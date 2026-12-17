<div align="center">

🌐 [简体中文](./README.md) | **繁體中文 (香港)** | [English](./README.en.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/cairn-logo-horizontal-light.svg">
  <img alt="成蹊 CairnOS" src="./assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# 成蹊網關（CairnOS）— 專為 AI 打造的智能路由系統與韌體

**成蹊 —— 不言自通，多端獨立分流 · 為 AI 指路的路由系統**

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[快速上手](docs/QUICK_START.md) · [韌體下載](https://github.com/getcairnos/router/releases) · [官方應用市集](https://github.com/getcairnos/apps/blob/main/README.zh-HK.md) · [常見問題](docs/FAQ.md) · [問題回饋](https://github.com/getcairnos/router/issues) · [開源合規](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

> **折騰路由器，最怕一輪操作把公司或家裡的整個網絡全部搞癱瘓。** 傳統路由器系統底層脆弱、各種插件互相衝突，裝錯一個功能就可能整機崩潰、全員斷網。**成蹊（CairnOS）從底層架構重新解決這件事：**

## 四大核心支柱

### 1. 微核心架構：極度穩定，怎麼折騰都不癱瘓
基於成熟廣泛的 OpenWrt 生態，打造 **成蹊（CairnOS）微核心架構**，將核心網絡底座與上層擴充徹底隔離；底層極簡純淨、告別插件衝突，配合設定快照與一鍵撤回恢復，確保系統極度穩定、刷不死、折騰不崩網，7×24 小時穩穩在線。

### 2. 全面開放介面與原生 AI 引導：讓 AI 真正接管路由器
在穩固的微核心之上全面開放標準介面與 **MCP 能力**，支援直接透過 AI 呼叫路由器各項功能；連管理後台網頁都專門做了 **AI 引導與結構化識別**——無須懂複雜網絡參數，用日常語言告訴 AI 需求即可安全排錯與設定，全過程白盒透明、每步可核對、改錯一鍵撤回。

### 3. AI 一鍵開發訂製插件：想要甚麼功能，讓 AI 直接造
喜歡折騰、有個人化需求？無須苦等官方更新，也不用冒險安裝來歷不明的衝突插件；基於成蹊開放插件體系，**直接讓 AI 一鍵為你開發專屬插件**，獨立運行不污染主系統、免刷韌體熱更新、不用隨時一鍵卸載零殘留。

### 4. 多模式 AI 呼叫、算力共享、長連接保護與全鏈路省錢

- **多模式一鍵接入與桌面算力共享**
  - 原生提供 OpenAI 與 Anthropic 雙協議本地 AI 入口，統一管理主流雲端模型與區域網絡自建模型（Ollama / LM Studio），支援 Claude Code、Cursor、Windsurf、Cherry Studio 等工具一鍵接入，告別每部電腦重複設定 Key；
  - **桌面算力共享**：配合電腦助手，可將區域網絡內閒置電腦的本地模型或 CLI 引擎共享為路由器在線算力節點（支援多節點故障切換，電腦端無須開放任何防火牆端口）；
  - **區域網絡與異地組網共享 + 6 位碼自助配對**：按裝置或成員發放獨立子密鑰，支援額度上限與模型白名單，透過 6 位確認碼審批即領，安全省心。
- **長連接保護：長思考不斷流，重試不花兩份錢**
  - 去除串流硬超時截斷，內置 15 秒事件邊界安全 SSE 心跳與分段超時保護，長推理、長程式碼生成全程穩穩跑完；
  - 內置**單飛去重 + 斷線寬限續接 + 短時零成本重放**，客戶端瞬時斷線重試或誤雙擊絕不重複扣費。
- **全鏈路 AI 省錢與防燒錢止損**
  - **自動 Prompt 緩存優化 + 會話黏性路由**：自動注入最優緩存斷點並鎖定上下文錨點，最大化命中上游緩存，大幅降低長對話 Token 開銷；
  - **多維度實時精算與硬預算上限**：零篡改位元組級透傳，支援多廠商刊例價、峰谷與 Batch 精確記賬、在途預扣，以及按全局、裝置、場景、賬號與廠商設定日／月硬預算；
  - **五重異常消費與緩存雷達**：自動識別小時花費突增、Agent 死循環重複請求、長思考佔比異常、大上下文緩存漏失、只寫不讀緩存浪費，觸發閾值自動告警或熔斷止損。

## 核心網關能力一覽

- **首頁 100 分健康守護看板與預設核心插件**：插上網線即用，系統狀態一目了然；「應用市集」與「成蹊 AI 助手」作為與微核心解耦的獨立預設插件，出廠預設啟用、支援免刷韌體熱更新，亦可隨時按需停用，保持主系統純淨零負擔；後台按硬體能力自動適配選單（純有線裝置自動隱藏無線 Wi-Fi 選單）。
- **防漂移與零洩漏安全防線**：支援多鏈路節點匯入與標準多協議透明接管，實現 **1 對 1 出口 IP 錨定與異常漂移秒級熔斷**（寧可斷網絕不亂漂移）、**5 分鐘主動見證巡檢與零洩漏見證報告**、**雙向 `MAC↔IP` 反漂移鎖**、新裝置入網審批與多網段隔離，保障跨區域雲辦公智能分流穩定可控。
- **雲端智能路由庫與白盒變更回執**：持續更新最優路由特徵庫；每次 AI 寫入操作均輸出結構化變更回執，支援一鍵「前往查看該設定」聚光燈高亮核對與一鍵「撤回修改 / 快照恢復」。

## 為何名為「成蹊」與 `Cairn`

- **中文「成蹊」**：出自《史記》「桃李不言，下自成蹊」。**蹊即小徑**——路由器的本分就是選路，不喧嘩、不折騰，把路選對、把網絡守穩，用戶自然會走上來。
- **英文 `Cairn` / `CairnOS`**：本義是登山者在山間岔路口堆疊的**路標石堆**，正是立在「蹊」上的那個路標；而且 **`AI` 天然嵌在單詞正中**，代表互聯 AI 路由網絡（`C·AI·R·N`）。

## 成蹊生態倉庫

| 倉庫 | 名稱 | 說明 |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router/blob/main/README.zh-HK.md) | **系統與韌體主倉** | 本倉庫：成蹊（CairnOS）AI 路由器系統與韌體發佈、使用說明、常見問題與回饋中心 |
| [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.zh-HK.md) | **應用市集與插件生態** | 面向成蹊系統的官方純白應用市集索引（`registry.json`）、開放插件規範與按需擴充生態 |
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
