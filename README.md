<p align="left">
  <img src="assets/routora-lockup-horizontal.svg" alt="Routora" height="72" />
</p>

# Routora 客户端发布中心

Routora 2.0 是一款专注稳定与低延迟的跨境网络加速客户端，采用统一 `sing-box` 内核，内置 **Hysteria2 主线路** 与 **VLESS REALITY 备用线路** 自动容灾切换，支持打开即用的 15 分钟体验与全平台原生客户端。

本仓库用于公开发布各平台官方安装包与 SHA-256 校验和。

## 官方下载

- 官网下载页：<https://ygroutora.com/download>
- 全部历史版本与校验文件：[GitHub Releases](https://github.com/ygbase/routora-releases/releases)

| 平台 | 分发格式 | 系统要求 |
| --- | --- | --- |
| macOS | `.dmg` 安装包（Apple Silicon / Intel） | macOS 13 及以上 |
| Windows | `.exe` NSIS 安装程序（64-bit，内置系统隧道服务） | Windows 10 / 11 (x64) |
| Android | `.apk` 直装包（VpnService + Libbox） | Android 8.0 及以上 |
| iOS | TestFlight / 企业分发 | iOS 16 及以上 |

> Routora 2.0 暂不提供 Linux 桌面端安装包。

## 安装包校验（SHA-256）

每次发布均附带 `SHA256SUMS.txt`，下载后可在本地核对文件完整性：

```bash
# macOS
shasum -a 256 -c SHA256SUMS.txt --ignore-missing

# Windows (PowerShell)
Get-FileHash .\Routora_*.exe -Algorithm SHA256
```

## 开源合规声明

Routora 客户端封装使用基于 GPLv3 协议的 `sing-box` / `libbox` 内核组件，本仓库仅分发客户端构建产物与校验信息。
