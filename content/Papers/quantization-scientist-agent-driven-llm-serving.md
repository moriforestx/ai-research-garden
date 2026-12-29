---
title: "Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving"
type: paper
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-12-08"
organization: "未於摘要明確列出機構"
source_url: "https://arxiv.org/abs/2612.12957"
date_collected: "2026-12-30"
date_updated: "2026-12-30"
tags:
  - ai
  - paper
---

# Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving

## 基本資訊

- 發布日期：2026-12-08
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://arxiv.org/abs/2612.12957

## 概要

提出 QScientist，首個全自動 Agentic 框架，針對特定模型–硬體組合自主發現量化方案，並與底層 GPU Kernel 協同設計以充分發揮原生硬體指令（如 H200 INT8 dp4a、RTX PRO 6000 FP4 轉換指令）。無人介入下，4 小時探索即在相同下游精度條件下，於 RTX PRO 6000 超越 SoTA MACaQ 1.26×、於 H200 (vLLM) 超越 NVFP4 1.23×。持續跨多樣 GPU–模型對發現真正新穎的量化策略，展示自主 Agent 優化關鍵基礎設施（LLM Serving 量化）的 RSI（遞歸自我智慧）潛力。

## 核心價值

首個端到端 Agentic 量化發現框架，實現部署專用量化配方與 Kernel 協同設計，自動超越專家設計的 Pareto 前緣；為 LLM 推理部署提供免人工調優的自動化優化管線。

## 應用情境與實務影響

從業者可直接獲得特定部署環境的最優量化方案，無需依賴通用方案或昂貴手工協同設計；代碼與發現的量化策略可直接整合進 vLLM 等服務框架，大幅降低生產環境推理成本。

## 補充細節

作者：Jeffrey T. H. Wong、Cheng Zhang、Wayne Luk、Yiren Zhao。arXiv:2612.12957v1 提交於 2026-12-08（cs.AI）。實驗平台含 RTX PRO 6000、H200，服務框架 vLLM。基線含 MACaQ、NVFP4 等 SoTA 量化方法。屬 Agent-driven optimization 範疇。

## 維護紀錄

- 收錄日期：2026-12-30
- 最後更新：2026-12-30
