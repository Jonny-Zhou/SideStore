# SideStore

> SideStore 是面向非越狱 iOS 设备的*免系留、社区驱动*的第三方应用商店

> **Jonny 维护说明**：本仓为 [Jonny-Zhou](https://github.com/Jonny-Zhou) 维护的 SideStore fork。中文说明由 Jonny-Zhou 整理翻译；项目原作者与上游归属见上游仓库 [SideStore/SideStore](https://github.com/SideStore/SideStore)，许可证文件与版权声明保持原样。
> - Jonny's Apps 合并源：`https://raw.githubusercontent.com/Jonny-Zhou/Source/release/apps.json`
> - Jonny 的 AltStore fork：https://github.com/Jonny-Zhou/AltStore

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://makeapullrequest.com)
[![Nightly SideStore build](https://github.com/Jonny-Zhou/SideStore/actions/workflows/nightly.yml/badge.svg)](https://github.com/Jonny-Zhou/SideStore/actions/workflows/nightly.yml)
[![.github/workflows/beta.yml](https://github.com/Jonny-Zhou/SideStore/actions/workflows/beta.yml/badge.svg)](https://github.com/Jonny-Zhou/SideStore/actions/workflows/beta.yml)
[![Discord](https://img.shields.io/discord/949183273383395328?label=Discord)](https://dis.sidestore.io)

SideStore 是一款 iOS 应用，只用你的 Apple ID 就能把应用侧载到 iOS 设备上。SideStore 用你的个人开发者证书重新签名应用，再通过[专门设计的 VPN](https://github.com/jkcoxson/em_proxy) 让 iOS 完成安装。SideStore 还会在后台定期「刷新」你的应用，避免 7 天开发者周期到期失效。

SideStore 的目标是提供免系留的侧载体验。它是 [AltStore](https://github.com/Jonny-Zhou/AltStore) 的社区驱动 fork（上游原作：[rileytestut/AltStore](https://github.com/rileytestut/AltStore)），并已实现社区呼声最高的一些功能。

（欢迎贡献！🙂）

## 下载与软件源

- Jonny's Apps 合并源（可在 SideStore / AltStore Classic 中添加）：`https://raw.githubusercontent.com/Jonny-Zhou/Source/release/apps.json`
- 本仓问题反馈：https://github.com/Jonny-Zhou/SideStore/issues

## 系统要求
- Xcode 15
- iOS 14+
- Rustup（`brew install rustup`）

为什么要求 iOS 14？瞄准较新的 iOS 版本能加快开发进度——毕竟很少有开发者备着旧设备做测试。SwiftUI 支持好得多也印证了这一点，让我们能转向更现代的 UI 代码。
## 项目概览

### SideStore
SideStore 只是一个普通的沙盒化 iOS 应用。AltStore 应用 target 包含 SideStore 的绝大部分功能，包括通过 SideStore 下载、更新应用的全部逻辑。SideStore 大量使用多数 iOS 开发者熟悉的标准 iOS 框架与技术。

### EM Proxy
[EM Proxy](https://github.com/jkcoxson/em_proxy) 是 SideStore 标志性功能——免系留安装——的动力来源。它借助一款带额外 entitlements 的自制 App Store 应用（[LocalDevVPN](https://github.com/jkcoxson/LocalDevVPN)）为我们建立 VPN 隧道，让 SideStore 能使用 [Jitterbug](https://github.com/osy/Jitterbug) 的回环方法，且不需要付费开发者账号。

### Minimuxer
[Minimuxer](https://github.com/jkcoxson/minimuxer) 是能在 iOS 沙盒内运行的 lockdown muxer。它复刻 macOS 上 Apple 的 usbmuxd 协议来「发现」设备，并与设备端的 LocalDevVPN 交互。

### Roxas
[Roxas](https://github.com/rileytestut/roxas) 是 Riley Testut 的 AltStore 内部框架，用于其多个 iOS 项目，旨在简化 iOS 开发中的各种常见任务。

我们希望最终去掉对它的依赖，因为它给项目带来了不必要的 Objective-C。

## 贡献 / 编译说明

请看 [CONTRIBUTING.md](./CONTRIBUTING.md)（英文原文）。

## 许可证

本项目采用 **AGPLv3 许可证**。
