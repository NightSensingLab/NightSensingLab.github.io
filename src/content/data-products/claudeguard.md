---
title: "ClaudeGuard（Claude 网络卫士）"
description: "面向 Claude Desktop 的 macOS 网络监测工具，可查看系统代理及 Clash／Mihomo 的连接状态，并在代理异常时暂停 Claude Desktop 或阻断其连接。"
type: "tool"
tags: ["macOS", "Apple Silicon", "Claude Desktop", "Clash", "Mihomo", "Swift"]
version: "1.0.0"
lastUpdated: "2026-12-12"
downloadUrl: "https://github.com/NightSensingLab/ClaudeGuard/releases/download/v1.0.0/ClaudeGuard-v1.0.0-macOS-arm64.zip"
documentation: "https://github.com/NightSensingLab/ClaudeGuard"
license: "MIT"
---

## 工具简介

ClaudeGuard 用于监测 Claude Desktop 的代理连接。它可查看系统代理和 Clash／Mihomo 的运行状态，并在代理中断等异常发生时，按设置暂停 Claude Desktop 或通过 macOS 的 `pf` 防火墙阻断连接，减少连接意外切换到直连的风险。

## 下载与使用

官网提供的 v1.0.0 安装包适用于 **Apple Silicon（ARM64）和 macOS 14 或更新版本**。下载后解压可获得 `ClaudeGuard.app`；启用 `pf` 防火墙守护组件需要管理员授权。安装说明和文件校验值见 [GitHub 发布页](https://github.com/NightSensingLab/ClaudeGuard/releases/tag/v1.0.0)。
