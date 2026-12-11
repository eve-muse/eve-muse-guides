# Lesson 2 — Publishing ports on purpose

**Objective:** publish a container's port to exactly the audience
you intend — this machine only, your tailnet only, or everyone —
and be able to prove which one you got.

**What you'll need:** Docker running (Phase 02), Lesson 1 done,
and ideally a second device (laptop or phone) to test from.

## The trap

In a Compose file, this line looks harmless:

```yaml
ports:
  - "8080:80"
```

It means "port 8080 on the VM forwards to port 80 in the
container" — on **every** network interface. Docker binds
`0.0.0.0`, which is shorthand for "all of them": your LAN, and the
public internet too if anything ever forwards to this VM. Most
people writing that line meant "so I can open it in my browser."
They got "so anyone who can reach this machine can open it."

Worse, **Docker bypasses `ufw`.** Docker writes its own firewall
rules for published ports, and container traffic is forwarded, not
delivered to the host — so your Phase 01 `ufw` rules don't apply.
`ufw` can say "deny 8080" while Docker serves 8080 to the world.

## Steps

1. **Decide the audience first.** Three honest choices:
   - **This machine only** — the default for anything you'll reach
     through Tailscale Serve, a tunnel, or a reverse proxy (Phase
     04). Bind `127.0.0.1`.
   - **Your tailnet only** — reachable from your own devices at the
     VM's Tailscale address. Bind that address.
   - **Everyone** — `0.0.0.0`, only when you truly mean it.
2. **Write the bind address into the Compose file.** Localhost
   only:
   ```yaml
   ports:
     - "127.0.0.1:8080:80"
   ```
   Tailnet only (get the address with `tailscale ip -4`, then use
   yours in place of the placeholder):
   ```yaml
   ports:
     - "<your-tailscale-ip>:8080:80"
   ```
3. **Apply it.** From the project folder:
   ```bash
   docker compose up -d
   ```
4. **Read back what actually bound.** `docker ps` shows the
   mapping, and `ss` shows the truth on the wire:
   ```bash
   docker ps
   sudo ss -tlnp | grep 8080
   ```
   You want to see `127.0.0.1:8080` (or your Tailscale address) —
   not `0.0.0.0:8080` and not `*:8080`.
5. **Test from outside the VM.** On your laptop, try the service
   the way a stranger would. If you bound localhost, this must
   fail while `curl http://127.0.0.1:8080` on the VM succeeds:
   ```bash
   curl --max-time 3 http://agent-vm:8080
   ```
   For a fuller picture, a quick scan of the VM from your laptop
   lists everything it offers the network:
   ```bash
   nmap -Pn agent-vm
   ```

## ✅ Verify it worked

- `sudo ss -tlnp | grep 8080` shows your chosen bind address, not
  `0.0.0.0`.
- The service answers where it should (on the VM, or over the
  tailnet) and refuses where it shouldn't (from the LAN).
- `nmap` from another machine shows no port you can't explain.

## Common issues

- **"But ufw says it's blocked."** For Docker-published ports, it
  isn't — see above. The bind address is your real control; fix it
  there, not in `ufw`.
- **Service unreachable after binding `127.0.0.1`.** Expected from
  other devices. That's the point: Phase 04 gives it a deliberate
  front door (Tailscale Serve, tunnel, or proxy) instead of an
  accidental one.
- **Tailscale address changed / bind fails at boot.** Tailscale
  addresses are normally stable for a device. If Docker starts
  before Tailscale and the address doesn't exist yet, the
  container may fail to start — check `docker compose logs`, and
  prefer the `127.0.0.1` + Phase 04 pattern if it bites.

## Checkpoint

Every published port now has a named audience, chosen by you, and
you've proven it from a second machine. That localhost-bound
service is exactly what Phase 04 builds on.
