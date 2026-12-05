---
title: "Sleep Framework：引入離線睡眠階段讓 LLM 持續學習並緩解災難性遺忘"
type: paper
research_topic: "大型語言模型與自然語言處理 / LLM & NLP"
published_date: "2026-10-27"
organization: "Google Research"
source_url: "https://research.google/blog/the-sleep-framework-a-new-way-for-llms-to-retain-knowledge-in-continual-learning"
date_collected: "2026-12-05"
date_updated: "2026-12-05"
tags:
  - ai
  - paper
---

# Sleep Framework：引入離線睡眠階段讓 LLM 持續學習並緩解災難性遺忘

## 基本資訊

- 發布日期：2026-10-27
- 研究主題：大型語言模型與自然語言處理 / LLM & NLP
- 主要來源：https://research.google/blog/the-sleep-framework-a-new-way-for-llms-to-retain-knowledge-in-continual-learning

## 概要

Google Research 於 2026-10-27 發表 Sleep Framework，仿照生物睡眠機制為 LLM 引入離線「睡眠階段」，包含記憶鞏固與做夢兩階段，使部署後模型能持續吸收新事實、增強推理並避免災難性遺忘。框架在固定架構下運作，睡眠期解鎖預分配的低秩 MoE 專家區塊，以自生成練習樣本更新權重，再重置臨時參數。實驗顯示於 10M-token BABILong 回憶、未見語言翻譯、知識注入與數學推理均有提升。

## 核心價值

首個在固定架構、無外部記憶體前提下實現 LLM 部署後持續學習的完整範式，以神經科學啟發的雙階段離線流程替代傳統微調/檢索增強路線。

## 應用情境與實務影響

為長期部署的專用模型（法律、醫療、程式碼助手）提供原生持續更新路徑；研究者可延伸 MoE 專家動態解鎖機制至多模態、工具使用等場景；奠基「模型自我演化」理論基礎。

## 補充細節

作者：Ali Behrouz、Vahab Mirrokni（Google Research），合著 Farnoosh Hashemi、Adel Javanmard。發表於 Google Research Blog，日期可驗證為 2026-10-27。對應 arXiv 論文 "Language Models Need Sleep"（2026-06 上線）。核心創新：離線鞏固將短時上下文蒸餾進低秩專家；做夢階段以合成資料自我蒸餾並經 RL 篩選。程式碼未公開發布。

## 維護紀錄

- 收錄日期：2026-12-05
- 最後更新：2026-12-05
