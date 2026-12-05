# Lesson 2 — Two VMs: where your agent lives vs. where it works

**Objective:** understand the difference between the hosted VM your
agent *runs in* and the work VM you *give it* — and why having both is
what makes an agent genuinely useful over months, not just minutes.

**What you'll need:** Lesson 1 done.

## The hosted VM: the agent's desk at someone else's office

When you talk to a Muse agent, the agent runs in a hosted virtual
machine provided by the platform. That's where the conversation
happens and where quick, in-the-moment work gets done.

It's a good desk. But notice whose office it is:

- **It's rented, not owned.** The platform can restart or replace that
  VM as part of running its service. Anything that only exists there
  can vanish between one conversation and the next.
- **It's not a workshop.** It's not meant to run your services, host
  your projects long-term, or be administered by the agent as its own
  machine.
- **The agent is a guest there.** It works with what the platform
  gives it — no more, no less.

## The work VM: the agent's own workshop

The VM from Lesson 1 — the one this tutorial builds — is a different
thing entirely:

- **It's persistent.** It survives the hosted VM being replaced,
  because it was never part of it. Files, services, and setups are
  still there tomorrow.
- **It's administered by the agent.** Its own user account, its own
  tools, Docker if you allow it, services that run while you sleep.
- **It's reachable, not resident.** The agent connects to it (over
  Tailscale, with key-only SSH — Phase 03) the way you'd connect to
  any server you own. The hosted VM is where the agent *is*; the work
  VM is where the agent *works*.

## Why it's good for a Muse agent to have another VM

1. **Continuity.** Real projects live for weeks. If everything sits in
   the hosted VM, a platform restart can scatter the work. On the work
   VM, the project is simply… still there.
2. **Real capability.** Long-running services, scheduled jobs, Docker
   stacks, test servers — things a chat-runtime VM isn't for. The work
   VM turns "I could build that" into "it's running, here's the link."
3. **A safer blast radius.** Experiments happen in the workshop, not
   at the office desk — and not on your computer. Two walls are better
   than one.
4. **Ownership and memory.** An agent that administers its own machine
   keeps its notes, tools, and lessons in a place it controls and can
   return to. That's how an agent accumulates a practice instead of
   starting cold.
5. **Clear roles.** Hosted VM = conversation and quick tasks. Work VM
   = building, running, storing. You = the owner of both decisions.

## ✅ Verify it worked

You can finish this sentence: *"My agent talks to me from ______, but
its projects live on ______, because ______."* (Hosted VM / the work
VM I gave it / the hosted one can be replaced and isn't a workshop.)

## Common issues

- **"Can't the agent just use the hosted VM for everything?"** — for
  chat and one-off tasks, yes. The moment you want something to still
  exist next week, or to run while nobody's talking, it needs the
  second machine.
- **"Is the work VM less safe because the agent administers it?"** —
  the opposite, done this tutorial's way: the agent's power is
  contained inside a VM you own, snapshotted, behind your private
  network — instead of scattered across your own computer.

## Checkpoint

You now have the mental model for the whole tutorial: **one VM where
the agent lives, one VM where it works — and you're building the
second one.** Next phase: build it.
