---
title: "Does Reasoning Make Language Models Agree?"
type: paper
research_topic: "大型語言模型與自然語言處理 / LLM & NLP"
published_date: "2026-10-30"
organization: "Mila / UC Berkeley"
source_url: "https://arxiv.org/abs/2610.41691"
date_collected: "2026-12-09"
date_updated: "2026-12-09"
tags:
  - ai
  - paper
---

# Does Reasoning Make Language Models Agree?

## 基本資訊

- 發布日期：2026-10-30
- 研究主題：大型語言模型與自然語言處理 / LLM & NLP
- 主要來源：https://arxiv.org/abs/2610.41691

## 概要

Mila Gorecki 與 Moritz Hardt 於 2026/10/30 發表 arXiv:2610.41691v1，探討推理機制對語言模型一致性的雙重效應。研究區分「推理作為干預」與「推理作為觀察行為」：啟用推理會提升模型間一致性（跨 9 模型、2 開發商、 3 分類任務驗證），但誘發較長推理軌跡的個體樣本，反而獲得較不一致的跨模型預測。啟用推理也使個體結果集中於全數正確與全數錯誤兩極，導致所有模型同時誤判的比例上升 2.0–2.4 個百分點。

## 核心價值

首次量化推理對模型一致性的對向效應，揭示「要求推理更多」與「觀察到推理更久」在一致性上截然不同的含義，對多模型集成與可信度評估具核心啟示。

## 應用情境與實務影響

部署多模型系統時，單純啟用推理可提升共識，但需警惕高推理成本樣本的分歧風險；為安全關鍵應用設計一致性檢查機制時，應區分干預效應與觀察效應，避免誤讀推理長度作為可信度指標。

## 補充細節

作者隸屬 Mila / UC Berkeley（Moritz Hardt 實驗室）。分類 cs.LG、cs.AI、stat.ML。實驗涵蓋兩家開發商的九個模型，任務包含醫療診斷、內容審核與招聘決策三大分類場景。

## 維護紀錄

- 收錄日期：2026-12-09
- 最後更新：2026-12-09
