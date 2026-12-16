<div align="center">

# 成蹊系统 · CairnOS Router

**新一代微内核智能路由与本地 AI 网关系统**

*Next-Generation Microkernel Smart Router & Local AI Gateway OS*

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[快速上手](docs/QUICK_START.md) · [固件下载](https://github.com/getcairnos/router/releases) · [常见问题](docs/FAQ.md) · [问题反馈](https://github.com/getcairnos/router/issues) · [开源合规](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

## 产品定位

**成蹊系统（CairnOS）** 是专为现代家庭、工作室与小微办公网络打造的智能路由与本地 AI 网关操作系统。它以「微内核极简稳定」为底座，将多线路智能调度、企业级安全防线、透明可视化管理与「本地 AI 大管家」深度融合，让普通用户也能轻松掌控复杂网络，同时为进阶用户提供清晰、可控、可追溯的扩展体系。

## 核心特性

- **微内核极简稳定（Clean Core）**
  主系统仅常驻最核心的网络数据面、安全防线与标准插件宿主框架；出厂底包不预装冗余组件，启动迅速、资源占用低、长期运行稳定。
- **透明可视化管理（Single Source of Truth）**
  清爽直观的现代化 WebUI 后台，每项配置拥有唯一真源控件，并依据路由器真实硬件能力自动适配界面（纯有线设备自动隐藏无线 Wi-Fi 相关菜单）。
- **多线路智能调度（Cairn Smart Routing）**
  支持多 WAN 接入、线路健康巡检、故障自动切换与策略分流，保障办公会议、远端协作与日常上网持续流畅。
- **全天候安全防线**
  内置边界防火墙、局域网设备可视化管控、异常连接识别与配置快照机制，随时掌控接入终端与网络边界状态。
- **本地 AI 大管家 · 白盒透明托管**
  支持通过自然语言完成网络诊断与配置调整。所有 AI 可改配置均与后台界面 1:1 映射，零黑盒隐藏状态；每次写操作均生成结构化变更回执，支持一键「前往查看该配置」聚光灯定位核验，以及「撤回修改 / 快照恢复」。
- **按需插件生态（卸载即净）**
  通过标准化插件接口按需安装扩展能力，启用、升级与卸载互不干扰，卸载后自动清理关联配置与后台进程，零残留。

## 成蹊生态仓库

| 仓库 | 名称 | 说明 |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router) | **固件与系统主仓** | 本仓库：成蹊系统（CairnOS）固件发布、使用文档、FAQ 与 Issue 反馈中心 |
| [`getcairnos/apps`](https://github.com/getcairnos/apps) | **应用市场与插件生态** | 面向成蹊系统的按需扩展插件集合与生态目录 |
| [`getcairnos/desktop`](https://github.com/getcairnos/desktop) | **电脑助手** | 桌面端协同工具，支持局域网设备快速发现与路由状态联动 |
| [`getcairnos/extension`](https://github.com/getcairnos/extension) | **浏览器插件** | 浏览器轻量伴侣，一键查看路由状态并直达管理后台 |

## 快速上手

1. **硬件接线**：将上级光猫或宽带网线接入路由器 **WAN** 口，电脑通过网线接入任意 **LAN** 口（无线型号也可连接默认 Wi-Fi：`OpenWrt` / `OpenWrt-5G`，默认密码 `12345678`）。
2. **登录后台**：在浏览器中打开路由器管理地址，完成管理员密码设置与基础联网配置。
3. **开始使用**：在 WebUI 中查看设备、配置多线路策略，或通过「AI 大管家」与「帮助与支持」快速上手。

完整图文步骤与硬件差异说明请阅读：**[快速上手指南 (QUICK_START.md)](docs/QUICK_START.md)**。

## 固件下载与版本发布

所有正式版与测试版固件、校验值（SHA-256）及更新日志均统一发布于 GitHub Releases：

- **下载中心**：[`https://github.com/getcairnos/router/releases`](https://github.com/getcairnos/router/releases)

## 问题反馈与支持

遇到使用问题、设备适配需求或功能建议，欢迎按以下方式获取帮助：

1. 先查阅 **[常见问题 (FAQ.md)](docs/FAQ.md)**，快速定位高频配置与网络排障问题。
2. 如需反馈 Bug，建议在路由器 WebUI 的 **「帮助与支持」** 页面复制脱敏诊断摘要，再前往 **[GitHub Issues](https://github.com/getcairnos/router/issues)** 提交对应模板。

## 开源合规与第三方声明

- 本项目遵循所使用开源组件的相应许可证要求，并按规定提供完整的开源合规声明与 GPL 书面源码要约模板，详见 **[开源合规声明 (OPEN_SOURCE_COMPLIANCE.md)](docs/OPEN_SOURCE_COMPLIANCE.md)**。
- 本系统内嵌的 IP 地理位置数据采用 DB-IP（CC BY 4.0 许可）：**IP Geolocation by DB-IP**。
