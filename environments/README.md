# Environments

What's running, and on what. Last reviewed December 25, 2026.

---

## Physical nodes

| Node | Role | Hardware | Software |
|---|---|---|---|
| Osiris | Edge router | TP-Link AX1500 | Vendor firmware |
| Jesus | Firewall | HP 14-dk1013od laptop, 16GB RAM | OPNsense 26.7 |
| Zeus | Layer 3 switch | Cisco SG300-10 | Vendor firmware |
| Genesis | Hypervisor | Acer Nitro AN515, Intel i7, 32GB RAM, 1TB HDD | Proxmox VE |
| Ra | Admin workstation | MacBook Air | macOS |

Jesus's interfaces: the built-in Realtek port is LAN, and `ue0` (Belkin USB-C) is WAN.

## Virtual machines on Genesis

| VM | OS | VLAN | Status |
|---|---|---|---|
| Kazuya | Windows Server 2025 | 30, Servers | Patched baseline, November 2026. Domain controller promotion planned |
| Armor-King | Ubuntu Server 26.04 | 30, Servers | Patched baseline, November 2026 |
| Scorpion | Kali Linux 2026.2 | 20, Desktops | For future security testing |

## VM build standard

- UEFI firmware (OVMF) on the q35 machine type
- VirtIO disk and network drivers
- VLAN tag set on the VM's network adapter
- Guest agent installed on Linux VMs
- Raw IP test, then DNS test, before calling it done
- Snapshot of the clean, patched state

## Retired

| Environment | Notes |
|---|---|
| Nested Proxmox inside VMware Workstation | Replaced by Genesis in mid-2026 |
| Alpha, an earlier Proxmox node | See [`nodes/alpha/`](../nodes/alpha/README.md) |
