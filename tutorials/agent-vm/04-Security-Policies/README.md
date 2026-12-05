# Phase 04 — Security Policies

**Objective:** decide, on purpose and in writing, how much power the
agent has inside its VM — and the rules it asks first about.

## Lessons

| # | Lesson | Status |
| --- | --- | --- |
| 1 | The sudo decision: none, limited, or full-inside-the-VM | Outlined |
| 2 | Ground rules: the ask-first list that makes it work | Outlined |

## The ask-first list (agree before real work starts)

The agent must ask first before:

- deleting or overwriting data
- taking a service down
- changing network, firewall, or proxy settings
- changing credentials, SSH, or sudoers
- anything that affects your access
- spending money

## Phase checklist

- [ ] Sudo level chosen, applied, and written into the VM's notes file
- [ ] Ask-first list agreed and written into the same notes file
- [ ] Fresh snapshot taken, labelled `ready-for-agent`
