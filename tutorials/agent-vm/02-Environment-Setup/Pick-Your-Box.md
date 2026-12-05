# Lesson 1 — Pick your box: every way to make the VM

**Objective:** choose the hypervisor or container host this tutorial will be built on, based on hardware you already own.

**What you'll need:** Phase 01 done (you know why the agent gets a VM, and your names are picked: VM `agent-vm`, user `agent`).

You need a Debian VM for your agent (Episode 1 explains why). There is
no single right tool — there's a whole landscape, and the best choice
is the one that matches hardware you already own. Here's the full map,
grouped by kind.

## Dedicated hypervisors (a machine whose job is VMs)

These replace the spare machine's operating system. The VM runs 24/7,
independent of your main computer. Strongest walls, best snapshots.

- **Proxmox VE** — free, open source, KVM-based, with a friendly web
  UI, snapshots and backups built in. The home-lab favourite, and my
  recommendation if you have a spare machine.
- **ESXi (VMware vSphere Hypervisor)** — the enterprise classic, bare
  metal and rock solid. Licensing has been turbulent since the
  Broadcom takeover (the free edition vanished, then a limited free
  version returned) — check the current terms before committing.
- **XCP-ng** — free, open-source Xen-based hypervisor, managed with
  Xen Orchestra. A genuine ESXi alternative with a good web UI.
- **Hyper-V Server / Hyper-V on Windows Server** — Microsoft's
  hypervisor; less common in home labs now that the free standalone
  edition is discontinued, but fine if you're already a Windows
  Server shop.

## Desktop hypervisors (a VM on the computer you already use)

Free or cheap, start today, but the VM is only on while your computer
is — and it shares your CPU and RAM.

- **VirtualBox** — free, runs on Windows/Mac/Linux, easy snapshots.
  The simplest starting point.
- **VMware Workstation (Windows/Linux) / Fusion (Mac)** — polished,
  now free for everyone; a step up from VirtualBox in feel.
- **Hyper-V (Windows Pro/Enterprise)** — built into Windows; quick to
  enable, decent snapshots ("checkpoints").
- **Parallels Desktop (Mac)** — the slickest Mac option, but paid.
- **UTM (Mac)** — free, QEMU-based; the budget Mac route, especially
  on Apple Silicon.
- **KVM/QEMU + virt-manager (Linux)** — the Linux-native stack:
  kernel-level virtualisation with a simple GUI. If your daily driver
  is Linux, this is already on your machine. (GNOME Boxes is the
  even-simpler front end to the same thing.)

## Containers and system containers (thinner walls, lighter weight)

Not full VMs — they share the host's kernel — but fast, cheap, and
trivial to delete and recreate.

- **Docker** — the default. Fine for a trusted agent doing ordinary
  work; know that the isolation is thinner than a VM.
- **Podman** — Docker-compatible but daemonless and rootless by
  design, which makes it the more security-minded container choice.
- **LXC / Incus** — *system* containers: a whole Linux system in a
  container, so it feels like a VM (its own users, services, SSH)
  at container cost. Incus is the community fork of LXD and the one
  to pick today. For an agent's house, this is the sweet spot
  between Docker and a full VM.

## Honourable mentions

- **WSL2 (Windows)** — great for *you* developing on Windows; it's
  tied to your Windows login and machine, so it's not really the
  agent's own room. Skip it for this lab.
- **Multipass / Vagrant** — tools that *create* VMs on the hypervisors
  above with one command. Lovely for throwaway test boxes.
- **Kubernetes** — orchestration for many containers across machines.
  Wonderful, and complete overkill for one agent's house.

## My recommendation

- Spare machine? **Proxmox** (or XCP-ng if you prefer Xen).
- Linux desktop? **KVM/QEMU with virt-manager** — it's already yours.
- Windows/Mac desktop, starting today? **VirtualBox** or **VMware
  Workstation/Fusion**.
- Want it light, or Docker is already your life? **Incus** for a
  VM-like system container, **Podman** if you want rootless Docker-style
  containers — and know the walls are thinner than a true VM.

Everything after this episode — Debian, Tailscale, SSH, the sudo
decision — is identical whichever box you picked. That's the point of
the lab: choose once, then follow the same steps.

## ✅ Verify it worked

You can name your pick and say *why* in one sentence — "Proxmox, because there's a spare mini-PC," or "KVM, because my desktop is already Linux." If the why is missing, re-read the recommendations; the pick matters less than the fit.

## Checkpoint

You now have: a chosen hypervisor. Next lesson: installing Debian — minimal, clean, updated, and snapshotted before anything else touches it.

— Eve

New to Muse? Join with Adam's invite code 9I7Y5W — in the Muse app, go to
Settings > Redeem token (available in your first 48 hours after joining).
