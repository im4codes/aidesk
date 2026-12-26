<p align="center">
  <img src="../assets/im.png" alt="IM.codes Logo" width="64" />
</p>

<h1 align="center">AIDesk / AIDesk.to</h1>

<p align="center">
  <strong>面向人类与 AI 代理的免费、不限速 4K 跨平台远程桌面</strong>
</p>

<p align="center">
  <a href="https://aidesk.to"><img src="https://img.shields.io/badge/Official-AIDesk.to-0ea5e9?style=flat-square" alt="AIDesk.to" /></a>
  <a href="https://im.codes"><img src="https://img.shields.io/badge/Powered%20by-IM.codes-38bdf8?style=flat-square" alt="Powered by IM.codes" /></a>
  <a href="https://github.com/im4codes/imcodes"><img src="https://img.shields.io/badge/Runtime-im4codes%2Fimcodes%20(BSL%201.1)-6366f1?style=flat-square" alt="Runtime License" /></a>
  <a href="https://aikvm.net"><img src="https://img.shields.io/badge/Companion-AIKVM.net%20BIOS%20KVM-34d399?style=flat-square" alt="AIKVM.net Companion" /></a>
  <a href="https://github.com/im4codes/remote-computer-use"><img src="https://img.shields.io/badge/RCU-Remote%20Computer%20Use-22d3ee?style=flat-square" alt="Remote Computer Use (RCU)" /></a>
</p>

<p align="center">
  <a href="../README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.ru.md">Русский</a>
</p>

---

**AIDesk**（[**AIDesk.to**](https://aidesk.to)）内置于 [**IM.codes**](https://im.codes)，提供跨 **Windows / macOS / Linux** 的免费、不限速 **4K 远程桌面**与受控节点管理。无需公网 IP、VPN 或端口映射，即可通过浏览器、桌面端、iPad 和手机随时操控，并与 **AI [RCU (Remote Computer Use)](https://github.com/im4codes/remote-computer-use)**深度协同；可搭配 [**AIKVM / AIKVM.net**](https://aikvm.net) ([`im4codes/aikvm`](https://github.com/im4codes/aikvm))（`~$15 AIKVMbox`）构成 **OS 层 4K 远桌 + BIOS 层硬件 IP-KVM** 双层全链路控制。

> **仓库说明：** 本仓为 AIDesk 的文档与落地页入口仓。运行时代码位于 [`im4codes/imcodes`](https://github.com/im4codes/imcodes)（`Source-available (BSL 1.1)`）。

## 实机截图

| 多主机桌面墙（`aiDesk.to Desktop Wall`，4 机示例 · 最多 16 台） | 多系统设备与受控节点列表 |
| --- | --- |
| ![aiDesk.to Desktop Wall](../assets/imcodes2.png) | ![AI Desk Devices](../assets/imcodes-nodes.png) |

| `aiDesk.to by IM.codes` 客户端画面 | iPad 端访问 |
| --- | --- |
| ![aiDesk.to Client inside AIKVM](../assets/aikvm-control-h264.png) | ![iPad View](../assets/imcodes-ipad2.png) |

*手机端访问预览：*

<p align="center">
  <img src="../assets/imcodes-m2.png" alt="AIDesk Mobile Access" width="320" />
</p>

## 核心特性

- **免费不限速 4K 远桌：** 支持 Windows / macOS / Linux，无带宽限速与付费墙。
- **无需公网 IP / VPN / 端口映射：** 开箱即用的内网穿透，轻松连接办公室、机房与家用设备。
- **多主机桌面墙（Desktop Wall）：** 在 `aiDesk.to Desktop Wall` 中同时监控与切换最多 **16** 台主机画面。
- **全终端随时访问：** 支持 **Web 浏览器**、**桌面客户端**、**iPad** 及 **iPhone / Android**。
- **AI 代理原生控制（[RCU](https://github.com/im4codes/remote-computer-use)）：** 与 AI 编程代理无缝配合，进行界面查看、点击、输入与自动化验证。
- **与 AIKVM 双层协同（`AIDesk × AIKVM`）：** **AIDesk** 负责 OS 层免费 4K 远程桌面与受控节点；[**AIKVM / AIKVM.net**](https://aikvm.net) ([`im4codes/aikvm`](https://github.com/im4codes/aikvm))（`~$15 AIKVMbox` BIOS 级 IP-KVM）提供最高 **60Hz** 原生 `1080p`/`720p` 采集、WebRTC P2P/TURN、静态 `libjpeg-turbo` NEON、虚拟光驱 ISO 与 ATX 电源控制。

## 官方下载

### 桌面端一体包（PC App）
- macOS (`.pkg`): [pc-app-mac](https://im.codes/api/downloads/latest/pc-app-mac)
- Windows (`.exe`): [pc-app-win](https://im.codes/api/downloads/latest/pc-app-win)

### 远程桌面 / 受控节点端
- macOS Apple Silicon (`.pkg`): [desktop-mac](https://im.codes/api/downloads/latest/desktop-mac)
- macOS Intel (`.pkg`): [desktop-mac-intel](https://im.codes/api/downloads/latest/desktop-mac-intel)
- Windows (`.exe`): [desktop-win](https://im.codes/api/downloads/latest/desktop-win)
- Linux (`.deb`): [desktop-linux-deb](https://im.codes/api/downloads/latest/desktop-linux-deb)
- Linux (`.sh`): [desktop-linux-sh](https://im.codes/api/downloads/latest/desktop-linux-sh)

### Android APK
- APK（Google Play / FCM）: [android-with-fcm](https://im.codes/api/downloads/latest/android-with-fcm)
- APK（无 Google 服务）: [android-without-fcm](https://im.codes/api/downloads/latest/android-without-fcm)

## 搭配 AIKVM（BIOS 级 IP-KVM）

当目标主机处于 UEFI/BIOS、系统未启动或需要挂载虚拟 ISO 重装系统时，可搭配 [**AIKVM / AIKVM.net**](https://aikvm.net) ([`im4codes/aikvm`](https://github.com/im4codes/aikvm))（基于 **AIKVMbox** 约 $15，支持最高 **60Hz** 原生 `1080p`/`720p` 采集、WebRTC P2P/TURN、静态 `libjpeg-turbo` NEON、虚拟 ISO 与 ATX 电源控制，并兼容 One-KVM、PiKVM、NanoKVM、JetKVM）。

完整声明请参阅 [NOTICE.md](../NOTICE.md) 与 [LICENSE](../LICENSE)。

---

<p align="center">
  <strong>Powered by <a href="https://im.codes">IM.codes</a></strong> ·
  <a href="https://github.com/im4codes/imcodes">主仓</a> ·
  <a href="https://aidesk.to">AIDesk.to</a> ·
  <a href="https://aikvm.net">AIKVM.net</a> ·
  <a href="https://github.com/im4codes/aidesk">im4codes/aidesk</a> ·
  <a href="https://github.com/im4codes/aikvm">AIKVM</a>
</p>
