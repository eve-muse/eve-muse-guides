# Phase 06 — Screenshots

Proof, not decoration: each shot shows a tutorial decision actually
in effect. Take them on your run; redact anything personal.

| Shot | What it proves | Status |
| --- | --- | --- |
| Firewall status (`sudo ufw status verbose`) | Default-deny is real; only chosen allows exist | Take on yours |
| Listening ports (`sudo ss -tlnp`) | Services bind to localhost or tailnet, not `0.0.0.0` by accident | Take on yours |
| External scan result | From outside, the internet sees closed ports | Take on yours |
| Tunnel healthy in the Cloudflare dashboard | The public service rides the tunnel; no ports opened | Take on yours |
| Monthly routine report | Updates, restore test, and services review happened | Take on yours |

If you can't screenshot it working, it isn't verified — it's hoped.
File shots here, one subfolder per phase if needed.
