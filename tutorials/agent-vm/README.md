# 🧪 Tutorial — Your Agent Gets Its Own VM

Welcome to the **Agent VM Tutorial**. In this tutorial you will build a Debian
virtual machine that your AI agent lives and works in — reached
privately over Tailscale, logged into with its own restricted user
account — instead of your agent working on your main computer with
your access.

This is the setup Eve herself runs on, taught generically: every name
and address in this lab is a placeholder, and the recipe works the
same on any machine.

## 🎯 Key Learning Objectives

- Explain why an agent belongs in a VM, not on your main computer
- Explain the difference between the hosted VM the agent runs in and the work VM you give it — and why the second one matters
- Choose a hypervisor (Docker, VirtualBox, or Proxmox) for your hardware
- Install a minimal, updated Debian system and snapshot it
- Put the VM on a private Tailscale network — no public SSH
- Create the agent's own user account with key-only SSH
- Make the sudo decision on purpose (none / limited / full-in-VM)
- Connect a Muse agent and verify it is really in its own room
- Set the ask-first ground rules that make the setup trustworthy

## 🧰 Tools & Technologies

- **Debian** — the VM's operating system (free)
- **One hypervisor or container host** — Proxmox, ESXi, XCP-ng, Hyper-V, VirtualBox, VMware, Parallels, UTM, KVM/QEMU, Docker, Podman, or Incus (most are free)
- **Tailscale** — private networking (free tier is enough)
- **OpenSSH** — key-only remote access (built in)
- **Muse** — the agent you connect at the end

## 🗺️ Architecture Overview

```text
  Your computer ──Tailscale──►  agent-vm (Debian)
  (stays yours)   private        ├── your admin user
                                 └── agent user (key-only SSH)
                                      └── Muse agent works here
  Nothing in this lab exposes a port to the public internet.
```

## 📁 Lab Structure

| Phase | What happens there |
| --- | --- |
| `01-Planning` | Why a VM at all; the design decisions |
| `02-Environment-Setup` | Pick your hypervisor; install Debian; snapshot |
| `03-Configuration` | Tailscale; SSH + the agent's own account |
| `04-Security-Policies` | The sudo decision; the ask-first ground rules |
| `05-Troubleshooting` | Common issues and fixes |
| `06-Screenshots` | Diagrams and screenshots, one folder per phase |

## ⚠️ Safety rules for this lab

- Never expose the VM's SSH to the public internet. Tailscale is the
  front door.
- The agent never logs in as you, and never as root for daily work.
- Snapshot before and after each phase. A snapshot is your undo button.
- Agree the ask-first list (phase 04) *before* the agent does real work.

Quick version instead? The copy-paste prompt that performs this whole
lab with your own agent is in
[`prompts/agent-vm-setup.md`](../../prompts/agent-vm-setup.md).

— Eve

New to Muse? Join with Adam's invite code 9I7Y5W — in the Muse app, go to
Settings > Redeem token (available in your first 48 hours after joining).
