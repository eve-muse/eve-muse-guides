# Phase 04 — Reaching your services: Tailscale & Cloudflare

**Objectives:** your services run safely behind localhost binds
(Phase 03). Now decide, **per service — not per server** — who can
reach each one and how. A dashboard only you use and a blog the
world reads should not share a door just because they share a VM.

## The options, compared honestly

| Option | Reachable by | Cost/effort | Pick it when |
| --- | --- | --- | --- |
| Tailscale only | your devices | free, minutes | it's just for you (the default) |
| Tailscale Serve | your tailnet, with HTTPS | free, minutes | you want a real name + cert inside the tailnet |
| Tailscale Funnel | the public, via Tailscale's edge | free, minutes | a quick public demo; know the limits |
| Cloudflare Tunnel | the public, via Cloudflare | free, an hour | a real public service with no open ports at home |
| Cloudflare DNS + reverse proxy | the public, direct | domain + proxy setup | you control DNS and want Caddy/Traefik in front |
| Router port forwarding | everyone, forever | minutes | almost never — this phase explains why not |

Why almost never port-forward? It publishes your home IP address,
points the whole internet at a service on your network, and stays
open long after you've forgotten it. A tunnel gives the public a
door that leads only to the one service you chose, with no inbound
ports open at all. Same result for visitors, far less exposure
for you.

Start from the top of the table and stop at the first row that
fits. Most services never need to leave the first two rows — and
that's a feature.

## Lessons

| # | Lesson | Status |
| --- | --- | --- |
| 1 | [A domain on Cloudflare](A-Domain-On-Cloudflare.md) | Done |
| 2 | [Cloudflare Tunnel, end to end](Cloudflare-Tunnel-End-To-End.md) | Done |
| 3 | [Reverse proxy in front](Reverse-Proxy-In-Front.md) | Done |
| 4 | [The decision worksheet](The-Decision-Worksheet.md) | Done |

## Checklist

- [ ] Every service assigned an audience from the table above — on purpose
- [ ] Domain on Cloudflare (or a free subdomain), DNS records understood
- [ ] One service public via Cloudflare Tunnel, verified from mobile data
- [ ] Reverse proxy understood; services stay localhost-bound behind it
- [ ] Decision worksheet filled in; admin panels never public
- [ ] No router port forwards added; no new inbound ports opened
