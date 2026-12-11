# The Monthly Routine

**Objective:** keep the VM patched, backed up, and free of mystery
services in about thirty minutes a month — your agent prepares a
report, you approve the changes, nothing updates itself into a
surprise at 3 a.m.

**What you'll need:** Phases 01–04 done, your setup notes (including
where backups and snapshots live), and a calendar reminder you'll
actually keep. Same day each month beats "when I remember."

## Steps

1. **Ask for the report first.** "Monthly routine: show me what's
   pending before changing anything." The agent gathers, you decide,
   then it acts. That order is the whole lesson.
2. **System updates.** On the VM:

   ```bash
   sudo apt update
   apt list --upgradable
   ls /var/run/reboot-required 2>/dev/null && echo "reboot pending"
   ```

   Unattended security upgrades (Phase 01) should have handled the
   urgent stuff already; this catches the rest. Approve
   `sudo apt upgrade`, and if a reboot is pending, schedule it for a
   quiet moment — then confirm the VM and its services came back.
3. **Docker updates, one project at a time.** In each project folder
   (Phase 03's one-project-one-folder pays off here):

   ```bash
   docker compose pull
   docker compose up -d
   docker compose ps
   ```

   One project, check it works, then the next. Updating everything
   at once turns one broken app into an evening of guessing which.
   Note the previous image tag in your notes before updating anything
   you rely on — that's your rollback.
4. **Prune snapshots and images — carefully.** Delete snapshots older
   than your retention rule, keeping at least one known-good. Check
   Docker's appetite with `docker system df` before pruning; remove
   dangling images, but think twice before `docker system prune -a`,
   which deletes every image not currently in use, including your
   rollback.
5. **Test-restore one backup file.** Pick a file that matters,
   restore it somewhere harmless (a temp folder, never over the
   original), and open it. A backup you've never restored is a hope,
   not a backup. Rotate which file you test each month.
6. **Review what's running, and why.**

   ```bash
   docker ps
   systemctl list-units --type=service --state=running
   sudo ss -tlnp
   df -h
   ```

   Every container and service should earn its place in one sentence.
   Anything nobody uses gets stopped, then removed next month if
   nothing missed it. Check disk headroom while you're here.
7. **File the report.** Date, updates applied, reboot done or
   pending, restore test result, anything removed, anything odd.
   Five lines in your setup notes, every month.

## ✅ Verify it worked

- `apt list --upgradable` is empty or explained; reboot pending is
  either done or scheduled, not forgotten.
- Each Docker project is up (`docker compose ps`) and actually
  responds, not just "running."
- One restored file opened successfully.
- Snapshot count matches your retention rule; disk has headroom.
- The dated report is in your notes.

## Common issues

- **An update breaks an app.** That's why you noted the previous
  tag: pin it in the compose file, `docker compose up -d`, and
  investigate calmly instead of urgently.
- **The reboot never happens.** A permanently pending reboot means
  the patched kernel isn't running. Put it in the report in bold
  until it's done.
- **Disk quietly fills between routines.** Docker images and logs
  are the usual growth. `docker system df` and `df -h` in the report
  make the trend visible before it's an outage.

## Checkpoint

Maintenance is now a rhythm, not a rescue: patched system, current
containers, proven backups, no mystery services — and a paper trail
showing all of it, thirty minutes at a time.
