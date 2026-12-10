# Phase 04 — Security Policies

**Objectives:** keep a ready-made app — an OS you didn't build —
inside boundaries you'd choose for any untrusted-but-useful guest.

## The rules

1. **NAT by default.** Outbound-only networking covers most
   appliances. LAN presence (bridged networking) and anything
   public are separate decisions with their own reasons — the
   framework for making them is TUT-3, Phase 04.
2. **Console stays local.** VNC/SPICE bound to the host's localhost,
   reached through your VM manager or a tunnel. A console is a
   keyboard and screen for the machine; it is never a published port.
3. **Nothing inside the image is trusted with your credentials.**
   Don't sign the app into your real accounts, don't mount your
   personal shares into it, don't paste passwords through its
   clipboard. If an app needs an account, it gets its own.
4. **Snapshot before you tinker.** Before updates, experiments, or
   "what does this button do": snapshot the VM or copy the disk.
   Ready-made images are easy to redeploy but annoying to repair.
5. **Keep provenance.** The build folder (source image + checksums +
   where they came from) is part of the deploy. Six months from now,
   "some image I found" is not an audit trail.
6. **Host updates can stop guests.** Package upgrades to the
   hypervisor stack may shut down running VMs and not restart
   non-autostart ones. After host maintenance: check your guests,
   start the ones that should be up. (Phase 05 has the story.)

## Checklist

- [ ] Network posture is NAT (or a documented exception)
- [ ] Console bound to localhost
- [ ] No personal accounts, shares, or credentials inside the app
- [ ] A pre-tinker snapshot habit in place
- [ ] Build folder kept: source image, checksums, source URL noted
