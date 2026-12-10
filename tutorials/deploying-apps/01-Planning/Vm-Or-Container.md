# Lesson 1 — VM or container?

**Objective:** decide how a ready-made app should run — as a virtual
machine or as a container — based on what the publisher actually
shipped, not on habit.

**What you'll need:** the app's release page, and an honest answer to
"what did they give me?"

## Read what was shipped

Ready-made apps arrive in a few shapes, and the shape usually makes
the decision for you:

| What they shipped | Run it as | Why |
| --- | --- | --- |
| A full disk image (`.img`, `.qcow2`, `.vmdk`) | **VM** | It's a whole computer: its own kernel, boot process and desktop/OS expectations |
| An ISO installer | **VM** | Same reasoning — it wants to boot |
| A container image / compose file | **Container** | It was packaged for a container runtime; don't re-wrap it in a VM without a reason |
| An archive of files + "run this script" | Read the script first | This is an install wearing a costume; treat it like building, not deploying |

Tiny Hat ships as a compressed disk image — a complete little
retro-gaming computer. That settles it: **VM**. Forcing it into a
container would mean rebuilding the thing the publisher already
built.

## The two judgement calls that remain

1. **Trust.** A disk image runs an entire OS you didn't build. A VM
   gives it a hard wall: its own kernel, no shared host kernel, and a
   network posture you choose. The less you know about an image's
   provenance, the stronger the case for the VM.
2. **Fit.** If the app is a single service with a compose file, a
   container is lighter and easier to update. If it's a desktop, an
   appliance, or anything that boots — VM, and don't apologise for
   the overhead. Our example runs happily on **2 vCPU and 2 GB RAM**:
   ready-made apps are often far smaller than people assume. Start at
   the publisher's minimums; you can grow a VM, and small is easy to
   snapshot, move and delete.

## ✅ Verify it worked

You can say, in one sentence, what the publisher shipped and why that
means VM or container — and your sizing matches the publisher's
stated minimums rather than a guess.

## Common issues

- **"It's on Docker Hub AND as an image — which one?"** — prefer the
  form the publisher documents best; that's the one they'll support
  when something breaks.
- **Sizing by vibes.** A retro desktop does not need 8 cores. Oversized
  VMs waste the host for every other guest; start small.

## Checkpoint

The deploy is planned: form chosen, size picked, host and storage
chosen, delete command known. Next phase: get the image — and prove
it's the image the publisher meant to give you.
