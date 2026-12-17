<div align="center">

**简体中文** | [繁體中文 (香港)](./README.zh-HK.md) | [English](./README.en.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/cairn-logo-horizontal-light.svg">
  <img alt="成蹊 CairnOS" src="./assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# 成蹊 AI 路由器（CairnOS）— 让 AI 接管路由，且折腾不崩、用得起

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[快速上手](docs/QUICK_START.md) · [固件下载](https://github.com/getcairnos/router/releases) · [官方应用市场](https://github.com/getcairnos/apps) · [常见问题](docs/FAQ.md) · [问题反馈](https://github.com/getcairnos/router/issues) · [开源合规](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

> 一句话说清：这是一台敢让 AI 直接管理、怎么折腾都不瘫痪、还能把 AI 开销管住的路由器。用大白话提需求，改错了可撤回，账单不再失控。

**为 AI 指路的路由系统。** 桃李不言，下自成蹊。路由器的本分是把路选对、把网守稳——不喧哗，不出事，人自然走上来。这句古语，是我们做系统的方式，也是这个名字的来历。

---

## 你会遇到的三个时刻

- 装了个插件，全家断网，线上会议掉线、孩子的网课卡住；
- 想改个网络设置，又怕改错了把自己锁在门外，连后台都进不去；
- AI 工具越用越顺手，月底账单却吓一跳，还查不出钱花在哪。

传统路由器把"稳"押在每个插件都不出错上——一处崩，全网瘫。
成蹊换了个做法：从架构上让错误影响不到主干，让 AI 替你操作，还替你盯着钱。

## 三个记得住的理由

### 稳 · 怎么折腾都不崩
核心网络底座与上层扩展彻底隔离，装错插件不会拖垮全网；配置快照加撤回修改，改坏了随时能退回。改网络有 60 秒确认期，没确认就自动还原；升级后自检不过关，自动回到上一版。7×24 小时稳稳在线。

*证据：OpenWrt 生态上的精简核心 + 插件独立沙箱架构、插件崩溃自动熔断、独立看门狗回滚、升级签名校验与上线自检、连续启动异常自动进入安全模式、双 WAN 主备自动切换；后台按硬件能力自动适配菜单（纯有线设备自动隐藏无线 Wi-Fi 菜单）。*

### 智 · 说人话，AI 就能配
开放标准接口与 MCP 能力，管理后台专为 AI 做了结构化识别。不必懂网络参数，用大白话讲需求，AI 直接排查与配置；每一步白盒透明、可点进去核验，改错了撤回修改。

*证据：AI 写操作输出结构化变更回执，聚光灯高亮定位到对应配置，支持撤回修改与快照恢复，全程可核验、可撤销。*

### 省 · 用 AI，不心疼钱
家里或办公室电脑上跑的本地模型（如 Ollama、vLLM）也能接进来统一调用；自动优化缓存命中，长对话 Token 开销更低；多维实时精算加硬预算上限，异常消费自动告警或熔断。长思考不断流，重试不花两份钱。

*证据：OpenAI 与 Anthropic 双协议本地入口，统一管理云端与自建模型（Ollama / vLLM 等），Claude Code、Cursor 一键复制接入配置，其他兼容 OpenAI 接口的客户端也能接入，设备凭 6 位码配对领取子密钥；15 秒 SSE 事件边界心跳、单飞去重、断线宽限续接与短时零成本重放；自动 Prompt 缓存优化与会话黏性路由；峰谷与 Batch 精确计账、五重异常消费雷达。*

## 不只省钱，还能替你造功能

想要的功能不用苦等官方更新，也不用冒险装来路不明的插件。基于开放插件规范，**让 AI 直接为你开发专属功能**：独立运行不污染主系统、免刷固件热更新、随时卸载零残留。
应用市场与成蹊 AI 助手作为解耦的默认插件出厂启用，也可按需停用，保持主系统纯净。

## 12 个藏在细节里的安心

1. **开机保护**：连续 3 次启动异常，自动进入安全模式并暂停加载第三方插件，后台照样进得去。
2. **改网络有后悔期**：改网络设置有 60 秒确认期，没确认就自动还原，远程改错也不会把自己锁在门外。
3. **升级不怕升坏**：升级包先校验签名，上线后自检 60 秒，不健康自动回到上一版。
4. **断网也能问**：断网时也能用大白话问拨号为什么失败、网口通不通、温度和存储是否正常。
5. **闪存留余量**：写入前保留 15% 闪存空间，不会因为写满而变砖。
6. **求助不泄露隐私**：一键复制脱敏诊断摘要，密码、密钥、公网 IP 后段与 MAC 地址自动隐去。
7. **三级账号**：管理员、操作员、只读三级权限，登录失败有限流，家人或同事可以只给有限权限。
8. **开箱更低延迟**：内核支持时自动启用 BBR、fq_codel、CAKE，不支持就保持默认。
9. **随时能退回原厂**：附原厂固件官方下载链接与救砖指南，没有被锁死的顾虑。
10. **AI 改配置要你点头**：MCP 默认只读，你明确打开后才允许 AI 修改配置。
11. **插件各管各的**：每个插件独立身份、限制内存和 CPU，反复崩溃自动熔断，出事不连累整机。
12. **三语后台**：简体中文、繁体中文（香港）、英文三种界面，切换即用。

## 名字的来历

- **成蹊**：出自《史记》"桃李不言，下自成蹊"。蹊即小径——把路选对、把网守稳，用户自然走上来。
- **Cairn / CairnOS**：登山者在岔路口堆叠的路标石堆，正是立在这条蹊上的标记；AI 天然嵌在单词正中（`C·AI·R·N` = Connected AI Routing Network，互联 AI 路由网络）。

## 谁适合用

- 受够了插件冲突、动不动就断网的家庭与办公室网络；
- 想让 AI 真正接管配置、又要每步看得见、改得回的人；
- 多工具接入 AI、在意 Token 开销与预算的开发者和小团队。

## 三步开始

1. 光猫或宽带网线接 WAN 口，电脑接 LAN 口（支持无线的型号也可连默认 Wi-Fi：`OpenWrt` / `OpenWrt-5G`，默认密码 `12345678`）。
2. 浏览器打开管理地址，设置管理员密码与联网。
3. 首页看 100 分 AI 智能守护看板，或直接向成蹊 AI 助手说出你的需求。

完整步骤见 **[快速上手指南 (QUICK_START.md)](docs/QUICK_START.md)**；从原厂路由器刷机可参考 **[Cudy TR3600 v1.0 刷入成蹊完整图文指南](docs/guides/cudy-tr3600-flash/README.md)**；遇到问题先看 **[常见问题 (FAQ.md)](docs/FAQ.md)**。

## 固件下载、反馈与生态

- **首批支持机型**：LinkEase EasePi R1（ARM64，纯有线）、Cudy TR3600（无线）
- **固件下载与更新日志**：[`https://github.com/getcairnos/router/releases`](https://github.com/getcairnos/router/releases)
- **官方应用市场与插件生态**：[`getcairnos/apps`](https://github.com/getcairnos/apps)（索引：[`registry.json`](https://github.com/getcairnos/apps/blob/main/registry.json)）
- **配套工具**：电脑助手、浏览器插件（规划中）
- **Telegram 官方发布频道**：[@getcairnos](https://t.me/getcairnos)，第一时间获取版本发布、更新日志和新机型适配消息
- **Telegram 官方交流群**：[@getcairnos_chat](https://t.me/getcairnos_chat)，使用答疑与经验交流
- **Telegram 自助助手**：[@cairnos_bot](https://t.me/cairnos_bot)，查看演示、支持机型和申请试用
- **问题反馈**：在路由器 WebUI 的 **帮助与支持** 页面复制脱敏诊断摘要，前往 **[GitHub Issues](https://github.com/getcairnos/router/issues)** 提交。

## 开源合规与第三方声明

- 本项目遵循所使用开源组件的相应许可证要求，完整声明与 GPL 书面源码要约模板见 **[开源合规声明 (OPEN_SOURCE_COMPLIANCE.md)](docs/OPEN_SOURCE_COMPLIANCE.md)**。
- 本系统内嵌的 IP 地理位置数据采用 DB-IP（CC BY 4.0 许可）：**IP Geolocation by DB-IP**。
