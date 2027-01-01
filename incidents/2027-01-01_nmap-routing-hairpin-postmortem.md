# Postmortem: my own nmap scan exposed a routing hairpin

**System:** Genesis (Proxmox), Ra (admin workstation), Zeus (Cisco SG300-10 L3 switch)
and Jesus (OPNsense firewall)
**Component:** Host routing tables and switch SYN protection
**Status:** Hairpin fixed and verified. The link between the scan and the alarm is
**not proven**
**Severity:** Low (no outage observed, found during testing)
**Date:** January 1, 2027

---

## Summary

I ran an `nmap` scan from the hypervisor against the server VLAN, and the switch logged
a TCP SYN attack. The alarm named the firewall's port, not the hypervisor's. Following
that mismatch turned up a routing hairpin: the hypervisor and the admin workstation were
sending VLAN traffic to the firewall, which sent it straight back to the switch. Two
static routes on each machine removed the detour.

## Diagnosis

| Evidence | What it meant |
|---|---|
| 14:55:15 CST, Zeus logged `SECSYNBLOCKED`: TCP SYN attack on `gi10`, blocked for 60 seconds | Zeus saw new connections arriving too fast on one port |
| `gi10` is Jesus's port. Genesis, which ran the scan, is on `gi9` | The traffic reached Zeus by way of Jesus |
| Route lookup on Ra for `10.30.30.1`: matched `default`, gateway `172.16.1.1` | Ra had no specific route to VLAN 30, so it used Jesus |

## The hairpin

```mermaid
sequenceDiagram
    participant G as Genesis (gi9)
    participant Z as Zeus (L3 switch)
    participant J as Jesus (gi10)
    participant S as VLAN 30 server
    Note over G,S: Before
    G->>Z: packet for 10.30.30.6, sent to the default gateway
    Z->>J: switched out gi10
    J->>Z: static route says 10.30.30.0/24 is behind Zeus
    Z->>S: routed to VLAN 30
    Note over G,S: After
    G->>Z: packet for 10.30.30.6, sent to Zeus
    Z->>S: routed to VLAN 30
```

## Root cause

Genesis and Ra had no specific route to `10.20.20.0/24` or `10.30.30.0/24`. Traffic for
those VLANs followed the default route to Jesus, and Jesus's own static routes sent it
back to Zeus.

- **Ra (confirmed):** I saved the route lookup before the fix.
- **Genesis (inferred):** I didn't save a "before" lookup. The alarm on `gi10` and the
  same default gateway point to the same path.

## Fix, in this order

1. **Genesis:** added routes to `10.20.20.0/24` and `10.30.30.0/24` via `172.16.1.2`.
2. **Genesis:** backed up `/etc/network/interfaces`, then made both routes permanent with
   `post-up` lines under `vmbr0`.
3. **Genesis:** rebooted to prove the saved config works.
4. **Ra:** saved the same two routes with `networksetup`, then rebooted.

The default route still points at Jesus on both machines. Only the two VLANs changed path.

## Verification

| Check | Result |
|---|---|
| Genesis after a reboot: both routes present, default still via `172.16.1.1` | Pass |
| Genesis: ping `10.30.30.1`, Armor-King and `8.8.8.8` | Pass |
| Genesis: ping `google.com` by name | Pass |
| Genesis: ping Kazuya | Pass, after 7 missed replies while it was still booting |
| Ra: lookup for `10.30.30.1` now matches `10.30.30.0`, gateway `172.16.1.2` | Pass |
| Ra after a reboot: routes still present | Pass |
| Traffic to a host on VLAN 20 | Not tested |

## What isn't proven

- **That the scan caused the alarm.** The timing and the path both fit. A rate-limited
  rescan would test it, and I haven't run one.
- **Why every port looked filtered.** All 1,000 TCP ports scanned on Armor-King and Kazuya
  came back `filtered`. Each host's own firewall is the likely reason, but the switch may
  have been dropping the same probes during its 60-second block. I didn't capture a
  firewall log entry that would separate the two.

## Trade-offs

- **Jesus can't filter this traffic.** Genesis and Ra now go around the firewall to reach
  VLANs 20 and 30, so any filtering has to be an access list on Zeus.
- **The alarm can still fire.** The fix changed the path, not the scan rate. I'd expect a
  fast scan from Genesis to trip `gi9` next, and that port also carries the VMs.

## Lessons learned

- **An alarm names the port traffic arrived on**, not the host that sent it.
- **The longest prefix wins.** A `/24` beats `0.0.0.0/0`, so two routes moved two networks
  and left internet traffic alone.
- **Filtered means no answer.** It doesn't say whether anything is listening.
- **Empty output means unknown, not no.**
- **`ip route add` is lost at reboot** unless the route is also saved.
- **Save the "before" first.** I did it for Ra and not for Genesis, so only one of the two
  is confirmed.

## Follow-ups

- [ ] Rescan at `--max-rate 40` and check for a new alarm
- [ ] Capture a host firewall log entry during that rescan
- [ ] Test a VLAN 20 host from Genesis and Ra
- [ ] Add access lists between VLANs on Zeus, and check first that they work alongside SYN
      protection on the same port
- [ ] Decide whether infrastructure hosts should have SSH access to Armor-King

## Related

- [Routing loop and private-range leak, Dec 21](2026-12-21_static-route-loop-postmortem.md)
- [Management-plane migration, Dec 21](../changes/2026-12-21_management-plane-migration.md)

---
*Written from session notes in January 2027.*
