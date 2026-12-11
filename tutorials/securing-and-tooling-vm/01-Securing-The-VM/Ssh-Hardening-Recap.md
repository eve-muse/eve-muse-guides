# Lesson 3 — SSH hardening recap

**Objective:** confirm — from the server's own mouth, not memory —
that SSH allows no root login, no passwords, and no agent
forwarding. TUT-1 set most of this up; this lesson proves it.

**What you'll need:** key-only SSH working for `agent`, sudo, and
the hypervisor console within reach.

> ⚠️ **Safety gate.** Changing SSH authentication can lock everyone
> out. Your agent must **stop and ask** before restarting SSH or
> changing any auth setting, your current session stays open
> throughout (a restart doesn't affect it — it's your lifeline),
> and you test a brand-new login before closing the old one.

## Steps

1. **Write a hardening drop-in** under `/etc/ssh/sshd_config.d/`
   rather than editing the main `sshd_config`. Name it with a low
   number — SSH uses the *first* value it reads per setting, and
   these files are read in name order, so `00-hardening.conf` wins:

   ```bash
   sudo tee /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null <<'EOF'
   PermitRootLogin no
   PasswordAuthentication no
   KbdInteractiveAuthentication no
   PubkeyAuthentication yes
   AllowAgentForwarding no
   X11Forwarding no
   MaxAuthTries 3
   AllowUsers agent
   EOF
   ```

   In plain terms: root can't log in, passwords are refused (keys
   only), your SSH agent's keys can't be borrowed by anything on
   the VM (`AllowAgentForwarding no` — the setting people most
   often forget), and only `agent` may connect. Add your own
   username to `AllowUsers` if you log in separately.

2. **Validate before touching the running service:**

   ```bash
   sudo sshd -t
   ```

   Silence means valid. Any error names file and line — fix it now,
   while the old config still runs.

3. **Read the effective config.** `sshd -T` prints what the server
   *will actually do*, after all files and defaults are merged:

   ```bash
   sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication|kbdinteractive|allowagentforwarding|allowusers'
   ```

   You want `permitrootlogin no`, `passwordauthentication no`,
   `kbdinteractiveauthentication no`, `allowagentforwarding no`,
   and your `allowusers` line. A wrong value means another file set
   it first — find it with `grep -r` over `/etc/ssh/`.

4. **Restart SSH — after the safety gate.** With your approval and
   your session held open:

   ```bash
   sudo systemctl restart ssh
   ```

   Then open a *new* SSH session from your device. Only when it
   connects do you close the original.

5. **Decide about fail2ban honestly.** It watches login logs and
   bans addresses that fail repeatedly — a good tool when SSH faces
   the public internet. Yours doesn't: after Lesson 2, only your
   tailnet can reach port 22, so the only addresses it could ban
   are your own devices. That's theatre with a small chance of
   locking you out. Skip it; revisit only if you ever expose SSH
   publicly (and ask yourself why first).

## ✅ Verify it worked

- `sudo sshd -T` shows the five settings above with the values you
  intended — this, not the config file, is the proof.
- A fresh key-based SSH login succeeds.
- Root login is refused: `ssh root@agent-vm` (using your VM's
  Tailscale name) fails immediately, before any password prompt.
- `sudo systemctl status ssh` shows the service `active (running)`
  since the restart.

## Common issues

- **`sshd -T` disagrees with your drop-in.** First value wins;
  something earlier set it. Check other files in `sshd_config.d/`
  and the main `sshd_config` above its `Include` line.
- **New logins fail after restart, old session fine.** Don't close
  the old session. From it, `sudo journalctl -u ssh -n 50` shows
  the refusal — usually `~/.ssh` permissions (directory `700`,
  `authorized_keys` `600`) or an `AllowUsers` typo.
- **`sshd -t` complains about a missing privilege-separation
  directory.** Rare on Debian; `sudo mkdir -p /run/sshd` and retry.

## Checkpoint

SSH is provably key-only, root-free, and forwarding-free, and you
can re-prove it any time with one command. Next: getting the whole
VM back when something goes wrong.
