# geekdojo

We build **Rasputin** — an open-source homelab cluster system: a small fleet
of nodes (a Raspberry Pi, or any UEFI amd64 box) plus a dedicated firewall node, managed
from one web UI. Atomic A/B OS updates with automatic rollback, passkey-only
auth, Docker Compose apps behind a catalog. Opinionated where you want
guidance, open where you want control — built to work in the first hour.

**→ [Get Rasputin](https://rasputin.geekdojo.com/download/)** — flashable
images and a four-step quickstart.

| Repo | What it is |
| --- | --- |
| [rasputin-control-plane](https://github.com/geekdojo/rasputin-control-plane) | The brain: Go API + web UI + node agent |
| [rasputin-os](https://github.com/geekdojo/rasputin-os) | Buildroot-based node OS (Pi + amd64 w/UEFI), RAUC A/B updates |
| [rasputin-openwrt-firewall](https://github.com/geekdojo/rasputin-openwrt-firewall) | OpenWrt-based firewall image, GRUB A/B updates, snort3 IDS |
| [rasputin-app-catalog](https://github.com/geekdojo/rasputin-app-catalog) | The app catalog: signed tile bundles, published on their own cadence |
| [rasputin-agents](https://github.com/geekdojo/rasputin-agents) | Agent-facing install & ops tooling: Claude Code plugin marketplace + portable Agent Skills |

Everything above is AGPL-3.0. **Status: alpha** — commodity-hardware proof
phase, running on real hardware today; custom hardware comes later.

Solo-maintained, built in public with AI assistance (each repo carries an
`AI_DISCLOSURE.md`). We're recruiting **design partners** — homelab folks
willing to run Rasputin for a couple of weeks and tell us what's broken:
[raise your hand](https://github.com/geekdojo/rasputin-control-plane/issues/new?title=design%20partner).
