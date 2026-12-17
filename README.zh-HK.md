<div align="center">

[简体中文](./README.md) | **繁體中文 (香港)** | [English](./README.en.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cairn-logo-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/cairn-logo-horizontal-light.svg">
  <img alt="成蹊 CairnOS" src="./assets/cairn-logo-horizontal-light.svg" height="52">
</picture>

# 成蹊 AI 路由器（CairnOS）— 讓 AI 接管路由，兼顧穩定與開銷

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[快速上手](docs/QUICK_START.md) · [韌體下載](https://github.com/getcairnos/router/releases) · [官方應用市集](https://github.com/getcairnos/apps/blob/main/README.zh-HK.md) · [常見問題](docs/FAQ.md) · [問題回饋](https://github.com/getcairnos/router/issues) · [開源合規](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

> 一句話說清：這是一部敢讓 AI 直接管理、怎麼折騰都不癱瘓、還能替你管住 AI 開銷的路由器。用日常語言提需求，改錯了可撤回，帳單不再失控。

**為 AI 指路的路由系統。** 桃李不言，下自成蹊。路由器的本分是選對路徑、守穩網絡——不喧嘩，不出事，用戶自然走上來。這句古語，是我們打造系統的方式，亦是這個名字的由來。

---

## 你會遇到的三個時刻

- 安裝了一個插件，全家斷網，視像會議斷線、網上課堂卡頓；
- 想改一個網絡設定，又怕改錯後連後台都進不去；
- AI 工具越用越順手，月底帳單卻嚇一跳，還查不出開支花在哪裡。

傳統路由器把"穩"押在每個插件都不出錯上——一處崩潰，全網癱瘓。
成蹊換了個做法：從架構上讓錯誤影響不到主幹，讓 AI 替你操作，亦替你盯緊開支。

## 三個記得住的理由

### 穩 · 怎麼折騰都不崩
核心網絡底座與上層擴充徹底隔離，裝錯插件不會拖垮全網；設定快照加撤回修改，改壞了隨時可以退回。改網絡設定有 60 秒確認期，未確認便自動還原；升級後自檢不合格，自動退回上一版。7×24 小時穩穩在線。

*證據：OpenWrt 生態上的精簡核心 + 插件獨立沙箱架構、插件崩潰自動熔斷、獨立看門狗回滾、升級簽名校驗與上線自檢、連續啟動異常自動進入安全模式、雙 WAN 主備自動切換；後台按硬件能力自動適配選單（純有線裝置自動隱藏無線 Wi-Fi 選單）。*

### 智 · 說人話，AI 就能配
開放標準介面與 MCP 能力，管理後台專為 AI 做了結構化識別。無須懂網絡參數，用日常語言講需求，AI 直接排查與設定；每一步白盒透明、可點進去核驗，改錯了撤回修改。

*證據：AI 寫入操作輸出結構化變更回執，聚光燈高亮定位到對應設定，支援撤回修改與快照恢復，全程可核驗、可復原。*

### 省 · 用 AI，不心痛錢
家中或辦公室電腦上運行的本地模型（如 Ollama、vLLM）亦能接入統一調用；自動優化緩存命中，長對話 Token 開銷更低；多維實時精算加硬預算上限，異常消費自動告警或熔斷。長思考不斷流，重試不花兩份錢。

*證據：OpenAI 與 Anthropic 雙協議本地入口，統一管理雲端與自建模型（Ollama / vLLM 等），Claude Code、Cursor 一鍵複製接入設定，其他兼容 OpenAI 接口的客戶端亦可接入，裝置憑 6 位碼配對領取子密鑰；15 秒 SSE 事件邊界心跳、單飛去重、斷線寬限續接與短時零成本重放；自動 Prompt 緩存優化與會話黏性路由；峰谷與 Batch 精確記帳、五重異常消費雷達。*

## 不止省錢，還能替你造功能

想要的功能無須苦等官方更新，也不用冒險安裝來歷不明的插件。基於開放插件規範，**讓 AI 直接為你開發專屬功能**：獨立運行不污染主系統、免刷韌體熱更新、隨時卸載零殘留。
應用市集與成蹊 AI 助手作為解耦的預設插件出廠啟用，亦可按需停用，保持主系統純淨。

## 12 個藏在細節裡的安心

1. **開機保護**：連續 3 次啟動異常，自動進入安全模式並暫停載入第三方插件，後台照樣進得去。
2. **改網絡有後悔期**：改網絡設定有 60 秒確認期，未確認便自動還原，遙距改錯也不會把自己鎖在門外。
3. **升級不怕升壞**：升級包先校驗簽名，上線後自檢 60 秒，不健康自動退回上一版。
4. **斷網也能問**：斷網時也能用日常語言問撥號為何失敗、網口通不通、溫度和儲存空間是否正常。
5. **閃存留餘量**：寫入前保留 15% 閃存空間，不會因為寫滿而變磚。
6. **求助不洩露私隱**：一鍵複製脫敏診斷摘要，密碼、密鑰、公網 IP 後段與 MAC 地址自動隱去。
7. **三級帳戶**：管理員、操作員、唯讀三級權限，登入失敗有限流，家人或同事可以只給有限權限。
8. **開箱更低延遲**：核心支持時自動啟用 BBR、fq_codel、CAKE，不支持便保持預設。
9. **隨時可退回原廠**：附原廠韌體官方下載連結與救磚指南，沒有被鎖死的顧慮。
10. **AI 改設定要你點頭**：MCP 預設唯讀，你明確開啟後才允許 AI 修改設定。
11. **插件各管各的**：每個插件獨立身份、限制記憶體和 CPU，反覆崩潰自動熔斷，出事不連累整機。
12. **三語後台**：簡體中文、繁體中文（香港）、英文三種介面，切換即用。

## 名字的由來

- **成蹊**：出自《史記》"桃李不言，下自成蹊"。蹊即小徑——選對路徑、守穩網絡，用戶自然走上來。
- **Cairn / CairnOS**：登山者在岔路口堆疊的路標石堆，正是立在這條蹊上的標記；AI 天然嵌在單詞正中（`C·AI·R·N` = Connected AI Routing Network，互聯 AI 路由網絡）。

## 誰適合用

- 受夠插件衝突、動不動就斷網的家庭與辦公室網絡；
- 想讓 AI 真正接管設定、又要每步看得見、改得回的用戶；
- 多工具接入 AI、在意 Token 開銷與預算的開發者與小團隊。

## 三步開始

1. 寬頻數據機或上級網線接 WAN 口，電腦接 LAN 口（支援無線的型號亦可連接預設 Wi-Fi：`OpenWrt` / `OpenWrt-5G`，預設密碼 `12345678`）。
2. 瀏覽器開啟管理地址，設定管理員密碼與連線。
3. 首頁檢視 100 分 AI 智能守護看板，或直接向成蹊 AI 助手說出你的需求。

完整步驟見 **[快速上手指南 (QUICK_START.md)](docs/QUICK_START.md)**；遇到問題先看 **[常見問題 (FAQ.md)](docs/FAQ.md)**。

## 韌體下載、回饋與生態

- **首批支援機型**：LinkEase EasePi R1（ARM64，純有線）、Cudy TR3600（無線）
- **韌體下載與更新日誌**：[`https://github.com/getcairnos/router/releases`](https://github.com/getcairnos/router/releases)
- **官方應用市集與插件生態**：[`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.zh-HK.md)（索引：[`registry.json`](https://github.com/getcairnos/apps/blob/main/registry.json)）
- **配套工具**：電腦助手、瀏覽器插件（規劃中）
- **Telegram 官方發佈頻道**：[@getcairnos](https://t.me/getcairnos)，第一時間取得版本發佈、更新日誌及新機型適配消息
- **Telegram 官方交流群**：[@getcairnos_chat](https://t.me/getcairnos_chat)，使用解答及經驗交流
- **Telegram 自助助手**：[@cairnos_bot](https://t.me/cairnos_bot)，查看示範、支援機型及申請試用
- **問題回饋**：在路由器 WebUI 的 **幫助與支援** 頁面複製脫敏診斷摘要，前往 **[GitHub Issues](https://github.com/getcairnos/router/issues)** 提交。

## 開源合規與第三方聲明

- 本項目遵守所採用開源元件的相應許可協議，完整聲明與 GPL 書面源碼要約範本見 **[開源合規聲明 (OPEN_SOURCE_COMPLIANCE.md)](docs/OPEN_SOURCE_COMPLIANCE.md)**。
- 本系統內置的 IP 地理位置數據採用 DB-IP（CC BY 4.0 授權）：**IP Geolocation by DB-IP**。
