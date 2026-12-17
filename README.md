<div align="center">

🌐 **简体中文** | [繁體中文 (香港)](./README.zh-HK.md) | [English](./README.en.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/cairn-logo-horizontal-light.svg">
  <img alt="成蹊 CairnOS" src="./assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# 成蹊网关（CairnOS）— 专为 AI 打造的智能路由系统与固件

**成蹊 —— 不言自通，多端独立分流 · 为 AI 指路的路由系统**

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[快速上手](docs/QUICK_START.md) · [固件下载](https://github.com/getcairnos/router/releases) · [官方应用市场](https://github.com/getcairnos/apps) · [常见问题](docs/FAQ.md) · [问题反馈](https://github.com/getcairnos/router/issues) · [开源合规](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

> **专为 AI 打造的智能路由系统——用大白话就能管好网络。不用懂技术，插上网线就能用；想要什么功能，告诉 AI 就行。**
>
> **路由器是路，网关是带门禁和账本的路口。** 成蹊形态是路由器，能力是企业级 AI 智能网关——不仅转发数据包，还管**哪个设备走哪条线路、谁不能访问什么、流量有没有泄漏、AI 花了多少钱**。

## 为什么叫「成蹊」与 `Cairn`

- **中文「成蹊」**：出自《史记》「桃李不言，下自成蹊」。**蹊即小径**——路由器的本分就是选路，不喧哗、不折腾，把路选对、把网守稳，用户自然走上来。
- **英文 `Cairn` / `CairnOS`**：本义是登山者在山间岔路口堆叠的**路标石堆**，正是立在「蹊」上的那个路标；而且 **`AI` 天然嵌在单词正中**，代表互联 AI 路由网络（`C·AI·R·N`）。

## 三层产品架构与核心能力

### 第一层 · 开箱极简，小白零门槛
- 告别传统软路由与企业网关满屏晦涩参数的劝退感，插上网线即可上手。
- 首页「100 分 AI 智能守护」看板一目了然，自动提供防断连与零泄漏保护。
- 不用懂底层网络参数，想要什么功能直接用大白话告诉 AI 助手即可完成诊断与调整。
- 后台按设备真实硬件能力自适应呈现菜单（纯有线路由器自动隐藏无线 Wi-Fi 菜单）。

### 第二层 · 云端智能路由库
- 像导航实时路况与杀毒特征库一样自动进化，实时感知链路拥堵与解析异常。
- 云端持续同步更新最优路由特征库，日常零感知、越用越稳。

### 第三层 · 微内核按需扩展 + 企业级网关能力
- **微内核解耦的独立默认插件**：「应用市场」与「成蹊 AI 助手」作为与微内核解耦的独立默认插件，出厂默认启用、支持免刷固件热更新，也可随时按需停用，保持主系统纯净零负担；其余扩展均通过官方应用市场 [`getcairnos/apps`](https://github.com/getcairnos/apps) 按需安装、强制 SHA-256 校验、卸载即净零残留。
- **防漂移与零泄漏安全防线**：支持多链路节点导入与标准多协议透明接管（终端零配置），实现终端 **1 对 1 专属通道锁定与异常漂移秒级熔断**（宁可断网绝不乱漂移）、**5 分钟主动见证巡检与零泄漏见证报告**、**双向 `MAC↔IP` 反漂移锁**、新设备入网审批与多网段隔离，保障跨区域云办公智能分流稳定可控。
- **AI 用量精算与防烧钱防护**：零篡改字节级透传、多厂商刊例价实时核算、峰谷与 Batch 精确计账、在途预扣，内置四大异常消费雷达（突增告警 / 死循环去重 / 长思考监控 / Cache 漏失 Top10），把每一笔 AI 支出管得清清楚楚。
- **白盒透明托管与 MCP 智能运维**：全量配置 1:1 可视化映射（零黑盒隐藏状态）；每次 AI 写操作均输出结构化变更回执，支持一键「前往查看该配置」聚光灯高亮核验，以及一键「撤回修改 / 快照恢复」。

## 成蹊生态仓库

| 仓库 | 名称 | 说明 |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router) | **系统与固件主仓** | 本仓库：成蹊（CairnOS）AI 路由器系统与固件发布、使用文档、常见问题与反馈中心 |
| [`getcairnos/apps`](https://github.com/getcairnos/apps) | **应用市场与插件生态** | 面向成蹊系统的官方纯白应用市场索引（`registry.json`）与按需扩展插件生态 |
| [`getcairnos/desktop`](https://github.com/getcairnos/desktop) | **电脑助手** | 桌面端协同工具，支持局域网设备快速发现与路由状态联动 |
| [`getcairnos/extension`](https://github.com/getcairnos/extension) | **浏览器插件** | 浏览器轻量伴侣，一键查看路由状态并直达管理后台 |

## 快速上手

1. **硬件接线**：将上级光猫或宽带网线接入路由器 **WAN** 口，电脑通过网线接入任意 **LAN** 口（支持无线硬件的型号也可连接默认 Wi-Fi：`OpenWrt` / `OpenWrt-5G`，默认密码 `12345678`）。
2. **登录后台**：在浏览器中打开路由器管理地址，完成管理员密码设置与基础联网配置。
3. **开始使用**：在首页查看「100 分 AI 智能守护」看板，管理终端专属通道与多网段隔离，或直接向「成蹊 AI 助手」提出需求。

完整步骤与纯有线/无线机型硬件差异说明请阅读：**[快速上手指南 (QUICK_START.md)](docs/QUICK_START.md)**。

## 固件下载与版本发布

所有正式版与测试版路由器固件、校验值（SHA-256）及更新日志均统一发布于 GitHub Releases：

- **下载中心**：[`https://github.com/getcairnos/router/releases`](https://github.com/getcairnos/router/releases)

## 问题反馈与支持

1. 先查阅 **[常见问题 (FAQ.md)](docs/FAQ.md)**，快速定位高频配置与网络排障问题。
2. 如需反馈 Bug，建议在路由器 WebUI 的 **「帮助与支持」** 页面复制脱敏诊断摘要，再前往 **[GitHub Issues](https://github.com/getcairnos/router/issues)** 提交对应模板。

## 开源合规与第三方声明

- 本项目遵循所使用开源组件的相应许可证要求，并按规定提供完整的开源合规声明与 GPL 书面源码要约模板，详见 **[开源合规声明 (OPEN_SOURCE_COMPLIANCE.md)](docs/OPEN_SOURCE_COMPLIANCE.md)**。
- 本系统内嵌的 IP 地理位置数据采用 DB-IP（CC BY 4.0 许可）：**IP Geolocation by DB-IP**。
