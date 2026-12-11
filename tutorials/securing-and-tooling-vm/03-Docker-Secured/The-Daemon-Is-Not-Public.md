# Lesson 1 — The daemon is not public

**Objective:** make sure Docker itself — the daemon that can start
any container it likes — is reachable only from inside `agent-vm`,
never from the network.

**What you'll need:** Phase 02 done (Docker installed, your `agent`
account can run it), and a terminal on the VM. Five minutes.

## Why this lesson exists

Docker has two doors. The normal one is a local socket file,
`/var/run/docker.sock`, which only users on the machine can touch.
The other is a TCP port — 2375 (plain) or 2376 (TLS) — meant for
managing Docker from another machine. Guides sometimes tell you to
open it "so you can connect remotely." Don't.

Here is the plain truth: **anyone who can talk to the Docker
daemon effectively has root on the machine.** No password is asked
on port 2375. A stranger who finds it can start a container that
mounts your whole filesystem, read your files, and install
whatever they want. Exposed Docker daemons are scanned for
constantly and are classic crypto-miner bait — many people learn
this from a maxed-out CPU and a mystery container. This is the one
Docker setting that must never face a network you don't fully
control, and "my home LAN" counts as a network.

## Steps

1. **Ask your agent to show you what is listening**, or run it
   yourself. This lists every TCP port accepting connections:
   ```bash
   sudo ss -tlnp
   ```
2. **Look specifically for Docker's TCP ports.** This should print
   nothing:
   ```bash
   sudo ss -tlnp | grep -E '2375|2376'
   ```
3. **Check how the daemon is configured.** If a file
   `/etc/docker/daemon.json` exists, read it; you are looking for
   any `"hosts"` entry mentioning `tcp://`. No file, or no `hosts`
   entry, is the safe default — leave it that way:
   ```bash
   cat /etc/docker/daemon.json 2>/dev/null || echo "no daemon.json - default socket only"
   ```
4. **Confirm the socket's permissions.** Only root and the `docker`
   group should have access. (Remember from Phase 02: membership
   in `docker` is root-equivalent, so keep that group small.)
   ```bash
   ls -l /var/run/docker.sock
   getent group docker
   ```
5. **If you ever need Docker from your laptop, use SSH, not TCP.**
   Docker can drive a remote daemon over your existing key-only SSH
   connection — no new port, no new password:
   ```bash
   docker context create agent-vm --docker "host=ssh://agent@agent-vm"
   docker --context agent-vm ps
   ```
   Run that on your laptop, not the VM. It reuses the Tailscale +
   SSH setup from TUT-1, which is exactly the door you already
   secured.

## ✅ Verify it worked

- `sudo ss -tlnp | grep -E '2375|2376'` prints nothing.
- `docker ps` still works locally for your `agent` account.
- From another machine, `curl --max-time 3 http://agent-vm:2375/version`
  fails to connect. A refusal or timeout is the pass mark.

## Common issues

- **Something *is* listening on 2375.** A tutorial or tool turned
  it on. Remove the `tcp://` host from `daemon.json` (or the
  `-H tcp://...` flag from the systemd unit), restart Docker with
  `sudo systemctl restart docker`, and re-run step 2. If you don't
  know how it got there, treat the VM as untrusted until you've
  checked for containers and images you don't recognise
  (`docker ps -a`, `docker images`).
- **`ss` shows ports you don't recognise.** That's a finding, not a
  failure — ask your agent to identify each listener before Phase
  04. Knowing your own open ports is the whole game.

## Checkpoint

Docker answers only to people already logged into the VM, remote
access rides the SSH door you secured in TUT-1, and you have a
one-line check you can re-run any time. Next: the ports your
*containers* publish, which are a separate trap.
