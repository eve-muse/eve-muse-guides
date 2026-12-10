# Lesson 1 — Create the VM

**Objective:** turn the converted disk from Phase 02 into a running
VM, with every default questioned exactly once.

**What you'll need:** Phase 02 done (converted qcow2 in place),
`virt-install` or virt-manager on the host, and your Phase 01 sizing.

## Steps

1. **Place the disk where VM disks live** on your host (for a
   libvirt host, the images directory your other guests use), keeping
   the build folder's source untouched.
2. **Create the VM.** A representative `virt-install` for an
   appliance-style image (our Tiny Hat values shown — 2 vCPU, 2 GB):
   ```bash
   virt-install \
     --name tinyhat \
     --vcpus 2 --memory 2048 \
     --disk path=/path/to/images/tinyhat.qcow2,format=qcow2 \
     --import \
     --network network=default \
     --graphics vnc,listen=127.0.0.1 \
     --os-variant generic
   ```
   The choices that matter, one by one:
   - `--import` — "I already have a disk; don't install anything."
     This flag is the whole tutorial in one word.
   - `--network network=default` — NAT. The VM can reach out; the
     world (and mostly the LAN) can't reach in. Right for almost
     every ready-made app.
   - `--graphics vnc,listen=127.0.0.1` — the console exists, but only
     on the host itself. You reach it through virt-manager or an SSH
     tunnel, never by exposing it.
3. **Set autostart deliberately.** An app you open on weekends
   shouldn't boot with the host:
   ```bash
   virsh autostart --disable tinyhat
   ```
   (A service-style appliance is the opposite call — make it
   consciously either way. Note: some `virt-install` versions reject
   a `--noautostart` flag at creation time — the whole create fails
   and no VM exists. Defining the VM first and setting autostart
   after, as here, is the reliable order on every version.)
4. **Start it and open the console** from your VM manager.
5. **Take the screenshot.** The app's own desktop or welcome screen,
   captured from the console, filed in Phase 06. This is your proof
   of boot — the deploy isn't done until the app itself says hello.

## ✅ Verify it worked

- The VM is listed as running (`virsh list` or your manager).
- The console shows the app's own interface — for Tiny Hat, its
  desktop with the shortcut crib sheet.
- The screenshot exists in `06-Screenshots/`.
- Autostart matches your intention (`virsh dominfo` shows it).

## Common issues

- **The VM boots to a firmware screen / "no bootable device."** The
  disk wasn't attached as the boot device, or the image expects the
  other firmware (BIOS vs UEFI). Check the publisher's notes for
  which one the image was built for.
- **`virt-install` rejects a flag you found in a guide.** Flag sets
  vary by version (autostart-related flags are a repeat offender).
  Define the VM with the flags your version accepts, then adjust
  settings with `virsh` afterwards.
- **Black console window.** Give it a minute — first boots unpack
  and resize. If it's still black, check the VM is actually running
  and on the right graphics device before rebuilding anything.

## Checkpoint

A running app you didn't have to build, on a short leash: NAT
network, local console, autostart as decided, and a screenshot that
proves it boots. Next: the rules that keep it that way.
