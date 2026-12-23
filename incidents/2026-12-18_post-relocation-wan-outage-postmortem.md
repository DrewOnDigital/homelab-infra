# Postmortem: WAN outage after relocating the lab

**System:** Jesus (OPNsense firewall)
**Component:** WAN interface on a USB-C Ethernet adapter (`ue0`, FreeBSD `ure` driver)
**Status:** Service restored. Root cause **not proven**
**Severity:** High (no internet for the lab; household unaffected behind the edge router)
**Dates:** December 18–19, 2026

---

## Summary

While bringing the lab back up at a new location, I swapped the firewall's
interface roles: the USB adapter became WAN and the built-in Realtek port became
LAN. The WAN link then flapped thousands of times in one evening and finally lost
carrier. The lab was back online by early December 20, after I upgraded OPNsense
from 26.1 to 26.7 to rule out a firmware incompatibility.

## Timeline (CST)

| When | What |
|---|---|
| Dec 18, evening | Interface roles swapped at the console. One saved attempt left LAN blank and wiped the assignments. Restored from the August 12 backup and redid it |
| Dec 18, evening | Admin workstation couldn't reach the firewall. It was cabled to the edge router instead of the switch |
| Dec 18, ~20:10–22:00 | WAN link flapped. About 7,955 link-state changes logged |
| Dec 18, late | No carrier on WAN, 100% loss to the edge router |
| Dec 19 to early Dec 20 | Upgraded to OPNsense 26.7. WAN back up. Exact restore time not recorded |

## What I ruled out

- **Upstream internet:** pings that left the firewall came back normally. The lost
  ones failed locally with `No route to host`.
- **LAN side:** 0% loss from firewall to switch.
- **DHCP reservation on the edge router:** it sets the address and can't cut a
  physical link.

## Root cause

**Not proven.** Two explanations are still open:

1. **Driver.** OPNsense 26.1 lacked a fix for a known `ure` race condition that
   reports link drops that never happened. Several flaps per second fits this,
   because a real gigabit renegotiation takes longer.
2. **Physical layer.** A link with no carrier at all isn't explained by false
   reports. The cable, the router port and the adapter are all suspects.

After the upgrade, the logs showed the new driver catching false link drops, so the
driver bug was real. That doesn't prove it caused the whole outage.

## A side effect worth knowing

During the outage, a traceroute bounced between the firewall and the switch until
its TTL expired. The likely cause: with WAN down, the firewall fell back to the
switch as its default gateway, and the switch's own default route points at the
firewall. I didn't capture the output, so this is inferred. WAN is now explicitly
marked as the upstream gateway.

## Lessons learned

- **In the OPNsense assignment menu, blank means delete.** Fill in every prompt.
- **Check Layer 1 first.** The workstation problem was one cable in the wrong port.
- **Record the restore time.** Without it, I can't state a time to recovery.
- **Silence isn't health.** The log went quiet because the link was dead.

## Follow-ups

- [ ] Take the USB adapter out of the WAN path
- [x] Mark WAN as the upstream gateway (Dec 20)

---
*Written from session notes in December 2026.*
