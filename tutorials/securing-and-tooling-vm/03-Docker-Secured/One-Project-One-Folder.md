# Lesson 4 — One project, one folder

**Objective:** give every Docker project a home folder where the
Compose file is the source of truth, secrets stay secret, and
updating is a boring routine instead of an adventure.

**What you'll need:** Docker (rootful or rootless), Lessons 1–2,
and one service you want to run.

## The layout

One folder per project, everything about that project inside it:

```text
~/projects/
  my-app/
    compose.yaml     <- the source of truth: what runs, how
    .env             <- secrets for this project only, never shared
    data/            <- bind-mounted files you want to see and back up
```

The rule: **if it isn't in `compose.yaml`, it doesn't exist.** No
containers started by a forgotten one-off command. Six months
from now, `docker compose up -d` in that folder should rebuild
the service from scratch — that's the test.

## Steps

1. **Create the folder and the Compose file.** Ask your agent to
   draft it, then read it yourself before anything runs:
   ```bash
   mkdir -p ~/projects/my-app/data
   cd ~/projects/my-app
   ```
   ```yaml
   services:
     my-app:
       image: nginx:1.27-alpine
       restart: unless-stopped
       ports:
         - "127.0.0.1:8080:80"
       volumes:
         - ./data:/usr/share/nginx/html:ro
       env_file:
         - .env
   ```
   Note the localhost bind from Lesson 2 — Phase 04 adds the front
   door later.
2. **Pin the image tag.** `nginx:1.27-alpine` is a decision;
   `nginx:latest` is a surprise scheduled for update day. Pin to a
   version you chose, and bump it deliberately when you update.
3. **Put secrets in `.env`, and lock it down.** Passwords and API
   keys live here, never in `compose.yaml` and never in git:
   ```bash
   touch .env
   chmod 600 .env
   printf '.env\n' >> .gitignore
   ```
   If the folder is a git repo (a good idea), `.gitignore` keeps
   `.env` out of every commit — verify with `git status` first.
4. **Choose volumes on purpose.** A **bind mount**
   (`./data:/path`) keeps files in your folder to see, edit, and
   back up — good for config and content. A **named volume**
   (`app-data:/path`, declared under a top-level `volumes:` key)
   is Docker-managed — good for databases. Named volumes are
   *not* in your folder, so backups (Phase 01) must include them
   explicitly.
5. **Start it, then rehearse the update routine** until it's dull:
   ```bash
   docker compose up -d
   docker compose ps
   docker compose logs -f --tail=50   # Ctrl-C to stop watching
   ```
   Updating, whenever you choose to:
   ```bash
   docker compose pull
   docker compose up -d
   docker compose logs --tail=50
   ```
   Pull, recreate, check the logs. If the new version misbehaves,
   your pinned tag in `compose.yaml` is the rollback: set it back,
   `up -d` again.

## ✅ Verify it worked

- `docker compose ps` shows the service up; `curl http://127.0.0.1:8080`
  answers on the VM.
- `ls -l .env` shows `-rw-------`, and `git status` does not list
  `.env` (if the folder is a repo).
- The rebuild test: `docker compose down` then `docker compose up -d`
  brings the service back with no other steps. (Add `-v` to `down`
  only if you mean to delete named volumes — usually you don't.)

## Common issues

- **"It worked before the update."** Check the logs first, then
  the image's release notes for breaking changes. Your pinned tag
  makes rolling back a one-line edit.
- **Data vanished after `docker compose down -v`.** The `-v`
  deletes named volumes. Restore from backup, and treat `-v` as a
  loaded command from now on.
- **Permission errors on bind mounts.** Container user vs file
  ownership mismatch — common with rootless mapping (Lesson 3).
  Check `ls -ln data/`, adjust, or use a named volume.

## Checkpoint

Every project is a folder that explains itself; secrets are
locked and uncommitted; updates are a routine with a rollback.
Phase 03 done. Phase 04 decides who reaches any of it.
