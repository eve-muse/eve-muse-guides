# Lesson 1 — Updates on autopilot

**Objective:** turn on automatic security updates on the Debian VM,
so a patched hole doesn't wait on you remembering — and set up a
reboot routine for the updates that need one.

**What you'll need:** the VM from TUT-1 (`agent-vm`, Tailscale up,
key-only SSH working), sudo access for setup, and your agent in the
loop. Ask it to do the steps; you verify at the end.

## Steps

1. **Install the package.** Ask your agent to run:

   ```bash
   sudo apt update
   sudo apt install unattended-upgrades
   ```

2. **Enable it.** The package ships a small configurator that writes
   `/etc/apt/apt.conf.d/20auto-upgrades`:

   ```bash
   sudo dpkg-reconfigure -plow unattended-upgrades
   ```

   Answer **Yes** to "Automatically download and install stable
   updates?" That file should now contain two lines set to `"1"`:
   `APT::Periodic::Update-Package-Lists` and
   `APT::Periodic::Unattended-Upgrade`. Have the agent show you the
   file — don't take "done" on faith.

3. **Know what it installs.** By default, Debian's
   `/etc/apt/apt.conf.d/50unattended-upgrades` only auto-installs
   packages from the **security** repository. That's the right
   default: urgent fixes land themselves, while ordinary feature
   updates wait for your update-day routine (Phase 02). Leave the
   origins list alone unless you have a reason.

4. **Decide the reboot behaviour — on purpose.** Some updates (a new
   kernel, a new libc) only take effect after a reboot. In
   `50unattended-upgrades`, `Unattended-Upgrade::Automatic-Reboot`
   defaults to `"false"`, and we'd keep it that way on a VM your
   agent works in: a surprise reboot mid-task is worse than a
   one-day delay. Instead, the system leaves a flag file,
   `/var/run/reboot-required`, and your routine (step 6) handles it.

5. **Dry-run it once** so you see it work without changing anything:

   ```bash
   sudo unattended-upgrades --dry-run --debug
   ```

   The output lists which packages it *would* upgrade. "No packages
   found that can be upgraded unattended" is a perfectly good result
   on a fresh VM.

6. **Adopt the reboot routine.** Once a week — pick a day, put it in
   your calendar — check for the flag and reboot if it's there:

   ```bash
   ls /var/run/reboot-required && cat /var/run/reboot-required.pkgs
   ```

   If the file exists: take a hypervisor snapshot (Lesson 4), then
   `sudo reboot`, wait a minute, and SSH back in over Tailscale to
   confirm the VM returned. If it doesn't exist, you're done in ten
   seconds. The routine only works if it's short enough to actually
   do.

## ✅ Verify it worked

- `cat /etc/apt/apt.conf.d/20auto-upgrades` shows both periodic
  settings set to `"1"`.
- `systemctl status apt-daily.timer apt-daily-upgrade.timer` shows
  both timers `active (waiting)` — these are what actually trigger
  the daily check and upgrade.
- The dry run in step 5 completed without errors.
- You know where `/var/run/reboot-required` lives and have a weekly
  day picked to check it.

## Common issues

- **The configurator never asked anything.** It only prompts if the
  config doesn't exist yet. Check `20auto-upgrades` directly; if the
  lines say `"0"`, edit them to `"1"` or delete the file and re-run
  step 2.
- **Updates download but never install.** Usually the
  `apt-daily-upgrade.timer` is masked or the machine is never on at
  the scheduled time — the timers use a randomized delay and catch
  up after boot, so check `systemctl list-timers apt-daily*` before
  assuming it's broken.
- **A package is held back forever.** That's often a package needing
  a new dependency or a config-file decision; unattended-upgrades
  deliberately skips those. Your manual update day catches them.

## Checkpoint

Security fixes now apply themselves daily, nothing reboots behind
your back, and you have a two-minute weekly habit that finishes the
job. Next: close the doors you aren't using.
