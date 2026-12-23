# Engineering Journal

> Running log of decisions made, things broken, things learned, and ground gained.
> Not polished. Just honest.

---

## How to read this

Each entry covers:

- **What I did** — the actual task or change
- **Why** — the reasoning behind it
- **What broke / surprised me** — real talk
- **What I learned** — the actual takeaway
- **Next** — what this unlocks

---

## 2026

---

### December 2026 — Relocation, WAN outages, and the management-plane migration

**What I did:**
- Moved the lab and put a TP-Link AX1500 (Osiris) at the edge
- Swapped the firewall's interface roles and upgraded OPNsense from 26.1 to 26.7
- Moved all infrastructure nodes to 172.16.1.0/24. See
  [`changes/2026-12-21_management-plane-migration.md`](../changes/2026-12-21_management-plane-migration.md)
- Added null routes for unused private ranges and disabled a route to a VLAN that didn't exist

**Why:**
The move forced the edge to change anyway. Infrastructure and workloads needed to be
easy to tell apart, and the lab needed its own failure domain behind the household router.

**What broke / surprised me:**
- [WAN flapped, then died, after the move](../incidents/2026-12-18_post-relocation-wan-outage-postmortem.md)
- [The USB adapter detached and WAN never came back on its own](../incidents/2026-12-20_wan-usb-nic-detach-postmortem.md)
- [A typo exposed a routing loop](../incidents/2026-12-21_static-route-loop-postmortem.md)
- I renamed the hypervisor to `8.8.8.8` with one stray command

**What I learned:**
- Make before break: add the new address, move the dependencies, remove the old one last.
- The longest prefix wins. Administrative distance only breaks ties.
- A change isn't done until it's saved and survives a reboot.

**Next:**
Close the migration follow-ups, starting with key-only SSH.

---

*April–August 2026 entries: [`JOURNAL_backfill_apr-aug_2026.md`](JOURNAL_backfill_apr-aug_2026.md)*

---

### April 2026 — Infrastructure baseline + GitHub portfolio setup

**What I did:**
- Documented existing lab architecture: Win11 + VMware Workstation (Type 2) with 3 nested
  Proxmox VE VMs (pve-vm-1/2/3), all running Ubuntu 22.04 LTS as the workload OS
- Bare metal Proxmox node on Switch B identified as high-performance / future K8s node
- Overhauled homelab-infra GitHub repo: replaced placeholder content with real architecture docs,
  Mermaid topology diagram, cert tracker, project roadmap table, and per-folder READMEs
- Fixed git_auto_push.sh — removed double-commit bug
- Removed index.html which contained fictional hardware that did not match the actual lab

**Why:**
No documentation = no portfolio. Writing architecture docs also forces you to actually understand
your own architecture — gaps become visible immediately.

**What broke / surprised me:**
- index.html listed a Dell PowerEdge R640, Synology NAS, and Ubiquiti Dream Machine — none of
  which are in the actual lab. Lesson: fake documentation is worse than no documentation.
- git_auto_push.sh double-commit bug was silently failing on every push.

**What I learned:**
- The VMware → Proxmox → Ubuntu nested virtualization stack is a legitimate interview talking point.
- GitHub repos are part of the portfolio. Treat them that way from day one.
- Documenting limitations honestly is more credible than pretending the lab is further along.

**Next:**
- Homelab Project 01: Docker containerization baseline
- Network Phase 1: Static IP assignment
- AWS SAA-C03 prep begins in parallel with new job ramp-up

---

### February 2026 — Lab genesis + cert track begins

**What I did:**
- Stood up VMware Workstation on Win11 desktop as primary lab host
- Created 3 nested Proxmox VE VMs (pve-vm-1/2/3) inside VMware
- Spun up Ubuntu 22.04 VMs inside Proxmox as primary workload environment
- Set up RHEL 9 VM directly in VMware for enterprise sysadmin practice
- Enrolled in AWS CLF-C02 study track

**Why:**
After years of being golden handcuffed in IT Support, the decision was made to aggressively
close the gap through a real homelab — depth you can demonstrate, not just describe.

**What broke / surprised me:**
Nested virtualization requires explicitly enabling VT-x/AMD-V passthrough in VMware settings.
First attempt had Proxmox VMs running without hardware virtualization — sluggish, Proxmox complained.

**What I learned:**
- Type 1 vs Type 2 performance difference is tangible when you run nested layers.
- Ubuntu 22.04 LTS is the right workload OS: stable, 5-year LTS window, massive docs.
- Starting with DHCP is fine. Staying with DHCP is a problem.

**Next:**
Pass AWS CLF-C02 (March 2026) ✅

---

## Skills log

| Skill | Context | Confidence |
|---|---|---|
| Proxmox VE — VM provisioning | Lab setup | Comfortable |
| Nested virtualization (VMware → PVE) | Lab architecture | Comfortable |
| Ubuntu 22.04 — server baseline | All lab VMs | Comfortable |
| VMware Workstation Pro | Lab host | Comfortable |
| Git — branching, staging, committing | Daily practice | Comfortable |
| Bash scripting | git_auto_push.sh + utilities | Developing |
| AWS — cloud fundamentals | CLF-C02 passed | Comfortable |
| Azure — cloud fundamentals | AZ-900 passed | Comfortable |
| Docker + Compose | Project 01 — in progress | Developing |

---

## Template

```
### [Month Year] — [Short title]

**What I did:**

**Why:**

**What broke / surprised me:**

**What I learned:**

**Next:**
```

*This journal is part of [homelab-infra](https://github.com/DrewOnDigital/homelab-infra)*
