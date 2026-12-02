---
title: "在 2015 款 MacBook Pro 上安装 Omarchy 作为桌面环境"
description: "在旧 MacBook 上安装 Linux 桌面环境，配置常用工具和软件"
slug: Omarchy-on-macbook-pro-2015
date: 2026-12-01T20:00:00+08:00
featuredImage: "https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/20130489963fa0aefe67/2760891b414f8f0a0a54a9d61311e3386ff102d8dfdf78b3b750c9ad0a9e6e45.webp"
tags:
  - OS
  - Linux
  - Omarchy
  - AI
  - MacBook
categories:
  - 折腾
draft: false
weight: 1
---

很早之前就关注到了 Omarchy Linux，自己有使用感觉不错，但是没有完全在记得机器上安装和使用过，最近有时间在在自己的旧的笔记本上安装 Omarchy Linux，这篇文章主要介绍我安装 Omarchy 的历程。

<!--more-->

## 我的电脑信息

- **电脑**：MacBook Pro 2015 款 (8GB RAM + 512GB SSD)
- **操作系统**：[Omarchy Linux](https://omarchy.org/)，版本 4.5

## Omarchy Linux 是什么？

Omarchy 是 DHH 发起的 Linux 发行版，底层是 Arch Linux，桌面用 Hyprland 管理窗口，用 Quickshell 提供顶部状态栏、菜单和通知。安装好后就有一套配好的桌面和常用软件，包括浏览器 Chromium、编辑器 Neovim 和办公套件 LibreOffice。[Omarchy 官方手册](https://omarchy.org/manual/)

### 桌面布局与主题

桌面默认采用平铺布局。比如打开浏览器后再开一个终端，两个窗口会自动分屏。按 `Super + Space` 可以打开菜单，启动应用或改设置。4.5 版还可以用 `Super + L` 在平铺、滚动和浮动布局之间切换。浮动模式下，窗口可以自由重叠，桌面也会显示程序坞。[桌面操作指南](https://omarchy.org/manual/navigation/)

Omarchy 的主题会一起切换壁纸、终端配色、状态栏和通知样式。下图是 4.5 版自带的 Jade Horse 主题。[主题指南](https://omarchy.org/manual/themes/)

![Omarchy 4.5 的 Jade Horse 主题，编辑器、终端和文件管理器平铺在桌面上](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/20130489963fa0aefe67/cfabe22d014bdb3bfabf337d13faae4542aea75d845097695649bf7eb4888024.webp "Omarchy 4.5 的 Jade Horse 桌面主题（官方截图）")

### AI 助手集成

Omarchy 也把 Codex、Claude Code 和 OpenCode 等 AI 助手的启动入口做进了系统，首次运行会安装对应的命令行工具。选好默认助手后，按 `Super + ~` 就能从屏幕顶部拉出终端，随时打开或收起当前会话。[AI 助手使用指南](https://omarchy.org/manual/ai/) · [4.5 版更新说明](https://omarchy.org/news/2026/11/omarchy-4-5/#agent-upgrades)

![Omarchy 桌面上方的下拉式终端正在运行 AI 助手](https://raw.githubusercontent.com/shangzongyu/blog-image/main/posts/20130489963fa0aefe67/28f73d849bd493d5dfc5376a71c08f0a6b846b5a22eb378eb6c0c7f541d9c9d4.webp "运行 AI 助手的下拉式终端（官方截图）")

## 为什么选择 Omarchy

为什么选择这个系统，我也尝试了很多 Linux Distro，在 AI 时代这个 Omarchy 有些不一定，他类似于 AI Agent 的 OS，安装好后只需要把 Codex 之类的部署好，就可以通过 AI 来操作自己的机器。

## 用 Codex 修复 Wi-Fi

我安装之后最大的问题是就是没有 WIFI，我用的是 Codex，登录成功后，我就让 Codex 自己帮助我解决 WIFI 的问题，这个问题很容易就解决了，在没有 AI 之前，需要查找很多资料才能解决，效率真的是高。

正文截图和封面壁纸均来自 [Omarchy 4.5 官方发布说明](https://omarchy.org/news/2026/11/omarchy-4-5/)。封面壁纸《Liftoff》由 Tom Ballard 创作。

## 安装自己使用的软件

系统安装好后发现我常用的工具 `tree` 和 `ifconfig` 有缺失，需要安装：

```sh
sudo pacman -S tree
sudo pacman -S net-tools
```

### net-tools

`ifconfig` 由 `net-tools` 提供。Arch Linux 的 `net-tools` 包含以下 11 个命令。[Arch Linux 软件包文件列表](https://archlinux.org/packages/core/x86_64/net-tools/files/)

| 命令 | 用途 |
| --- | --- |
| `ifconfig` | 查看和配置网络接口与 IP 地址 |
| `netstat` | 查看网络连接、监听端口和协议统计 |
| `route` | 查看和修改路由表 |
| `arp` | 查看和修改 IPv4 地址与 MAC 地址的映射 |
| `ipmaddr` | 查看和管理多播地址 |
| `iptunnel` | 查看和管理 IP 隧道 |
| `mii-tool` | 查看和设置以太网链路的速率、双工模式和自动协商 |
| `nameif` | 根据 MAC 地址给网络接口改名 |
| `rarp` | 查看和管理反向 ARP 表 |
| `plipconfig` | 配置通过并口通信的 PLIP 接口 |
| `slattach` | 将串口用作 SLIP 等网络接口 |
