<div align="center">

🌐 [简体中文](./README.md) | [繁體中文 (香港)](./README.zh-HK.md) | **English**

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/cairn-logo-horizontal-light.svg">
  <img alt="CairnOS" src="./assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# CairnOS — The Smart Routing OS & Gateway Firmware Built for AI

**The routing system that shows AI the way. A waymarker at every fork. Every AI flow takes its own path.**

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[Quick Start](docs/QUICK_START.md) · [Firmware Downloads](https://github.com/getcairnos/router/releases) · [App Registry](https://github.com/getcairnos/apps/blob/main/README.en.md) · [FAQ](docs/FAQ.md) · [Issues](https://github.com/getcairnos/router/issues) · [Open Source Compliance](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

> **The biggest fear of tinkering with a router is bringing down your entire office or home network.** Traditional router systems suffer from fragile cores and conflicting plugins—one bad install can crash the whole network. **CairnOS solves this from the architecture up:**

## Four Core Pillars

### 1. Microkernel Architecture: Rock-Solid Stability—Tinker Without Breaking the Network
Built on the mature OpenWrt ecosystem, the **CairnOS Microkernel** cleanly isolates the core networking base from upper-layer extensions. With a lean, conflict-free core, configuration snapshots, and one-click undo recovery, your router stays rock-solid and online 24/7 no matter how much you customize it.

### 2. Open Interfaces & Native AI Guidance: Let AI Truly Operate Your Router
On top of the microkernel, CairnOS exposes clean standard interfaces and **MCP capabilities** so AI can directly invoke router controls. Even the WebUI is built with **AI guidance and structured recognition**—describe what you want in plain language to safely diagnose and configure your network, with full white-box visibility, step-by-step verification, and one-click rollback.

### 3. One-Click AI Custom Plugins: Need a Feature? Have AI Build It
Love customizing or need a specialized workflow? No need to wait for official updates or gamble on conflicting third-party packages. Built on CairnOS's open plugin specification, **have AI generate your own custom plugin in one click**—running isolated without touching the core OS, hot-updatable without reflashing firmware, and cleanly removable with zero leftovers.

### 4. Multi-Mode AI Access, Compute Sharing, Long-Connection Protection & Full-Link Cost Control

- **Multi-Mode One-Click Access & Desktop Compute Sharing**
  - Native dual OpenAI and Anthropic local AI endpoints unify leading cloud models and LAN self-hosted models (Ollama / LM Studio), with one-click setup for Claude Code, Cursor, Windsurf, and Cherry Studio—no more copying API keys across every machine;
  - **Desktop Compute Sharing**: Pair with the Desktop Companion to turn idle LAN computers running local models or CLI engines into online router compute nodes (with multi-node failover and zero firewall ports opened on your desktop);
  - **LAN & Remote Mesh Sharing + 6-Digit Pairing**: Issue isolated per-device or per-member sub-keys with quota caps and model allowlists, approved effortlessly via 6-digit self-service pairing codes.
- **Long-Connection Protection: Uninterrupted Reasoning, Zero Double-Billing**
  - Eliminates hard streaming cutoffs with 15-second event-boundary-safe SSE heartbeats and staged timeout protection so deep reasoning and long code generation run smoothly to completion;
  - Built-in **single-flight deduplication, disconnect grace resumption, and short-window zero-cost replay** prevent double charges on transient disconnects, client retries, or accidental double-clicks.
- **Full-Link AI Cost Saving & Anti-Overspend Guardrails**
  - **Automatic Prompt Cache Optimization + Sticky Session Routing**: Automatically injects optimal cache breakpoints and anchors session context to maximize upstream cache hits and slash long-conversation token costs;
  - **Multi-Dimensional Real-Time Accounting & Hard Budgets**: Tamper-free byte-level passthrough with multi-provider list-price accounting, peak/off-peak & Batch billing accuracy, in-flight reservation, and hard daily/monthly budget caps per global, device, scene, account, or provider;
  - **Five Spend Anomaly & Cache Radars**: Automatically detects hourly spend spikes, Agent retry loops, abnormal long-thinking ratios, large-context cache misses, and write-only cache waste—alerting or circuit-breaking automatically at your threshold.

## Core Gateway Capabilities

- **100-Point Health Dashboard & Decoupled Core Plugins**: Plug in and get instant clarity. Both the App Store and Cairn AI Assistant ship as decoupled default plugins—enabled at factory with firmware-free hot updates, and freely toggleable on demand. Menus adapt automatically to real hardware (wired-only routers hide Wi-Fi sections).
- **Anti-Drift & Zero-Leak Perimeter**: Supports multi-link node import and transparent standard multi-protocol takeover, delivering **1-to-1 exit IP anchoring with sub-second circuit breaking on unexpected drift** (prefer clean cutoff over silent drift), **5-minute active witness checks with exportable zero-leak witness reports**, **bidirectional `MAC↔IP` anti-drift locks**, new-device admission approval, and multi-subnet isolation.
- **Cloud Routing Intelligence & White-Box Receipts**: Continuously synced optimal routing intelligence; every AI write operation returns a structured change receipt with one-click spotlight verification ("Jump to Setting") and instant undo via snapshot restore.

## The Story Behind `Cairn`

- **Waymarker at the Fork**: A *cairn* is a stack of stones hikers build at mountain forks to guide travelers safely onto the right trail—silent, steady, and dependable.
- **Built Around AI**: **`AI`** sits naturally at the heart of the word **`C·AI·R·N`**—**C**onnected **AI** **R**outing **N**etwork.

## Ecosystem Repositories

| Repository | Role | Description |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router/blob/main/README.en.md) | **OS & Firmware** | This repository: CairnOS AI Router firmware releases, documentation, FAQ, and issue tracker |
| [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.en.md) | **Official App Registry** | Official pure-white plugin registry (`registry.json`), open plugin schema, and on-demand extensions |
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
