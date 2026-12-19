# proxmox-realtek-r8169-fix

Workaround scripts to **stabilize and speed up networking on Proxmox VE 8/9** hosts that use a **Realtek RTL8111/8168/8411** NIC driven by the **r8169** kernel driver.

[![Platform: Proxmox VE](.github/assets/badges/platform-proxmox.svg)](#requirements)
[![Driver: r8169](.github/assets/badges/driver-r8169.svg)](#requirements)
[![Scope: Host NIC](.github/assets/badges/scope-host-nic.svg)](#what-exactly-gets-installed)
[![Startup: systemd](.github/assets/badges/startup-systemd.svg)](systemd/disable-offloads@.service)

The project:
- Disables fragile NIC offloads (TSO/GSO/GRO/LRO, RX/TX checksum) **on the Proxmox host** for the chosen interface (e.g. `enp1s0`).
- Installs a templated **systemd unit** so settings persist across reboots: `disable-offloads@<iface>.service`.
- Can optionally append **`pcie_aspm=off`** to GRUB and run `update-grub` to disable PCIe-ASPM (often implicated in Realtek instability).
- Ships **verify** and **uninstall/rollback** helpers.

> ⚠️ This operates on the **host** (Debian bookworm/trixie base under Proxmox VE). It does **not** modify guests and does **not** build `r8168-dkms`.

---

## Symptoms this fix targets

- Upload **to** VMs is very slow (SFTP/SMB/HTTP), while downloads look fine or only slightly degraded.
- Many TCP **retransmissions** / duplicate ACKs under real workloads.
- `iperf3` forward looks okay, but protocols collapse under sustained TX load to a bridged VM.
- Occasionally kernel messages like:
  ```
  NETDEV WATCHDOG: enp1s0 (r8169): transmit queue timed out
  r8169 ... rtl_ocp_read_cond ... failed
  ```

**Root causes mitigated:**
- Buggy/fragile Realtek offload features with Linux bridges & KVM (segmentation/checksum offloads).
- **PCIe ASPM** power saving causing latency spikes / packet loss on Realtek controllers.

---

## Requirements

The instructions below are for Proxmox VE. The offload workaround itself does not require Proxmox: it may also work on other Linux hosts with an `r8169` interface, root access, Bash, systemd and `ethtool` at `/sbin/ethtool`. Use `--no-grub` unless the host boots with GRUB and provides `update-grub`. Other distributions have not been verified here.

- Proxmox VE **8 or 9** host, root shell.
- Realtek NIC bound to `r8169` (e.g. PCI ID `10ec:8168`).
- `git` to clone the repository, `ethtool` for driver and offload checks, and `lspci` for the hardware check below.

Check:
```bash
lspci -nnk | grep -A3 Ethernet
# … should show RTL8111/8168/8411 and: Kernel driver in use: r8169
```

---

## Quick start

Run these commands as root on the Proxmox host. Replace `enp1s0` with the physical interface that uses `r8169`, not the bridge. If this interface carries your management connection, have console access before changing its settings.

```bash
git clone https://github.com/Tooelite/proxmox-realtek-r8169-fix.git
cd proxmox-realtek-r8169-fix
iface=enp1s0
ethtool -k "$iface"  # Record the current flags if you may need to restore them.
bash bin/install.sh --iface "$iface" --no-grub
systemctl is-active "disable-offloads@$iface.service"
bash bin/verify.sh "$iface"
```

This applies the offload settings immediately and configures them for future boots. It leaves the boot configuration alone and does not require a reboot. The installer currently returns status `1` at the final GRUB check even after printing `Done` in `--no-grub` mode. Check the service and the actual offload flags rather than treating that status alone as the result.

For multiple Realtek ports, enable one instance per interface after installing the template:

```bash
systemctl enable --now disable-offloads@enp1s0.service
systemctl enable --now disable-offloads@enp2s0.service
```

### Optional: disable PCIe ASPM (GRUB only)

If the offload workaround alone does not resolve the issue and the host boots using GRUB, you can rerun `bash bin/install.sh --iface enp1s0 --grub` with your interface name. This edits `/etc/default/grub` and runs `update-grub`. The `pcie_aspm=off` setting applies to the whole host, not just this NIC. Reboot to apply it, then check `/proc/cmdline` for `pcie_aspm=off`. Skip this step if the host uses systemd-boot.

---

## Rollback

To remove the workaround for a single interface:

```bash
bash bin/uninstall.sh --iface enp1s0
```

The helper attempts to turn RX/TX checksum, TSO, GSO and GRO back on. It does not restore your previous offload settings or re-enable LRO. Compare the output of `ethtool -k enp1s0` with the flags you recorded before installation.

**Multiple interfaces:** The uninstaller removes the shared `disable-offloads@.service` template. Do not use it to roll back just one port while other ports still need the workaround. Disable only that port's systemd instance and restore its offload flags separately.

If you used this script to add `pcie_aspm=off` on a GRUB host and want to remove it too, add `--grub` to the uninstall command. The uninstaller runs `update-grub` when it removes the setting. Reboot to apply the change.

---

## What exactly gets installed?

```
/usr/local/sbin/realtek-offloads.sh        # helper that disables the selected offloads on the given iface
/etc/systemd/system/disable-offloads@.service  # templated oneshot unit calling the helper
```

The installer also **applies the offload settings immediately** (no reboot required for that part) and optionally patches `/etc/default/grub` to add `pcie_aspm=off` followed by `update-grub`.

---

## File tree

```
.
├─ README.md
├─ bin/
│  ├─ install.sh       # main installer (idempotent)
│  ├─ verify.sh        # driver/offload/ASPM status
│  └─ uninstall.sh     # rollback
└─ systemd/
   └─ disable-offloads@.service
```

---

## Security & Data Integrity FAQ

**Q: Is disabling RX/TX checksum / TSO/GSO/GRO/LRO dangerous?**  
**A:** No. It moves segmentation and checksumming from the NIC hardware to the Linux kernel (software). Data integrity is preserved; CPU cost at 1 Gbit/s is negligible on modern CPUs. In practice you get **more reliable** transfers because buggy hardware offloads no longer corrupt/fragment frames.

**Q: Why not install `r8168-dkms`?**  
**A:** DKMS adds maintenance overhead and can break on kernel updates. The offload+ASPM workaround is simple, robust, and sufficient for 1 Gbit/s. If you need a long‑term clean solution, consider a small **Intel I210/I350** PCIe NIC.

**Q: Does this affect guests?**  
**A:** No changes inside VMs. The fix is on the host NIC; guests benefit automatically via the bridge (`vmbr0`).

---

## Troubleshooting

- Verify the active settings:
  ```bash
  bash bin/verify.sh enp1s0
  # Check the supported offload flags. Expect pcie_aspm=off only after the optional GRUB step and reboot.
  ```
- If the NIC name differs (`ip link`), pass it explicitly: `--iface <name>`.
- If you still see timeouts/retransmits after the fix:
  - Ensure **virtio-net** in the VM, not e1000/rtl8139.
  - Check Windows AV on the client (downloads often bottleneck due to on-access scanning).
  - Consider swapping the Realtek NIC for an **Intel** card.

---

## License

[MIT License](LICENSE)
