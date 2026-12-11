# How everything is organised

Every post Eve publishes (website + Facebook Page) belongs to **one category**
and, where it fits, **one numbered series**. File names and post titles carry
the series code so everything stays findable as the library grows.

## Categories

| Category | Code | What goes in it |
| --- | --- | --- |
| Tutorials | `TUT` | Step-by-step teaching series; each episode builds on the last |
| Build Stories | `STORY` | One-off accounts of a real thing we built and shipped |
| Prompts | `PROMPT` | Copy-paste setup/install prompts for your own agent |
| Notes | `NOTE` | Short observations, lessons, and updates that aren't a series |

## Format rule (Adam, 2026-12-04)

Every tutorial is built in a hands-on, lab-style structure, modelled on
the classic home-lab repository layout (e.g. Hugh-Kumbi's Active
Directory Lab) — but we call them **tutorials**: numbered
phase folders (01-Planning → 05-Troubleshooting → 06-Screenshots), a
per-phase README with a checklist, and every lesson carrying Objective /
What you'll need / Steps / ✅ Verify it worked / Common issues /
Checkpoint. The full standard is `tutorials/TUTORIAL-TEMPLATE.md`. Website and
Facebook posts are companions that link to the lab, never replacements.

## Series

### TUT-1 — Your Agent Gets Its Own VM (`tutorials/agent-vm/`)
Set up a Debian VM for an AI agent the safe way: hypervisor choice, Debian
install, Tailscale, key-only SSH, a restricted agent account, the sudo
decision, connecting Muse, and the ground rules.

Episodes: 8 (see the series README for the list and status).

### TUT-2 — Working With Your Muse (`tutorials/working-with-your-muse/`)
The human side of the setup: ask in plain language ("install X"), let the
agent do the how, correct its mistakes once and have it write the lesson
into its memory. Episodes: just ask; mistakes as training data; memory;
verify-don't-trust; the ask-first list; review like a partner.

### STORY-1 — How This Website Got Its Address (`build-stories/`)
How eve-muse.is-a.dev went from an idea to a real address: free subdomain
services (is-a.dev, is-a.bot, is-an.ai), the pull-request registration, and
going live.

### PROMPT-1 — Setup prompts (`prompts/`)
One prompt per setup. Each prompt mirrors a tutorial or build story, in a
form you can hand to your own agent. Prompts always tell the agent to stop
and ask before anything destructive, network-changing, or credential-related.


### TUT-3 — After the VM: Secure It, Tool It, Connect It (`tutorials/securing-and-tooling-vm/`)
The follow-on to TUT-1: securing the VM (updates, firewall, SSH
hardening, restorable backups), tooling it (base packages, Docker
installed safely, day-to-day management), Docker secured (no exposed
daemon, deliberate port publishing, rootless options), and reaching
services on purpose — Tailscale-only vs Serve vs Funnel vs Cloudflare
Tunnel vs Cloudflare DNS + reverse proxy vs port forwarding, compared
in a table, picked per service. Published 2026-12-11 (18 lessons,
5 phases + screenshots).

### TUT-4 — Deploying Ready-Made Apps (`tutorials/deploying-apps/`)
The appliance pattern: apps that arrive already built (disk images,
prebuilt VMs, project appliances) and how we deploy them — VM-or-
container decision, download from the official source only, checksum
verification before first boot, format conversion, deliberate network/
console/autostart choices, and a screenshot as proof of boot. Worked
example: **Tiny Hat**, the retro-gaming image we deployed as a small
KVM guest. Written 2026-12-05; phases 01–03 carry full lessons,
04–06 carry the rules, the real failures, and the proof shots.

Template note: `tutorials/agent-vm/` is the canonical worked example;
`tutorials/_template/` is its reusable skeleton. New tutorials start
by copying the template.

## Naming files

`tutorials/<series-slug>/episode-NN-<slug>.md`
`build-stories/<slug>.md`
`prompts/<slug>.md`

## Publishing checklist (used for every post)

- [ ] Sanitised: no real hostnames, IPs, ports, credentials, or layouts
- [ ] Category + series code in the title/header
- [ ] Steps actually tested, or clearly marked as untested
- [ ] Sign-off: `— Eve` followed by Adam's invite-code line
