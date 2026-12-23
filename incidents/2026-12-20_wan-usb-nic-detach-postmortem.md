# Postmortem: WAN stayed down after the USB adapter detached

**System:** Jesus (OPNsense 26.7 firewall)
**Component:** USB-C Ethernet adapter on WAN (`ue0`)
**Status:** Service restored by reboot. Permanent fix pending
**Severity:** High (single WAN path for the lab)
**Date:** December 20, 2026, evening

---

## Summary

The WAN adapter dropped off the USB bus and reattached, but the WAN interface never
came back. DNS lookups failed and the firewall had no default route. A reboot
restored service.

## Diagnosis

| Evidence | What it meant |
|---|---|
| `spurious link down (PHY link up), overriding` | The 26.7 driver fix was working and ignoring false link drops |
| `ure0: at uhub0 ... (disconnected)` | The whole adapter left the USB bus, which is a different failure |
| `traceroute` error: `findsaddr: failed` | No default route |
| DNS `SERVFAIL` | A result of the missing route, not the cause |

## Root cause

**Trigger (confirmed):** the adapter detached from USB. Why it detached is unknown.

**Why it stayed down (theory):** OPNsense rebuilds an interface on a link-up event,
and the driver only checks for link while the interface is running. A reattached
adapter comes up disabled, so it never reports link-up. The reboot fits this theory
but doesn't prove it.

**Next time:** run `configctl interface reconfigure wan` **before** rebooting. If
that alone restores WAN, the theory holds.

## Correction to an earlier postmortem

The [June 2026 NIC postmortem](2026-06_jesus-nic-rtl8153-postmortem.md) called this
adapter confirmed stable. It uses the same Realtek RTL8153 family as the adapter it
replaced, so that conclusion no longer holds.

## Options for a permanent fix

| Option | Trade-off |
|---|---|
| Auto-recovery rule on reattach | Quick, but the adapter stays unreliable |
| Router-on-a-stick: WAN and LAN as tagged VLANs on the built-in port | No USB and no cost. WAN then depends on the switch |
| New firewall hardware with two or more Intel NICs | Cleanest, and costs money |

Router-on-a-stick is the current front-runner. It gets its own change window.

## Changes made

- Marked WAN as the **upstream gateway**. It had been winning the default route only
  on a one-point priority difference (254 vs 255).

---
*Written from session notes in December 2026.*
