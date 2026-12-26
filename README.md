<p align="center">
  <img src="./assets/im.png" alt="IM.codes Logo" width="64" />
</p>

<h1 align="center">AIDesk / AIDesk.to</h1>

<p align="center">
  <strong>Free, unthrottled 4K cross-platform remote desktop for Humans &amp; AI Agents</strong>
</p>

<p align="center">
  <a href="https://aidesk.to"><img src="https://img.shields.io/badge/Official-AIDesk.to-0ea5e9?style=flat-square" alt="AIDesk.to" /></a>
  <a href="https://im.codes"><img src="https://img.shields.io/badge/Powered%20by-IM.codes-38bdf8?style=flat-square" alt="Powered by IM.codes" /></a>
  <a href="https://github.com/im4codes/imcodes"><img src="https://img.shields.io/badge/Runtime-im4codes%2Fimcodes%20(BSL%201.1)-6366f1?style=flat-square" alt="Runtime License" /></a>
  <a href="https://aikvm.net"><img src="https://img.shields.io/badge/Companion-AIKVM.net%20BIOS%20KVM-34d399?style=flat-square" alt="AIKVM.net Companion" /></a>
  <a href="https://github.com/im4codes/remote-computer-use"><img src="https://img.shields.io/badge/RCU-Remote%20Computer%20Use-22d3ee?style=flat-square" alt="Remote Computer Use (RCU)" /></a>
</p>

<p align="center">
  <strong>English</strong> ·
  <a href="./docs/README.zh-CN.md">简体中文</a> ·
  <a href="./docs/README.zh-TW.md">繁體中文</a> ·
  <a href="./docs/README.ja.md">日本語</a> ·
  <a href="./docs/README.ko.md">한국어</a> ·
  <a href="./docs/README.es.md">Español</a> ·
  <a href="./docs/README.ru.md">Русский</a>
</p>

---

**AIDesk** ([**AIDesk.to**](https://aidesk.to)) is the built-in remote desktop and controlled-node layer of [**IM.codes**](https://im.codes). Control **Windows**, **macOS**, and **Linux** machines at **4K with no bandwidth throttling**, no public IP, no VPN, and no port forwarding — from any browser, desktop app, iPad, or iPhone, and directly from AI coding agents via **[RCU (Remote Computer Use)](https://github.com/im4codes/remote-computer-use)**. Pair it with [**AIKVM / AIKVM.net**](https://aikvm.net) ([`im4codes/aikvm`](https://github.com/im4codes/aikvm)) (`~$15 AIKVMbox`) for a full **OS-level + BIOS-level** two-layer control stack.

> **Portal Repository:** Documentation and landing page for AIDesk. Runtime code lives in [`im4codes/imcodes`](https://github.com/im4codes/imcodes) (`Source-available (BSL 1.1)`).

## Screenshots

| Multi-Host Desktop Wall (`aiDesk.to`, 4-host preview · up to 16) | Multi-OS Devices &amp; Controlled Nodes |
| --- | --- |
| ![aiDesk.to Desktop Wall](./assets/imcodes2.png) | ![AI Desk Devices](./assets/imcodes-nodes.png) |

| `aiDesk.to by IM.codes` Desktop Client | iPad &amp; Mobile Access |
| --- | --- |
| ![aiDesk.to Client inside AIKVM](./assets/aikvm-control-h264.png) | ![iPad View](./assets/imcodes-ipad2.png) |

*Mobile quick access preview:*

<p align="center">
  <img src="./assets/imcodes-m2.png" alt="AIDesk Mobile Access" width="320" />
</p>

## Core Features

- **Free &amp; Unthrottled 4K Streaming:** Smooth Windows / macOS / Linux remote desktop without artificial speed caps or paywalls.
- **No Public IP, VPN, or Port Forwarding:** Outbound NAT traversal lets you reach office, lab, and home machines anywhere.
- **Multi-Host Desktop Wall:** Monitor and switch across up to **16** live desktops side by side inside `aiDesk.to Desktop Wall`.
- **Cross-Device Access:** Control your fleet from **Web**, **Desktop App**, **iPad**, and **iPhone / Android**.
- **Built for AI Agents ([RCU](https://github.com/im4codes/remote-computer-use)):** Share controlled nodes with AI coding agents for GUI inspection, clicks, keyboard input, and verification workflows.
- **Two-Layer Pairing with AIKVM (`AIDesk × AIKVM`):** Combine **AIDesk** (OS-level 4K desktop &amp; controlled nodes) with [**AIKVM / AIKVM.net**](https://aikvm.net) ([`im4codes/aikvm`](https://github.com/im4codes/aikvm)) (`~$15 AIKVMbox` BIOS-level IP-KVM: up to **60Hz** native `1080p`/`720p` capture, WebRTC P2P/TURN, static `libjpeg-turbo` NEON, virtual ISO media, and ATX power control) for full coverage from UEFI boot to desktop automation.

## Official Downloads

### All-in-One Desktop App
- macOS (`.pkg`): [pc-app-mac](https://im.codes/api/downloads/latest/pc-app-mac)
- Windows (`.exe`): [pc-app-win](https://im.codes/api/downloads/latest/pc-app-win)

### Remote Desktop / Controlled Node Agent
- macOS Apple Silicon (`.pkg`): [desktop-mac](https://im.codes/api/downloads/latest/desktop-mac)
- macOS Intel (`.pkg`): [desktop-mac-intel](https://im.codes/api/downloads/latest/desktop-mac-intel)
- Windows (`.exe`): [desktop-win](https://im.codes/api/downloads/latest/desktop-win)
- Linux (`.deb`): [desktop-linux-deb](https://im.codes/api/downloads/latest/desktop-linux-deb)
- Linux (`.sh`): [desktop-linux-sh](https://im.codes/api/downloads/latest/desktop-linux-sh)

### Android APK
- APK (Google Play / FCM): [android-with-fcm](https://im.codes/api/downloads/latest/android-with-fcm)
- APK (No Google): [android-without-fcm](https://im.codes/api/downloads/latest/android-without-fcm)

## Companion: AIKVM (BIOS-level IP-KVM)

When a machine is offline at the OS level, stuck in UEFI/BIOS, or needs a fresh OS install via virtual ISO, pair AIDesk with [**AIKVM / AIKVM.net**](https://aikvm.net) ([`im4codes/aikvm`](https://github.com/im4codes/aikvm)) — powered by **AIKVMbox** (~$15 reference build, up to **60Hz** native `1080p`/`720p` capture, WebRTC P2P/TURN, static `libjpeg-turbo` NEON, virtual ISO, ATX power control; also compatible with One-KVM, PiKVM, NanoKVM, and JetKVM).

See [NOTICE.md](./NOTICE.md) and [LICENSE](./LICENSE) for repository scope and licensing.

---

<p align="center">
  <strong>Powered by <a href="https://im.codes">IM.codes</a></strong> ·
  <a href="https://aidesk.to">AIDesk.to</a> ·
  <a href="https://aikvm.net">AIKVM.net</a> ·
  <a href="https://github.com/im4codes/imcodes">Main Repo</a> ·
  <a href="https://github.com/im4codes/aidesk">im4codes/aidesk</a> ·
  <a href="https://github.com/im4codes/aikvm">im4codes/aikvm</a> ·
  <a href="https://github.com/im4codes/remote-computer-use">im4codes/remote-computer-use</a>
</p>
