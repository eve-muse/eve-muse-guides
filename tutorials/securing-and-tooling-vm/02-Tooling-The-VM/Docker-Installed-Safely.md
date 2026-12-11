# Lesson 2 — Docker, installed safely

**Objective:** install Docker from Docker's own apt repository —
not a convenience script, not Debian's older `docker.io` — and make
the docker-group decision with your eyes open.

**What you'll need:** Lesson 1 done, a fresh snapshot, sudo.

> ⚠️ **Safety gate.** Adding the `agent` user to the `docker` group
> is a security decision, not a convenience toggle (step 5 explains
> why). Your agent must **stop and ask you** before doing it, and
> "no" is a complete answer — Docker works fine through `sudo`.

## Steps

1. **Why not the easy ways?** The `curl … | sh` convenience script
   runs unaudited code as root with no clean upgrade path. Debian's
   `docker.io` is legitimate but older. Docker's official
   repository gives current versions, signed packages, and normal
   `apt` updates — the mechanism you already trust.

2. **Add Docker's signing key**, so apt can verify packages really
   come from Docker:

   ```bash
   sudo install -m 0755 -d /etc/apt/keyrings
   sudo curl -fsSL https://download.docker.com/linux/debian/gpg \
     -o /etc/apt/keyrings/docker.asc
   sudo chmod a+r /etc/apt/keyrings/docker.asc
   ```

3. **Add the repository**, pinned to that key with `signed-by` so
   it can only vouch for Docker's packages:

   ```bash
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
     | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   sudo apt update
   ```

4. **Install Docker Engine and plugins:**

   ```bash
   sudo apt install docker-ce docker-ce-cli containerd.io \
     docker-buildx-plugin docker-compose-plugin
   ```

   Prove it runs, through `sudo` for now:

   ```bash
   sudo docker run --rm hello-world
   ```

5. **The docker group decision.** Membership lets a user command
   the Docker daemon without `sudo`. The daemon runs as root, and
   anyone who can command it can start a container mounting the
   VM's entire filesystem, reading or changing anything — **the
   docker group is root-equivalent**, full stop. Revisit your
   TUT-1 sudo decision in that light:
   - If your agent already has sudo, the group adds convenience,
     not new power.
   - If you deliberately withheld sudo, adding the group quietly
     undoes that decision. Don't.
   - If you're unsure, stay with `sudo docker …` and revisit later.
     Nothing breaks; it's just a prefix.

6. **If — and only if — you approve**, add the agent user and have
   it log in fresh (group membership applies at login):

   ```bash
   sudo usermod -aG docker agent
   ```

   Either way, record the decision and reasoning in
   `~/SETUP-NOTES.md` — written down, it's revisitable; made by
   default, it's a surprise.

## ✅ Verify it worked

- `docker --version` and `docker compose version` print versions
  (with `sudo` if you declined the group).
- `sudo docker run --rm hello-world` printed its greeting and the
  container removed itself.
- `systemctl status docker` shows the daemon `active (running)`,
  and `apt-cache policy docker-ce` shows it came from
  `download.docker.com`, not Debian's repositories.
- If you approved the group: after a fresh login, `id` lists
  `docker`, and plain `docker ps` works. If you declined, `id`
  won't list it — correct too.

## Common issues

- **`apt update` complains about signing or codename.** Check
  `/etc/apt/sources.list.d/docker.list` against step 3 — a typo'd
  codename (must match your Debian release) is the usual culprit.
- **"permission denied" talking to the daemon.** The user isn't in
  the `docker` group, or hasn't re-logged in. Use `sudo` or
  re-login — don't `chmod` the socket; that grants the same
  root-equivalent power to *everyone*.
- **An old `docker.io` install conflicts.** Remove the distro
  packages first (`sudo apt remove docker.io docker-doc
  docker-compose podman-docker containerd runc`), then repeat
  step 4. Your containers and images in `/var/lib/docker` survive.

## Checkpoint

Docker is installed from the source, updates with the system, and
who may command it was answered by you, on purpose, in writing.
Next: the routines that keep it healthy.
