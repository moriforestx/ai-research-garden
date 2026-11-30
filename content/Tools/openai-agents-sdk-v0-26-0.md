---
title: "OpenAI Agents SDK v0.26.0 釋出：沙盒代理與即時追蹤增強"
type: tool
research_topic: "AI 代理人 / AI Agents"
published_date: "2026-11-24"
organization: "OpenAI"
source_url: "https://github.com/openai/openai-agents-python/releases/tag/v0.26.0"
date_collected: "2026-12-01"
date_updated: "2026-12-01"
tags:
  - ai
  - tool
---

# OpenAI Agents SDK v0.26.0 釋出：沙盒代理與即時追蹤增強

## 基本資訊

- 發布日期：2026-11-24
- 研究主題：AI 代理人 / AI Agents
- 主要來源：https://github.com/openai/openai-agents-python/releases/tag/v0.26.0

## 概要

OpenAI 於 2026-11-24 釋出 Agents SDK v0.26.0（Python），為輕量級多代理工作流框架的最新穩定版。此版本包含 Docker 掛載變更、自訂 Realtime 追蹤、MCP 元資料優先權、過濾歷史記錄於交接、沙盒指南中的可攜式連結與別名移動等功能。v0.24.0（10/15）已引入沙盒代理，提供受控工作區與可恢復執行；v0.25.0（11/18）為中間版本。框架四大核心原語：Agents、Handoffs、Guardrails、Tracing，支援 100+ 模型供應商、TypeScript 對等 API、語音代理。GitHub 釋出流程通過 `final-release-review` 技能驗證，標記為 GREEN LIGHT TO SHIP。

## 核心價值

OpenAI 官方輕量級代理框架持續快速迭代，v0.26.0 鞏固沙盒執行與可觀測性基礎設施，為生產級代理應用提供標準化、供應商中立的開發體驗。

## 應用情境與實務影響

開發者可透過 `pip install openai-agents==0.26.0` 立即升級，獲得改進的沙盒隔離、Realtime 追蹤客製化、MCP 整合穩定性；配合官方文檔遷移指南可平滑升級既有代理工作流。

## 補充細節

作者：OpenAI SDKs 團隊；倉庫：openai/openai-agents-python；授權：MIT；Python ≥3.10；TypeScript 對應版本 v0.22.0（2026-11-12）；PyPI：openai-agents；核心依賴：OpenAI Responses/Chat Completions API、可選 Redis 會話、Voice 群組。

## 維護紀錄

- 收錄日期：2026-12-01
- 最後更新：2026-12-01
