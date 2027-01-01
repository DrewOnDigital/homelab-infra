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

## 2027

---

### January 2027 — My own scan exposed a routing hairpin

**What I did:**
- January 1: scanned the server VLAN with `nmap` from Genesis, then traced the switch alarm
  that followed
- Added static routes on Genesis and Ra, so traffic for VLANs 20 and 30 goes straight to Zeus
- Rebooted both machines and confirmed the routes came back

**Why:**
Both machines were sending VLAN traffic to the firewall, which sent it straight back to the
switch. The detour added a hop and put traffic on a link that didn't need it.

**What broke / surprised me:**
- [Zeus flagged a SYN attack on the firewall's port, not the port I was scanning from](../incidents/2027-01-01_nmap-routing-hairpin-postmortem.md)
- Every port I scanned on both servers came back `filtered`, even with services listening

**What I learned:**
- An alarm names the port traffic arrived on, not the host that sent it.
- Filtered means no answer. It doesn't say whether anything is listening.
- Save the "before" output first. I have it for Ra, but not for Genesis.

**Next:**
Rescan slowly to test whether the scan caused the alarm, then plan access lists on Zeus.

---

## 2026

---

### December 2026 — Relocation, WAN outages, management-plane migration, time synchronization across homelab nodes 

**What I did:**
- Moved the lab and put a TP-Link AX1500 (Osiris) at the edge
- Swapped the firewall's interface roles and upgraded OPNsense from 26.1 to 26.7
- Moved all infrastructure nodes to 172.16.1.0/24. See
  [`changes/2026-12-21_management-plane-migration.md`](../changes/2026-12-21_management-plane-migration.md)
- Added null routes for unused private ranges and disabled a route to a VLAN that didn't exist
- Turned off SSH passwords on the firewall and switch, so both need a key. See
  [`changes/2026-12-25_key-only-ssh.md`](../changes/2026-12-25_key-only-ssh.md)
- Closed three more migration follow-ups: switch time sync, one internal domain, and VLAN 40 removed
- Changed time in Jesus so Genesis, Jesus, and Zeus now show timestamps in the America/Chicago CST time zone

**Why:**
The move forced the edge to change anyway. Infrastructure and workloads needed to be
easy to tell apart, and the lab needed its own failure domain behind the household router.
Time needed to be both synchronized and easy to read, relative to time zone. 

**What broke / surprised me:**
- [WAN flapped, then died, after the move](../incidents/2026-12-18_post-relocation-wan-outage-postmortem.md)
- [The USB adapter detached and WAN never came back on its own](../incidents/2026-12-20_wan-usb-nic-detach-postmortem.md)
- [A typo exposed a routing loop](../incidents/2026-12-21_static-route-loop-postmortem.md)
- I renamed the hypervisor to `8.8.8.8` with one stray command
- The switch kept asking for a password because I'd stored my SSH key under the wrong username
- While retiring VLAN 40, I found the firewall and the switch both configured as `10.40.40.1`

**What I learned:**
- Make before break: add the new address, move the dependencies, remove the old one last.
- The longest prefix wins. Administrative distance only breaks ties.
- A change isn't done until it's saved and survives a reboot.
- SSH keys are matched per account, and the key's comment has no effect on login.
- Time zone synchonization is both essential for log review and for the engineer to clearly read logs. 

**Next:**
Further implementation of networking concepts learned from N+ 10-009 studies and exam. 
Passed N+ 10-009 on December 31, 2026.

---

*The May to August entries below were written in August 2026 from session notes.*

---

### August 2026 — Network+ sprint, and two firewall regressions

**What I did:**
Ran DNS recursive-resolution deep dives (`nslookup`/`drill`) and port
memorization drilling as part of Network+ prep (exam date: August 29).
Also hit and resolved two firewall-related regressions on Jesus: kazuya
(VLAN 30) losing outbound internet access due to outbound NAT reverting to
Automatic mode, and DNS resolution breaking network-wide after renaming
Jesus in the OPNsense UI.

**Why:**
Network+ is the fixed near-term milestone; the two live incidents doubled
as real-world validation of the troubleshooting methodology being studied
for the exam.

**What broke:**
- Kazuya lost internet access; confirmed root cause was outbound NAT mode
  on Automatic instead of Hybrid, fixed by switching to Hybrid. See:
  `incidents/2026-08-11_kazuya-vlan30-nat-regression-postmortem.md`.
- Renaming Jesus in the UI broke DNS network-wide; fixed via a gateway
  priority correction and adding explicit Unbound DNS forwarders
  (1.1.1.1, 8.8.8.8) — fix confirmed, exact causal mechanism not yet
  isolated between the two changes. See:
  `incidents/2026-08-12_jesus-rename-dns-breakage-postmortem.md`.

**What I learned:**
This is the second time outbound NAT/gateway-priority behavior has caused
an outage on Jesus — a pattern, not a one-off. A UI rename on core
infrastructure is a config-risk event, not a cosmetic change. The
raw-IP-ping-vs-nslookup triage is the fastest way to fork "NAT problem" vs.
"DNS problem" before touching any config.

**Next:**
- Isolate incident 4's root cause by testing the gateway priority fix and
  the DNS forwarder fix independently.
- Add a standing post-change checklist item: ping/dig triage across all
  VLANs after any Jesus or Zeus config change, including renames.
- Continue Network+ sprint toward the August 29 exam date.

---

### July 2026 — VLAN rollout, HOW_TO_LOG.md, and the LAN-to-WAN cascade

**What I did:**
Locked in the VLAN stack (10 BYOD / 20 Desktops / 30 Servers / 40 IoT / 1001
Management), configured the VLAN 1001 management trunk on Zeus, and diagnosed
a full LAN-to-WAN outage caused by three stacked misconfigurations —
backwards gateway priority, an implicit-deny firewall drop on VLAN 30, and an
outbound NAT scope gap for routed subnets. Also created `HOW_TO_LOG.md` to
formalize session logging discipline going forward.

**Why:**
The VLAN stack needed to move from "designed" to "actually enforced," and the
outage needed root-causing before more VLAN work could safely continue on
top of it.

**What broke:**
Adding a routine static route took down all outbound internet access
network-wide. Root-caused and fixed in sequence — gateway priority, then
firewall rule, then NAT — verifying connectivity after each step. See:
`incidents/2026-07_lan-wan-nat-vlan-cascade-postmortem.md`.

**What I learned:**
Automatic outbound NAT in OPNsense only covers directly-attached interfaces
— any subnet reached via static route needs manual/hybrid NAT, or it fails
silently on the return path. Implicit-deny firewall behavior also fails
silently — "not working" usually means "no rule for it," not "wrong rule."

**Next:** Begin Network+ exam prep sprint; keep hardening the VLAN/NAT
config against regression.

---

### June 2026 — Genesis buildout, NIC research, VLAN foundations

**What I did:**
Migrated off the retired nested-VM setup and stood up Genesis clean under
Proxmox VE. Researched USB-C-to-Ethernet chipset compatibility for Jesus's
LAN interface (RTL8153 vs. AX88179A on FreeBSD/OPNsense), deployed an
RTL8153-chipset adapter, and began locking in the VLAN stack (10/20/30/40/
1001).

**Why:**
The nested VMware→Proxmox architecture was being formally retired in favor
of real bare-metal — Genesis needed to be the clean foundation everything
else builds on.

**What broke:**
The RTL8153 adapter that research flagged as the "safe" chipset didn't hold
up in production on Jesus. Swapped to a Belkin USB-C NIC, which has been
stable since. See: `incidents/2026-06_jesus-nic-rtl8153-postmortem.md`.

**What I learned:**
Chipset-level compatibility research is necessary but not sufficient —
real-world burn-in testing on the actual hardware is what actually validates
a component for production use, not a spec sheet.

**Next:** Full VLAN architecture rollout across Zeus and Jesus.

---

### May 2026 — Alpha node storage crisis + stabilization

**What I did:**
Diagnosed and fully resolved a critical Proxmox storage crisis on the "alpha"
bare-metal node — EXT4 journal aborts and a reboot loop caused by a VM disk
creation consuming the last free Physical Extents in the volume group.
Executed a 7-step stabilization runbook: shrank swap, cleaned `/root`,
purged old packages, set journald limits, deployed hourly disk-monitoring
cron, and committed a formal incident report to GitHub.

**Why:**
Alpha was in a reboot loop with a read-only filesystem — this was a live
production-style incident, not a planned lab exercise.

**What broke:**
Ran the volume group's free space to zero without noticing, which cascaded
into I/O errors and forced the filesystem read-only.

**What I learned:**
LVM free-space monitoring isn't optional once you're running real workloads
on bare metal — the cron-based disk_check.sh threshold monitor came directly
out of this incident, not from planning ahead.

**Next:** Alpha was later decommissioned as the lab architecture consolidated
onto Genesis; this incident's monitoring habits carried forward.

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

Skills are tracked in the [main README](../README.md#skills-log).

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
