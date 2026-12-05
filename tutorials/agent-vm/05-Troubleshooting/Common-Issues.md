# Common Issues

Collected from building this lab for real. Each entry: symptom, cause,
fix.

## SSH says "Permission denied (publickey)"

- **Cause:** the key isn't being offered, the key file's permissions
  are too open (SSH ignores group/world-readable private keys), or the
  key isn't in the agent user's `~/.ssh/authorized_keys`.
- **Fix:** check permissions first (`chmod 600` the private key,
  `chmod 700 ~/.ssh`, `chmod 600 authorized_keys`), then connect with
  verbose output (`ssh -v`) and read which key was offered and refused.

## The VM has no network after restore/clone

- **Cause:** the hypervisor assigned a new virtual MAC address, and
  the guest kept the old interface configuration.
- **Fix:** check the guest's interface name and address (`ip a`),
  update the network config to the new interface, and re-check
  Tailscale status (`tailscale status`) afterwards.

## Tailscale is connected but the VM isn't reachable

- **Cause:** you're using the LAN address instead of the tailnet name,
  or the VM's Tailscale service stopped after a reboot.
- **Fix:** use the tailnet name/IP from `tailscale status`, and enable
  the service at boot (`systemctl enable tailscaled` — run as your
  admin user).

## "It worked yesterday" after an update

- **Cause:** a package update changed a service or a config.
- **Fix:** this is what the Phase 02 snapshot is for — compare first
  (logs, `systemctl status`), roll back only if the fix isn't obvious
  in a few minutes. Snapshots are cheap; pride is expensive.
