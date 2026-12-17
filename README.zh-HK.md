<div align="center">

🌐 [简体中文](./README.md) · **繁體中文 (香港)** · [English](./README.en.md)

# CairnOS（成蹊）— AI 路由器系統與智能網絡閘道韌體

*Smart AI Router OS & Local AI Gateway Firmware*

[![Releases](https://img.shields.io/github/v/release/getcairnos/router?label=Release&color=2563eb)](https://github.com/getcairnos/router/releases)
[![Issues](https://img.shields.io/github/issues/getcairnos/router?label=Issues&color=0ea5e9)](https://github.com/getcairnos/router/issues)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-CairnOS-10b981)](https://github.com/getcairnos)

[快速上手](docs/QUICK_START.md) · [韌體下載](https://github.com/getcairnos/router/releases) · [應用市集](https://github.com/getcairnos/apps/blob/main/README.zh-HK.md) · [常見問題](docs/FAQ.md) · [問題回饋](https://github.com/getcairnos/router/issues) · [開源合規](docs/OPEN_SOURCE_COMPLIANCE.md)

</div>

---

## 產品定位

**CairnOS（成蹊）** 是專為現代家庭、工作室及中小企辦公網絡打造的新一代 **AI 路由器系統** 與 **本地 AI 閘道韌體**。系統採用微核心極簡架構，兼容 OpenWrt 硬體與網絡生態，將多線路智能調度、企業級安全防線、透明可視化管理、白盒託管的本地 AI 大管家以及按需安裝的微核心應用市集融為一體，讓每一部路由器成為穩定、清晰、可擴充的智能網絡中樞。

## 核心特性

- **微核心極簡穩定（Clean Core）**
  出廠韌體僅常駐最核心的網絡數據面、安全防線與標準插件宿主介面，不預載冗餘元件；開機迅速、記憶體佔用低，適合 7×24 小時穩定運作。
- **透明可視化管理（Single Source of Truth）**
  簡潔直觀的現代化 WebUI 後台，每項設定均設有唯一真源控制項，並按路由器實際硬體能力自動適配介面（純有線機型會自動隱藏無線 Wi-Fi 相關選單）。
- **多線路智能調度（Cairn Smart Routing）**
  支援多 WAN 接入、線路健康巡檢、故障自動切換及策略分流，確保視像會議、團隊協作與日常上網流暢穩定。
- **全天候安全防線**
  內置邊界防火牆、區域網絡（LAN）裝置可視化管控、異常連線識別及設定快照機制，隨時掌握已連線裝置與網絡邊界狀態。
- **本地 AI 大管家 · 白盒透明託管**
  支援以自然語言進行網絡排錯與路由設定調整。所有 AI 可修改的項目均與後台介面 1:1 對應，絕無隱藏黑盒狀態；每次寫入變更均會產生結構化回執，支援一鍵「前往查看該設定」聚光燈定位核對，以及「撤回修改 / 快照恢復」。
- **微核心應用市集與按需插件生態（卸載即淨）**
  透過官方純白應用市集 [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.zh-HK.md) 按需安裝擴充插件，強制 SHA-256 完整性校驗；卸載後自動清理相關設定檔及背景服務，零殘留。

## 成蹊生態倉庫

| 倉庫 | 名稱 | 說明 |
| --- | --- | --- |
| [`getcairnos/router`](https://github.com/getcairnos/router) | **韌體與系統主倉** | 本倉庫：CairnOS（成蹊）AI 路由器韌體發佈、使用說明、常見問題及 Issue 回饋中心 |
| [`getcairnos/apps`](https://github.com/getcairnos/apps/blob/main/README.zh-HK.md) | **應用市集與插件生態** | 面向成蹊系統的官方純白應用市集索引及按需擴充插件生態 |
| [`getcairnos/desktop`](https://github.com/getcairnos/desktop) | **電腦助手** | 桌面端協同工具，支援區域網絡裝置快速探索及路由狀態聯動 |
| [`getcairnos/extension`](https://github.com/getcairnos/extension) | **瀏覽器插件** | 輕量級瀏覽器伴侶，一鍵檢視路由狀態並直達管理後台 |

## 快速上手

1. **硬體接線**：將寬頻數據機（光貓）或上級網絡線接入路由器 **WAN** 接口，電腦以網線接入任意 **LAN** 接口（配備無線硬體的機型亦可連接預設 Wi-Fi：`OpenWrt` / `OpenWrt-5G`，預設密碼 `12345678`）。
2. **登入管理後台**：於瀏覽器開啟路由器管理網址，完成管理員密碼設定及基本連線配置。
3. **開始使用**：在 WebUI 管理區域網絡裝置、配置多線路策略，或透過「AI 大管家」及「幫助與支援」快速展開日常排錯。

完整步驟及純有線／無線機型硬體差異說明請參閱：**[快速上手指南 (QUICK_START.md)](docs/QUICK_START.md)**。

## 韌體下載與版本發佈

所有正式版及測試版路由器韌體、SHA-256 校驗值及更新日誌均統一發佈於 GitHub Releases：

- **下載中心**：[`https://github.com/getcairnos/router/releases`](https://github.com/getcairnos/router/releases)

## 問題回饋與支援

如遇使用問題、新硬體適配需求或功能建議，歡迎透過以下途徑取得協助：

1. 先查閱 **[常見問題 (FAQ.md)](docs/FAQ.md)**，快速排解常見設定與網絡連線問題。
2. 如需回報 Bug，建議在路由器 WebUI 的 **「幫助與支援」** 頁面複製已脫敏的診斷摘要，再前往 **[GitHub Issues](https://github.com/getcairnos/router/issues)** 提交對應範本。

## 開源合規與第三方聲明

- 本項目嚴格遵守所採用開源元件之相應許可協議，並按規定提供完整開源合規聲明及 GPL 書面源碼要約範本，詳情請參閱 **[開源合規聲明 (OPEN_SOURCE_COMPLIANCE.md)](docs/OPEN_SOURCE_COMPLIANCE.md)**。
- 本系統內置之 IP 地理位置數據採用 DB-IP（CC BY 4.0 授權）：**IP Geolocation by DB-IP**。
