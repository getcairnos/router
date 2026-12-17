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

> **折腾路由器，最怕一顿操作把公司或家里的整个网络全搞瘫痪。** 传统路由器系统底层脆弱、各种插件互相冲突，装错一个功能就可能整机崩溃、全员断网。**成蹊（CairnOS）从底层架构重新解决这件事：**

## 四大核心支柱

### 1. 微内核架构：极度稳定，怎么折腾都不瘫痪
基于成熟广泛的 OpenWrt 生态，打造 **成蹊（CairnOS）微内核架构**，将核心网络底座与上层扩展彻底隔离；底层极简纯净、告别插件冲突，配合配置快照与一键撤回恢复，确保系统极度稳定、刷不死、折腾不崩网，7×24 小时稳稳在线。

### 2. 全面开放接口与原生 AI 引导：让 AI 真正接管路由器
在稳固的微内核之上全面开放标准接口与 **MCP 能力**，支持直接通过 AI 调用路由器各项功能；连管理后台网页都专门做了 **AI 引导与结构化识别**——无需懂复杂网络参数，用大白话告诉 AI 需求即可安全排查与配置，全过程白盒透明、每步可核验、改错一键撤回。

### 3. AI 一键开发定制插件：想要什么功能，让 AI 直接造
喜欢折腾、有个性化需求？无需苦等官方更新，也不用冒险安装来路不明的冲突插件；基于成蹊开放插件体系，**直接让 AI 一键为你开发专属插件**，独立运行不污染主系统、免刷固件热更新、不用随时一键卸载零残留。

### 4. 多模式 AI 调用、算力共享、长连接保护与全链路省钱

- **多模式一键接入与桌面算力共享**
  - 原生提供 OpenAI 与 Anthropic 双协议本地 AI 入口，统一管理主流云端模型与局域网自建模型（Ollama / LM Studio），支持 Claude Code、Cursor、Windsurf、Cherry Studio 等工具一键接入，告别每台电脑重复配置 Key；
  - **桌面算力共享**：配合电脑助手，可将局域网内闲置电脑的本地模型或 CLI 引擎共享为路由器在线算力节点（支持多节点故障切换，电脑端无需开放任何防火墙端口）；
  - **局域网与异地组网共享 + 6 位码自助配对**：按设备或成员发放独立子密钥，支持额度上限与模型白名单，通过 6 位确认码审批即领，安全省心。
- **长连接保护：长思考不断流，重试不花两份钱**
  - 去除流式硬超时截断，内置 15 秒事件边界安全 SSE 心跳与分段超时保护，长推理、长代码生成全程稳稳跑完；
  - 内置**单飞去重 + 断线宽限续接 + 短时零成本重放**，客户端瞬时断线重试或误双击绝不重复扣费。
- **全链路 AI 省钱与防烧钱止损**
  - **自动 Prompt 缓存优化 + 会话黏性路由**：自动注入最优缓存断点并锁定上下文锚点，最大化命中上游缓存，大幅降低长对话 Token 开销；
  - **多维度实时精算与硬预算上限**：零篡改字节级透传，支持多厂商刊例价、峰谷与 Batch 精确计账、在途预扣，以及按全局、设备、场景、账号与厂商设置日/月硬预算；
  - **五重异常消费与缓存雷达**：自动识别小时花费突增、Agent 死循环重复请求、长思考占比异常、大上下文缓存漏失、只写不读缓存浪费，触发阈值自动告警或熔断止损。

## 核心网关能力一览

- **首页 100 分健康守护看板与默认核心插件**：插上网线即用，系统状态一目了然；「应用市场」与「成蹊 AI 助手」作为与微内核解耦的独立默认插件，出厂默认启用、支持免刷固件热更新，也可随时按需停用，保持主系统纯净零负担；后台按硬件能力自动适配菜单（纯有线设备自动隐藏无线 Wi-Fi 菜单）。
- **防漂移与零泄漏安全防线**：支持多链路节点导入与标准多协议透明接管，实现 **1 对 1 出口 IP 锚定与异常漂移秒级熔断**（宁可断网绝不乱漂移）、**5 分钟主动见证巡检与零泄漏见证报告**、**双向 `MAC↔IP` 反漂移锁**、新设备入网审批与多网段隔离，保障跨区域云办公智能分流稳定可控。
- **云端智能路由库与白盒变更回执**：持续更新最优路由特征库；每次 AI 写操作均输出结构化变更回执，支持一键「前往查看该配置」聚光灯高亮核验与一键「撤回修改 / 快照恢复」。

## 为什么叫「成蹊」与 `Cairn`

- **中文「成蹊」**：出自《史记》「桃李不言，下自成蹊」。**蹊即小径**——路由器的本分就是选路，不喧哗、不折腾，把路选对、把网守稳，用户自然走上来。
- **英文 `Cairn` / `CairnOS`**：本义是登山者在山间岔路口堆叠的**路标石堆**，正是立在「蹊」上的那个路标；而且 **`AI` 天然嵌在单词正中**，代表互联 AI 路由网络（`C·AI·R·N`）。

## 成蹊生态仓库

| 仓库 | 名称 | 说明 |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router) | **系统与固件主仓** | 本仓库：成蹊（CairnOS）AI 路由器系统与固件发布、使用文档、常见问题与反馈中心 |
| [`getcairnos/apps`](https://github.com/getcairnos/apps) | **应用市场与插件生态** | 面向成蹊系统的官方纯白应用市场索引（`registry.json`）、开放插件规范与按需扩展生态 |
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
