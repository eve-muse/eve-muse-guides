# Lesson 3 — Rootless options

**Objective:** understand what "rootless" containers actually buy
you, try the setup if it fits, and make an honest decision either
way.

**What you'll need:** Docker from Phase 02, your `agent` account,
and sudo for prerequisites. Skipping the install and writing
down *why* is a perfectly good outcome.

## The idea, in plain language

Normal Docker runs as root, and a container's "root" is
uncomfortably close to the machine's root. Break out of a
container, land with serious power.

**User namespaces** fix the mapping: the container thinks it has
root (UID 0 inside), but the kernel maps that to an ordinary,
unprivileged host UID from a range reserved in `/etc/subuid`.
Root inside the box, nobody special outside. **Rootless Docker**
runs the daemon as your regular user on that mapping; **Podman**,
a Docker-compatible alternative with no daemon, is rootless by
default.

## Steps

1. **Check the prerequisites** (Debian): the UID-mapping tools and
   a session bus. Ask your agent to install what's missing:
   ```bash
   sudo apt update
   sudo apt install -y uidmap dbus-user-session
   grep "^agent:" /etc/subuid /etc/subgid
   ```
   You want a line like `agent:100000:65536` in both files.
2. **Install rootless Docker** as your `agent` user — not with
   sudo. The setup tool ships with Docker's rootless extras
   package:
   ```bash
   sudo apt install -y docker-ce-rootless-extras
   dockerd-rootless-setuptool.sh install
   ```
3. **Let it run when you're logged out**, and point your shell at
   the new socket:
   ```bash
   sudo loginctl enable-linger agent
   systemctl --user enable --now docker
   export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock
   docker info | grep -i rootless
   ```
   Add the `export` line to `~/.bashrc` if you keep rootless as
   your daily driver.
4. **Or try Podman instead.** It reads the same images, most
   `docker` commands work as `podman`, and there's no daemon to
   secure:
   ```bash
   sudo apt install -y podman
   podman run --rm hello-world
   ```
5. **Decide, and write the decision down** in your VM notes
   (Phase 02's notes file): rootless, Podman, or rootful-with-care
   — and the reason. Future-you will thank present-you.

## When is it worth the friction?

Rootless is worth it when your agent runs things you haven't
fully vetted, or several people share the machine. The friction
is real, though:

- **Low ports:** binding 80/443 directly needs a sysctl
  (`net.ipv4.ip_unprivileged_port_start=0`) or a proxy in front —
  Phase 04's reverse proxy sidesteps this neatly.
- **Networking and filesystem quirks:** some container networking
  features, `ping` inside containers, and files owned by mapped
  UIDs can look odd (`ls -l` shows numbers like 100999).
- **Compose** works, but a few projects assume a rootful daemon
  and need small adjustments.

Plenty of careful home labs run rootful Docker safely — localhost
binds, daemon never exposed (Lessons 1–2), trusted images.
Rootless is a stronger wall, not the only wall.

## ✅ Verify it worked

- `docker info | grep -i rootless` shows `rootless` in the
  security options (or `podman info` runs cleanly).
- A test container runs: `docker run --rm hello-world`.
- After logging out and back in, `systemctl --user status docker`
  shows it still running (that's the linger step working).

## Common issues

- **`dockerd-rootless-setuptool.sh` complains about missing
  packages.** It names them — usually `uidmap` or `slirp4netns`.
  Install, re-run; it's safe to run twice.
- **"Cannot connect to the Docker daemon" after setup.** Your
  shell is still pointing at the old socket. Check
  `echo $DOCKER_HOST` and re-export it.
- **Bind-mount files owned by strange UIDs.** The mapping working
  as designed. Use named volumes (next lesson) or adjust
  ownership in the container.

## Checkpoint

You know what user namespaces do, you've seen rootless run (or
chosen Podman, or stayed rootful on purpose), and the decision is
written down. Next: keeping projects tidy.
