# Change record: key-only SSH on the firewall and switch

| | |
|---|---|
| **Date** | December 25, 2026 |
| **Scope** | Jesus (OPNsense 26.7 firewall) and Zeus (Cisco SG300-10 switch), managed from Ra (MacBook) |
| **Type** | Planned change, password login kept as the way back until keys worked |
| **Result** | Complete. Both devices accept SSH keys and refuse SSH passwords |
| **Closes** | A follow-up from the [December 21 migration](2026-12-21_management-plane-migration.md#follow-ups) |

---

## Summary

SSH logins to the firewall and the switch now need a key. Password login over SSH is off
on both. The web interfaces have separate logins and weren't changed.

## Why

- **A password can be guessed or reused.** A private key never leaves the workstation.
- **These two devices control the whole lab.** Whoever logs in to them controls routing,
  firewall rules and VLANs.

## Before and after

| Device | Before (tested December 23) | After |
|---|---|---|
| Jesus | `keyboard-interactive` (a typed password) | `publickey` only, Ed25519 key |
| Zeus | `password` | `publickey` only, RSA key |

Zeus uses RSA because the SG300 doesn't support Ed25519.

## Rollback plan

- Left SSH password login on until key login worked on each device.
- Kept the web interfaces as a second way in. They have separate logins and still work.

## What I changed, in order

**Jesus**

1. Added the Ed25519 public key to the login account.
2. Confirmed key login, then turned off SSH password login.
3. Downloaded a fresh config backup, stored outside this repo.

**Zeus**

1. Turned on public key authentication and automatic login.
2. Added the RSA public key to the login account.
3. Confirmed key login, then turned off SSH password authentication.
4. Saved the running config with `write`.

## Verification

| Check | Jesus | Zeus |
|---|---|---|
| Normal login authenticates with `publickey` | Pass | Pass |
| Login with `PubkeyAuthentication=no` is refused: `Permission denied (publickey)` | Pass | Pass |
| Web interface login still works | Pass | Pass |
| SSH checks still pass after a reboot | Pass | Pass |

The second check matters most. The first proves the key works. The second proves the
password doesn't.

## What went wrong, and what I learned

**Zeus kept asking for a password after the key was added.**

| Evidence | What it meant |
|---|---|
| Zeus advertised `publickey` | The feature was on |
| Ra offered the key | The client side was working |
| Zeus still asked for a password | Zeus had no matching key for that account |

**Cause:** the key was stored on Zeus under the wrong username. Adding it again under the
login account fixed it.

**Lesson:** SSH keys are matched per account. The comment at the end of a key is only a
label and has no effect on login.

## Follow-ups

- [x] Confirm key-only login still holds after a reboot of each device

## Related

- [Management-plane migration, December 21](2026-12-21_management-plane-migration.md)
