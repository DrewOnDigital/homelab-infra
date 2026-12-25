# Change record: management-plane migration to 172.16.1.0/24

| | |
|---|---|
| **Window** | December 21, 2026, about 01:45–04:30 CST |
| **Scope** | Firewall, Layer 3 switch, hypervisor, admin workstation |
| **Type** | Planned change, written playbook, rollback point set before starting |
| **Result** | Complete. All infrastructure nodes on 172.16.1.0/24, end-to-end checks passed |
| **Cleanup left** | See [Follow-ups](#follow-ups) |

---

## Summary

After relocating the lab, I put a TP-Link AX1500 router at the customer edge and
moved every infrastructure node from `192.168.1.0/24` to `172.16.1.0/24`. Server
and desktop VLANs kept their `10.x` addresses, so no workload had to be rebuilt.

The switch briefly held its old and new addresses at the same time. That let each
dependency move one by one, and the old address came off last
(make-before-break).

## Why

- **Separate infrastructure from workloads at a glance.** `172.16.x` is
  infrastructure, `10.x` is workloads.
- **Get off a default range.** `192.168.1.0/24` is what many consumer routers ship
  with, which invites overlaps on any new site or VPN.
- **Contain failures.** The household runs on the edge router. The lab sits behind
  its own firewall, so a lab outage can't take the house offline.

## Topology after the change

```mermaid
graph TD
    ISP["ISP"] --> OSIRIS["Osiris: edge router<br/>TP-Link AX1500<br/>192.168.0.1"]
    OSIRIS --> HOME["Household and IoT devices<br/>192.168.0.0/24"]
    OSIRIS -->|"WAN 192.168.0.2"| JESUS["Jesus: OPNsense 26.7 firewall<br/>172.16.1.1"]
    JESUS -->|"LAN 172.16.1.0/24"| ZEUS["Zeus: Cisco SG300-10 L3 switch<br/>172.16.1.2"]
    ZEUS --> RA["Ra: admin workstation<br/>172.16.1.3"]
    ZEUS -->|"VLAN 20 + 30 tagged"| GENESIS["Genesis: Proxmox VE<br/>172.16.1.4"]
    GENESIS --> V20["VLAN 20 Desktops<br/>10.20.20.0/24"]
    GENESIS --> V30["VLAN 30 Servers<br/>10.30.30.0/24"]
```

## Addressing

| Node | Role | Before | After |
|---|---|---|---|
| Osiris | Edge router | (new) | 192.168.0.1/24 |
| Jesus | OPNsense firewall | 192.168.1.1 | 172.16.1.1/24 |
| Zeus | Cisco SG300-10 L3 switch | 192.168.1.4 | 172.16.1.2/24 |
| Ra | Admin workstation | 192.168.1.3 | 172.16.1.3/24 |
| Genesis | Proxmox VE hypervisor | 192.168.1.2 | 172.16.1.4/24 |
| VLAN 20 / VLAN 30 | Workloads | 10.20.20.0/24, 10.30.30.0/24 | Unchanged |

**Deviation from plan:** the playbook had Genesis on `.2` and Zeus on `.4`. Zeus
was set to `.2` during the window, so Genesis took `.4`, and every later step was
adjusted to match.

## Rollback plan

- Exported the firewall and switch configs, and copied the hypervisor's network
  files, before touching anything.
- Left the switch's changes in **running-config only** until the checks passed. A
  power cycle would have restored the old state.
- Gave the admin workstation an address on **both** subnets, so it couldn't be
  locked out mid-change.

## What I changed, in order

1. **Firewall:** LAN interface to `172.16.1.1`.
2. **Admin workstation:** added `172.16.1.3` next to the old address.
3. **Switch:** enabled SSH, then added `172.16.1.2` on VLAN 1. The SG300 kept the
   old address too, which made the make-before-break approach possible.
4. **Switch:** default gateway to `172.16.1.1`, and DNS in both DHCP pools (VLAN 20
   and VLAN 30) to `172.16.1.1`.
5. **Firewall:** moved the gateway used for the VLAN routes to `172.16.1.2`.
6. **Verified** from a server on VLAN 30, then saved the switch config.
7. **Switch:** removed `192.168.1.4`. The `192.168.1.0/24` route went with it. Saved
   again, then **reloaded the switch** to prove the saved config boots.
8. **Firewall:** moved the LAN DHCP range to `172.16.1.100–199`.
9. **Hypervisor:** updated the bridge address, gateway, `/etc/hosts` and
   `/etc/resolv.conf`.

## Verification

Raw IP first, then DNS. If the first passes and the second fails, the problem is
name resolution, not routing.

| Check | Result |
|---|---|
| VLAN 30 server: gateway, firewall, `8.8.8.8`, then DNS lookup | Pass |
| Admin workstation: raw IP, then DNS | Pass |
| Hypervisor: raw IP, then DNS | Pass |
| Proxmox web UI on port 8006 | Pass |
| Switch config survives a reload | Pass |
| `192.168.1.0/24` gone from the switch's routing table | Pass |

## What went wrong, and what I learned

- **A DHCP scope doesn't follow its interface.** After the firewall's LAN address
  moved, its DHCP range still pointed at the old subnet, so a VLAN 1 client timed
  out waiting for a lease. The range has to sit inside the interface's subnet.
- **`hostname -- 8.8.8.8` renames the machine.** With an argument, `hostname`
  writes instead of reads, so I accidentally renamed the hypervisor. A check in the
  playbook (`hostname --ip-address`) returned the wrong answer and exposed it. Fixed
  with `hostnamectl set-hostname`.
- **Removal syntax differs by platform.** The SG300 takes `no ip address <address>`
  with no mask. Left bare, the command can remove every address on the interface,
  including the one carrying your session.
- **Old switch, modern SSH client.** The switch only offers legacy algorithms. I
  allowed them for that one host in `~/.ssh/config` instead of weakening the client
  for everything.

## Follow-ups

- [x] Confirm key-only SSH on the firewall and the switch
      ([done December 25](2026-12-25_key-only-ssh.md))
- [ ] Remove the workstation's leftover `192.168.1.3` address
- [ ] Move the game console off VLAN 1, so 172.16.1.0/24 carries infrastructure only
- [x] Set time sync (SNTP) on the switch, whose clock was never set
      (done December 25: it syncs from the firewall)
- [x] Retire VLAN 40 on the firewall and switch (IoT now lives on the edge router)
      (done December 25: VLAN, interfaces and alias entry removed)
- [x] Use one internal domain across the firewall and hypervisor
      (done December 25: both use `internal`)
- [ ] Replace the USB WAN adapter ([why](../incidents/2026-12-20_wan-usb-nic-detach-postmortem.md))

## Related

- [Post-relocation WAN outage, Dec 18–19](../incidents/2026-12-18_post-relocation-wan-outage-postmortem.md)
- [WAN down after USB adapter detach, Dec 20](../incidents/2026-12-20_wan-usb-nic-detach-postmortem.md)
- [Routing loop and private-range leak, Dec 21](../incidents/2026-12-21_static-route-loop-postmortem.md)
