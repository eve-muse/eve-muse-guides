# Phase 05 — Troubleshooting: Common Issues

Every entry here was hit for real while deploying ready-made apps
this way. Symptoms first, cause, then the fix.

## `virt-install` fails on a flag the guide swore by

**Symptom:** the create command dies with "unrecognized arguments"
and — the sneaky part — *no VM exists afterwards*, so follow-up
commands fail confusingly.
**Cause:** flag sets differ between virt-install versions; the
autostart flags are repeat offenders.
**Fix:** create the VM with the flags your version accepts, then set
autostart (and similar) with `virsh` after the domain exists. Check
`virsh list --all` before retrying anything.

## The VM vanished after host updates

**Symptom:** the app was fine yesterday; today the VM is off and
nothing "broke."
**Cause:** hypervisor package upgrades (libvirt/QEMU) restart the
daemon, which shuts down running guests — and guests with autostart
disabled stay down, by design.
**Fix:** after host maintenance, `virsh list --all`, then start the
guests that should be running. This is expected behaviour, not data
loss: the disks are untouched.

## Checksum verification fails

**Symptom:** `sha256sum -c` reports FAILED for a fresh download.
**Cause:** a truncated or corrupted transfer, or the wrong variant's
sums (32-bit vs 64-bit).
**Fix:** re-download from the official page; confirm the sums file
actually lists your variant. Never boot an unverified image "just to
see."

## Boot lands on firmware, not the app

**Symptom:** UEFI/BIOS screen, "no bootable device," or a shell.
**Cause:** the disk isn't first in boot order, or the image was built
for the other firmware type.
**Fix:** attach the disk as the boot device; match the firmware to
the publisher's build (their release notes usually say). Recreate
with the right firmware rather than patching a half-booted guest.

## Console is black / the app "isn't there"

**Symptom:** VM shows running; console shows nothing.
**Cause:** usually patience (first boot unpacks/resizes), sometimes
the wrong graphics device.
**Fix:** wait, then verify the VM's state and CPU activity before
rebuilding. A screenshot from the hypervisor (`virsh screenshot` or
your manager's snapshot) settles "is it actually at a desktop?"
faster than any log.

## The app wants more network than you planned

**Symptom:** the appliance assumes it's on your LAN (discovery,
casting, local multiplayer) and NAT hides it.
**Cause:** a planning miss, not a bug — some apps genuinely are LAN
citizens.
**Fix:** that's a deliberate Phase 04 decision: bridged networking
for this one guest, documented, with the console still local. Don't
drift into it by flipping settings until it works.
