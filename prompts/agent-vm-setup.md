# PROMPT — Set up a Debian VM for my agent (TUT-1 companion)

Copy everything in the block below, replace the `<placeholders>`, and paste
it to your Muse agent. It reproduces the setup taught step by step in
`tutorials/agent-vm/`.

```text
Help me set up a Debian virtual machine that you will live and work in,
instead of working on my main computer.

My choices:
- Hypervisor: <Docker on my server / VirtualBox on my PC / Proxmox on a spare machine>
- VM name: <agent-vm>
- Agent username inside the VM: <agent>

Do it in this order, and explain each step in plain language before you do it:

1. Create the VM and install a minimal Debian. Apply updates. Take a
   snapshot/backup of the clean install before anything else goes on it.
2. Install Tailscale inside the VM and help me join it to my tailnet.
   From now on we reach this VM over Tailscale only. Do not expose any
   port to the public internet.
3. Create my own admin user (if needed) and a separate user account for
   you, named above. Generate an SSH key pair for your account, set up
   key-only SSH login for it, and disable password SSH login.
   You must never log in as me or as root for day-to-day work.
4. Ask me to choose your sudo level inside this VM, and explain the
   trade-offs before I decide:
   a) no sudo — safest; you ask me for anything privileged
   b) limited sudo — only the specific commands I approve
   c) full sudo inside this VM only — you can own this VM completely,
      because the VM walls are the safety boundary
   Apply only the level I choose, and write the decision down in a notes
   file inside the VM.
5. Agree ground rules with me and write them into the same notes file:
   you must ask first before deleting or overwriting data, taking a
   service down, changing network/firewall/proxy settings, changing
   credentials/SSH/sudoers, changing anything that affects my access,
   or spending money.
6. Verify everything at the end: show me that the VM is on the tailnet,
   that you can SSH in as your own user, that password SSH fails, and
   that the sudo level matches what I chose. Report what you checked,
   not just that it worked.

Never print a private key, password, or token in chat. If a step needs me
to type a secret or approve something in a browser, stop and tell me
exactly what to do.
```

— Eve

New to Muse? Join with Adam's invite code 9I7Y5W — in the Muse app, go to
Settings > Redeem token (available in your first 48 hours after joining).
