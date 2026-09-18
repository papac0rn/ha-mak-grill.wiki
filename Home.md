# MAK Grill — Home Assistant Integration

Welcome to the **MAK Grill** integration wiki. This integration provides local-push control of MAK Pellet Boss WiFi grills through Home Assistant — no cloud, no polling, no internet dependency.

> **MAK Grills has closed its doors**, but your grill still works. This integration keeps your Pellet Boss WiFi connected — locally, forever.

## How it works

The Pellet Boss WiFi controller POSTs telemetry to `makgrillsmobile.com` every few seconds while running. This integration registers that same HTTP endpoint on your Home Assistant instance. A local DNS rewrite redirects the grill's traffic to HA instead of the (now-defunct) MAK cloud.

```
┌──────────┐   POST /GrillService/Service   ┌──────────────────┐
│ MAK Grill │ ─────────────────────────────► │ Home Assistant    │
│ Pellet    │ ◄───────────────────────────── │ (your LAN)       │
│ Boss WiFi │   setPoint, cookMode, power    │                  │
└──────────┘                                 └──────────────────┘
     DNS rewrite: makgrillsmobile.com → your HA IP
```

## Dashboard — one-click setup

After installing, go to **Settings → Devices → MAK Grill** and press the **Create Dashboard** button. A fully configured dashboard with gauge, controls, probes, history graph, and diagnostics appears in your sidebar. See the [[Dashboard Guide]] for details or manual setup.

## Wiki pages

- **[[Setup Guide]]** — Step-by-step installation and DNS configuration for various routers
- **[[Dashboard Guide]]** — Build a dashboard to monitor and control your grill, with copy-paste YAML
- **[[Network Hardening]]** — Lock down the grill with firewall rules, DHCP reservations, and VLAN isolation
- **[[Troubleshooting]]** — Common issues and how to fix them
- **[[Protocol Reference]]** — Full technical details of the Pellet Boss WiFi HTTP protocol

## Quick links

- [GitHub Repository](https://github.com/papac0rn/ha-mak-grill)
- [HACS Installation](https://github.com/papac0rn/ha-mak-grill#installation)
- [Buy Me a Coffee](https://buymeacoffee.com/papac0rn)

## Credits

- **[bawilson2](https://github.com/bawilson2)** — Original protocol reverse-engineering and [mak-controller](https://github.com/bawilson2/mak-controller) Docker container that proved local control was possible
- Built with [Claude Code](https://claude.com/claude-code)
