---
title: "OpenAI 釋出 GPT-Live-1.1 至 Live API，新增 Standby 模式降低靜音成本"
type: technical-development
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-11-19"
organization: "OpenAI"
source_url: "https://platform.openai.com/docs/changelog.md#december-2026"
date_collected: "2026-12-19"
date_updated: "2026-12-19"
tags:
  - ai
  - technical-development
---

# OpenAI 釋出 GPT-Live-1.1 至 Live API，新增 Standby 模式降低靜音成本

## 基本資訊

- 發布日期：2026-11-19
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://platform.openai.com/docs/changelog.md#december-2026

## 概要

OpenAI 官方平台變更日誌於 2026 年 11 月 19 日發布 GPT-Live-1.1 模型至 Live API（端點 v1/live/sessions）。GPT-Live-1.1 為全雙工即時語音模型，官方說明改善多語言發音、口音一致性與轉寫準確度，並支援以自然語言描述何時委派後端。同步推出 Standby 會話模式：靜音期間暫停推理、自動恢復，將閒置計費從 $0.05/分降至 $0.02/分。GPT-Live-1.1 自 10 月 15 日起已在 ChatGPT Voice 推出，此次為開放 API 存取。

## 核心價值

OpenAI 將新一代即時語音模型與省電待機模式正式開放給開發者，大幅降低語音代理應用的長時段運行成本，並提升多語言發音與轉寫品質。

## 應用情境與實務影響

語音代理開發者可立即在 Live API 使用 gpt-live-1.1 獲得更佳多語言表現；Standby 模式讓長時間待命的語音應用（如客服、助理）成本降低 60%；需注意 GPT-Live-1.1 與 1.0 有獨立併發限制。

## 補充細節

變更日誌條目日期：2026-11-19。模型 ID：gpt-live-1.1。端點：v1/live/sessions。功能：多語言發音/口音/轉寫改進、自然語言委派後端描述、Standby 模式（靜音暫停推理）。定價：Active $0.05/分、Standby $0.02/分（生效日 11/19）。系統卡發布於 2026-10-15（Deployment Safety Hub）。GPT-Live-1.1 Quip 為免費方案預設語音，不在 API 定價頁。

## 維護紀錄

- 收錄日期：2026-12-19
- 最後更新：2026-12-19
