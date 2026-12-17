<div align="center">

[简体中文](./README.md) | [繁體中文 (香港)](./README.zh-HK.md) | **English**

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/cairn-logo-horizontal-light.svg">
  <img alt="CairnOS" src="./assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# Cairn AI Router — Spend less on AI, keep your network steady

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[Quick Start](docs/QUICK_START.md) · [Firmware Downloads](https://github.com/getcairnos/router/releases) · [App Registry](https://github.com/getcairnos/apps/blob/main/README.en.md) · [FAQ](docs/FAQ.md) · [Issues](https://github.com/getcairnos/router/issues) · [Open Source Compliance](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

> In one line: for AI requests at home or in the office routed through Cairn, the same question is never billed twice, long chats use prompt caching automatically, and spending alerts you or stops at the limit you set — even if the network hiccups or a plugin misbehaves, you won't pay twice or lose your connection.

**The routing system that guides AI.** Self-evident routing. A router's job is to pick the right path and keep the network steady — no noise, no drama. That idea is how we build the system, and where the name comes from.

---

## The moments that hurt most

- The network hiccups, the answer stops halfway, your tool retries automatically, and you pay twice for the same question;
- Every turn of a long chat resends tens of thousands of words, and your quota drains before your eyes;
- A script or plugin gets stuck in a loop and uses up a month's quota overnight before anyone notices;
- The bill arrives and nobody can tell which device, tool or model spent it;
- One plugin takes down the whole home network, or one wrong setting locks you out.

An ordinary router just forwards packets; it never asks whether a request is worth paying for. Cairn sits between you and AI: it cuts out wasted spend first, and helps keep your connection up.

## Three reasons to remember it

### Thrifty · Spend less, never pay twice, cap before you spend

- **Never pay twice**: for AI requests routed through Cairn, if you send the same request again while it is still running, Cairn merges it into the first one and bills once; an identical question within 10 seconds of a finished answer simply hands back that answer at no extra cost; if your device drops mid-response, Cairn waits 20 seconds in the background so a reconnect picks up the result without paying again.
- **Spend less**: for models that support prompt caching, Cairn adds cache markers automatically, so the repeated part of a long chat is billed at roughly a tenth of the input price under the provider's rules; each conversation stays pinned to one model so the cache isn't wasted; you can also set a length cap on long answers per scenario.
- **Cap before you spend**: set daily and monthly limits globally or per device, scenario, member or provider; each request is estimated before it goes out, and when it is projected to go over you can get an alert or set it to block right away; sudden spend spikes over 5 minutes or an hour and repeated retries raise an alert or can be set to pause automatically; requests never quietly switch to a pricier model, and an empty balance won't keep retrying in vain.
- **See clearly where it goes**: every call is logged under its device, dedicated credential and model; a five-signal spend radar flags where money leaks: spend spikes, duplicate requests, unusual reasoning share, large prompts missing the cache, and caches written but never read.

*Evidence: native OpenAI and Anthropic dual-protocol local endpoints, unified cloud and local models (Ollama, vLLM and more), copy-ready setup for Claude Code and Cursor plus any OpenAI-compatible client, with 6-digit sub-key pairing; single-flight dedupe, 10-second zero-cost replay, 20-second reconnect grace; automatic Prompt cache breakpoints and sticky session routing; daily and monthly budget alerts and hard caps, spend breakers and a price guard; peak/off-peak and Batch accounting.*

### Steady · Network hiccups, crashed plugins, bad settings — stay online

- **Stay connected to AI**: long answers send a keep-alive signal every 15 seconds so apps don't think the call timed out and retry; two broadband lines back each other up, switching automatically to the backup after 3 missed checks on the primary; traffic adapts automatically under congestion for smoother video calls and gaming.
- **Tinker without breaking the router**: every plugin runs isolated on its own and is automatically disabled if it misbehaves, without taking down the network; settings have snapshots so you can roll back any bad change; network changes include a 60-second confirmation window and revert automatically if unconfirmed; an upgrade that fails its self-check returns to the previous version; repeated failed startups drop into safe mode automatically.

*Evidence: a lean core with plugin isolation on OpenWrt, automatic circuit-breaking for crashing plugins, an independent rollback watchdog, signed upgrades with post-install self-check, automatic safe mode after repeated failed boots, dual-WAN active/standby failover, and BBR / fq_codel / CAKE congestion control; hardware-aware menus (wired-only models automatically hide Wi-Fi sections).*

### Smart · Plain language is enough

Open standard interfaces and MCP, with an admin UI structured for AI recognition. You don't need to know network parameters — describe what you need in plain language, and AI investigates and configures it. Every step is visible and verifiable with a click, and reversible whenever you want.

*Evidence: every AI write returns a structured change receipt, with spotlight jump-to-verify on the exact setting and snapshot restore — fully inspectable and reversible.*

## Put AI to work across your team

### Share team quotas from one pool

When a team shares AI, some people run dry while others leave quota unused. Cairn splits quotas cleanly by member and device, so it's always clear who spent what and which models they can use.

- Self-service 6-digit pairing hands each new member a dedicated credential (sub-key) — no sharing account passwords;
- Each dedicated credential has its own spending cap and model allowlist;
- Idle computers on your LAN can join as online compute nodes without opening firewall ports.

*Evidence: dedicated sub-keys with 6-digit approval, per-key spending caps and model allowlists, desktop compute sharing, peak/off-peak and Batch accounting.*

### Use AI on the road just like in the office

HQ, branch offices, home, or on the road — enterprise site-to-site networking lets everyone reach the company network and AI services the same way. Traffic travels over the organization's own compliant links (licensed carrier leased lines or self-hosted encrypted gateways) over standard protocols, with no extra setup on client devices.

- Connect the same way in the office LAN, from home, or while traveling;
- Multi-subnet isolation and new-device admission approval keep guests and work devices in separate lanes.

*Evidence: standard multi-protocol access, WireGuard / IPsec integration, multi-subnet isolation, and new-device admission approval.*

## More than saving — build the feature you want

No waiting on the next official release, no gambling on unknown plugins. On the open plugin spec, **let AI build the feature you need**: it runs isolated from the main system, updates without reflashing the system, and uninstalls cleanly without leftovers. The App Market and Cairn AI Assistant come built in as small add-ons that you can also disable anytime to keep the core clean.

## 12 details that let you relax

1. **Boot protection**: after 3 failed boots in a row it enters safe mode and pauses third-party plugins, so you can still reach the admin page.
2. **A grace period for network changes**: every network change has a 60-second confirmation window and reverts on its own if you don't confirm, so a remote mistake won't lock you out.
3. **Upgrades you can't break**: packages are signature-checked, the new version self-checks for 60 seconds, and an unhealthy one rolls back automatically.
4. **Ask even when offline**: with the internet down, ask in plain language why dial-up failed, whether a port is linked, and whether temperature and storage look fine.
5. **Flash headroom**: 15% of flash stays free before any write, so it never bricks from a full disk.
6. **Get help without leaking**: copy a redacted diagnostic summary directly; passwords, keys, public-IP suffixes and MAC addresses are stripped.
7. **Three account roles**: admin, operator and read-only, with sign-in rate limiting, so family or colleagues get only what they need.
8. **Lower latency out of the box**: low-latency optimizations (BBR / fq_codel / CAKE) turn on when the kernel supports them, and defaults stay otherwise.
9. **Back to stock any time**: official links to the original firmware and an unbricking guide, so you're never locked in.
10. **AI changes need your OK**: MCP is read-only by default; AI can change settings only after you turn that on.
11. **Plugins mind their own business**: each plugin runs under its own identity with memory and CPU limits, and one that keeps crashing is disabled automatically without taking down the router.
12. **Three languages**: Simplified Chinese, Traditional Chinese (Hong Kong) and English interfaces.

## Where the name comes from

- **成蹊**: our Chinese brand name, from the *Records of the Grand Historian*: "Peach and plum trees don't speak, yet a path forms beneath them." A path is what a router chooses — get the route right, hold the line steady, and people find their way.
- **Cairn**: the stack of stones hikers leave at a fork in the trail to mark the way — the waymarker standing on the path, and our English brand name. AI sits naturally in the middle of the word (`C·AI·R·N` = Connected AI Routing Network).
- **CairnOS**: the technical codename for the system, firmware and open-source repositories (such as the `getcairnos` GitHub organization), not a separate product name.

## Who it's for

- Developers using Claude Code, Cursor and similar tools with their own API keys who keep running out of quota;
- Teams and families sharing AI accounts who want to see who spent what and set a cap for each;
- Homes and offices tired of plugin conflicts and random outages;
- Anyone who wants AI to handle configuration while still seeing and undoing every step.

## Start in three steps

1. Plug your modem or broadband cable into WAN and your computer into LAN (wireless models can also connect to the default Wi-Fi).
2. Open the management address in a browser, set the admin password and connect to the internet.
3. Check the 100-point AI Smart Guard dashboard on the home page, or simply tell the Cairn AI Assistant what you need.

Full steps: **[Quick Start (docs/QUICK_START.md)](docs/QUICK_START.md)**. Flashing from stock router firmware: **[Cudy TR3600 v1.0 Flashing Guide](docs/guides/cudy-tr3600-flash/README.md)**. Stuck: **[FAQ (docs/FAQ.md)](docs/FAQ.md)**.

## Downloads, Feedback & Ecosystem

- **First supported devices**: LinkEase EasePi R1 (ARM64, wired-only), Cudy TR3600 (wireless)
- **Firmware Releases**: [`https://github.com/getcairnos/router/releases`](https://github.com/getcairnos/router/releases)
- **Official App Registry**: [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.en.md) (`registry.json`: [`registry.json`](https://github.com/getcairnos/apps/blob/main/registry.json))
- **Companions**: Desktop Companion and Browser Extension (coming soon)
- **Telegram announcements**: [@getcairnos](https://t.me/getcairnos) for releases, changelogs and new-device news
- **Telegram community**: [@getcairnos_chat](https://t.me/getcairnos_chat) for Q&A and tips from other users
- **Telegram assistant**: [@cairnos_bot](https://t.me/cairnos_bot) for demos, supported devices and trial requests
- **Feedback**: Copy the sanitized diagnostic snippet from the WebUI **Help & Support** page and submit via **[GitHub Issues](https://github.com/getcairnos/router/issues)**.

## Open Source Compliance & Attribution

- CairnOS respects open-source licenses and provides full compliance notices and a GNU GPL/LGPL written offer template in **[docs/OPEN_SOURCE_COMPLIANCE.md](docs/OPEN_SOURCE_COMPLIANCE.md)**.
- Built-in IP geolocation data is powered by DB-IP under CC BY 4.0: **IP Geolocation by DB-IP**.
