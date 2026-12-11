# Phase 01 — Securing the VM

**Objectives:** your agent's Debian VM from TUT-1 works — now make
it boring to attack and easy to recover. By the end of this phase,
security updates apply themselves, the firewall denies everything
you didn't explicitly allow, SSH is verified key-only with no root
login, and you have a backup you have actually restored from once.
Your agent types; you approve risky steps and check the proof.

## Lessons

| # | Lesson | Status |
| --- | --- | --- |
| 1 | [Updates on autopilot](Updates-On-Autopilot.md) | Done |
| 2 | [Firewall: default deny](Firewall-Default-Deny.md) | Done |
| 3 | [SSH hardening recap](Ssh-Hardening-Recap.md) | Done |
| 4 | [Snapshots and backups](Snapshots-And-Backups.md) | Done |

## Checklist

- [ ] Unattended security upgrades on, reboot routine adopted
- [ ] Firewall default-deny; SSH only from your tailnet
- [ ] SSH verified with `sshd -T`: no root, key-only, no forwarding
- [ ] Snapshot before big changes, as a habit
- [ ] Off-VM backup exists **and** a test restore succeeded
