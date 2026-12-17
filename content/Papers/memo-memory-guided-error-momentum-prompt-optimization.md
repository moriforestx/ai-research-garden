---
title: "MEMO：記憶引導的錯誤動量用於長上下文推理的提示優化"
type: paper
research_topic: "大型語言模型與自然語言處理 / LLM & NLP"
published_date: "2026-12-09"
organization: "NeurIPS 2026"
source_url: "https://arxiv.org/abs/2612.15968"
date_collected: "2026-12-18"
date_updated: "2026-12-18"
tags:
  - ai
  - paper
---

# MEMO：記憶引導的錯誤動量用於長上下文推理的提示優化

## 基本資訊

- 發布日期：2026-12-09
- 研究主題：大型語言模型與自然語言處理 / LLM & NLP
- 主要來源：https://arxiv.org/abs/2612.15968

## 概要

MEMO（Memory-Guided Error Momentum）針對長上下文推理中自動提示優化（APO）的核心難題：單次反思受限於隨機噪聲，且聯合處理多長上下文樣本成本極高。作者提出透過錯誤頻率記憶單元累積文字反饋，跨迭代聚合錯誤訊號並在後續反思中作為先驗知識；僅當徵錯誤超過預設頻率閾值才觸發提示更新，模仿梯度優化中的動量機制抑制樣本特有噪聲。在 LCR 基準 Oolong 上，MEMO 在多種骨幹模型上穩定超越既有 APO 方法，平均提升 1%-4%，消融實驗驗證關鍵組件有效性。

## 核心價值

將「動量」概念引入離散提示優化：以錯誤頻率記憶替代梯度累積，在不增加上下文長度、不聯合多樣本的前提下，以單樣本反思捕獲跨任務的系統性錯誤模式。

## 應用情境與實務影響

為長上下文任務（如程式碼生成、文檔問答、多跳推理）提供即插即用的提示優化增強；無需模型微調，相容現有 APO 流程（TextGrad、GEPA、MIPRO 等），推理階段零額外開銷。

## 補充細節

arXiv:2612.15968 [cs.CL]，提交日期 2026-12-09，接受於 NeurIPS 2026（TTCL workshop track）。作者未於摘要列出，NeurIPS 虛擬頁面為 https://neurips.cc/virtual/2026/165659。評估基準 Oolong 涵蓋多輪長上下文推理任務；對比基線含 TextGrad、MIPRO、GEPA。

## 維護紀錄

- 收錄日期：2026-12-18
- 最後更新：2026-12-18
