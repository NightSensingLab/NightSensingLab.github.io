---
title: "Formal Report Skill（中文正式报告生成）"
description: "面向 Google Antigravity 的中文正式报告生成 Skill。可将结构化材料排版为 A4 Word 文档，并按运行环境导出 PDF，支持三线表、可编辑公式和 Word 原生目录。"
type: "tool"
tags: ["Antigravity", "Agent Skill", "Word", "PDF", "Python"]
lastUpdated: "2026-12-12"
downloadUrl: "https://github.com/NightSensingLab/formal-report-skill/archive/refs/heads/main.zip"
documentation: "https://github.com/NightSensingLab/formal-report-skill"
---

## 工具简介

Formal Report Skill 适合将项目总结、技术说明等已有材料整理成版式统一的中文报告。封面、标题层级、图表题注和页码按同一套规则排版；表格采用三线表样式，公式可生成 Word 原生可编辑格式（OMML）。

## 安装与使用

- **在 Antigravity 中使用**：支持全局安装或单项目安装，具体路径和 Python 依赖见[仓库说明](https://github.com/NightSensingLab/formal-report-skill)。
- **独立生成 Word 文档**：可直接运行仓库内的 Python 脚本，根据 JSON 规格文件生成 `.docx`，仓库附有示例。
- **更新目录和导出 PDF**：Windows 上可用 Microsoft Word 自动刷新目录和页码并导出 PDF；macOS 上可用 Word 或 LibreOffice 导出 PDF，Linux 上可用 LibreOffice。
