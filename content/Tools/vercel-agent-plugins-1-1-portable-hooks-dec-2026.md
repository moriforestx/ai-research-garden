---
title: "Vercel 推出 Agent Plugins 1.1：跨客戶端可移植 Hooks 標準"
type: tool
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-12-16"
organization: "Vercel"
source_url: "https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents"
date_collected: "2026-12-19"
date_updated: "2026-12-19"
tags:
  - ai
  - tool
---

# Vercel 推出 Agent Plugins 1.1：跨客戶端可移植 Hooks 標準

## 基本資訊

- 發布日期：2026-12-16
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents

## 概要

Vercel 官方更新日誌於 2026 年 12 月 16 日發布 Agent Plugins 1.1，引入可移植 Hooks 機制，讓插件作者能將技能說明、MCP 伺服器配置與可執行鉤子打包成單一跨客戶端插件格式。Hooks 可在工具調用後、會話開始、用戶提交提示、待決工具調用審查等節點執行，支援檢查、補充上下文、允許/拒絕工具調用、要求進一步工作等操作。1.1 版發布時已獲 ChatGPT/Codex、GitHub Copilot、Google Antigravity、Grok Build (原 Cursor)、Kiro 五大客戶端支援。並建立可移植工具描述層，統一不同客戶端的檔案編輯、Shell 命令、網頁抓取等操作表達。

## 核心價值

首個主流平台級的跨 AI 代理人客戶端插件互通標準，將技能、工具配置與運行時鉤子封裝為可攜包，解決團隊在多客戶端環境下共享編碼規範、自動檢查與合規流程的部署難題。

## 應用情境與實務影響

企業團隊可一次編寫插件，在 ChatGPT、Copilot、Grok Build 等主流客戶端統一套用代碼風格檢查、安全掃描、審計追蹤等鉤子邏輯；插件作者獲得標準化發布管道；客戶端開發者依規範實作即可接入生態。降低多客戶端協作的配置碎片化與維護成本。

## 補充細節

發布日誌：vercel.com/changelog/agent-plugins-1-1-brings-portable-hooks-to-agents（2026-12-16）。核心概念：Portable Hooks（可移植鉤子）、Portable Tool Profiles（可移植工具描述）、Shared Package Format（共享包格式）。支援鉤子類型：post-tool-call、session-start、prompt-submit、pre-tool-call-approval、pre-yield。合作夥伴：AWS Developers、GitHub、OpenAI Developers、SpaceX SI、Google DeepMind。官方 X 宣傳貼文：2026-12-16T21:28:23Z。規範站點提供插件作者指南、鉤子指南、客戶端實作指南、兼容列表。

## 維護紀錄

- 收錄日期：2026-12-19
- 最後更新：2026-12-19
