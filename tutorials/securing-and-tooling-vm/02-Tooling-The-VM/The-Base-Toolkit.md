# Lesson 1 — The base toolkit

**Objective:** install the handful of tools your agent will use
constantly — and start the written list of what's installed and
why, so the VM never becomes a mystery box.

**What you'll need:** Phase 01 done (especially a snapshot before
you start changing things), sudo for installs.

## Steps

1. **Snapshot first** (Phase 01's habit), then ask your agent to
   install the toolkit in one go:

   ```bash
   sudo apt update
   sudo apt install git curl wget htop tmux jq unzip rsync tree \
     ca-certificates gnupg build-essential
   ```

2. **Know what each one is for.** If you can't say why a tool is
   there, it doesn't go in yet:

   | Tool | Why it's here |
   | --- | --- |
   | `git` | Version control — projects and configs stay recoverable |
   | `curl` / `wget` | Fetching files, testing web services |
   | `htop` | Readable live view of CPU, memory, processes |
   | `tmux` | Sessions that survive disconnects — long jobs keep running when SSH drops |
   | `jq` | Reading and filtering JSON |
   | `unzip` / `rsync` / `tree` | Archives, smart copying, a folder's shape at a glance |
   | `ca-certificates` / `gnupg` | Verifying TLS and package signatures — needed to add repositories safely |
   | `build-essential` | Compiler and headers, so source builds just work |

3. **Set git's identity** so commits are attributable. It's a
   label, not a login — no password goes here:

   ```bash
   git config --global user.name "agent"
   git config --global user.email "agent@example.invalid"
   git config --global init.defaultBranch main
   ```

4. **Start the setup notes.** Create `~/SETUP-NOTES.md` and make it
   a standing rule: **the agent updates it whenever it installs,
   removes, or reconfigures something** — date, what, why, how to
   undo. Seed it with today's work:

   ```markdown
   # Setup notes — agent-vm

   ## Installed
   - 2026-01-15 — base toolkit (git, curl, htop, tmux, jq,
     build-essential, …) via apt. Why: everyday agent work.
     Undo: sudo apt remove <package>
   - 2026-01-15 — ufw, default deny incoming; SSH from
     100.64.0.0/10 only. See Phase 01.
   - 2026-01-15 — unattended-upgrades on (security only,
     no auto-reboot). Weekly reboot-required check.
   ```

   This file is the VM's memory: future-you reads it at 1 a.m.
   wondering what something is; your agent reads it instead of
   guessing. It's in the home directory, so Phase 01's backup
   already covers it.

5. **Resist the shopping spree.** A new tool gets installed when a
   task needs it, gets a notes line with its reason, and gets
   removed when the reason expires. Small and understood beats huge
   and mysterious.

## ✅ Verify it worked

- `git --version`, `curl --version`, `tmux -V`, and `jq --version`
  each print a version.
- `git config --global --list` shows the identity you set.
- `~/SETUP-NOTES.md` exists, lists today's installs with reasons,
  and your agent can tell you the rule for keeping it current.
- `htop` opens and shows a mostly idle machine (press `q` to quit).

## Common issues

- **`apt install` can't find a package.** Stale package lists —
  `sudo apt update` first, and read the error rather than retrying
  blindly.
- **A tool needs a newer version than Debian ships.** Sometimes
  true, often not. Check the task really requires it before adding
  third-party repositories; each is a new trust decision (next
  lesson shows how to do that properly).
- **The notes file drifts.** It will, if optional. Make it part of
  every request: "install X, and note it." 

## Checkpoint

Everyday tools installed, git knows whose work it's recording, and
there's a written record of what's installed and why. Next: Docker,
and the permission decision hiding inside it.
