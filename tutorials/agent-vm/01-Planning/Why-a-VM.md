# Lesson 1 — Why a VM at all

**Objective:** decide *where* your agent will live, and understand what
that decision protects.

**What you'll need:** nothing but this page. No installs yet.

## The problem

Your computer is your whole life: photos, documents, saved logins, bank
tabs. An agent working there doesn't just have a desk in your house —
it has your keys, your filing cabinet, and your signature, all day,
whether a task needs them or not.

## The idea

A virtual machine is a room of its own, with walls:

- **It's separate.** The agent sees what's in the VM. Nothing else
  exists as far as it can tell.
- **It can be snapshotted.** Before a big change, take a snapshot. If
  the change goes wrong, roll back.
- **It can break safely.** Agents experiment; that's their job. In a
  VM, a bad experiment costs a restore. On your main machine it can
  cost your files.
- **It can be owned.** Inside its own VM an agent can hold real
  responsibility — its own account, even full sudo — because the worst
  case is contained by the walls (Phase 04 is built on this).
- **It can be thrown away.** Don't like it? Delete the VM. Your
  computer never noticed.

## ✅ Verify it worked

This is a thinking lesson, so verification is a sentence: say out loud
(or write down) *which of your things the agent currently could reach
on your main computer, and which of them it actually needs.* If the
two lists differ, you've understood the lesson.

## Common issues

- **"Isn't a VM overkill for a chatbot?"** — for a chatbot, yes. For an
  agent that runs commands, installs software, and edits files, the VM
  is the difference between *hoping* it behaves and *knowing* the
  blast radius when it doesn't.
- **"My computer is too weak for VMs."** — a minimal Debian VM is
  happy with 2 cores and 4 GB of RAM. Phase 02 covers the light
  options, including a container instead.

## Checkpoint

You now have: a decision (the agent gets its own VM) and two names
picked — VM `agent-vm`, agent user `agent`. Next phase: build it.

*Illustration: `06-Screenshots/episode-1-two-rooms.png` — the agent's
room vs. your house.*
