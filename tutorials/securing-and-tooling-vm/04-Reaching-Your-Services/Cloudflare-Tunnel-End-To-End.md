# Lesson 2 — Cloudflare Tunnel, end to end

**Objective:** publish one localhost-bound service from Phase 03
at a real public address — with **zero inbound ports open** on
your VM or router.

**What you'll need:** a domain on Cloudflare (Lesson 1), a service
answering on `127.0.0.1:8080` (Phase 03, Lesson 2), and sudo on
the VM.

## How it works

Normally, publishing a service means opening a port and letting
the internet connect *in*. A tunnel flips that: a small program,
`cloudflared`, running on your VM connects *out* to Cloudflare
and holds that connection open. Visitors reach Cloudflare, which
passes their requests down the tunnel to your service. Your
firewall never opens, your home address is never published, and
if the VM is off, the service is simply gone — no dangling open
port.

## Steps

1. **Install `cloudflared`** from Cloudflare's Debian repository:
   ```bash
   sudo mkdir -p /usr/share/keyrings
   curl -L https://pkg.cloudflare.com/cloudflare-main.gpg \
     | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
   echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' \
     | sudo tee /etc/apt/sources.list.d/cloudflared.list
   sudo apt update && sudo apt install -y cloudflared
   ```
2. **Log in and create the tunnel.** The login opens a browser
   link to authorise your Cloudflare account; the create step
   makes the tunnel and a credentials file:
   ```bash
   cloudflared tunnel login
   cloudflared tunnel create agent-vm
   ```
   Note the tunnel ID it prints — you'll need it next.
3. **Write the config** at `~/.cloudflared/config.yml`. This is
   the whole routing table: this hostname goes to that local
   service, everything else gets a 404:
   ```yaml
   tunnel: <tunnel-id>
   credentials-file: /home/agent/.cloudflared/<tunnel-id>.json
   ingress:
     - hostname: app.example.com
       service: http://127.0.0.1:8080
     - service: http_status:404
   ```
4. **Route the DNS name to the tunnel.** This creates the proxied
   CNAME record for you (Lesson 1's orange cloud, set correctly
   by construction):
   ```bash
   cloudflared tunnel route dns agent-vm app.example.com
   ```
5. **Test it in the foreground** before making it permanent:
   ```bash
   cloudflared tunnel run agent-vm
   ```
   Visit `https://app.example.com` from your phone **with Wi-Fi
   off**, on mobile data — that proves the public path, not your
   LAN. Ctrl-C when it works.
6. **Run it as a systemd service** so it survives reboots. The
   service reads its config from `/etc/cloudflared/`, so copy
   yours there (adjusting the `credentials-file` path to match),
   then install and start:
   ```bash
   sudo mkdir -p /etc/cloudflared
   sudo cp ~/.cloudflared/config.yml /etc/cloudflared/config.yml
   sudo cp ~/.cloudflared/<tunnel-id>.json /etc/cloudflared/
   sudo sed -i 's|/home/agent/.cloudflared/|/etc/cloudflared/|' /etc/cloudflared/config.yml
   sudo cloudflared service install
   sudo systemctl enable --now cloudflared
   systemctl status cloudflared
   ```
   The credentials file is a secret — it *is* the tunnel's
   identity. It stays on the VM, never in git.

## ✅ Verify it worked

- `https://app.example.com` loads from your phone on mobile data.
- `systemctl status cloudflared` shows it active, and it comes
  back after `sudo systemctl restart cloudflared`.
- Nothing new is listening publicly: `sudo ss -tlnp` shows your
  service still on `127.0.0.1:8080` only, and no router forwards
  were touched.

## Common issues

- **Error 1033 / "tunnel not found" in the browser.** DNS points
  at the tunnel but `cloudflared` isn't running, or the config's
  tunnel ID doesn't match. Check the service status and logs:
  `journalctl -u cloudflared -n 50`.
- **502 Bad Gateway.** The tunnel works; the local service
  doesn't. `curl http://127.0.0.1:8080` on the VM separates the
  two problems instantly.
- **It worked in the foreground, fails as a service.** Usually
  the credentials path — the service runs as root and reads
  `/etc/cloudflared/config.yml`, so paths pointing into
  `/home/agent/` break. Re-check step 6.

## Checkpoint

A public HTTPS address for your service, no open inbound ports,
no published home IP, and a systemd service keeping the tunnel
alive. Next: one front door for many services.
