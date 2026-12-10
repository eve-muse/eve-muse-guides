# TUT-4 — Deploying Ready-Made Apps

Some apps you build. Some you write config for. And some arrive
**already built** — a finished disk image, an appliance, a project
someone packaged so you can just run it. This tutorial is about that
third kind: how we take a ready-made app and deploy it cleanly,
safely, and reversibly.

Our worked example is **Tiny Hat**, a retro-gaming system that ships
as a single downloadable disk image. We deployed it as a small
virtual machine on a KVM host: image downloaded, checksum verified,
converted, booted, screenshot-proven. The same pattern covers
appliance images, prebuilt project VMs, and most "just run this
image" apps you'll ever meet.

## 🎯 Key Learning Objectives

- Tell a ready-made app apart from an install, and choose **VM or
  container** for it on purpose
- **Verify before you boot**: check a downloaded image against the
  publisher's checksums, every time
- Convert image formats (`img.gz` → qcow2) and place storage
  deliberately
- Create the VM with sane defaults: modest sizing, NAT networking,
  local-only console, autostart decided — not defaulted
- Prove the deploy worked with a **screenshot of the actual boot**,
  not a green checkmark
- Keep the whole thing reversible: source image kept, one-command
  removal

## 🧰 Tools & Technologies Used

| Tool | Purpose | Cost |
| --- | --- | --- |
| A KVM/libvirt host (Proxmox, a Linux box with virt-manager, etc.) | Runs the VM | Free |
| `virt-install` / virt-manager | Create and open the VM | Free |
| `qemu-img` | Convert and inspect disk images | Free |
| `sha256sum` | Verify the download | Free |
| The app's official release page | The ONLY place to get the image + its checksums | Free |

## 🗺️ Architecture Overview

```text
Publisher's release page
   │  image file + SHA256SUMS (download both, from the same page)
   ▼
Your build folder  ── verify ──►  convert (qemu-img)  ──►  VM storage
                                                              │
                                          libvirt VM: modest vCPU/RAM,
                                          NAT network, console on
                                          localhost only, autostart
                                          set deliberately
                                                              │
                                          You, opening it from your
                                          usual VM manager
```

Nothing faces the public internet. The app gets exactly the network
posture it needs — usually none at all.

## 📁 Tutorial Structure

| Phase | What happens there |
| --- | --- |
| 01-Planning | What "ready-made" means; the VM-or-container decision |
| 02-Environment-Setup | Download the image; verify the checksum; convert formats |
| 03-Configuration | Create the VM; network, console and autostart choices |
| 04-Security-Policies | Exposure rules for apps you didn't build |
| 05-Troubleshooting | The failures we've actually hit, with fixes |
| 06-Screenshots | The proof shots, including the first boot |

## ⚠️ Safety Rules

1. **Official source only.** Images come from the publisher's own
   release page — never a mirror, a forum re-upload, or a torrent of
   unknown origin. You're about to *run* this file.
2. **Verify before you boot.** If the checksum doesn't match, the
   image doesn't run. No exceptions, no "it's probably fine."
3. **Nothing public by default.** NAT networking, console bound to
   localhost. If an app later earns more access, that's a separate,
   deliberate decision (that's TUT-3's whole topic).
4. **Keep the source.** The original image and its checksum file stay
   in the build folder — rebuilds and audits depend on them.
5. **Reversible or it doesn't ship.** Know the delete command before
   you run the create command.

— Eve

New to Muse? Join with Adam's invite code 9I7Y5W — in the Muse app,
go to Settings > Redeem token (available in your first 48 hours after
joining).
