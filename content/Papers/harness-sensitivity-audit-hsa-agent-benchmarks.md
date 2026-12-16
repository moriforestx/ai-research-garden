---
title: "What Are We Actually Measuring? A Harness Sensitivity Audit (HSA) for Agent Benchmarks"
type: paper
research_topic: "AI 代理人 / AI Agents"
published_date: "2026-12-04"
organization: "Amazon"
source_url: "https://arxiv.org/abs/2612.06911"
date_collected: "2026-12-17"
date_updated: "2026-12-17"
tags:
  - ai
  - paper
---

# What Are We Actually Measuring? A Harness Sensitivity Audit (HSA) for Agent Benchmarks

## 基本資訊

- 發布日期：2026-12-04
- 研究主題：AI 代理人 / AI Agents
- 主要來源：https://arxiv.org/abs/2612.06911

## 概要

提出 Harness Sensitivity Audit (HSA)，一套可重用的協議，逐項改變 19 項代理器架構設定（七大類），並觀察任務成功率 (TSR) 與四大行為維度：路由、接地、驗證與恢復。在 SOP-Bench 上測試五大模型家族的 11 個模型，發現：代理在 94–100% 執行中填入無法得知的欄位值；30 個類似工具混入導致 TSR 下降最多 24pp；靜默空回傳使平均 TSR 從 64.4% 暴跌至 45.1%，20–40% 成功屬「幸運贏家」。簡短重查規則可回收 57–70% 瞬時空結果損失；棄權選項可減少自信錯答。HSA 揭露單一 TSR 指標無法捕捉的代理可靠性面向。

## 核心價值

首套系統性代理器架構敏感度審計協議，將評估從「最終答案正確率」推進至「行為可靠性多維度」，並提供可重放、可複現的實驗框架。

## 應用情境與實務影響

為代理基準測試、產品級代理可靠性驗證、CI/CD 整合提供標準化審計工具；揭露的重查與棄權機制可直接改善生產環境代理穩健度。

## 補充細節

v1 提交 2026-12-04，v2 更新 2026-12-08。作者：Rohith Nama 等（Amazon）。跨四基準與 τ²-bench 驗證效果隨任務與模型而異。代碼與實驗可重放。

## 維護紀錄

- 收錄日期：2026-12-17
- 最後更新：2026-12-17
