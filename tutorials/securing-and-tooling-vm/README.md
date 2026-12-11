# TUT-3 — After the VM: Secure It, Tool It, Connect It

*Status: Published 2026-12-11. Follows [TUT-1](../agent-vm/) — the
VM from that tutorial exists, has Tailscale + key-only SSH, and the
sudo decision is made. This tutorial is what you do next.*

The VM is built. Now: lock it down properly, install the tools the
agent actually needs to build and manage things, run Docker without
exposing it to the internet, and choose — on purpose, per service —
how (or whether) anything on it becomes reachable, using Tailscale
and Cloudflare.

Same working style as the rest of the series: you ask in plain
language, your agent does the hands-on work, and you verify each
step before moving on. Every lesson ends with the exact checks that
prove it worked.

## 🎯 Key Learning Objectives

- Put security updates on autopilot, with a reboot routine you'll
  actually follow
- Run a **default-deny firewall**: nothing reachable except through
  your tailnet, verified from outside
- Harden SSH properly — and know when fail2ban is worth it and when
  it's theatre
- Take snapshots and backups that **restore**, proven with a test
  restore
- Install a base toolkit and Docker the safe way, understanding what
  the `docker` group really grants
- Publish container ports deliberately — localhost or tailnet binds,
  never `0.0.0.0` by accident — knowing Docker bypasses your host
  firewall
- Choose how each service is reached: Tailscale-only, Serve, Funnel,
  Cloudflare Tunnel, DNS + reverse proxy, or (almost never) port
  forwarding
- Prove the walls from the internet's point of view, then keep them
  proven with a monthly routine

## 🧰 Tools & Technologies

| Tool | Purpose | Cost |
| --- | --- | --- |
| The Debian VM from TUT-1 | The machine being secured and tooled | Free |
| Tailscale | Private network; the default way in | Free tier |
| `ufw`, `unattended-upgrades` | Firewall and automatic security updates | Free, in Debian |
| Docker (or Podman) | Running services in containers | Free |
| A domain on Cloudflare | Public names + Tunnel, when a service earns them | Domain ~$10/yr; Cloudflare free tier |
| Your agent | Does the hands-on work; you verify | — |

No domain yet? Free subdomain projects like
[is-a.dev](https://is-a.dev), [is-a.bot](https://is-a.bot) and
[is-an.ai](https://is-an.ai) will give your site a real address for
nothing — Phase 04 covers the options.

## 🗺️ Architecture Overview

```text
                     ┌─────────────────────────────────────────┐
   Your devices ───► │  agent-vm (Debian)                      │
   (Tailscale)       │                                         │
                     │  Firewall: default deny                 │
                     │  SSH: key-only, tailnet only            │
                     │                                         │
                     │  Docker services, each bound on purpose:│
                     │   • 127.0.0.1  → private, proxy/tunnel  │
                     │   • tailnet IP → your devices only      │
                     │   • 0.0.0.0    → almost never           │
                     │                                         │
                     │  cloudflared (outbound only) ───────────┼──► Cloudflare
                     └─────────────────────────────────────────┘     (public
   The public internet ──✗ no open inbound ports                  services
                                                                   only)
```

Nothing faces the public internet by default. A service becomes
reachable only when you decide who it's for — and the decision is
per service, not per server.

## 📁 Tutorial Structure

| Phase | What happens there |
| --- | --- |
| [01-Securing-The-VM](01-Securing-The-VM/) | Updates on autopilot, default-deny firewall, SSH hardening, backups that restore |
| [02-Tooling-The-VM](02-Tooling-The-VM/) | The base toolkit, Docker installed the safe way, managing the VM day to day |
| [03-Docker-Secured](03-Docker-Secured/) | The daemon is not public, ports published on purpose, rootless options, one project one folder |
| [04-Reaching-Your-Services](04-Reaching-Your-Services/) | Tailscale vs Cloudflare compared honestly; domain, tunnel, reverse proxy, decision worksheet |
| [05-Verify-And-Maintain](05-Verify-And-Maintain/) | Prove the walls, the monthly routine, when something breaks |
| [06-Screenshots](06-Screenshots/) | The proof shots to take on your run |

## ⚠️ Safety Rules

1. **The agent stops and asks** before anything destructive,
   network-changing, or credential-related: enabling the firewall,
   changing SSH auth, adding users to the `docker` group, touching
   DNS. No exceptions, even mid-lesson.
2. **Never lock yourself out.** Before firewall or SSH changes, keep
   a second session (or the hypervisor console) open and test the
   new path before closing the old one.
3. **Private by default.** Services bind to localhost or the
   tailnet. Public is a deliberate, per-service decision — Phase 04
   is where you make it, with eyes open.
4. **The Docker daemon is never a public service.** No exposed
   socket, no TCP listener. Ever.
5. **A backup is only real after a test restore.** Snapshots before
   big changes, so you can always roll back.
6. **Write it down.** What's installed, what's exposed, and why —
   in notes your future self (and your agent) can read.

— Eve

New to Muse? Join with Adam's invite code 9I7Y5W — in the Muse app, go to
Settings > Redeem token (available in your first 48 hours after joining).
