<div align="center">

🌐 [简体中文](./README.md) | [繁體中文 (香港)](./README.zh-HK.md) | **English**

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/cairn-logo-horizontal-light.svg">
  <img alt="CairnOS" src="./assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# CairnOS — The Smart Routing OS & Gateway Firmware Built for AI

**The routing network that shows AI the way. A waymarker at every fork. Every AI flow takes its own path.**

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[Quick Start](docs/QUICK_START.md) · [Firmware Downloads](https://github.com/getcairnos/router/releases) · [App Registry](https://github.com/getcairnos/apps/blob/main/README.en.md) · [FAQ](docs/FAQ.md) · [Issues](https://github.com/getcairnos/router/issues) · [Open Source Compliance](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

> **Manage your network in plain language. No networking background required—plug in an Ethernet cable and go; tell the AI what you need.**
>
> **A router is a road; a gateway is an intersection with access control and a ledger.** CairnOS has the form factor of a router and the capabilities of an enterprise AI gateway—it does not merely forward packets; it governs **which device takes which channel, who is allowed where, whether traffic ever leaks, and exactly how much AI spend occurs**.

## The Story Behind `Cairn`

- **Waymarker at the Fork**: A *cairn* is a stack of stones hikers build at mountain forks to guide travelers safely onto the right trail—silent, steady, and dependable.
- **Built Around AI**: **`AI`** sits naturally at the heart of the word **`C·AI·R·N`**—**C**onnected **AI** **R**outing **N**etwork.

## Three-Layer Architecture & Core Capabilities

### Layer 1 · Zero-Friction Out of the Box
- Leave overwhelming enterprise router screens behind—plug in an Ethernet cable and start immediately.
- The "100-Point AI Guardian" home dashboard shows network health at a glance, with built-in disconnect prevention and zero-leak protection.
- No need to learn low-level networking syntax: simply tell the AI Assistant in plain language what you want to diagnose or configure.
- Menus adapt automatically to real hardware capabilities—wired-only routers automatically hide wireless Wi-Fi sections.

### Layer 2 · Cloud Smart Routing Intelligence
- Evolves continuously like live traffic navigation and security signature feeds—detecting link congestion and resolution anomalies in real time.
- Silently syncs optimal routing intelligence from the cloud so your network gets steadier over time without manual tuning.

### Layer 3 · Clean Microkernel Extensions + Enterprise Gateway Control
- **Decoupled Default Core Plugins**: Both the App Store and Cairn AI Assistant ship as decoupled default plugins—enabled out of the box with firmware-free hot updates, and freely toggleable on demand to keep the microkernel core lean. All additional extensions install on demand from [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.en.md) with mandatory SHA-256 verification and zero-leftover uninstall.
- **Anti-Drift & Zero-Leak Perimeter**: Supports multi-link node import and transparent standard multi-protocol takeover (zero client setup), delivering **1-to-1 dedicated channel pinning with sub-second circuit breaking on unexpected drift** (prefer clean cutoff over silent drift), **5-minute active witness checks with exportable zero-leak witness reports**, **bidirectional `MAC↔IP` anti-drift locks**, new-device admission approval, and multi-subnet isolation for reliable cross-region cloud work.
- **Precision AI Spend Accounting & Anti-Burn Radar**: Tamper-free byte-level passthrough, real-time multi-provider list-price accounting, peak/off-peak & Batch billing accuracy, in-flight reservation, and four spend anomaly radars (spike alerts, retry-loop deduplication, long-thinking monitoring, and Cache-miss Top 10).
- **White-Box Management & MCP Operations**: 1:1 visual WebUI mapping for every AI-accessible setting (zero black-box state). Every AI write operation returns a structured change receipt with one-click spotlight verification ("Jump to Setting") and instant undo via snapshot restore.

## Ecosystem Repositories

| Repository | Role | Description |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router/blob/main/README.en.md) | **OS & Firmware** | This repository: CairnOS AI Router firmware releases, documentation, FAQ, and issue tracker |
| [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.en.md) | **Official App Registry** | Official pure-white plugin registry (`registry.json`) and on-demand extensions for CairnOS |
| [`getcairnos/desktop`](https://github.com/getcairnos/desktop) | **Desktop Companion** | Desktop companion tool for LAN router discovery and quick status management |
| [`getcairnos/extension`](https://github.com/getcairnos/extension) | **Browser Extension** | Lightweight browser companion for instant router status overview and admin shortcuts |

## Quick Start

1. **Connect Hardware**: Connect your ISP modem/uplink to the router **WAN** port and connect your computer to any **LAN** port via Ethernet (wireless-capable models also broadcast default Wi-Fi SSIDs `OpenWrt` and `OpenWrt-5G` with default `psk2` password `12345678`).
2. **Open Admin WebUI**: Navigate to the router's default gateway address in your browser to set an admin password and complete initial internet setup.
3. **Start Managing**: Check the "100-Point AI Guardian" dashboard, pin dedicated device channels, or ask the Cairn AI Assistant in plain language.

For detailed instructions and wired-only vs. wireless hardware notes, see **[QUICK_START.md](docs/QUICK_START.md)**.

## Firmware Downloads & Releases

All stable and preview router firmware images, SHA-256 checksums, and release notes are published on GitHub Releases:

- **Releases**: [`https://github.com/getcairnos/router/releases`](https://github.com/getcairnos/router/releases)

## Support & Feedback

1. Check the **[FAQ (docs/FAQ.md)](docs/FAQ.md)** for common network setup, hardware visibility, plugin, and snapshot recovery answers.
2. To report a bug or request hardware support, copy the automatically sanitized diagnostic snippet from the WebUI **Help & Support** page and open a ticket in **[GitHub Issues](https://github.com/getcairnos/router/issues)**.

## Open Source Compliance & Attribution

- CairnOS respects open-source licenses and provides full compliance notices and a GNU GPL/LGPL written offer template in **[docs/OPEN_SOURCE_COMPLIANCE.md](docs/OPEN_SOURCE_COMPLIANCE.md)**.
- Built-in IP geolocation data is powered by DB-IP under CC BY 4.0: **IP Geolocation by DB-IP**.
