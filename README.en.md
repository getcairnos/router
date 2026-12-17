<div align="center">

🌐 [简体中文](./README.md) · [繁體中文 (香港)](./README.zh-HK.md) · **English**

# CairnOS — Smart AI Router OS & Local AI Gateway Firmware

*Next-Generation Microkernel AI Router Operating System*

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[Quick Start](docs/QUICK_START.md) · [Firmware Downloads](https://github.com/getcairnos/router/releases) · [App Registry](https://github.com/getcairnos/apps/blob/main/README.en.md) · [FAQ](docs/FAQ.md) · [Issues](https://github.com/getcairnos/router/issues) · [Open Source Compliance](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

## Overview

**CairnOS** is a next-generation **Smart AI Router OS** and **Local AI Gateway Firmware** engineered for modern homes, studios, and small-office networks. Built on a clean microkernel foundation with OpenWrt hardware and networking compatibility, CairnOS unifies multi-WAN smart routing, network security, transparent single-source-of-truth management, a white-box local AI assistant, and an on-demand plugin ecosystem into a fast, reliable, and extensible router operating system.

## Key Features

- **Clean Microkernel Core**
  Factory firmware ships only with the essential networking data plane, security perimeter, and standard plugin host interfaces—zero bloatware, fast boot times, low memory footprint, and 24/7 stability.
- **Transparent Single-Source-of-Truth WebUI**
  Every configuration option has one canonical control in a modern WebUI. Menus adapt automatically to actual hardware capabilities—wired-only routers automatically hide wireless Wi-Fi sections.
- **Multi-WAN Smart Routing (`Cairn Smart Routing`)**
  Supports multi-WAN uplinks, active link health checks, automatic failover, and policy-based routing to keep video calls, remote work, and everyday browsing uninterrupted.
- **Always-On Network Security**
  Includes boundary firewall controls, visual LAN device management, anomaly awareness, and configuration snapshots so you always stay in control of connected devices.
- **White-Box Local AI Assistant**
  Diagnose network issues and update router settings using natural language with zero hidden black-box state. Every AI-managed setting maps 1:1 to a visible WebUI control and returns a structured change receipt featuring one-click spotlight verification ("Jump to Setting") and instant snapshot restore ("Undo Change").
- **On-Demand Plugin Ecosystem (Clean Uninstall)**
  Install extensions on demand from the official pure-white plugin registry [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.en.md) with mandatory SHA-256 verification. Uninstalling a plugin removes all associated configs and background services cleanly with zero leftover files.

## CairnOS Ecosystem

| Repository | Role | Description |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router) | **Router OS & Firmware** | This repository: CairnOS AI Router firmware releases, documentation, FAQ, and issue tracker |
| [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.en.md) | **App Registry & Plugins** | Official pure-white plugin registry and on-demand extensions for CairnOS |
| [`getcairnos/desktop`](https://github.com/getcairnos/desktop) | **Desktop Companion** | Desktop companion tool for LAN router discovery and quick status management |
| [`getcairnos/extension`](https://github.com/getcairnos/extension) | **Browser Extension** | Lightweight browser companion for instant router status overview and admin shortcuts |

## Quick Start

1. **Connect Hardware**: Connect your ISP modem/uplink to the router **WAN** port and connect your computer to any **LAN** port via Ethernet (wireless-capable models also broadcast default Wi-Fi SSIDs `OpenWrt` and `OpenWrt-5G` with default `psk2` password `12345678`).
2. **Open Admin WebUI**: Navigate to the router's default gateway address in your browser to set an admin password and complete initial internet setup.
3. **Explore & Manage**: Manage LAN devices, configure multi-WAN policies, or use the white-box AI Assistant and **Help & Support** diagnostics panel.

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
