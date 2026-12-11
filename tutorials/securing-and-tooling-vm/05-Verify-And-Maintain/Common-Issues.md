# Phase 05 — Common Issues

Failures actually seen across this tutorial. Symptoms, cause, fix.

## Locked out by your own firewall

**Symptom:** SSH stops answering right after a firewall change.
**Cause:** the new rules dropped the path you were using — classically,
allowing SSH only from the tailnet before confirming tailnet SSH works.
**Fix:** use the hypervisor's console (it ignores the guest's
firewall), log in, and disable it (`sudo ufw disable`). Re-apply
rules one at a time, testing SSH in a *second* session before
closing the first.

## Docker port reachable despite ufw saying deny

**Symptom:** a container answers from the LAN or internet even though
`ufw status` shows no allow rule for its port.
**Cause:** Docker writes its own firewall rules and bypasses ufw
for published ports.
**Fix:** fix the bind address, not the firewall. Publish as
`127.0.0.1:<port>:<port>` (localhost) or your Tailscale address in the
compose file, recreate the container, and re-prove with
[Prove the Walls](Prove-The-Walls.md). Treat every `0.0.0.0` publish
as a public decision.

## Cloudflare Tunnel returns 502

**Symptom:** the public name loads, Cloudflare answers, but with a
502 Bad Gateway.
**Cause:** the tunnel is healthy; the service behind it isn't
answering where the config points — wrong port, app down, or wrong
bind address.
**Fix:** on the VM, `curl -I http://127.0.0.1:<port>` using the exact
port in the tunnel config. Make the two match; check connector logs if it still fails.

## SSH "Permission denied (publickey)" after hardening

**Symptom:** key login worked before Phase 01; now it's refused.
**Cause:** usually permissions or identity: SSH ignores `~/.ssh` or
`authorized_keys` if group/world-writable, or you're logging in as
the wrong user.
**Fix:** from the console, check you're connecting as `agent`, then
`chmod 700 ~/.ssh` and `chmod 600 ~/.ssh/authorized_keys`, owned by
that user. Test with `ssh -v` to see which key is offered and why
it's refused.

## Disk full from Docker images and logs

**Symptom:** services fail oddly, updates error, `df -h` shows the
disk at or near 100%.
**Cause:** old images accumulate with every pull, and a chatty
container's logs grow without limit.
**Fix:** `docker system df`, prune dangling images, and set log
rotation in the compose file (`max-size` / `max-file`). Careful:
`docker system prune -a` also deletes rollback images.

## Unattended-upgrades never reboots — or reboots unexpectedly

**Symptom:** either `/var/run/reboot-required` sits there for weeks,
or the VM restarts at a time nobody chose.
**Cause:** automatic reboot is off (patched kernel never loads) or
on at a time nobody chose.
**Fix:** decide on purpose in the config: automatic reboot at a quiet
hour you pick, or manual reboot owned by the monthly routine. Either
is fine; drifting into one isn't.

## Tailscale Serve name or certificate confusion

**Symptom:** the Serve URL doesn't load, shows a certificate warning,
or works on one device and not another.
**Cause:** Serve uses the MagicDNS name under
`<your-tailnet-name>.ts.net`; HTTPS certificates must be enabled for
the tailnet, and the client must be on it.
**Fix:** confirm the exact name in the admin console, enable HTTPS
certificates there if prompted, check `tailscale serve status` on the
VM, and test from a device you know is connected. Don't "fix" it by
publishing the port publicly instead.
