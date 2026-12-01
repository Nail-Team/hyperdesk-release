<div align="center">

# HyperDesk

**低延迟、120Hz 高刷、端到端 10-bit HDR10 与加密直连的 P2P 远程桌面客户端**

[![Release](https://img.shields.io/github/v/release/Nail-Team/hyperdesk-release?label=最新版本&color=2563EB&style=flat-square)](https://github.com/Nail-Team/hyperdesk-release/releases/latest)
[![Platform](https://img.shields.io/badge/支持平台-Windows%20x64%20%7C%20Android%20ARM64-0EA5E9?style=flat-square)](https://github.com/Nail-Team/hyperdesk-release/releases/latest)
[![Refresh Rate](https://img.shields.io/badge/最高帧率-120Hz%20%C2%B7%20HDR10%20%C2%B7%20音频-10B981?style=flat-square)](#核心特性)
[![Downloads](https://img.shields.io/github/downloads/Nail-Team/hyperdesk-release/total?label=累计下载&color=6366F1&style=flat-square)](https://github.com/Nail-Team/hyperdesk-release/releases)

用手机或另一台电脑，随时直连你的 Windows 主机——流畅办公、远程游戏、声音同步与 HDR 色彩预览一步到位。

[官方网站](https://nail-team.github.io/hyperdesk-release/) · [立即下载](#立即下载) · [v2.0 架构升级](#v20-全新升级亮点) · [核心特性](#核心特性) · [快速上手](#快速上手) · [问题反馈](https://github.com/Nail-Team/hyperdesk-release/issues)

</div>

## 立即下载

前往 [Releases 最新版本页面](https://github.com/Nail-Team/hyperdesk-release/releases/latest) 获取 **v2.0.1** 客户端安装包，或点击下方直链下载：

| 平台 | 文件名 | 说明 | 下载 |
| :--- | :--- | :--- | :--- |
| **Windows 安装版（推荐）** | `HyperDesk-Setup-x64.exe` | 简体中文安装向导，主控 / 被控二合一，内置 120Hz 虚拟显示器驱动与后台系统服务（支持锁屏 / UAC 操作） | [下载安装版](https://github.com/Nail-Team/hyperdesk-release/releases/latest/download/HyperDesk-Setup-x64.exe) |
| **Windows 绿色免安装版** | `hyperdesk-desktop-win-x64.zip` | 解压即用，包含完整 Windows 桌面主控与被控端组件 | [下载绿色版](https://github.com/Nail-Team/hyperdesk-release/releases/latest/download/hyperdesk-desktop-win-x64.zip) |
| **Android 客户端** | `hyperdesk-android-arm64.apk` | 64 位安卓手机 / 平板 / 折叠屏控制端，支持硬件低延迟解码、AAudio 音频与多指手势 | [下载 APK](https://github.com/Nail-Team/hyperdesk-release/releases/latest/download/hyperdesk-android-arm64.apk) |

> **提示**：Windows 桌面版同时支持作为**被控端**（被其他设备远程控制）和**控制端**（远程控制其他主机），安装一个程序即可满足双向需求。

## v2.0 全新升级亮点

* **原生硬件编码引擎与自动回退**：直接调用 NVIDIA NVENC / AMD AMF / Intel QSV 原生硬件后端并支持显存零拷贝，驱动异常时自动无缝回退至系统 WMF 硬件编码；支持脏区域智能增量更新与静止画面 200ms 清晰度精修。
* **实时链路状态徽章与热切回**：远控界面实时展示当前处于 **P2P 直连** 或 **中继兜底** 状态，弱网走中继时后台持续探测直连可用性并自动无感热切回。
* **低延迟音频、独立光标与文件互通**：新增系统音频低延迟回传（Android AAudio / Windows WASAPI 渲染）、硬件光标分离零延迟显示，以及双向剪贴板与断点续传 P2P 文件通道。
* **端到端加密与弱网抗抖动升级**：全新 Protocol v2 采用 `X25519 + ChaCha20-Poly1305` 0-RTT 端到端加密与防重放保护；引入 Reed-Solomon 前向纠错与拥塞自适应码率（GCC ABR）。
* **Windows 后台系统服务（Session 0）**：安装版内置系统服务支持，可在 Windows 锁屏输密码、重启登录及管理员 UAC 弹窗界面持续操作，不再黑屏卡死。
* **全新客户端界面与自适应操控**：内置 MiSans 字体与右侧滑出亚克力实时控制抽屉；升级自适应虚拟鼠标、Windows 高 DPI 缩放适配，并确保断开连接瞬间秒级恢复物理显示器。

## 为什么选择 HyperDesk

| 常见远程桌面的痛点 | HyperDesk 的体验 |
| :--- | :--- |
| 画面经云端中继转发，延迟高、画质压缩严重 | 局域网 / IPv6 / UDP 打洞点对点直连，并支持 0-RTT 端到端加密与直连热切回 |
| 多数工具仅支持 30Hz 或 60Hz，操作拖影明显 | 支持 **30 / 60 / 90 / 120Hz** 高刷与可变帧率（VFR），高刷屏滑动与游戏丝滑跟手 |
| Windows 开启 HDR 后远程画面发白过曝 | 支持 **端到端 10-bit HDR10** 直出，SDR 设备自动高速色调映射，色彩还原准确 |
| 远程操作家里或办公室电脑时，旁人能看到屏幕 | 支持黑屏防窥与**虚拟超级屏**，物理显示器真正熄屏，并自动匹配高刷手机原生比例 |
| 锁屏或弹出 UAC 权限框时无法操作 | 安装版集成 Windows 系统服务，锁屏解锁与管理员弹窗均可顺畅控制 |

## 核心特性

* **高帧率与 10-bit HDR10 画质**
  * 原生动态调度 NVIDIA NVENC / AMD AMF / Intel QSV 硬件编码（带自动 WMF 回退），兼容 H.265、H.264 与 AV1。
  * Android 端采用低延迟硬件 `MediaCodec` 直出 `SurfaceView`，开启 HDR10 时自动切换高动态范围显示。
  * 内置四档清晰直观的码率预设：**标清（4M）/ 高清（12M）/ 原画（30M）/ 无上限（100M）**，并支持动态无感切换。
* **全套桌面级生产力体验**
  * **低延迟系统音频**：实时同步远程电脑声音，静音自动省流（DTX）。
  * **硬件光标分离**：光标形状与位置独立同步，消除远程鼠标拖影。
  * **双向剪贴板与文件传输**：跨端复制粘贴文字，并支持断点续传的 P2P 文件直传。
* **隐私防窥与虚拟超级屏**
  * 内置签名虚拟显示器驱动，开启虚拟超级屏后可将物理显示器真正熄屏，同时解锁手机原生比例与 120Hz 刷新率。
  * 断开连接瞬间立即还原原有显示拓扑，内置断连看门狗与紧急热键（`Ctrl+Alt+Shift+R`），杜绝黑屏风险。
* **原生多点触控与高效手势**
  * 支持 Windows 原生 10 点多点触控、精准触控板加速、自适应虚拟鼠标与 5 键鼠标操作。
  * 移动端支持双指纵横惯性滚轮、三指中键 / 任务视图 / 显示桌面 / 切换虚拟桌面，以及四指呼出键盘栏。

## 适用场景

* **移动办公**：出门在外用手机、平板或笔记本流畅操控家里 / 办公室的 Windows 主机，支持锁屏解锁与文件互通。
* **远程高刷游戏**：在 90Hz / 120Hz 高刷屏手机上以原生比例、低延迟声画同步游玩 PC 游戏。
* **设计与色彩预览**：借助高码率、静止帧精修与 HDR10 色彩链路随时查看桌面内容与设计稿。

## 快速上手

1. **在被控电脑安装 Windows 版**
   * 下载并运行 `HyperDesk-Setup-x64.exe`（或解压绿色版 `hyperdesk-desktop-win-x64.zip`）。
   * 按简体中文向导完成安装；如需使用物理熄屏、手机原生比例或锁屏远程解锁，安装时保持勾选虚拟显示器驱动与系统服务即可。
   * 启动 HyperDesk，登录后即可查看当前设备的连接信息。
2. **在手机或另一台电脑安装控制端**
   * **Android**：下载安装 `hyperdesk-android-arm64.apk`（如系统提示允许安装未知来源应用，点击允许即可）。
   * **Windows**：直接安装同一个 Windows 桌面版客户端。
3. **发起远程连接**
   * 在控制端输入目标设备信息完成配对，即可建立点对点加密低延迟连接；连接后可呼出右侧实时控制抽屉，随时查看直连/中继状态并调整帧率、码率档位、音频、触控模式与超级屏选项。

## 系统要求

| 平台 | 最低要求 | 推荐配置 |
| :--- | :--- | :--- |
| **Windows（被控端 / 控制端）** | Windows 10 64 位（x64） | Windows 10 / 11 64 位，支持硬件编码的独立显卡或核显（NVIDIA / AMD / Intel） |
| **Android（控制端）** | Android 8.0+，ARM64 架构设备 | Android 10+，支持 90Hz / 120Hz 高刷与 HDR 显示的手机、平板或折叠屏 |

## 问题反馈

使用过程中遇到任何问题或有功能建议，欢迎在 [Issues](https://github.com/Nail-Team/hyperdesk-release/issues) 中提交反馈，附上系统版本与问题描述将有助于更快定位。
