# Postmortem: routing loop and private-range leak

**System:** Jesus (OPNsense firewall) and Zeus (Cisco SG300-10 L3 switch)
**Component:** Static routes
**Status:** Resolved and verified
**Severity:** Low (no user impact, found during testing)
**Date:** December 21, 2026

---

## Summary

A mistyped `traceroute` to an unused private address left the lab and reached the
ISP. Reviewing the firewall's routing table to find out why turned up a second
problem: a static route to a VLAN that doesn't exist, which made packets loop between
the firewall and the switch.

## Problem 1: private traffic leaking to the ISP

`172.16.82.83` isn't used anywhere in the lab. Nothing in the table matched it, so it
followed the default route out to the internet provider.

## Problem 2: the loop

```mermaid
sequenceDiagram
    participant S as VLAN 30 server
    participant Z as Zeus (L3 switch)
    participant J as Jesus (firewall)
    S->>Z: packet for 10.10.10.50
    Z->>J: no VLAN 10 here, use default route
    J->>Z: static route says 10.10.10.0/24 is behind Zeus
    Z->>J: no VLAN 10 here, use default route
    Note over Z,J: repeats until TTL reaches 0
```

`tracert -d 10.10.10.50` showed all 30 hops alternating between the two devices.

## Root cause

- The firewall had a static route for `10.10.10.0/24`, but VLAN 10 was never built on
  the switch.
- Neither device had a catch-all for private ranges that aren't in use.

## Fix, in this order

1. Backed up the firewall config.
2. Added null routes for `10.0.0.0/8` and `172.16.0.0/12` on the firewall.
3. Disabled the `10.10.10.0/24` route.
4. Tested from a VLAN 30 server.

**Order matters.** Disabling the route first would have sent `10.10.10.x` traffic out
to the ISP, the same leak as Problem 1.

**Why live networks still work:** the longest prefix wins. Real subnets are `/24`s, so
they beat the `/8` and `/12`. Only unused addresses fall through to the null route.

## Verification

| Check from a VLAN 30 server | Result |
|---|---|
| Ping the firewall | Pass |
| Ping `8.8.8.8` | Pass |
| DNS lookup | Pass |
| `tracert` to `10.10.10.50` no longer loops | Pass |

## Lessons learned

- **Build the VLAN before the route to it.** A route to nowhere is worse than none.
- **Known gap:** if a live VLAN goes down on the switch, the firewall's `/24` still
  points there and the loop returns. The null route for that case belongs on the
  **switch**, the device that owns the subnet.

## Follow-ups

- [ ] Add a null route on the switch covering the VLAN ranges it owns
- [x] Remove leftover VLAN 40 configuration from both devices (December 25)

---
*Written from session notes in December 2026.*
