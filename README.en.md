<div align="center">

[简体中文](./README.md) | [繁體中文 (香港)](./README.zh-HK.md) | **English**

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/cairn-logo-horizontal-light.svg">
  <img alt="CairnOS" src="./assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# Cairn AI Router (CairnOS) — Let AI run your network, without the crashes or the bill shock

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[Quick Start](docs/QUICK_START.md) · [Firmware Downloads](https://github.com/getcairnos/router/releases) · [App Registry](https://github.com/getcairnos/apps/blob/main/README.en.md) · [FAQ](docs/FAQ.md) · [Issues](https://github.com/getcairnos/router/issues) · [Open Source Compliance](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

> In one line: a router brave enough to let AI take the wheel, stable enough to survive anything you throw at it, and smart enough to keep your AI spend in check. Tell it what you need in plain language. If something goes wrong, take it back.

**The routing system that shows AI the way.** Self-evident routing. A router's job is to pick the right path and keep the network steady — no noise, no drama. That idea is how we build the system, and where the name comes from.

---

## Three moments you know too well

- Install one plugin and the whole house loses internet — the meeting drops, the kids' class freezes;
- You want to change one network setting, but you're afraid one mistake will lock you out of the admin page;
- Your AI tools get more useful every month, until the bill arrives — and you can't tell where the money went.

A traditional router bets on every plugin behaving. One bad actor takes down everything.
Cairn changes the bet: errors can't reach the core, AI does the work for you, and your spending stays in view.

## Three reasons to remember it

### Steady · Tinker all you want, it won't crash
The core network base is fully isolated from everything on top. A bad plugin can't take down the whole network; configuration snapshots and undo let you roll back any change. Network changes come with a 60-second confirmation window and restore themselves if you don't confirm; an upgrade that fails its post-install self-check rolls back to the previous version. Steady, 7×24.

*Evidence: a lean core with per-plugin sandboxes on OpenWrt, automatic circuit-breaking for crashing plugins, an independent rollback watchdog, signed upgrades with post-install self-check, automatic safe mode after repeated failed boots, dual-WAN active/standby failover; hardware-aware menus (wired-only models automatically hide Wi-Fi sections).*

### Smart · Plain language is enough
Open standard interfaces and MCP, with a web UI built for AI structured recognition. You don't need to know network parameters — say what you need and AI investigates and configures. Every step is a transparent white box you can open and verify, and undo a change when you want.

*Evidence: every AI write returns a structured change receipt, with spotlight jump-to-verify on the exact setting and snapshot restore — fully inspectable and reversible.*

### Thrifty · Use AI without wincing at the bill
Local models running on computers in your home or office (such as Ollama or vLLM) plug in alongside cloud models. Cache hits get optimized automatically so long conversations cost less. Real-time multi-dimensional accounting meets hard budget caps, with alerts or breakers on abnormal spend. Long reasoning doesn't get cut off, and a retry doesn't cost you twice.

*Evidence: native OpenAI and Anthropic dual-protocol local endpoints, unified cloud and self-hosted models (Ollama, vLLM and more), one-click setup for Claude Code and Cursor plus any OpenAI-compatible client, with 6-digit sub-key pairing; 15-second SSE event-boundary heartbeat, single-flight dedupe, graceful reconnect with short-window zero-cost replay; automatic Prompt cache optimization and sticky session routing; peak/off-peak and Batch accounting, five-signal spend radar.*

## More than saving — build the feature you want

No waiting on the next release, no gamble on mystery plugins. On the open plugin spec, **let AI build the feature you need**: it runs isolated from the core, hot-updates without a firmware flash, and uninstalls cleanly. The App Market and Cairn AI Assistant ship as decoupled default plugins, on by default and easy to switch off.

## 12 details that let you relax

1. **Boot protection**: after 3 failed boots in a row it enters safe mode and pauses third-party plugins, so you can still reach the admin page.
2. **A grace period for network changes**: every network change has a 60-second confirmation window and reverts on its own if you don't confirm, so a remote mistake won't lock you out.
3. **Upgrades you can't break**: packages are signature-checked, the new version self-checks for 60 seconds, and an unhealthy one rolls back automatically.
4. **Ask even when offline**: with the internet down, ask in plain language why dial-up failed, whether a port is linked, and whether temperature and storage look fine.
5. **Flash headroom**: 15% of flash stays free before any write, so it never bricks from a full disk.
6. **Get help without leaking**: copy a redacted diagnostic summary in one click; passwords, keys, public-IP suffixes and MAC addresses are stripped.
7. **Three account roles**: admin, operator and read-only, with sign-in rate limiting, so family or colleagues get only what they need.
8. **Lower latency out of the box**: BBR, fq_codel and CAKE turn on when the kernel supports them, and defaults stay otherwise.
9. **Back to stock any time**: official links to the original firmware and an unbricking guide, so you're never locked in.
10. **AI changes need your OK**: MCP is read-only by default; AI can change settings only after you turn that on.
11. **Plugins mind their own business**: each plugin runs under its own identity with memory and CPU limits, and one that keeps crashing is cut off without taking down the router.
12. **Three languages**: Simplified Chinese, Traditional Chinese (Hong Kong) and English interfaces.

## Where the name comes from

- **Cairn / CairnOS** is the stack of stones hikers leave at a fork in the trail to mark the way — the waymarker standing on the path. `C·AI·R·N` expands to **Connected AI Routing Network**, with AI sitting naturally in the middle of the word.
- Its Chinese counterpart comes from the *Records of the Grand Historian*: "Peach and plum trees don't speak, yet a path forms beneath them." A path is what a router chooses — get the route right, hold the line steady, and people find their way.

## Who it's for

- Homes and offices tired of plugin conflicts and surprise outages;
- People who want AI to really manage configuration, with every step visible and reversible;
- Developers and small teams running many AI tools who care about token cost and budgets.

## Start in three steps

1. Plug the modem or ISP line into WAN, your computer into LAN (Wi-Fi models also expose default SSIDs `OpenWrt` / `OpenWrt-5G`, password `12345678`).
2. Open the management address in a browser, set the admin password and connectivity.
3. Check the 100-point AI health dashboard, or just tell the Cairn AI Assistant what you need.

Full steps: **[Quick Start (docs/QUICK_START.md)](docs/QUICK_START.md)**. Stuck: **[FAQ (docs/FAQ.md)](docs/FAQ.md)**.

## Downloads, Feedback & Ecosystem

- **First supported devices**: LinkEase EasePi R1 (ARM64, wired-only), Cudy TR3600 (wireless)
- **Firmware Releases**: [`https://github.com/getcairnos/router/releases`](https://github.com/getcairnos/router/releases)
- **Official App Registry**: [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.en.md) (`registry.json`: [`registry.json`](https://github.com/getcairnos/apps/blob/main/registry.json))
- **Companions**: Desktop Companion and Browser Extension (planned)
- **Telegram announcements**: [@getcairnos](https://t.me/getcairnos) for releases, changelogs and new-device news
- **Telegram community**: [@getcairnos_chat](https://t.me/getcairnos_chat) for Q&A and tips from other users
- **Telegram assistant**: [@cairnos_bot](https://t.me/cairnos_bot) for demos, supported devices and trial requests
- **Feedback**: Copy the sanitized diagnostic snippet from the WebUI **Help & Support** page and submit via **[GitHub Issues](https://github.com/getcairnos/router/issues)**.

## Open Source Compliance & Attribution

- CairnOS respects open-source licenses and provides full compliance notices and a GNU GPL/LGPL written offer template in **[docs/OPEN_SOURCE_COMPLIANCE.md](docs/OPEN_SOURCE_COMPLIANCE.md)**.
- Built-in IP geolocation data is powered by DB-IP under CC BY 4.0: **IP Geolocation by DB-IP**.
