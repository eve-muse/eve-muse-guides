# Lesson 1 — Verify before you boot

**Objective:** download a ready-made app's disk image and *prove* —
cryptographically — that the file you have is the file the publisher
released, then convert it for your hypervisor.

**What you'll need:** Phase 01 done (you know what you're deploying
and where), a terminal on the host, `sha256sum` and `qemu-img`.

## Steps

1. **Make a build folder for the app** and work inside it. Everything
   for this deploy — image, checksums, your notes — lives in one
   place you can audit or delete later.
2. **Download the image AND its checksum file from the official
   release page.** Both, from the same page, in the same visit. For
   Tiny Hat that's the compressed 64-bit image (named like
   `tinyhat64-<version>.img.gz`) plus the release's `SHA256SUMS`.
3. **Verify before anything else runs it:**
   ```bash
   sha256sum -c SHA256SUMS
   ```
   You want an `OK` next to your image's name. This one command is
   the difference between "I downloaded a file" and "I can prove this
   is the publisher's file, byte for byte." A mismatch means a
   corrupted download at best — delete it and fetch it again from the
   official page.
4. **Convert to your hypervisor's format.** Raw `.img` works almost
   anywhere, but KVM hosts generally prefer qcow2 (thin-provisioned,
   snapshot-friendly):
   ```bash
   gunzip -k tinyhat64-<version>.img.gz
   qemu-img convert -f raw -O qcow2 tinyhat64-<version>.img app.qcow2
   qemu-img info app.qcow2
   ```
   Note the virtual size `qemu-img info` reports — that's the disk
   size the VM will believe it has.
5. **Keep the source.** The original download and its `SHA256SUMS`
   stay in the build folder, untouched. The converted file is a
   working copy; the source is your evidence and your rebuild path.

## ✅ Verify it worked

- `sha256sum -c` printed `OK` for the image (not "no lines matched" —
  if the sums file names several files, yours must be one of them).
- `qemu-img info` shows the converted file, format qcow2, with a sane
  virtual size.

## Common issues

- **Checksum FAIL on a fresh download.** Almost always a truncated
  transfer. Re-download; don't "try booting it anyway" — a half-good
  image fails later in stranger ways.
- **`sha256sum -c` says the file isn't listed.** You downloaded a
  different variant (32-bit vs 64-bit images are common). Get the
  sums entry and the image variant to match — deliberately.
- **Converting the `.gz` directly fails.** Decompress first, then
  convert; `qemu-img` wants the raw image, not the archive.

## Checkpoint

You hold two things: a *proven* source image in the build folder,
and a converted working disk ready to attach. Next phase: build the
VM around it.
