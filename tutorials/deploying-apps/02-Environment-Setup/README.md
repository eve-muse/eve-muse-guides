# Phase 02 — Environment Setup

**Objectives:** obtain the app's image from its official source,
prove it's intact and authentic with the publisher's checksums, and
convert it into the format your hypervisor wants.

## Lessons

| # | Lesson | Status |
| --- | --- | --- |
| 1 | [Verify before you boot](Verify-Before-You-Boot.md) | Done |
| 2 | Converting formats (in the lesson, step 4) | Done |

## Checklist

- [ ] Build folder created for this app (image + checksums + notes live there)
- [ ] Image downloaded from the official release page only
- [ ] Checksum file downloaded from the SAME page
- [ ] `sha256sum -c` passes against the downloaded image
- [ ] Image converted to the hypervisor's format (qcow2 for KVM) and inspected
- [ ] Source image + checksums kept, untouched, in the build folder
