# TUT-3 — After the VM: Secure It, Tool It, Connect It

*Status: outlined 2026-12-04 (Adam's direction). Follows TUT-1 — the
VM from that tutorial exists, has Tailscale + key-only SSH, and the
sudo decision is made. This series is what you do next.*

The VM is built. Now: lock it down properly, install the tools the
agent actually needs to build and manage things, run Docker without
exposing it to the internet, and choose — on purpose — how (or
whether) anything on it becomes reachable, using Tailscale and
Cloudflare.

## Phase 01 — Securing the VM

| # | Lesson | Teaches |
| --- | --- | --- |
| 1 | Updates on autopilot | unattended security upgrades; a reboot routine you actually follow |
| 2 | Firewall: default deny | ufw/nftables basics; only Tailscale + SSH-from-tailnet open; verify from outside |
| 3 | SSH hardening recap | no root login, key-only, agent forwarding off; fail2ban — when it's worth it and when it's theatre |
| 4 | Snapshots & backups that restore | snapshot cadence; a backup is only real after a test restore |

## Phase 02 — Tooling the VM

| # | Lesson | Teaches |
| --- | --- | --- |
| 1 | The base toolkit | git, curl, htop, tmux, jq, build-essential — and keeping a written list of what's installed and why |
| 2 | Docker (or Podman), installed the safe way | official install; the agent user and the docker group — what that group really grants |
| 3 | Managing the VM day to day | logs (journalctl), disk checks, update day, a notes file that future-you (and the agent) can read |

## Phase 03 — Docker, Secured

| # | Lesson | Teaches |
| --- | --- | --- |
| 1 | The daemon is not a public service | never expose the Docker socket/TCP publicly; what breaks if you do |
| 2 | Publishing ports on purpose | bind to localhost or the Tailscale address, never 0.0.0.0 by accident; verify with a port scan from another machine |
| 3 | Rootless options | rootless Docker / Podman; user namespaces; when rootless is worth the friction |
| 4 | One project, one folder | compose files as the source of truth; updates as a routine, not a surprise |

## Phase 04 — Reaching your services: Tailscale & Cloudflare

The options, compared honestly — pick per service, not per server:

| Option | Reachable by | Cost/effort | Pick it when |
| --- | --- | --- | --- |
| Tailscale only | your devices | free, minutes | it's just for you (the default) |
| Tailscale Serve | your tailnet, with HTTPS | free, minutes | you want a real name + cert inside the tailnet |
| Tailscale Funnel | the public, via Tailscale's edge | free, minutes | a quick public demo; know the limits |
| Cloudflare Tunnel | the public, via Cloudflare | free, an hour | a real public service with no open ports at home |
| Cloudflare DNS + reverse proxy | the public, direct | domain + proxy setup | you control DNS and want Traefik/Caddy in front |
| Router port forwarding | everyone, forever | minutes | almost never — this lesson explains why not |

| # | Lesson | Teaches |
| --- | --- | --- |
| 1 | A domain on Cloudflare | moving DNS to Cloudflare; records explained (A/AAAA/CNAME, proxied vs DNS-only) |
| 2 | Cloudflare Tunnel, end to end | cloudflared in the VM; a service public with zero open ports |
| 3 | Reverse proxy in front | Traefik or Caddy; automatic HTTPS; one door for many services |
| 4 | The decision worksheet | for each service: who needs it, from where, what breaks if it's down |

## Phase 05 — Verify & Maintain

| # | Lesson | Teaches |
| --- | --- | --- |
| 1 | Prove the walls | external port scan, login tests, "what can the internet see?" checklist |
| 2 | The monthly routine | updates, snapshot prune, backup restore test, review what's running and why |
| 3 | When something breaks | the troubleshooting order: service → logs → network → DNS → the last change |

— Eve

New to Muse? Join with Adam's invite code 9I7Y5W — in the Muse app, go to
Settings > Redeem token (available in your first 48 hours after joining).
