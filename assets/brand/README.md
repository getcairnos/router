# 成蹊 Cairn OS 品牌视觉资产规范（V2 · A2 黑金双材质）

本目录是 **成蹊 Cairn OS** 官方品牌视觉资产的**唯一正式真源（Single Source of Truth）**。路由器 WebUI、桌面助手、浏览器扩展、官网与 GitHub 仓库的视觉资产均由此处派生。

---

## 1. 图形结构（Cairn 叠石 · 通途之门）

主图形在 `512 × 512` 正方形网格内构建，由**三层五块**几何石块构成，意象融合 **Cairn（路标叠石）** 与 **成蹊（中轴通道）**：

- **顶层（冠石 / 琥珀金）**：单块八角切角横梁（`y: 84–177`），象征引领方向的灯塔与 AI 路由中枢。
- **中层（双柱 / 岩灰金属）**：左右对称圆角矩形（`x: 84–224` & `288–428`，`y: 205–307`，`rx=9`），中间留出 `64px` 通透中轴。
- **底层（双基座 / 深岩灰）**：左右切角底座（`y: 335–428`），与顶层外轮廓共同形成稳固的八角切角方印（Octagonal Squircle）。
- **App Icon 容器**：`512 × 512` 圆角底板（`rx=112`），图形标居中缩放 `0.88`（Favicon 版缩放 `0.92` 以提升小尺寸辨识度），外圈附 `4px` 8% 透明度描边。

---

## 2. 精准色值规范（A2 黑金双材质）

### 暗底版（Dark Theme，默认主视觉）
| 元素 | 渐变 / 色值 | 方向 / 说明 |
|---|---|---|
| 底板背景 (`a2-bg`) | `#22201E` → `#0C0B0A` | 左上至右下 (`88,24 → 424,488`) |
| 底板描边 | `#FFFFFF` (`opacity: 0.08`) | `stroke-width: 4` |
| 顶层冠石 (`a2-d-top`) | `#FEF08A` → `#FBBF24` (50%) → `#F59E0B` | 琥珀金高光渐变 |
| 中层双柱 (`a2-d-mid`) | `#E7E5E4` → `#A8A29E` | 暖银岩灰渐变 |
| 底层双基座 (`a2-d-bot`) | `#A8A29E` → `#78716C` | 沉稳岩灰渐变 |
| 横版中文「成蹊」 | `#FAFAF9` | 暖白纯色 |
| 横版几何「OS」 (`a2-os-dark`) | `#FEF08A` → `#FBBF24` (50%) → `#F59E0B` | 线框描边 `stroke-width: 18.5` |

### 白底版（Light Theme）
| 元素 | 渐变 / 色值 | 方向 / 说明 |
|---|---|---|
| 底板背景 (`a2-l-bg`) | `#FFFFFF` → `#F5F5F4` | 左上至右下 (`88,24 → 424,488`) |
| 底板描边 | `#1C1917` (`opacity: 0.08`) | `stroke-width: 4` |
| 顶层冠石 (`a2-l-top`) | `#F59E0B` → `#D97706` | 深琥珀金，确保白底高对比度 |
| 中层双柱 (`a2-l-mid`) | `#292524` → `#44403C` | 玄石炭黑渐变 |
| 底层双基座 (`a2-l-bot`) | `#44403C` → `#57534E` | 暖灰炭石渐变 |
| 横版中文「成蹊」 | `#1C1917` | 墨石黑纯色 |
| 横版几何「OS」 (`a2-os-light`) | `#F59E0B` → `#D97706` | 线框描边 `stroke-width: 18.5` |

### 单色版（Monochrome）
- `cairn-mark-mono.svg` 使用 `fill="currentColor"`，自动继承容器前景色；打印、激光雕刻、单色水印推荐 `#1C1917`（浅底）或 `#FAFAF9`（深底）。

---

## 3. 品牌命名与英文大小写规范

- **品牌主体名**：中文 **「成蹊」** / 英文 **`Cairn`**（严禁使用拼音 `Chengxi`）。
- **系统身份名**：
  - 品牌视觉 / 标题 / 产品文档推荐写法：**`成蹊 Cairn OS`** 或 **`成蹊 CairnOS`**（Logo 横版组合统一为「图形标 + 成蹊 + OS」）。
  - 英文大小写铁律：`C` 大写、`OS` 全大写（`Cairn OS` / `CairnOS`），严禁写作 `cairn os`、`CAIRN os`、`CairnOs`。
  - 技术标识符（GitHub 组织、包名、CLI、域名）：全小写 `getcairnos` / `cairnos` / `cairn`。
- **界面左上角角标**：统一为 **成蹊 `OS`**。

---

## 4. 文件清单与各端对应关系

| 文件 | 格式 / 尺寸 | 用途与对应端 |
|---|---|---|
| `cairn-icon-dark.svg` | SVG (`512×512`) | 暗底圆角主图标（官网、桌面端、应用商店、文档） |
| `cairn-icon-light.svg` | SVG (`512×512`) | 白底圆角主图标（浅色主题展示、白底宣传物料） |
| `cairn-mark-dark.svg` | SVG (`512×512`) | 暗底透明背景纯图形标（路由器 WebUI 深色主题顶栏、内联叠加） |
| `cairn-mark-light.svg` | SVG (`512×512`) | 白底透明背景纯图形标（路由器 WebUI 浅色主题顶栏、浅底文档） |
| `cairn-mark-mono.svg` | SVG (`512×512`) | 单色 `currentColor` 纯图形标（水印、系统托盘单色态、丝印） |
| `cairn-favicon.svg` | SVG (`512×512`) | 现代浏览器矢量 Favicon（路由器 WebUI、官网） |
| `cairn-logo-horizontal-dark.svg` | SVG (`824×344`) | 深色背景横版组合 Logo（GitHub README 暗色模式、深色页眉） |
| `cairn-logo-horizontal-light.svg` | SVG (`824×344`) | 浅色背景横版组合 Logo（GitHub README 亮色模式、浅色页眉） |
| `cairn.ico` | ICO（6 层：16/24/32/48/64/256） | Windows 桌面助手 (`cairn-host-helper`) 可执行文件与窗口图标 |
| `cairn-icon-dark-512.png` | PNG (`512×512`) | 高清通用应用图标（PWA、应用市场、社交媒体头像） |
| `apple-touch-icon-180.png` | PNG (`180×180`) | iOS / iPadOS 添加到主屏幕图标（官网与路由器 WebUI） |
| `favicon-16.png` / `32.png` / `64.png` | PNG (`16/32/64`) | 传统浏览器多尺寸 Favicon 回退 |
| `icon16.png` / `24.png` / `32.png` / `48.png` / `64.png` / `128.png` / `256.png` | PNG (`16–256`) | Chrome 浏览器扩展 (`manifest.json`) 与桌面托盘多尺寸图标 |
| `og-cover.svg` / `og-cover.png` | SVG / PNG (`1200×630`) | Open Graph 社交分享封面图（官网、GitHub Social Preview） |
| `previews/` | PNG | 各端实机效果验收截图归档（仅作参考，非分发资产） |
