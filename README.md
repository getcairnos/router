<div align="center">

🌐 **简体中文** · [繁體中文 (香港)](./README.zh-HK.md) · [English](./README.en.md)

# CairnOS（成蹊）— AI 路由器系统与智能网络网关固件

*Smart AI Router OS & Local AI Gateway Firmware*

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[快速上手](docs/QUICK_START.md) · [固件下载](https://github.com/getcairnos/router/releases) · [应用市场](https://github.com/getcairnos/apps) · [常见问题](docs/FAQ.md) · [问题反馈](https://github.com/getcairnos/router/issues) · [开源合规](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

## 产品定位

**CairnOS（成蹊）** 是面向现代家庭、工作室与小微办公场景打造的新一代 **AI 路由器系统** 与 **本地 AI 网关固件**。系统立足微内核极简架构，兼容 OpenWrt 硬件与网络生态，将多线路智能调度、企业级安全防线、透明可视化管理、白盒托管的本地 AI 大管家以及按需拉取的微内核应用市场融为一体，让每一台路由器都能成为稳定、透明、可扩展的智能网络中枢。

## 核心特性

- **微内核极简稳定（Clean Core）**
  出厂固件仅常驻最核心的网络数据面、安全防线与标准插件宿主接口，不预装冗余组件；启动迅速、内存占用低，兼顾家用与长期 7×24 小时稳定运行。
- **透明可视化管理（Single Source of Truth）**
  清爽直观的现代化 WebUI 后台，每项配置拥有唯一真源控件，并依据路由器真实硬件能力自动适配界面（纯有线设备自动隐藏无线 Wi-Fi 相关菜单）。
- **多线路智能调度（Cairn Smart Routing）**
  支持多 WAN 接入、线路健康巡检、故障自动切换与策略分流，保障远程会议、团队协作与日常上网持续流畅。
- **全天候安全防线**
  内置边界防火墙、局域网设备可视化管控、异常连接识别与配置快照机制，随时掌控接入终端与网络边界状态。
- **本地 AI 大管家 · 白盒透明托管**
  支持通过自然语言完成网络诊断与路由配置调整。所有 AI 可改配置均与后台界面 1:1 映射，零黑盒隐藏状态；每次写操作均生成结构化变更回执，支持一键「前往查看该配置」聚光灯定位核验，以及「撤回修改 / 快照恢复」。
- **微内核应用市场与按需插件生态（卸载即净）**
  通过官方纯白应用市场 [`getcairnos/apps`](https://github.com/getcairnos/apps) 按需安装扩展插件，强制 SHA-256 校验；卸载后自动清理关联配置与后台服务，零残留。

## 成蹊生态仓库

| 仓库 | 名称 | 说明 |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router) | **固件与系统主仓** | 本仓库：CairnOS（成蹊）AI 路由器固件发布、使用文档、FAQ 与 Issue 反馈中心 |
| [`getcairnos/apps`](https://github.com/getcairnos/apps) | **应用市场与插件生态** | 面向成蹊系统的官方纯白应用市场索引与按需扩展插件生态 |
| [`getcairnos/desktop`](https://github.com/getcairnos/desktop) | **电脑助手** | 桌面端协同工具，支持局域网设备快速发现与路由状态联动 |
| [`getcairnos/extension`](https://github.com/getcairnos/extension) | **浏览器插件** | 浏览器轻量伴侣，一键查看路由状态并直达管理后台 |

## 快速上手

1. **硬件接线**：将上级光猫或宽带网线接入路由器 **WAN** 口，电脑通过网线接入任意 **LAN** 口（支持无线硬件的型号也可连接默认 Wi-Fi：`OpenWrt` / `OpenWrt-5G`，默认密码 `12345678`）。
2. **登录后台**：在浏览器中打开路由器管理地址，完成管理员密码设置与基础联网配置。
3. **开始使用**：在 WebUI 中管理终端设备、配置多线路策略，或通过「AI 大管家」与「帮助与支持」快速上手。

完整步骤与有线/无线机型硬件差异说明请阅读：**[快速上手指南 (QUICK_START.md)](docs/QUICK_START.md)**。

## 固件下载与版本发布

所有正式版与测试版路由器固件、校验值（SHA-256）及更新日志均统一发布于 GitHub Releases：

- **下载中心**：[`https://github.com/getcairnos/router/releases`](https://github.com/getcairnos/router/releases)

## 问题反馈与支持

遇到使用问题、设备适配需求或功能建议，欢迎按以下方式获取帮助：

1. 先查阅 **[常见问题 (FAQ.md)](docs/FAQ.md)**，快速定位高频配置与网络排障问题。
2. 如需反馈 Bug，建议在路由器 WebUI 的 **「帮助与支持」** 页面复制脱敏诊断摘要，再前往 **[GitHub Issues](https://github.com/getcairnos/router/issues)** 提交对应模板。

## 开源合规与第三方声明

- 本项目遵循所使用开源组件的相应许可证要求，并按规定提供完整的开源合规声明与 GPL 书面源码要约模板，详见 **[开源合规声明 (OPEN_SOURCE_COMPLIANCE.md)](docs/OPEN_SOURCE_COMPLIANCE.md)**。
- 本系统内嵌的 IP 地理位置数据采用 DB-IP（CC BY 4.0 许可）：**IP Geolocation by DB-IP**。
