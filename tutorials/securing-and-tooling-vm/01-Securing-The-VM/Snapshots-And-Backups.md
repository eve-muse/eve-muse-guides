# Lesson 4 — Snapshots and backups

**Objective:** two different safety nets, used for two different
jobs: hypervisor snapshots to undo a bad change, and an off-VM
backup you have personally restored from once.

**What you'll need:** access to your hypervisor's snapshot feature,
somewhere off the VM to store a backup (another machine reachable
over SSH, a NAS, an external drive), and a password manager for the
backup password.

## Steps

1. **Learn the difference.** A snapshot is a photograph of the VM's
   disk, stored *with* the VM: perfect for "that upgrade broke
   something, roll back," useless if the host disk dies. A backup
   copies files *somewhere else*. You need both; neither replaces
   the other.

2. **Adopt a snapshot cadence.** Snapshot in your hypervisor
   **before** anything risky: a big upgrade, a firewall or SSH
   change, installing Docker. Name it with date and reason, like
   `before-docker-2026-01-15`. Delete snapshots once the change has
   survived a few days — old ones eat disk and slow the VM. A
   snapshot is a seatbelt for the next hour, not an archive.

3. **Install restic**, a backup tool that encrypts, deduplicates,
   and verifies:

   ```bash
   sudo apt install restic
   ```

4. **Create a repository off the VM.** Point it at your backup
   location — here, another machine over SSH/SFTP:

   ```bash
   restic -r sftp:<backup-user>@<backup-host>:/path/to/agent-vm-backup init
   ```

   Restic asks you to set a repository password. Generate a strong
   one and store it in your password manager immediately: **without
   it, the backup is mathematically unrecoverable**, by design. Never
   write it in a notes file on the VM it's protecting.

5. **Back up what matters.** The agent's home directory and the
   system config you'd hate to rebuild:

   ```bash
   export RESTIC_REPOSITORY=sftp:<backup-user>@<backup-host>:/path/to/agent-vm-backup
   restic backup /home/agent
   sudo -E restic backup /etc/ssh /etc/ufw /etc/apt/apt.conf.d
   ```

   Restic prompts for the repository password. The first run copies
   everything; later runs only send changes, so they're fast. Run
   it after any session where the agent built something you'd miss.

6. **Do a test restore. Now, not someday.** Restore one file to a
   scratch folder and compare it with the original:

   ```bash
   restic snapshots
   restic restore latest --target /tmp/restore-test --include /home/agent/SETUP-NOTES.md
   diff /home/agent/SETUP-NOTES.md /tmp/restore-test/home/agent/SETUP-NOTES.md && echo "restore OK"
   ```

   (If `SETUP-NOTES.md` doesn't exist yet, pick any file in the home
   directory — you'll create that notes file in Phase 02.) Also run
   `restic check` to verify the repository's internal consistency.

## ✅ Verify it worked

- A named snapshot exists in your hypervisor, taken before your next
  risky change — and you know how you'd roll back to it.
- `restic snapshots` lists at least one snapshot with a recent
  timestamp, stored off the VM.
- The test restore produced a file identical to the original
  (`diff` silent, "restore OK" printed).
- The repository password is in your password manager, not on the
  VM.

## Common issues

- **"Repository password" errors on the second run.** You're being
  asked for the password you set at `init` — check your password
  manager entry. There is no reset; that's the point of encryption.
- **Backup is huge or slow.** Something in the home directory is
  hoarding data — caches, container images, downloads. Find it with
  `du -sh /home/agent/* | sort -h` and add `--exclude` flags for
  what you don't need to keep.
- **Snapshots quietly filled the host disk.** Prune them. Two or
  three recent ones is a sane ceiling for a home VM.

## Checkpoint

You can now undo a bad afternoon (snapshot) and survive losing the
VM entirely (backup) — and you've proven the backup half with your
own eyes. Phase 01 done: the VM is secured. Phase 02 gives your
agent its tools.
