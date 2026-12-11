# Prove the Walls

**Objective:** answer "what can the internet actually see?" with
evidence from outside your network — not with what the config files
were *supposed* to do.

**What you'll need:** Phases 01–04 done (firewall default-deny,
key-only SSH, services bound deliberately), your setup notes, a phone
with mobile data, and your agent ready to run commands on `agent-vm`.

## Steps

1. **Ask the question plainly.** Tell your agent: "Prove what the
   internet can see of this VM, and what only my tailnet can see."
   Everything below is how that gets answered.
2. **Scan from outside.** Turn off Wi-Fi on your phone so you're on
   mobile data — genuinely outside your home network. If the VM (or
   your router) has a public IP, point an online port checker at it,
   or run `nmap -Pn <public-ip>` from another machine you control.
   Only scan addresses that are yours. Expect: nothing open, except
   anything you deliberately published in Phase 04. If the VM sits
   behind your router with no port forwards, the scan tests the
   router — that's still the right question, and "all closed" is the
   answer you want.
3. **Audit what's listening on the VM.** Have your agent run:

   ```bash
   sudo ss -tlnp
   sudo ufw status verbose
   ```

   Read the local-address column together. `127.0.0.1` means
   localhost only — good default. Your Tailscale address means
   tailnet only. `0.0.0.0` or `[::]` means every interface, which
   should only appear for things you chose to expose. Every line
   gets a name and a reason; a listener nobody can explain gets
   investigated, not shrugged at.
4. **Test SSH the three ways.** From your own machine:

   ```bash
   ssh agent@agent-vm.<your-tailnet-name>.ts.net          # key: should work
   ssh root@agent-vm.<your-tailnet-name>.ts.net           # root: should be refused
   ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password agent@agent-vm.<your-tailnet-name>.ts.net   # password: should be refused
   ```

   "Permission denied" on the last two is the pass mark.
5. **Check the tailnet itself.** Open the Tailscale admin console
   and read the device list. Every device should be one you
   recognise, named sensibly, with key expiry handled the way you
   decided. Remove anything stale — an old laptop you sold has no
   business keeping a key to the VM.
6. **Write it down.** Date, what was scanned, what was open, what
   was refused, anything surprising. Two minutes in your setup notes
   turns this from a vibe into a baseline you can compare against
   next time.

## ✅ Verify it worked

- External scan shows no open ports beyond what Phase 04 deliberately
  published (ideally none).
- `ss -tlnp` output is fully explained, line by line, in your notes.
- Key SSH over Tailscale works; root and password attempts are refused.
- Tailscale console lists only your devices.
- Results are dated and saved where future-you will find them.

## Common issues

- **The scan shows an open port you didn't expect.** Don't panic;
  identify it. Match the port against the `ss` output and your
  router's port-forward list. Docker-published ports are the usual
  culprit — see [Common Issues](Common-Issues.md).
- **Everything looks closed, even the service you published.** You
  may be scanning the router while the service goes through a tunnel
  (Cloudflare/Tailscale Funnel) — tunnels need no open port, so
  closed is correct. Test the public name in the phone browser
  instead.
- **SSH password test still asks for a password.** The prompt alone
  isn't failure; refusal after entering anything is the pass. If a
  correct password actually logs you in, `PasswordAuthentication`
  isn't off — back to Phase 01.

## Checkpoint

You now have dated proof, from outside, of exactly how reachable
your VM is — and a written baseline. Re-run this after any Phase 04
change; walls are only proven until you move one.
