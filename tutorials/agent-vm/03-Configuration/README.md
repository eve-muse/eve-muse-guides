# Phase 03 — Configuration

**Objective:** the VM joins your tailnet, and the agent gets its own
key-only SSH account.

## Lessons

| # | Lesson | Status |
| --- | --- | --- |
| 1 | Tailscale first: a private network before anything else | Outlined |
| 2 | SSH, key-only, and the agent's own user account | Outlined |
| 3 | Connect your Muse agent and verify its room | Outlined |

## Phase checklist

- [ ] Tailscale installed in the VM and joined to your tailnet
- [ ] VM reachable by its tailnet name from your computer
- [ ] Your admin user created; agent user `agent` created separately
- [ ] SSH key login works for `agent`; password SSH login disabled
- [ ] Muse agent connected and verified (it reports the VM's hostname, not your computer's)
