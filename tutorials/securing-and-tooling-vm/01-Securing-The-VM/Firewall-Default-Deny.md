# Lesson 2 — Firewall: default deny

**Objective:** put a firewall on the VM that blocks all incoming
connections by default, with exactly one exception: SSH, and only
from your tailnet.

**What you'll need:** Lesson 1 done, Tailscale connected on the VM
and on the device you're SSHing from, and access to the VM's console
in your hypervisor — just in case.

> ⚠️ **Safety gate.** Enabling a firewall is the classic way to lock
> yourself out of your own machine. Your agent must **stop and ask
> you** before running the enable step, and before that you keep
> **two ways in**: your current SSH session stays open the whole
> time, and the hypervisor console is open in another window. You
> only close the old session after a *new* one succeeds.

## Steps

1. **Install ufw**, Debian's friendly front-end to the kernel
   firewall:

   ```bash
   sudo apt install ufw
   ```

2. **Set the defaults** — deny incoming, allow outgoing. Outgoing
   stays open so the VM can fetch updates and your agent can reach
   the internet:

   ```bash
   sudo ufw default deny incoming
   sudo ufw default allow outgoing
   ```

3. **Allow SSH from the tailnet only.** Every Tailscale address
   lives in the range `100.64.0.0/10`, so one rule covers all your
   devices and nothing else:

   ```bash
   sudo ufw allow from 100.64.0.0/10 to any port 22 proto tcp comment 'SSH from tailnet'
   ```

   Note what this rule does *not* do: open SSH to your home
   network, or blanket-allow everything arriving on the
   `tailscale0` interface. Later services each get their own
   deliberate rule (Phase 03's whole topic).

4. **Review before enabling.** `sudo ufw show added` prints the
   rules you've staged. Read them. If SSH-from-tailnet isn't there,
   stop — enabling now would cut your only door.

5. **Enable it — after the safety gate.** With your session open and
   the console ready, you approve, and the agent runs:

   ```bash
   sudo ufw enable
   ```

   ufw warns that this may disrupt existing SSH connections. Your
   current session should survive (the firewall lets established
   connections continue), but that's exactly why the console is
   open.

6. **Test a fresh login before closing anything.** From your device,
   open a *new* SSH session to the VM's Tailscale name or address.
   Only when that lands do you close the original session.

## ✅ Verify it worked

- `sudo ufw status verbose` shows `Status: active`, default deny
  (incoming), and the single `22/tcp` rule limited to
  `100.64.0.0/10`.
- A new SSH session over Tailscale connects fine.
- From a device **not** on your tailnet — or using the VM's ordinary
  LAN address instead of its Tailscale one — SSH does not connect:

  ```bash
  ssh -o ConnectTimeout=5 agent@<vm-lan-address>
  ```

  A timeout is the correct, boring result: the packets are being
  silently dropped.

## Common issues

- **You locked yourself out anyway.** Use the hypervisor console,
  log in locally, and run `sudo ufw disable`, then re-check your
  rules. This is why the console was open.
- **SSH works, but a service you added later doesn't.** That's the
  firewall doing its job. Add a specific rule for that port, ideally
  also limited to `100.64.0.0/10`, rather than opening it to the
  world.
- **Tailscale feels slower / connections relay instead of going
  direct.** Direct peer connections use UDP port 41641 inbound;
  default-deny can push Tailscale onto its relays. It still works.
  If you want direct connections, `sudo ufw allow 41641/udp` is a
  reasonable, narrow exception — decide it on purpose.

## Checkpoint

The VM now ignores everyone except your own devices, and even they
only get SSH. Next: make sure that one open door is as strong as it
should be.
