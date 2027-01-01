# homelab-infra

> Infrastructure documentation and engineering journal for my SRE/DevOps transition.
>  
> Built from scratch.
>  
> Broken on purpose.
>  
> Fixed with intent.

[![Proxmox](https://img.shields.io/badge/Proxmox-VE-E57000?logo=proxmox&logoColor=white)](https://www.proxmox.com/) [![OPNsense](https://img.shields.io/badge/OPNsense-Firewall-D94F00?logo=freebsd&logoColor=white)](https://opnsense.org/) [![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04_LTS-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/) [![Windows Server](https://img.shields.io/badge/Windows_Server-2025-0078D6?logo=windows&logoColor=white)](https://www.microsoft.com/windows-server) [![AWS CLF-C02](https://img.shields.io/badge/AWS-CLF--C02-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/certification/) [![AZ-900](https://img.shields.io/badge/Azure-AZ--900-0089D6?logo=microsoftazure&logoColor=white)](https://learn.microsoft.com/en-us/certifications/azure-fundamentals/)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-andrew--jones-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/andrew-jones-8779b6247/) [![YouTube](https://img.shields.io/badge/YouTube-DrewOnDigital-FF0000?logo=youtube&logoColor=white)](https://youtube.com/@DrewonDigital) [![Twitch](https://img.shields.io/badge/Twitch-DrewOnDigital-9146FF?logo=twitch&logoColor=white)](https://twitch.tv/DrewOnDigital) [![TikTok](https://img.shields.io/badge/TikTok-drewondigital-000000?logo=tiktok&logoColor=white)](https://tiktok.com/@drewondigital)

---

## About

**Andrew Jones** · Dallas–Fort Worth, TX

Over a decade in IT Support Engineering  → actively transitioning to **Junior SRE / DevOps Engineer**.

This repo is the infrastructure spine of that transition — a living system that documents architecture decisions,
incidents survived, and lessons learned along the way.

This is not a tutorial repo. This is a real lab, running real services, breaking in real ways, and getting fixed
with real root-cause diagnosis — not "restart it and hope."

---

## Start here

**[Management-plane migration, December 2026](changes/2026-12-21_management-plane-migration.md)**:
a planned change window that moved every infrastructure node to a new network, with a
rollback plan, verification results and an honest list of what's left.

---

## Current state (as of January 2027)

A firewalled, VLAN-segmented lab on real hardware, sitting behind its own edge router
with a bare-metal hypervisor running the server workloads.

### Physical & logical topology

```mermaid
graph TD
    ISP["ISP"] --> OSIRIS["Osiris: edge router<br/>TP-Link AX1500"]
    OSIRIS --> HOME["Household and IoT devices"]
    OSIRIS -->|"WAN"| JESUS["Jesus: OPNsense 26.7 firewall"]
    JESUS -->|"LAN 172.16.1.0/24"| ZEUS["Zeus: Cisco SG300-10<br/>L3 switch, inter-VLAN routing"]
    ZEUS -->|"GE8"| RA["Ra: MacBook, admin client"]
    ZEUS -->|"GE9: VLAN 20 + 30 tagged"| GENESIS["Genesis: Proxmox VE"]
    GENESIS --> KAZUYA["Kazuya: Windows Server 2025<br/>VLAN 30"]
    GENESIS --> ARMORKING["Armor-King: Ubuntu Server 26.04<br/>VLAN 30"]
    GENESIS --> SCORPION["Scorpion: Kali Linux<br/>VLAN 20"]
```

### Networks

| VLAN | Name | Subnet | Gateway | Notes |
| --- | --- | --- | --- | --- |
| 1 | Infrastructure | 172.16.1.0/24 | Jesus, 172.16.1.1 | Firewall, switch, hypervisor, admin client |
| 20 | Desktops | 10.20.20.0/24 | Zeus, 10.20.20.1 | Routed by Zeus, static route on Jesus |
| 30 | Servers | 10.30.30.0/24 | Zeus, 10.30.30.1 | Routed by Zeus, static route on Jesus |

Full address plan, routing table and known gaps: [`networking/`](networking/README.md).

### Hardware

| Node | Role | Hardware |
| --- | --- | --- |
| Osiris | Edge router | TP-Link AX1500 (Wi-Fi 6) |
| Jesus | Firewall | HP 14-dk1013od, 16GB RAM, OPNsense 26.7 |
| Zeus | L3 managed switch | Cisco SG300-10 |
| Genesis | Hypervisor | Acer Nitro AN515, 32GB RAM, Proxmox VE |
| Ra | Admin client | MacBook Air |

---

## Recent work

**Changes**

- **[Key-only SSH](changes/2026-12-25_key-only-ssh.md)** (Dec 2026):
  turned off SSH passwords on the firewall and switch, then proved both refuse them.
- **[Management-plane migration](changes/2026-12-21_management-plane-migration.md)** (Dec 2026):
  re-addressed the firewall, switch, hypervisor and admin client without rebuilding a workload.

**Incidents**

- **[Routing hairpin found by my own scan](incidents/2027-01-01_nmap-routing-hairpin-postmortem.md)** (Jan 2027):
  a switch alarm on the wrong port led to a detour through the firewall. Fixed with static routes.
- **[Routing loop and private-range leak](incidents/2026-12-21_static-route-loop-postmortem.md)** (Dec 2026):
  a route to a VLAN that didn't exist bounced packets until TTL expired. Fixed with null routes.
- **[WAN down after USB adapter detach](incidents/2026-12-20_wan-usb-nic-detach-postmortem.md)** (Dec 2026):
  separated a hardware detach from an already-fixed driver bug using kernel messages.
- **[Post-relocation WAN outage](incidents/2026-12-18_post-relocation-wan-outage-postmortem.md)** (Dec 2026):
  thousands of link flaps, then no carrier. Restored, with the root cause marked unproven.
- **[Hostname-rename DNS outage](incidents/2026-08-12_jesus-rename-dns-breakage-postmortem.md)** (Aug 2026):
  a cosmetic rename on the firewall took DNS down across the network.
- **[NAT regression on the server VLAN](incidents/2026-08-11_kazuya-vlan30-nat-regression-postmortem.md)** (Aug 2026):
  internal routing stayed healthy while one subnet lost internet access.
- **[LAN-to-WAN cascade](incidents/2026-07_lan-wan-nat-vlan-cascade-postmortem.md)** (Jul 2026):
  three stacked misconfigurations: gateway priority, firewall rule, NAT scope.
- **[Firewall NIC instability](incidents/2026-06_jesus-nic-rtl8153-postmortem.md)** (Jun 2026):
  why a "supported" chipset still failed in production.

---

## Certifications

| Certification | Status | Date |
| --- | --- | --- |
| AZ-900 — Azure Fundamentals | ✅ Passed | December 2024 |
| AWS CLF-C02 — Cloud Practitioner | ✅ Passed | March 2026 |
| CompTIA Network+ | ✅ Passed  | December 2026 |
| CompTIA Security+ | 🔄 In progress| — |
| AWS SAA-C03 — Solutions Architect Associate | 📋 Queued | — |

---

## What's next
 
- Close the [migration follow-ups](changes/2026-12-21_management-plane-migration.md#follow-ups)
- Take the USB adapter out of the WAN path
- Add access lists between VLANs
- Promote Kazuya to an Active Directory domain controller

---

## Repository structure

```
homelab-infra/
├── README.md          ← You are here: current state + hub
├── changes/           ← Planned changes: plan, rollback, verification
├── incidents/         ← Unplanned outages: postmortems
├── networking/        ← Address plan, routing, known gaps
├── architecture/      ← Design decisions and known limitations
├── environments/      ← Hardware, virtual machines, build standard
├── nodes/             ← Archived files from a retired node
└── progress/          ← Engineering journal and logging guide
```

---

## Engineering journal

Running notes on decisions made, things broken, things learned, and skills acquired are tracked in
[`progress/JOURNAL.md`](progress/JOURNAL.md).

---

## Skills log

| Skill | Context | Confidence |
| --- | --- | --- |
| OPNsense firewall administration | Jesus — NAT, routing, interface config | Comfortable |
| VLAN design & segmentation | Segmented network across Zeus + Jesus | Comfortable |
| Cisco SG300 L3 switching | Zeus — inter-VLAN routing, port/VLAN mgmt | Developing |
| Network incident diagnosis | NAT gap, DNS outage, routing loop | Comfortable |
| Change management | Planned window, rollback point, verification | Developing |
| FreeBSD driver-level troubleshooting | `ure` driver race condition on Jesus | Developing |
| Proxmox VE — bare metal hypervisor | Genesis | Comfortable |
| Git — branching, staging, committing | Daily practice | Developing |
| Windows Server 2025 | Daily practice | Developing |
| AWS — cloud fundamentals | CLF-C02 passed | Comfortable |
| Azure — cloud fundamentals | AZ-900 passed | Comfortable |
| Networking — network fundamentals | CompTIA N+ 10-009 passed | Comfortable |

---

## Tech stack

`OPNsense` `FreeBSD` `Linux` `Proxmox VE` `Cisco SG300` `Ubuntu Server` `Windows Server` `VLAN/802.1Q` `AWS` `Azure`

---

*Last updated: January 1, 2027 · DFW, TX*
