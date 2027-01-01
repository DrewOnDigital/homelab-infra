# Networking

Current network design for the lab. Last verified December 25, 2026.
Host routes added January 1, 2027.

---

## Address plan

| Network | Purpose | Gateway | DHCP server |
|---|---|---|---|
| 192.168.0.0/24 | Household and IoT, on the edge router | Osiris, 192.168.0.1 | Osiris |
| 172.16.1.0/24 | Lab infrastructure (VLAN 1) | Jesus, 172.16.1.1 | Jesus, .100–.199 |
| 10.20.20.0/24 | VLAN 20, Desktops | Zeus, 10.20.20.1 | Zeus |
| 10.30.30.0/24 | VLAN 30, Servers | Zeus, 10.30.30.1 | Zeus |

Infrastructure uses `172.16.x`. Workloads use `10.x`.

## Who does what

| Device | Job |
|---|---|
| **Osiris**, TP-Link AX1500 | Customer edge: ISP uplink, household Wi-Fi |
| **Jesus**, OPNsense 26.7 | Lab firewall, NAT, DNS and time source (NTP) |
| **Zeus**, Cisco SG300-10 | Layer 3 switch: routes between VLANs, DHCP for VLANs 20 and 30 |

## Routing

| Device | Destination | Next hop |
|---|---|---|
| Jesus | default | Osiris, 192.168.0.1 |
| Jesus | 10.20.20.0/24, 10.30.30.0/24 | Zeus, 172.16.1.2 |
| Jesus | 10.0.0.0/8, 172.16.0.0/12 | Null (drops unused private ranges) |
| Zeus | default | Jesus, 172.16.1.1 |
| Genesis, Ra | default | Jesus, 172.16.1.1 |
| Genesis, Ra | 10.20.20.0/24, 10.30.30.0/24 | Zeus, 172.16.1.2 |

## Settings that must not drift

- Outbound NAT mode on Jesus is **Hybrid**. Automatic mode misses the VLANs routed
  behind Zeus.
- WAN is marked as the **upstream gateway**. The gateway pointing at Zeus is not.
- DNS in both of Zeus's DHCP pools is `172.16.1.1`.

After any change, run the
[post-change checklist](../progress/HOW_TO_LOG.md): raw IP first, then DNS.

## Known gaps

- No access lists between VLANs yet, so inter-VLAN traffic is unfiltered.
  Genesis and Ra also reach VLANs 20 and 30 without crossing the firewall.
- WAN runs on a USB adapter that has already failed once.

## Change history

- [2027-01-01: host routes for VLANs 20 and 30](../incidents/2027-01-01_nmap-routing-hairpin-postmortem.md)
- [2026-12-21: management-plane migration](../changes/2026-12-21_management-plane-migration.md)
