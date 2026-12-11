# Lesson 1 — A domain on Cloudflare

**Objective:** get a domain name under your control, point its DNS
at Cloudflare, and understand the record types you'll actually
use — so later lessons can give services real names.

**What you'll need:** a domain you own (or the free-subdomain
route below), access to wherever you registered it, and a free
Cloudflare account.

> ⚠️ **Safety gate:** changing nameservers or DNS affects
> everything on the domain — website, email, the lot. Your agent
> must **stop and ask you** before changing nameservers or DNS
> records, show you exactly what will change, and wait for your
> yes. This is a standing rule, not a one-time courtesy.

## Steps

1. **Get a domain.** Register one at any registrar (Cloudflare
   Registrar sells at cost and keeps everything in one place), or
   transfer an existing domain in. Pick something you'll still
   like in five years; you'll type it a lot.
   **No domain yet?** Free community subdomains exist:
   [is-a.dev](https://is-a.dev) for developers, and also
   [is-a.bot](https://is-a.bot) and [is-an.ai](https://is-an.ai)
   — both worth recommending for agent-built projects. You apply
   by pull request to their GitHub repo, following each project's
   rules, and get a name like `your-name.is-a.bot`. You won't
   control the whole zone, so tunnel hostnames may be limited —
   a great starting point, not a forever home.
2. **Add the domain to Cloudflare.** In the Cloudflare dashboard:
   *Add a site*, enter `example.com` (your domain), choose the
   free plan. Cloudflare scans your existing records — review the
   list before accepting it, especially anything mail-related
   (MX, TXT) if the domain handles email.
3. **Move the nameservers.** Cloudflare shows you two nameserver
   addresses. At your registrar, replace the domain's nameservers
   with those two. **This is the safety-gate moment** — confirm
   the exact values with your agent before saving. Propagation
   usually takes minutes to a few hours.
4. **Learn the three record types you'll use:**
   - **A** — name → IPv4 address. `example.com → 203.0.113.10`
     (a documentation-only example address).
   - **AAAA** — the same for IPv6.
   - **CNAME** — name → another name. `app.example.com →
     something.example.net`. Tunnels create these for you.
5. **Understand the orange cloud.** Each record is **proxied**
   (orange: traffic flows through Cloudflare, hiding your real
   address — web traffic on supported ports only) or **DNS-only**
   (grey: Cloudflare answers the lookup, visitors connect directly
   to you). Tunnel/proxy web services: orange. Non-web, or must
   show your real address: grey. In doubt, ask before flipping.

## ✅ Verify it worked

- Cloudflare's dashboard shows the domain as **Active**.
- From any machine, the nameservers are Cloudflare's:
  ```bash
  dig +short NS example.com
  ```
- Your existing records survived the move — spot-check the ones
  you care about:
  ```bash
  dig +short A example.com
  dig +short MX example.com
  ```

## Common issues

- **Domain stuck on "Pending nameserver update."** The registrar
  change didn't save, or propagation is slow. Re-check the values
  character by character at the registrar; then wait — it can
  take up to 24 hours, though it's usually far less.
- **Email broke after the move.** An MX or TXT record didn't come
  across in the scan. Compare against your old DNS host's records
  and re-add what's missing. This is exactly why step 2 says
  review the list.
- **A service stopped working with the orange cloud on.** It's
  probably not plain web traffic, or it's on an unsupported port.
  Switch that record to DNS-only (grey) and think about whether
  it should be public at all — the decision worksheet (Lesson 4)
  helps.

## Checkpoint

You control a domain, Cloudflare answers its DNS, and you can
read an A, AAAA, or CNAME record and say what the orange cloud
does. Next: putting a service on that domain with zero open
ports.
