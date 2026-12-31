<div align="center">
  <img src="assets/logo.png" alt="Routora Logo" width="108" height="108" />
  <h1>Routora</h1>
  <p><strong>轻量稳定的全平台跨境网络加速客户端 · Hysteria2 主线路 + VLESS REALITY 自动容灾</strong></p>
  <p>统一 sing-box 内核 · 打开即用 15 分钟体验 · macOS / Windows / Android / iOS 原生支持 · USDT (TRC20) 扫码秒开通</p>

  <p>
    <a href="https://ygroutora.com/">
      <img src="https://img.shields.io/badge/%E5%AE%98%E6%96%B9%E7%BD%91%E7%AB%99-ygroutora.com-1755cf?style=flat-square" alt="Official Site" />
    </a>
    <a href="https://ygroutora.com/download">
      <img src="https://img.shields.io/badge/%E5%AE%98%E7%BD%91%E4%B8%8B%E8%BD%BD%E9%A1%B5-Download-0e7a56?style=flat-square" alt="Download Page" />
    </a>
    <a href="https://github.com/ygbase/routora-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/ygbase/routora-releases?style=flat-square&color=1755cf&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&cacheSeconds=300" alt="Latest Release" />
    </a>
    <a href="https://github.com/ygbase/routora-releases/releases">
      <img src="https://img.shields.io/github/downloads/ygbase/routora-releases/total?style=flat-square&color=2563eb&label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&cacheSeconds=300" alt="Total Downloads" />
    </a>
    <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Android%20%7C%20iOS-111827?style=flat-square" alt="Platforms" />
    <img src="https://img.shields.io/badge/Built%20with-Rust%20%2B%20Tauri%202%20%2B%20Flutter-4b5565?style=flat-square" alt="Tech Stack" />
  </p>

  <p>
    <a href="https://ygroutora.com/download"><strong>立即下载</strong></a> ·
    <a href="#-下载安装">安装包说明</a> ·
    <a href="#-核心特性">核心特性</a> ·
    <a href="#-安装包校验">SHA-256 校验</a> ·
    <a href="#-常见问题">常见问题</a> ·
    <a href="#-问题反馈">问题反馈</a>
  </p>
</div>

---

## 📦 下载安装

前往 **[GitHub Releases 最新版本页面](https://github.com/ygbase/routora-releases/releases/latest)**，按设备系统选择对应安装包：

| 平台 | 适用设备 / 架构 | 推荐安装包 | 说明 |
| :--- | :--- | :--- | :--- |
| **macOS** | Apple Silicon（M1 / M2 / M3 / M4） | `Routora_*_aarch64.dmg` | 原生 Tauri 2 + `sing-box` 内核，支持系统代理与菜单栏常驻 |
| **Windows** | 64 位（Windows 10 / 11） | `Routora_*_x64-setup.exe` | NSIS 一键安装，内置独立系统隧道服务与 `sing-box.exe` |
| **Android** | Android 8.0 及以上（arm64） | `Routora-android-arm64-release.apk` | 原生 `VpnService` + `Libbox`，开箱直连 |
| **iOS** | iOS 16 及以上 | TestFlight / 企业直装 | 原生 `NEPacketTunnelProvider` + `Libbox` |

> [!TIP]
> 桌面端内置版本检查功能，发布新版本后客户端会自动提醒并引导至最新版本下载页。Routora 2.0 暂不提供 Linux 桌面端安装包。

---

## ✨ 核心特性

### 1. 打开即用，零注册门槛
- 首次启动自动获得访客编号（`RT-XXXXXXXX`）与 **15 分钟 / 1 GB** 体验额度，先测试真实速度与稳定性再决定是否绑定或续费。
- 绑定 **Google / GitHub / 邮箱验证码** 立即升级 **7 天 / 5 GB** 免费试用，并支持多设备登录与随时解绑管理。

### 2. 双协议智能容灾（Hysteria2 + VLESS REALITY）
- 默认优先 **Hysteria2**（端口跳跃 + Salamander 混淆），在跨境高延迟、弱网丢包环境下依然保持流畅。
- 当所在网络对 UDP 限速或阻断时，客户端自动无缝切换至 **VLESS REALITY** 备用线路，无需手动排查或导入订阅。

### 3. 全平台原生体验与一键测速
- 桌面端基于 **Rust + Tauri 2**，移动端基于 **Flutter + Libbox**，体积轻量、启动迅速、常驻内存占用低。
- 内置真实 TCP 节点一键测速，实时展示每个节点的毫秒级延迟与在线状态。

### 4. USDT (TRC20) 链上自动核账
- 客户端内置原生 **TRC20 收款二维码** 与唯一尾数金额识别，支持主流加密钱包直接扫码支付。
- 链上确认后自动发放流量配额并实时同步至全网节点，无需人工客服干预。

---

## 🔐 安装包校验

每次正式发布均附带 `SHA256SUMS.txt`，建议下载后在本地核对安装包完整性：

```bash
# macOS
shasum -a 256 -c SHA256SUMS.txt --ignore-missing

# Windows (PowerShell)
Get-FileHash .\Routora_*_x64-setup.exe -Algorithm SHA256
```

---

## ❓ 常见问题

<details>
<summary><strong>macOS 首次打开提示「已损坏，无法打开」或「无法验证开发者」？</strong></summary>

由于直装分发版本尚未走 Mac App Store 商店审核，macOS Gatekeeper 会拦截浏览器下载的应用。将 `Routora.app` 拖入「应用程序」后，在终端执行一行命令移除隔离属性即可正常打开：

```bash
xattr -cr "/Applications/Routora.app"
```
</details>

<details>
<summary><strong>Windows 安装时弹出 SmartScreen「Windows 已保护你的电脑」？</strong></summary>

点击弹窗中的 **「更多信息」→「仍要运行」** 即可继续安装。建议安装前先按上方命令核对 `SHA256SUMS.txt` 校验值。
</details>

<details>
<summary><strong>为什么客户端连接后自动切换到了 VLESS REALITY？</strong></summary>

部分校园网、公司内网或运营商网络会对 UDP 流量限速或阻断。Routora 在「自动优选」模式下探测到 Hysteria2 握手异常时，会自动回退到基于 TCP/TLS 的 VLESS REALITY 线路以保证稳定可用。
</details>

<details>
<summary><strong>USDT (TRC20) 付款后多久到账？</strong></summary>

请务必按客户端页面显示的 **精确含尾数金额**（例如 `3.0012 USDT`）通过 TRC20 网络转账，链上确认后通常在 1–2 分钟内自动到账生效；若超时未到账可在「套餐与订单」页点击刷新链上状态。
</details>

---

## 💬 问题反馈

使用过程中如遇客户端异常、节点线路问题或功能建议，欢迎在 **[Issues](https://github.com/ygbase/routora-releases/issues)** 提交反馈。

> 开源合规声明：Routora 客户端封装使用基于 GPLv3 协议的 `sing-box` / `libbox` 内核组件，本仓库仅分发客户端构建产物与校验信息。
