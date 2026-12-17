# Cudy TR3600 v1.0（BE3600 Wi-Fi 7）刷入成蹊 AI 路由器完整图文指南

本指南面向首次接触刷机的普通用户，全程配以实机截图，带你从 **Cudy TR3600 v1.0** 原厂系统出发，安全、稳妥地完成 **成蹊 AI 路由器** 的安装与初始化。

---

## 一、适用硬件与特性确认

开始前，请先确认你的设备机身底部铭牌或原厂后台显示为 **`TR3600 V1.0`**。

| 项目 | 硬件规格 / 特性说明 |
| :--- | :--- |
| **适用型号** | Cudy TR3600 V1.0（BE3600 双频 Wi-Fi 7 路由器） |
| **处理器** | MediaTek MT7987B 双核 2.0GHz（ARM64 / Cortex-A53） |
| **内存与闪存** | 512MB DDR4 内存 / 256MB NAND 闪存（空间充裕，运行插件与 AI 网关游刃有余） |
| **有线接口** | 双 2.5G 网口（2.5G WAN + 2.5G LAN）+ 多千兆 LAN 口 |
| **无线规格** | 双频 Wi-Fi 7（BE3600，2.4GHz + 5GHz） |
| **防变砖架构** | **原生 A/B 双系统槽位**，异常启动时具备自动回退机制，刷机容错率极高 |

> [!IMPORTANT]
> 请勿将本教程用于其他硬件版本（如非 `V1.0` 型号）或其他品牌机型，不同硬件的分区与驱动不通用。

---

## 二、刷前准备

1. **物理连接（强烈推荐有线直连）**
   - 用网线将电脑直接连接到路由器的 **LAN 口**（不要插在 WAN 口）。
   - 电脑网卡设置为「自动获取 IP 地址（DHCP）」。
   - **为什么推荐网线直连？** 刷入过渡固件后无线网络会自动重置，使用网线直连可以避免刷机中途 Wi-Fi 断开导致无法访问后台。
   - 请确保路由器供电稳定，**整个刷机过程中切勿断电或拔掉电源线**。

2. **下载 Cudy 官方签名 OpenWrt 过渡固件**
   - 官方下载地址：<https://www.cudy.com/cdn/shop/files/Develop_files_for_TR3600.zip>
   - 下载完成后解压压缩包，进入 `Intermediate firmware` 文件夹，找到文件：
     - `cudy_tr3600-v1-sysupgrade_260715.bin`
   - **SHA-256 校验值**（请务必核对一致后再刷入）：
     ```text
     ba259ec55c3bd8fcd4b34660e629ad9542c815ed2bb4ec57bef8ff977771df90
     ```
   - 校验命令参考：
     - **Windows (PowerShell)**：
       ```powershell
       Get-FileHash .\cudy_tr3600-v1-sysupgrade_260715.bin -Algorithm SHA256
       ```
     - **macOS / Linux**：
       ```bash
       sha256sum cudy_tr3600-v1-sysupgrade_260715.bin
       ```

3. **准备成蹊系统程序**
   - 从官方发布页下载对应 `linux/arm64` 架构的成蹊核心程序或一体 `sysupgrade` 固件：
     - [CairnOS Releases](https://github.com/getcairnos/router/releases)

---

## 三、完整 6 步图文刷机流程

### 第 1 步：首次进入原厂后台并核对硬件版本

1. 接通路由器电源，等待指示灯常亮稳定后，在浏览器地址栏输入原厂管理地址：
   - **`http://192.168.10.1`**
2. 首次打开会要求创建一个临时管理员密码（仅用于本次登录刷机，设一个好记的即可），点击登录。

![首次进入 Cudy TR3600 原厂后台设置临时密码](./images/01-stock-first-login.png)

3. 登录后会自动弹出快速配置向导，点击页面左下角的 **`Exit`** 直接跳过向导，进入主界面。
4. 进入 **`System Status`（系统状态）** 页面，确认右侧硬件信息显示为 **`HW: TR3600 V1.0`**。

![在原厂后台系统状态页核对 HW: TR3600 V1.0](./images/02-stock-system-status.png)

---

### 第 2 步：上传 Cudy 官方 OpenWrt 过渡固件

1. 在原厂后台顶部或左侧导航依次进入：**`General Settings` → `Firmware` → `Local Update`**。
2. 点击选择文件按钮，选中刚才解压并校验通过的过渡固件：
   - `cudy_tr3600-v1-sysupgrade_260715.bin`

![在原厂后台 Local Update 页面选择官方 OpenWrt 过渡固件](./images/03-stock-firmware-upgrade.png)

3. 确认上传并开始刷写。页面会显示固件写入与重启进度条，整个过程大约需要 **2～3 分钟**。

> [!WARNING]
> **切勿断电！切勿关闭路由器电源或拔掉网线！** 耐心等待进度条走完且路由器自动完成重启。

![原厂后台正在刷入过渡固件并等待重启](./images/04-stock-flashing-intermediate.png)

---

### 第 3 步：确认进入纯净 OpenWrt 25.12 底座

1. 路由器重启完成后，电脑会重新从 LAN 口获取到 `192.168.1.x` 网段的 IP 地址。
2. 在浏览器打开全新的 OpenWrt 后台地址：
   - **`http://192.168.1.1`**
3. 默认用户名为 `root`，**密码为空**，直接点击 **`Log in`** 即可进入纯净 OpenWrt 25.12 系统。

![重启后进入纯净 OpenWrt 25.12 登录页面](./images/05-openwrt-intermediate-login.png)

4. 你可以顺手在菜单中查看 **`System` → `Backup / Flash Firmware`** 页面。如果你持有成蹊官方打包的整机一体 `sysupgrade` 固件，后续也可以直接通过这里的 **`Flash image...`** 整机刷入或升级。

![OpenWrt 系统升级入口 Backup / Flash Firmware](./images/06-openwrt-flash-firmware.png)

---

### 第 4 步：通过 SSH 安装成蹊核心系统并初始化

在纯净 OpenWrt 25.12 底座上，使用终端（Windows PowerShell / Terminal、macOS 终端或任意 SSH 工具）连接路由器：

```bash
ssh root@192.168.1.1
```

> 首次连接若提示确认主机指纹，输入 `yes` 回车即可（默认 `root` 无密码）。

#### 4.1 停用原厂 LuCI 的 `uhttpd` 并安装成蹊核心服务

成蹊管理台默认接管 `80 / 443` 端口，因此先停用 OpenWrt 自带的 `uhttpd`，再将下载好的成蹊 `linux/arm64` 核心程序上传到路由器并启用 `cairn` 与 `cairn-watchdog` 服务：

```sh
# 1. 停用并禁用 uhttpd，释放 80 / 443 端口
/etc/init.d/uhttpd stop
/etc/init.d/uhttpd disable

# 2. 解压/安装成蹊核心包（以实际下载的安装包文件名为准）
# 例如通过 scp 上传至 /tmp 后解压安装并注册服务：
# /etc/init.d/cairn enable
# /etc/init.d/cairn-watchdog enable
# /etc/init.d/cairn start
# /etc/init.d/cairn-watchdog start
```

#### 4.2 配置统一默认双频 Wi-Fi

成蹊无线机型统一使用以下默认 Wi-Fi 参数，方便手机和电脑快速接入，默认密码见下表：

| 频段 | 默认无线名称（SSID） | 默认密码 | 加密方式 |
| --- | --- | --- | --- |
| 2.4 GHz | `OpenWrt` | `12345678` | WPA2-PSK (`psk2`) |
| 5 GHz | `OpenWrt-5G` | `12345678` | WPA2-PSK (`psk2`) |

默认密码是公开的，进入后台后请立即修改。也可在 SSH 中通过 UCI 确认或写入，把命令里的 `<你的 Wi-Fi 密码>` 换成你自己设的新密码：

```sh
uci set wireless.default_radio0.ssid='OpenWrt'
uci set wireless.default_radio0.encryption='psk2'
uci set wireless.default_radio0.key='<你的 Wi-Fi 密码>'
uci set wireless.default_radio0.disabled='0'

uci set wireless.default_radio1.ssid='OpenWrt-5G'
uci set wireless.default_radio1.encryption='psk2'
uci set wireless.default_radio1.key='<你的 Wi-Fi 密码>'
uci set wireless.default_radio1.disabled='0'

uci set wireless.radio0.disabled='0'
uci set wireless.radio1.disabled='0'
uci commit wireless
wifi reload
```

#### 4.3 （可选）修改路由器 LAN 管理网段

如果你的上级光猫或主路由已经占用了 `192.168.1.1`，建议将本机 LAN IP 改到其他网段（例如 `192.168.103.1`）。

> [!CAUTION]
> **OpenWrt 25.12 必看避坑**：使用 `uci` 修改 `network.lan.ipaddr` 时，**务必保留 `/24` CIDR 掩码后缀**！不要写成裸 IP（如 `'192.168.103.1'`），否则网络重载后可能因缺少子网掩码导致 LAN 口失联。

```sh
# 正确示例：务必保留 /24 后缀
uci set network.lan.ipaddr='192.168.103.1/24'
uci commit network
/etc/init.d/network reload
```

修改网段后，重新拔插一下电脑网线（或在 Windows 执行 `ipconfig /release && ipconfig /renew`），即可通过新地址访问。

---

### 第 5 步：首次登录成蹊管理台并解锁初始化

1. 在 SSH 中查看本机自动生成的初始设备码：
   ```sh
   cat /etc/cairn/initial-passcode
   ```
   终端会输出一串形如 `XXXX-XXXX-XXXX-XXXX` 的一次性初始设备码（每台设备独立随机生成，请妥善保管）。

2. 在浏览器打开成蹊管理台地址（未改网段为 `http://192.168.1.1`，改过网段则打开对应地址，例如 `http://192.168.103.1`）。
3. 输入刚才获取的初始设备码，阅读并勾选同意用户服务协议，点击解锁并完成管理员密码设置。

![成蹊管理台首次登录解锁界面](./images/07-cairn-first-login.png)

---

### 第 6 步：确认双频 Wi-Fi 7 就绪并完成联网配置

1. 解锁进入 **成蹊管理台总览**，即可看到系统健康评分、设备在线状态、CPU/内存负载与网络连通概况。

![成蹊 AI 路由器管理台总览界面](./images/08-cairn-dashboard-overview.png)

2. 点击左侧菜单 **「无线网络」**，确认 **2.4GHz（`OpenWrt`）** 与 **5GHz（`OpenWrt-5G`）** 双频 Wi-Fi 7 均已开启并正常工作，你可以按需在这里修改 Wi-Fi 名称、密码、信道与频宽。

![成蹊管理台无线网络设置页面确认双频 Wi-Fi 7 就绪](./images/09-cairn-wifi-settings.png)

3. 点击 **「网络向导」**，根据你的实际使用场景选择上网方式即可开始畅快体验：
   - **有线 WAN 接入**：光猫/宽带网线插入 2.5G WAN 口，支持自动获取 IP（DHCP）或宽带拨号（PPPoE）；
   - **手机热点 / 上级 Wi-Fi 中继（WISP）**：无网线环境下直接桥接手机热点或酒店/客厅 Wi-Fi 上网；
   - **USB 共享网络**：通过 USB 接口接入支持网络共享的手机或随身 Wi-Fi 设备。

---

## 四、常见问题与救砖 / 复位避坑

### 1. 修改 LAN IP 后无法访问后台怎么办？
- **最常见原因**：在 OpenWrt 25.12 中修改 `network.lan.ipaddr` 时漏写了 `/24` 子网掩码（正确写法：`uci set network.lan.ipaddr='192.168.103.1/24'`）。
- **处理方式**：
  1. 先确认电脑已重新获取 IP（拔插网线，或 Windows 运行 `ipconfig /renew`）；
  2. 如果依然无法获取 IP，可将电脑网卡手动设为同网段静态 IP（如 `192.168.103.10`，子网掩码 `255.255.255.0`）尝试 SSH 进入修复；
  3. 若仍无法连接，直接长按物理 `Reset` 键恢复出厂即可。

### 2. 刷入过渡固件重启后打不开 `http://192.168.1.1`？
- 请确认网线插在路由器的 **LAN 口** 而非 WAN 口；
- 部分电脑在路由器重启切换网段（从 `192.168.10.x` 变为 `192.168.1.x`）后不会立刻刷新 DHCP 租约，拔插一次网线或禁用再启用网卡即可恢复；
- 清除浏览器缓存或使用隐私/无痕窗口重新打开 `http://192.168.1.1`。

### 3. 如何物理恢复出厂设置？
- 在路由器通电且完全启动的状态下，用卡针或牙签**持续按住机身 Reset 复位孔约 10 秒**，待指示灯快速闪烁后松开。
- 等待路由器自动重启完成，所有网络与配置将恢复为 OpenWrt 初始状态（管理地址 `192.168.1.1`，默认 `root` 无密码）。

### 4. 关于原生 A/B 双系统槽位（防变砖机制）
- Cudy TR3600 v1.0 内置 **A/B 双固件分区（Dual Boot）**。
- 当你在新槽位刷入固件或升级系统时，如果因固件损坏、断电等异常导致连续多次启动失败，Bootloader 会自动切回上一个可正常启动的备用槽位，大幅降低常规折腾变砖的风险。
- 尽管有双槽位保护，**刷写固件期间仍应保持供电稳定，切勿人为断电**。

---

> 遇到其他问题？欢迎前往 [常见问题 (FAQ)](../../FAQ.md) 查看，或在 [GitHub Issues](https://github.com/getcairnos/router/issues) 提交反馈。
