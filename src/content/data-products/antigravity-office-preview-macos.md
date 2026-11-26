---
title: "Antigravity Office 预览（macOS）"
description: "在 Mac 版 Google Antigravity 的项目文件树中点开 Word、Excel 或 PowerPoint 文件，即可在标签页里阅读文档、切换工作表或翻看幻灯片。"
type: "tool"
tags: ["macOS", "Antigravity", "Word", "Excel", "PowerPoint"]
version: "0.1.0"
lastUpdated: "2026-11-26"
downloadUrl: "https://github.com/NightSensingLab/antigravity-office-preview-macos/releases/download/v0.1.0/Office-Preview-macOS-0.1.0.zip"
documentation: "https://github.com/NightSensingLab/antigravity-office-preview-macos"
---

## 支持的文件

- **Word（`.docx`）** 可阅读正文、表格和内嵌图片。
- **Excel（`.xlsx`）** 可按工作表查看数据，公式显示文件中已保存的计算结果。
- **PowerPoint（`.pptx`）** 可逐页查看静态幻灯片。

插件在本机以只读方式渲染文档，单个文件上限为 **10 MiB**。

## 安装与使用

1. 在装有 **Google Antigravity 桌面应用 2.34.0 或更高版本**的 Mac 上，下载并解压本页的 ZIP 安装包，双击 `安装到 Antigravity.command`。插件会对当前用户的所有 Antigravity 项目生效。
2. 打开 **Customizations → Installed → Office 预览 → MCP**。看到 **1 tool enabled** 即可使用。若一直显示 **Starting...**，在插件菜单中点 **Disable**，再点 **Enable**。
3. 在项目文件树中点开 Office 文件，或按 **⌘P** 搜索文件名。安装包的 `test/fixtures/` 目录提供三种格式的示例文件。

此 macOS 版使用 Antigravity 的自定义文件预览接口实现，设计参考了 [Artriai 的 Windows 版 Office Viewer](https://github.com/Artriai/antigravity-office-viewer)。
