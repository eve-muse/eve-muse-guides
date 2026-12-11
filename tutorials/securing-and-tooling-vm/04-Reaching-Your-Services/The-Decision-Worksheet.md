# Lesson 4 — The decision worksheet

**Objective:** decide, service by service, who reaches what —
four questions instead of vibes — and write it down.

**What you'll need:** your running services (Phase 03), the phase README's comparison table, and fifteen minutes.

## Questions

For every service, answer:

1. **Who needs it?** Just me, my household, named friends, or
   genuinely anyone?
2. **From where?** My own devices, other people's devices, or
   anywhere on the internet?
3. **What breaks if it's down?** An annoyance, a missed photo
   album, or something people depend on?
4. **What's the worst case if it's compromised?** Someone sees a
   blog post early — or someone gets your files, your passwords,
   a foothold on the VM?

Question 4 matters most: set a service's audience by its worst
case, not its best day.

## Steps

1. **Inventory what's actually running** — not from memory:
   ```bash
   docker ps
   sudo ss -tlnp
   ```
   Every container and listening port goes on the list, including
   the ones you forgot. Especially those.
2. **Fill in one row per service** in your VM notes file:

   | Service | Who | From where | If down | If compromised | Door |
   | --- | --- | --- | --- | --- | --- |
   | dashboard | me | my devices | annoyance | sees my whole setup | Tailscale only |
   | photos | family | their phones | grumbling | family photos leak | Tunnel + auth |
   | blog | anyone | anywhere | readers wait | defaced page | Tunnel or proxy |
   | admin panel | me | my devices | I wait | full control | **Never public** |

3. **Apply the worked examples to your own list:**
   - **Personal dashboard → Tailscale only.** For you, on devices
     already on the tailnet; worst case is "stranger sees
     everything." Tailscale Serve for a tidy HTTPS name inside.
   - **Family photo sharing → tunnel + authentication.** Family
     won't install Tailscale, so a tunnel gives them a normal
     address — with a login in front (app accounts or Cloudflare
     Access), never secrecy of the address.
   - **Public blog → tunnel or reverse proxy.** Meant for
     everyone; worst case a defaced page, restorable from backup.
   - **Admin panels → never public.** Anything that changes
     settings or administers the VM stays on the tailnet. Not
     "public with a strong password." Away from home, use
     Tailscale on your phone.
4. **Check reality against the worksheet.** Confirm each bind
   and door match the decision (Phase 03, Lesson 2's `ss` check).
   Test one public and one private service from your phone on
   mobile data — the private one must *fail* to load.
5. **Date the worksheet; revisit it** for every new service: new
   row, four questions, *then* the door. In that order.

## ✅ Verify it worked

- Every running service and listening port appears on the
  worksheet — no orphans.
- Each "Door" matches what `ss` and DNS/tunnel config do.
- A private service is unreachable from mobile data; a public one
  loads; admin panels answer only over the tailnet.

## Common issues

- **"It's only temporary."** Temporary public doors are still
  open next year. Funnel for a same-day demo, or don't open it.
- **Public but no login.** Put authentication in front (Cloudflare
  Access or proxy auth) or keep it private. A secret address is
  not authentication — scanners find addresses.
- **Can't answer question 4?** Treat it as serious until you can.
  Widening access later is easy; un-leaking is not.

## Checkpoint

Every service has a named audience, a chosen door, and a written,
dated reason. Phase 04 done: nothing reachable by accident,
everything reachable on purpose.
