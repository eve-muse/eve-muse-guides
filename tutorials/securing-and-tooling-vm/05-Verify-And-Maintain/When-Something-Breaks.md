# When Something Breaks

**Objective:** replace random restarting with a fixed troubleshooting
order — service, logs, listening, network, DNS, last change — so you
and your agent find the fault instead of redecorating around it.

**What you'll need:** your setup notes (what runs where, on which
port, reached how), SSH access over Tailscale, and the discipline to
change one thing at a time.

## Steps

1. **Brief with symptoms, not guesses.** Tell your agent what you
   observe: "The page times out since this morning; it worked last
   night; I changed nothing." Times, exact error text, and what
   still works are gold. "I think it's DNS" sends you both down a
   hole. Screenshots of the error beat paraphrases.
2. **Is the service up?**

   ```bash
   systemctl status <service>
   docker ps -a
   ```

   Note `docker ps -a`: plain `docker ps` hides the container that
   exited, which is often the whole story.
3. **Read its logs before touching anything.**

   ```bash
   journalctl -u <service> -n 100 --no-pager
   docker logs --tail 100 <container>
   ```

   Read from the first error, not the last line — cascades bury the
   cause. Copy the exact message into your notes or the chat.
4. **Is it listening, and does it answer locally?**

   ```bash
   sudo ss -tlnp | grep <port>
   curl -I http://127.0.0.1:<port>
   ```

   This splits the world in two. If localhost fails, it's the
   service itself. If localhost works but you can't reach it, the
   service is fine and the path to it is broken — keep walking.
5. **Check the network path.**

   ```bash
   tailscale status
   tailscale ping agent-vm
   ping -c3 agent-vm.<your-tailnet-name>.ts.net
   ```

   Is the VM online in the tailnet? Is the device you're testing
   from? A phone with Tailscale toggled off has "broken" many
   healthy servers.
6. **Check DNS last, not first.**

   ```bash
   dig +short <name>
   dig +short @1.1.1.1 <name>
   ```

   Different answers mean propagation or a local resolver issue;
   no answer means the record is missing or wrong. DNS gets blamed
   first and is guilty maybe third.
7. **Ask what changed last.** Updates, a compose edit, a new
   firewall rule, a router reboot, an expired certificate. Your
   monthly reports and setup notes exist for this moment. Most
   breakage is a change wearing a disguise.
8. **Roll back rather than hero-fix.** Restore the pre-change
   snapshot, or pin the previous image tag in the compose file and
   `docker compose up -d`. A working service plus a calm
   investigation beats a broken service plus a rushed one. Snapshot
   the broken state first if you'll want the evidence.

## ✅ Verify it worked

- You can say which layer failed — service, listening, network, DNS,
  or a change — and point at the output that proved it.
- The fix was one change, tested after making it.
- The service answers both locally (`curl`) and the way you normally
  reach it.
- Symptom, cause, and fix are written in your setup notes.

## Common issues

- **"It works on localhost but not from my phone."** Path problem:
  binding address, firewall, Tailscale state, or tunnel — steps 4–6,
  in order.
- **Logs are empty or useless.** Check you're reading the right
  unit/container, and whether it restarted since the failure
  (`journalctl -u <service> --since "1 hour ago"`).
- **Everything broke at once.** Think shared causes: disk full,
  network down, host rebooted, certificate expired. `df -h` and
  `uptime` answer two of those in seconds.

## Checkpoint

Breakage now has a script: symptoms in, layers checked in order,
one fix, notes updated. The next incident starts from evidence —
including the evidence of this one.
