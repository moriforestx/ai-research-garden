---
title: "Imagine Before You Answer: Inference-Time Planning for Multi-Turn Dialogue"
type: paper
research_topic: "大型語言模型與自然語言處理 / LLM & NLP"
published_date: "2026-12-01"
organization: "arXiv"
source_url: "https://arxiv.org/abs/2612.02814"
date_collected: "2026-12-08"
date_updated: "2026-12-08"
tags:
  - ai
  - paper
---

# Imagine Before You Answer: Inference-Time Planning for Multi-Turn Dialogue

## 基本資訊

- 發布日期：2026-12-01
- 研究主題：大型語言模型與自然語言處理 / LLM & NLP
- 主要來源：https://arxiv.org/abs/2612.02814

## 概要

提出「想像對話規劃」，一種推理階段的多輪對話規劃方法，結合偏好神諭、LLM 使用者模擬器與對話層級價值函數。對每個候選回應，模型模擬未來 H 輪對話軌跡，以輪級偏好獎勵、終局對話分數或兩者結合評估，選擇預期目標最高的回應。在 PRISM 與 ColBench 基準上，證明對話前瞻能改善回應選擇，效果取決於規劃目標的選擇。

## 核心價值

首次將模型預測控制 (MPC) 原則引入 LLM 推理階段多輪對話規劃，解決單輪優化忽略長程對話結果的問題，為對話代理人提供可落地的前瞻機制。

## 應用情境與實務影響

適用於客服機器人、教育陪伴、程式設計助手等需長程規劃的對話系統；方法無需重新訓練模型，可直接套用於既有 RLHF 模型，部署門檻低。

## 補充細節

版本 v1 於 2026-12-01 提交 (arXiv:2612.02814v1)，屬 cs.CL、cs.AI、cs.LG、eess.SY 跨領域。採 CC BY-NC-ND 4.0 授權。作者：Fatemeh Fardno、Vishesh Prasad、Arindam Banerjee。

## 維護紀錄

- 收錄日期：2026-12-08
- 最後更新：2026-12-08
