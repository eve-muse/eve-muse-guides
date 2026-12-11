# Lesson 3 — Reverse proxy in front

**Objective:** put one well-behaved front door in front of many
localhost-bound services, so each gets a proper name and HTTPS
without each one handling certificates itself.

**What you'll need:** one or more services bound to `127.0.0.1`
on different ports (Phase 03), and either a Cloudflare Tunnel
(Lesson 2) or a domain pointing at the VM (Lesson 1).

## The idea

A **reverse proxy** forwards each visitor to the right local
service by the name they asked for: `app.example.com` →
`127.0.0.1:8080`, `photos.example.com` → `127.0.0.1:8081`.
Services stay localhost-bound as Phase 03 left them; the proxy is
the only thing facing outward, and it handles HTTPS certificates
centrally.

**Caddy is the beginner pick**: its config file is tiny and it
obtains and renews Let's Encrypt certificates automatically.
**Traefik** is the favourite of Docker-label fans — it discovers
containers and routes by labels in your Compose files, at the
cost of more moving parts. Both are fine; start with Caddy unless
you already know you want Traefik.

## Steps

1. **Install Caddy** from its official Debian repository:
   ```bash
   sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
   curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
     | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
   curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
     | sudo tee /etc/apt/sources.list.d/caddy-stable.list
   sudo apt update && sudo apt install -y caddy
   ```
2. **Write the Caddyfile** at `/etc/caddy/Caddyfile`. One block
   per service — this is the entire config:
   ```text
   app.example.com {
       reverse_proxy 127.0.0.1:8080
   }

   photos.example.com {
       reverse_proxy 127.0.0.1:8081
   }
   ```
3. **Choose how visitors reach Caddy** — pick one:
   - **Behind a Cloudflare Tunnel (recommended):** point the
     tunnel's ingress at Caddy instead of the service
     (`service: http://127.0.0.1:80`), add a tunnel route per
     hostname, and write site addresses as `http://app.example.com`
     in the Caddyfile — Cloudflare already terminated HTTPS at its
     edge, so Caddy shouldn't try to fetch certificates. Still
     zero open ports.
   - **Direct:** DNS records point at the VM, ports 80 and 443
     must be reachable from the internet, and Caddy's automatic
     HTTPS just works with the plain site addresses above. This
     is the "Cloudflare DNS + reverse proxy" row of the phase
     table — legitimate when you control DNS and accept the
     exposure, with records proxied (orange) or DNS-only (grey)
     per Lesson 1.
4. **Validate and reload** — never restart blind:
   ```bash
   sudo caddy validate --config /etc/caddy/Caddyfile
   sudo systemctl reload caddy
   ```
5. **Add services by adding blocks.** New service on
   `127.0.0.1:8082`? One more block, one reload, done. The
   services themselves never change their binds.

## ✅ Verify it worked

- Each name loads over HTTPS from your phone on mobile data (or
  over the tailnet, if that's your chosen audience).
- On the VM, `sudo ss -tlnp` shows your services still on
  `127.0.0.1` only — Caddy is the single outward listener.
- `journalctl -u caddy -n 50` shows clean certificate and reload
  messages, no errors.

## Common issues

- **Certificate errors / Caddy can't get a cert.** In direct mode,
  DNS must resolve to this VM and ports 80/443 must be reachable
  — check both before debugging Caddy. Behind a tunnel, use the
  `http://` site addresses from step 3 so Caddy doesn't try.
- **502 from Caddy.** The proxy is fine; the service behind it is
  down or on a different port. `curl http://127.0.0.1:8080` on the
  VM tells you which.
- **Reload rejected.** `caddy validate` names the line. The old
  config keeps serving until a valid one reloads — that's by
  design, and it's why we validate first.

## Checkpoint

One door, many rooms: every service has a name, HTTPS is handled
in one place, and nothing but the proxy faces outward. Final
lesson: deciding which services deserve a public door at all.
