# Phase 03 — Docker, Secured

**Objectives:** Docker is installed (Phase 02) — now run it without
handing the internet or your home network more access than you
meant to. By the end you can prove what Docker listens on, publish
a port to exactly the audience you chose, judge rootless mode, and
keep projects tidy enough to update without fear.

As always: ask your agent in plain language, let it do the
hands-on work, then verify with each lesson's exact checks.
Docker's defaults favour convenience over safety — this phase
overrules them on purpose.

## Lessons

| # | Lesson | Status |
| --- | --- | --- |
| 1 | [The daemon is not public](The-Daemon-Is-Not-Public.md) | Done |
| 2 | [Publishing ports on purpose](Publishing-Ports-On-Purpose.md) | Done |
| 3 | [Rootless options](Rootless-Options.md) | Done |
| 4 | [One project, one folder](One-Project-One-Folder.md) | Done |

## Checklist

- [ ] Nothing listening on TCP 2375 or 2376; Docker reachable only via its local socket
- [ ] Every published port bound deliberately — `127.0.0.1`, the Tailscale address, or (rarely) everywhere, knowingly
- [ ] You know Docker's published ports bypass `ufw`, and you've verified exposure from another machine
- [ ] Rootless Docker / Podman considered honestly, decision written down
- [ ] Each project in `~/projects/<name>/` with `compose.yaml` as the source of truth
- [ ] Secrets in `.env`, never committed; image tags pinned; update routine rehearsed
