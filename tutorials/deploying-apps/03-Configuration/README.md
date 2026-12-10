# Phase 03 — Configuration

**Objectives:** create the VM around the converted disk, with the
network, console and autostart choices made deliberately.

## Lessons

| # | Lesson | Status |
| --- | --- | --- |
| 1 | [Create the VM](Create-The-VM.md) | Done |

## Checklist

- [ ] VM created with the Phase 01 sizing (start at the publisher's minimums)
- [ ] Converted disk attached; boot device set to it
- [ ] Network: NAT (default) unless the app genuinely needs the LAN
- [ ] Console (VNC/SPICE) bound to localhost, or opened only through your VM manager
- [ ] Autostart set on purpose — off for occasional-use apps, on for services
- [ ] First boot proven with a screenshot (Phase 06)
