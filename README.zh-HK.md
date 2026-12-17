<div align="center">

🌐 [简体中文](./README.md) | **繁體中文 (香港)** | [English](./README.en.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/cairn-logo-horizontal-light.svg">
  <img alt="成蹊 CairnOS" src="./assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# 成蹊網關（CairnOS）— 專為 AI 打造的智能路由系統與韌體

**成蹊 —— 不言自通，多端獨立分流 · 為 AI 指路的路由網絡**

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[快速上手](docs/QUICK_START.md) · [韌體下載](https://github.com/getcairnos/router/releases) · [官方應用市集](https://github.com/getcairnos/apps/blob/main/README.zh-HK.md) · [常見問題](docs/FAQ.md) · [問題回饋](https://github.com/getcairnos/router/issues) · [開源合規](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

> **專為 AI 打造的智能路由系統——用日常語言就能管好網絡。無須懂技術，插上網線即用；想要甚麼功能，告訴 AI 就行。**
>
> **路由器是路，網關是帶門禁和賬本的路口。** 成蹊形態是路由器，能力是企業級 AI 智能網關——不只轉發數據包，還管**哪部裝置走哪條線路、誰不能存取甚麼、流量有沒有洩漏、AI 花了多少錢**。

## 為何名為「成蹊」與 `Cairn`

- **中文「成蹊」**：出自《史記》「桃李不言，下自成蹊」。**蹊即小徑**——路由器的本分就是選路，不喧嘩、不折騰，把路選對、把網絡守穩，用戶自然會走上來。
- **英文 `Cairn` / `CairnOS`**：本義是登山者在山間岔路口堆疊的**路標石堆**，正是立在「蹊」上的那個路標；而且 **`AI` 天然嵌在單詞正中**，代表互聯 AI 路由網絡（`C·AI·R·N`）。

## 三層產品架構與核心能力

### 第一層 · 開箱極簡，新手零門檻
- 告別傳統軟路由與企業網關滿屏艱深參數的困擾，插上網線即可上手。
- 首頁「100 分 AI 智能守護」看板一目了然，自動提供防斷線與零洩漏保護。
- 無須研究底層網絡參數，想要甚麼功能直接用日常語言告訴 AI 助手即可完成診斷與調整。
- 後台按裝置實際硬體能力自動適配選單（純有線路由器會自動隱藏無線 Wi-Fi 選單）。

### 第二層 · 雲端智能路由庫
- 像導航實時路況與防毒特徵庫一樣自動進化，實時感知線路擠塞與解析異常。
- 雲端持續同步更新最優路由特徵庫，日常零感知、越用越穩。

### 第三層 · 微核心按需擴充 + 企業級網關能力
- **微核心解耦的獨立預設插件**：「應用市集」與「成蹊 AI 助手」作為與微核心解耦的獨立預設插件，出廠預設啟用、支援免刷韌體熱更新，亦可隨時按需停用，保持主系統純淨零負擔；其餘擴充均透過官方應用市集 [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.zh-HK.md) 按需安裝、強制 SHA-256 校驗、卸載即淨零殘留。
- **防漂移與零洩漏安全防線**：支援多鏈路節點匯入與標準多協議透明接管（終端零設定），實現終端 **1 對 1 專屬通道鎖定與異常漂移秒級熔斷**（寧可斷網絕不亂漂移）、**5 分鐘主動見證巡檢與零洩漏見證報告**、**雙向 `MAC↔IP` 反漂移鎖**、新裝置入網審批與多網段隔離，保障跨區域雲辦公智能分流穩定可控。
- **AI 用量精算與防燒錢防護**：零篡改位元組級透傳、多廠商刊例價實時核算、峰谷與 Batch 精確記賬、在途預扣，內置四大異常消費雷達（突增告警 / 死循環去重 / 長思考監控 / Cache 漏失 Top10），把每一筆 AI 支出管得清清楚楚。
- **白盒透明託管與 MCP 智能運維**：全量設定 1:1 可視化對應（零黑盒隱藏狀態）；每次 AI 寫入操作均輸出結構化變更回執，支援一鍵「前往查看該設定」聚光燈高亮核對，以及一鍵「撤回修改 / 快照恢復」。

## 成蹊生態倉庫

| 倉庫 | 名稱 | 說明 |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router/blob/main/README.zh-HK.md) | **系統與韌體主倉** | 本倉庫：成蹊（CairnOS）AI 路由器系統與韌體發佈、使用說明、常見問題與回饋中心 |
| [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.zh-HK.md) | **應用市集與插件生態** | 面向成蹊系統的官方純白應用市集索引（`registry.json`）與按需擴充插件生態 |
| [`getcairnos/desktop`](https://github.com/getcairnos/desktop) | **電腦助手** | 桌面端協同工具，支援區域網絡裝置快速探索與路由狀態聯動 |
| [`getcairnos/extension`](https://github.com/getcairnos/extension) | **瀏覽器插件** | 輕量級瀏覽器伴侶，一鍵檢視路由狀態並直達管理後台 |

## 快速上手

1. **硬體接線**：將寬頻數據機或上級網線接入路由器 **WAN** 接口，電腦以網線接入任意 **LAN** 接口（配備無線硬體的機型亦可連接預設 Wi-Fi：`OpenWrt` / `OpenWrt-5G`，預設密碼 `12345678`）。
2. **登入後台**：於瀏覽器開啟路由器管理網址，完成管理員密碼設定與基本連線配置。
3. **開始使用**：在首頁檢視「100 分 AI 智能守護」看板，管理終端專屬通道與多網段隔離，或直接向「成蹊 AI 助手」提出需求。

完整步驟及純有線／無線機型硬體差異說明請參閱：**[快速上手指南 (QUICK_START.md)](docs/QUICK_START.md)**。

## 韌體下載與版本發佈

所有正式版與測試版路由器韌體、SHA-256 校驗值及更新日誌均統一發佈於 GitHub Releases：

- **下載中心**：[`https://github.com/getcairnos/router/releases`](https://github.com/getcairnos/router/releases)

## 問題回饋與支援

1. 先查閱 **[常見問題 (FAQ.md)](docs/FAQ.md)**，快速排解常見設定與網絡排錯問題。
2. 如需回報 Bug，建議在路由器 WebUI 的 **「幫助與支援」** 頁面複製已脫敏的診斷摘要，再前往 **[GitHub Issues](https://github.com/getcairnos/router/issues)** 提交對應範本。

## 開源合規與第三方聲明

- 本項目遵守所採用開源元件之相應許可協議，並按規定提供完整開源合規聲明與 GPL 書面源碼要約範本，詳情請參閱 **[開源合規聲明 (OPEN_SOURCE_COMPLIANCE.md)](docs/OPEN_SOURCE_COMPLIANCE.md)**。
- 本系統內置之 IP 地理位置數據採用 DB-IP（CC BY 4.0 授權）：**IP Geolocation by DB-IP**。
