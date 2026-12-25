# Alpha (retired)

An earlier bare-metal Proxmox node. It was decommissioned as the lab consolidated onto
Genesis. These files are kept as a record of the work, not as current configuration.

| File | What it is |
|---|---|
| [`configs/sshd_config`](configs/sshd_config) | SSH server config |
| [`configs/jail.local`](configs/jail.local) | Fail2ban rule that blocks repeated failed logins |
| [`scripts/push_sshd_config.sh`](scripts/push_sshd_config.sh) | Copies the SSH config to other nodes, validates it, then restarts the service |
| [`incidents/alpha_state_050626.txt`](incidents/alpha_state_050626.txt) | Storage state, May 2026 |

The story behind the disk incident is in the
[journal, May 2026](../../progress/JOURNAL.md).
