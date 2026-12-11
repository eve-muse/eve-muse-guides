# Lesson 3 — Managing day to day

**Objective:** the checks and routines that keep the VM healthy
and understandable — logs, disk space, update day, and the notes
file.

**What you'll need:** Lessons 1–2 done, `~/SETUP-NOTES.md` started,
ten minutes a week.

## Steps

1. **Learn to read the logs.** Almost everything on Debian logs to
   the systemd journal; four commands cover most situations:

   ```bash
   journalctl -u ssh --since today        # one service, today
   journalctl -p err -b                   # errors since this boot
   journalctl -f                          # follow live (Ctrl+C to stop)
   sudo journalctl --disk-usage           # how much space logs take
   ```

   When something misbehaves: which service, what do its logs say,
   what changed recently (your notes answer that). Ask your agent
   to show the log lines, not just its summary.

2. **Watch the disk before it's full** — a full disk breaks things
   confusingly; a weekly glance prevents most of it:

   ```bash
   df -h /                                # overall space
   du -sh /home/agent/* 2>/dev/null | sort -h | tail   # biggest folders
   sudo docker system df                  # space Docker is using
   ```

   Usual suspects: old snapshots, Docker images and stopped
   containers (`sudo docker system prune` reclaims them — read its
   prompt first), unchecked logs. Above ~85% full deserves a
   cleanup session, not a shrug.

3. **Check the basics at a glance:**

   ```bash
   systemctl --failed                     # services that failed to start
   free -h                                # memory and swap
   sudo ss -tlnp                          # what's listening, and on what
   ```

   That last one is your exposure audit: every listening port
   should be one you can explain. An unrecognised listener is a
   question for your agent today. (Phase 03 goes deep on
   publishing ports on purpose.)

4. **Run update day weekly.** Security fixes apply themselves
   (Phase 01); update day covers everything else, on your
   schedule:

   ```bash
   sudo apt update
   apt list --upgradable                  # read what's coming
   ```

   Then: snapshot, `sudo apt upgrade`, check
   `/var/run/reboot-required` and reboot if it's flagged, confirm
   SSH and Docker came back, and add a dated line to
   `~/SETUP-NOTES.md`. Fifteen minutes, same day each week — pair
   it with the reboot check from Phase 01 and it's one habit, not
   two.

5. **Keep the notes file sacred.** Two rules: the agent updates
   `~/SETUP-NOTES.md` in the same session as any change, and
   nothing secret ever goes in it — decisions and reasons, yes;
   passwords, tokens, keys, never. After time away, "read
   SETUP-NOTES.md first" brings your agent — and you — back up to
   speed fastest.

## ✅ Verify it worked

- You can pull up today's SSH log and this boot's errors.
- `df -h /` shows comfortable free space, and you know your three
  biggest folders.
- `systemctl --failed` shows nothing (or only things you can
  explain), and every listening port in `ss -tlnp` is accounted
  for.
- One full update day is done and recorded in `~/SETUP-NOTES.md`,
  with next week's day picked.

## Common issues

- **`journalctl` shows nothing for a service.** Wrong unit name —
  check `systemctl list-units | grep -i <name>`. Some services log
  to files under `/var/log/` instead; note where in SETUP-NOTES.
- **Disk full but `du` finds nothing.** Deleted files held open by
  a process still occupy space. `sudo lsof +L1` finds them;
  restarting the process releases it.
- **Update day keeps getting skipped.** Shrink it, don't abandon
  it: `apt update`, the reboot check, and a notes line beat a
  perfect routine you never run.

## Checkpoint

You can see what the VM is doing, prove it's healthy, update it on
your terms, and hand the story to future-you in one file. Phase 02
done. Next: Docker services without exposing them to the world.
