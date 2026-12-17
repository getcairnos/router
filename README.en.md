<div align="center">

[简体中文](./README.md) | [繁體中文 (香港)](./README.zh-HK.md) | **English**

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/cairn-logo-horizontal-light.svg">
  <img alt="CairnOS" src="./assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# Cairn AI Router (CairnOS) — Stop burning money on AI, and stay online when the network wobbles

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[Quick Start](docs/QUICK_START.md) · [Firmware Downloads](https://github.com/getcairnos/router/releases) · [App Registry](https://github.com/getcairnos/apps/blob/main/README.en.md) · [FAQ](docs/FAQ.md) · [Issues](https://github.com/getcairnos/router/issues) · [Open Source Compliance](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

> In one line: every AI request at home or in the office goes through Cairn first. The same question is never billed twice, long chats use prompt caching automatically, spending stops at the limit you set, and a network blip or a crashed plugin won't cost you a second charge or knock you offline.

**The routing system that shows AI the way.** Self-evident routing. A router's job is to pick the right path and keep the network steady — no noise, no drama. That idea is how we build the system, and where the name comes from.

---

## The moments that hurt most

- The network blips, the answer stops halfway, your tool retries, and you pay twice for the same question;
- Every turn of a long chat resends the whole history, and your credits drain fast;
- A script or plugin loops overnight and burns a month of quota before anyone notices;
- The bill arrives and nobody can tell which device, tool or model spent it;
- One plugin takes the whole network down, or one wrong setting locks you out.

An ordinary router just forwards traffic; it never asks whether a request is worth paying for. Cairn sits between you and AI: it stops the wasted spend first, then keeps the line up.

## Three reasons to remember it

### Thrifty · Spend less, waste nothing, with a gate before you spend
- **No wasted spend**: send the same request again while it is still running and it joins the first one, billed once; an identical request within 10 seconds of a finished answer is replayed at no cost; if the client drops, the call keeps running for 20 seconds so a reconnect picks up the result without paying again.
- **Spend less**: for models that support prompt caching, Cairn adds cache breakpoints automatically, so the repeated part of a long chat is billed at about a tenth of the input price under the provider's rules; a session stays on one model so the cache isn't thrown away; you can also cap reasoning tokens per scenario.
- **A gate before you spend**: set daily and monthly limits globally or per device, scenario, account or provider; each request is estimated before it goes out and blocked if it would go over; spend spikes over 5 minutes or an hour and retry storms raise an alert or, if you choose, trip a breaker; requests never slip onto a pricier model or from a free account to a paid reseller; and an account that is out of credit isn't retried in vain.
- **See where it goes**: every call is booked to a device, sub-key and model, and a five-signal spend radar points to the leaks: spend spikes, duplicate requests, reasoning-ratio drift, large prompts missing the cache, and caches that are written but never read.

*Evidence: native OpenAI and Anthropic dual-protocol local endpoints, unified cloud and local models (Ollama, vLLM and more), one-click setup for Claude Code and Cursor plus any OpenAI-compatible client, with 6-digit sub-key pairing; single-flight dedupe, 10-second zero-cost replay, 20-second reconnect grace; automatic Prompt cache breakpoints and sticky session routing; daily and monthly hard budgets, spend breakers and a price guard; peak/off-peak and Batch accounting.*

### Steady · Network blips, plugin crashes, bad settings: none of them stop you
- **AI streams don't drop**: long answers send a heartbeat every 15 seconds so clients don't time out and retry; dual-WAN failover switches to the backup line after 3 failed checks; BBR, fq_codel and CAKE cut latency out of the box.
- **The system survives tinkering**: every plugin runs in its own sandbox and is cut off automatically if it keeps crashing; configuration snapshots and undo let you roll back any change; network changes come with a 60-second confirmation window and roll back if unconfirmed; an upgrade that fails its self-check rolls back; repeated failed boots drop into safe mode.

*Evidence: a lean core with per-plugin sandboxes on OpenWrt, automatic circuit-breaking for crashing plugins, an independent rollback watchdog, signed upgrades with post-install self-check, automatic safe mode after repeated failed boots, dual-WAN active/standby failover; hardware-aware menus (wired-only models automatically hide Wi-Fi sections).*

### Smart · Plain language is enough
Open standard interfaces and MCP, with a web UI built for AI structured recognition. You don't need to know network parameters — say what you need and AI investigates and configures. Every step is a transparent white box you can open and verify, and undo a change when you want.

*Evidence: every AI write returns a structured change receipt, with spotlight jump-to-verify on the exact setting and snapshot restore — fully inspectable and reversible.*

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

- Developers on Claude Code, Cursor and similar tools who keep running out of credits;
- Teams and families sharing AI accounts who want to see who spent what and set a cap for each;
- Homes and offices tired of plugin conflicts and random outages;
- Anyone who wants AI to run the configuration but still see and undo every step.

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
