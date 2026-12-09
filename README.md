<div align="center">

# HyperDesk

**低延迟、120Hz 高刷、端到端 10-bit HDR10 与加密直连的 P2P 远程桌面客户端**

[![Release](https://img.shields.io/github/v/release/Nail-Team/hyperdesk-release?label=最新版本&color=2563EB&style=flat-square)](https://github.com/Nail-Team/hyperdesk-release/releases/latest)
[![Platform](https://img.shields.io/badge/支持平台-Windows%20x64%20%7C%20Android%20ARM64-0EA5E9?style=flat-square)](https://github.com/Nail-Team/hyperdesk-release/releases/latest)
[![Refresh Rate](https://img.shields.io/badge/最高帧率-120Hz%20%C2%B7%20HDR10%20%C2%B7%20音频-10B981?style=flat-square)](#核心优势)
[![Downloads](https://img.shields.io/github/downloads/Nail-Team/hyperdesk-release/total?label=累计下载&color=6366F1&style=flat-square)](https://github.com/Nail-Team/hyperdesk-release/releases)

用手机或另一台电脑，随时直连你的 Windows 主机——流畅办公、远程游戏、扫码秒连、远程唤醒与高速文件传输一步到位。

[官方网站](https://remote.nailteam.cn/) · [立即下载](#立即下载) · [核心优势](#核心优势) · [为什么选择 HyperDesk](#为什么选择-hyperdesk) · [快速上手](#快速上手) · [版本更新](#版本更新) · [问题反馈](https://github.com/Nail-Team/hyperdesk-release/issues)

</div>

## HyperDesk 是什么

HyperDesk 是一款跨平台远程桌面客户端：用手机、平板或另一台电脑，直连你的 Windows 主机，办公、游戏、传文件都能做。

它和常见远程工具最大的不同是连接方式：优先走点对点直连，画面和操作数据不经过第三方服务器转发，延迟更低、画质更好；只有在直连实在打不通时，才临时走中继兜底，而且一旦直连恢复会自动无感切回。

Windows 版装一个程序就能既当被控端又当控制端，手机装个 APK 扫码就能连。

## 核心优势

### 画质与流畅度

* 最高 **120Hz 高刷**与可变帧率（VFR），高刷屏滑动与游戏丝滑跟手。
* 端到端 **10-bit HDR10** 直出，SDR 设备自动高速色调映射，不发白、不偏色。
* 原生硬件编码：NVIDIA NVENC / AMD AMF / Intel QSV，自动回退 WMF；支持 H.265、H.264 与 AV1。
* 四档码率预设：**标清（4M）/ 高清（12M）/ 原画（30M）/ 无上限（100M）**，弱网自动适配。

### 连接：直连优先，打不通再换路

* 局域网、IPv6、UDP 打洞点对点直连，不用服务器也能连。
* 打不通时走中继兜底（6 Mbps 上限），每 5 秒自动尝试无感切回直连。
* 弱网 VSync、抗丢包纠错与 443 加密通道兜底，复杂校园网、企业网也能稳住。

### 隐私与安全

* 端到端加密，画面和操作数据只在两端之间传输。
* 黑屏防窥与**虚拟超级屏**：物理显示器真正熄屏，旁人看不到，还能自动匹配高刷手机原生比例。
* 断开瞬间恢复原有显示拓扑，断连看门狗与紧急热键（`Ctrl+Alt+Shift+R`）双重兜底。
* 锁屏、UAC 弹窗也能直接远控：安装版集成 Windows 系统服务，动态安全桌面切换，带辅助链接防护（主线最新）。

### 生产力：不只是看屏幕

* **断点续传 P2P 文件传输**：跨端高速直传文件与中断续传；被控端收到文件时，桌面角落弹出 HUD 通知（主线最新）。
* **双向剪贴板**：跨端复制粘贴文字。
* **低延迟音频与独立光标**：实时回传系统音频（AAudio / WASAPI，静音省流），硬件光标分离消除拖影。
* **远程电源控制**：局域网唤醒（WOL）、远程重启与关机。

### 操控与多端体验

* **扫码秒连与设备管理**：手机扫码直连桌面端，内置设备详情页。
* Windows 原生 10 点多点触控、自然滚轮、自适应虚拟鼠标与实体键鼠直通；移动端支持双指纵横惯性滚轮、三指中键 / 任务视图 / 显示桌面 / 切换虚拟桌面，以及四指呼出键盘栏。
* **平板自适应布局与桌面端视觉统一（主线最新，未发版）**：平板左侧悬浮胶囊 Dock 与双栏布局、桌面端 1240px 统一网格、中性纯色视觉与安静动效、统一圆角层级。
* 悬浮控制球空闲时保持 HD 标识与圆形外观（主线最新）。

## 为什么选择 HyperDesk

| 常见远程桌面的痛点 | HyperDesk 的体验 |
| :--- | :--- |
| 画面经云端中继转发，延迟高、画质压缩严重 | 局域网 / IPv6 / UDP 打洞点对点直连，支持 0-RTT 加密、弱网 VSync 与 443 通道兜底 |
| 多数工具仅支持 30Hz 或 60Hz，操作拖影明显 | 支持 **30 / 60 / 90 / 120Hz** 高刷与可变帧率（VFR），高刷屏滑动与游戏丝滑跟手 |
| Windows 开启 HDR 后远程画面发白过曝 | 支持 **端到端 10-bit HDR10** 直出，SDR 设备自动高速色调映射，色彩还原准确 |
| 远程操作家里或办公室电脑时，旁人能看到屏幕 | 支持黑屏防窥与**虚拟超级屏**，物理显示器真正熄屏，并自动匹配高刷手机原生比例 |
| 锁屏、关机或弹出 UAC 权限框时无法操作 | 安装版集成 Windows 系统服务与 WOL 唤醒，支持远程开机、锁屏解锁与管理员弹窗操控 |

## 立即下载

前往 [Releases 最新版本页面](https://github.com/Nail-Team/hyperdesk-release/releases/latest) 获取 **v2.5.3** 客户端安装包，或点击下方直链下载：

| 平台 | 文件名 | 说明 | 下载 |
| :--- | :--- | :--- | :--- |
| **Windows 安装版（推荐）** | `HyperDesk-Setup-x64.exe` | 简体中文安装向导，主控 / 被控二合一，内置 120Hz 虚拟显示器驱动与后台系统服务（支持锁屏 / UAC / WOL 唤醒） | [下载安装版](https://github.com/Nail-Team/hyperdesk-release/releases/latest/download/HyperDesk-Setup-x64.exe) |
| **Windows 绿色免安装版** | `hyperdesk-desktop-win-x64.zip` | 解压即用，包含完整 Windows 桌面主控与被控端组件 | [下载绿色版](https://github.com/Nail-Team/hyperdesk-release/releases/latest/download/hyperdesk-desktop-win-x64.zip) |
| **Android 客户端** | `hyperdesk-android-arm64.apk` | 64 位安卓手机 / 平板 / 折叠屏控制端，支持硬件低延迟解码、AAudio 音频、扫码直连与多指手势 | [下载 APK](https://github.com/Nail-Team/hyperdesk-release/releases/latest/download/hyperdesk-android-arm64.apk) |

> **提示**：Windows 桌面版同时支持作为**被控端**（被其他设备远程控制）和**控制端**（远程控制其他主机），安装一个程序即可满足双向需求。

## 快速上手

1. **在被控电脑安装 Windows 版**
   * 下载并运行 `HyperDesk-Setup-x64.exe`（或解压绿色版 `hyperdesk-desktop-win-x64.zip`）。
   * 按简体中文向导完成安装；如需使用物理熄屏、手机原生比例或锁屏远程解锁，安装时保持勾选虚拟显示器驱动与系统服务即可。
   * 启动 HyperDesk，即可查看设备码、临时密码或点击「手机扫码」生成配对二维码。
2. **在手机或另一台电脑安装控制端**
   * **Android**：下载安装 `hyperdesk-android-arm64.apk`，可直接扫码或输入设备码连接。
   * **Windows**：直接安装同一个 Windows 桌面版客户端。
3. **发起远程连接**
   * 配对后即可建立端到端加密低延迟连接；远控中可呼出右侧实时控制抽屉，查看直连/中继状态并随时调整帧率、码率档位、音频、文件传输与超级屏选项。

## 版本更新

* **v2.5.1**：消除虚拟光标漂移，修复 5G 广域网 CWND 崩溃与 Intel Arc 编码器卡死；清理 Flutter 手势状态残留复位。
* **v2.5.2**：7 项审计修复，5G ABR 与路由重置调优，新增 FPS 模式与 120Hz 合并，广域网音频改为 24kHz 单声道。
* **v2.5.3**：修复 Windows 关闭/托盘 HWND 冻结，彻底消除虚拟/真实光标漂移。

> 服务域名已迁移至 nailteam.cn：信令 connect.nailteam.cn，官网 remote.nailteam.cn。

### v2.5.0 全新升级亮点

* **扫码直连、设备详情页与远程电源控制（WOL）**：Android 端新增相机扫码秒连电脑，设备列表升级详情视图，支持一键 **局域网唤醒（WOL）**、远程重启与关机。
* **断点续传 P2P 文件传输与双向剪贴板**：支持跨端高速直传文件与中断续传，搭配 Windows 端系统级加密凭据保护（DPAPI）与实体键鼠直通体验。
* **弱网 VSync、交织 RS-FEC 与 443 加密通道兜底**：新增广域网动态分辨率缩放、40ms 拥塞反馈控制、交织抗丢包纠错与 443 WSS 加密穿透通道，复杂校园网 / 企业网也能稳定直连或秒级无感切回。
* **原生硬件编码加固与 Intel Arc QSV 修复**：直接调用 NVIDIA NVENC / AMD AMF / Intel oneVPL(QSV) 原生硬件后端并支持自动回退，结合 Android MediaCodec 智能解码评分选型，大幅降低延迟与卡顿。
* **全新桌面壁纸卡片与移动端自然触控**：Windows 端新增桌面壁纸卡片与自然滚轮体验，移动端优化多指触控手势与实时直连 / 中继路径状态徽章。

## 系统要求

| 平台 | 最低要求 | 推荐配置 |
| :--- | :--- | :--- |
| **Windows（被控端 / 控制端）** | Windows 10 64 位（x64） | Windows 10 / 11 64 位，支持硬件编码的独立显卡或核显（NVIDIA / AMD / Intel） |
| **Android（控制端）** | Android 8.0+，ARM64 架构设备 | Android 10+，支持 90Hz / 120Hz 高刷与 HDR 显示的手机、平板或折叠屏 |

## 问题反馈

使用过程中遇到任何问题或有功能建议，欢迎在 [Issues](https://github.com/Nail-Team/hyperdesk-release/issues) 中提交反馈，附上系统版本与问题描述将有助于更快定位。
