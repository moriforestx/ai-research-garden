---
title: "Local-First RSI：在消費級 Apple Silicon 上實現 LLM 代理人的確定性驗證自我改進迴路"
type: paper
research_topic: "大型語言模型與自然語言處理 / LLM & NLP"
published_date: "2026-11-30"
organization: "arXiv (作者單位待確認)"
source_url: "https://arxiv.org/abs/2611.40944"
date_collected: "2026-12-07"
date_updated: "2026-12-07"
tags:
  - ai
  - paper
---

# Local-First RSI：在消費級 Apple Silicon 上實現 LLM 代理人的確定性驗證自我改進迴路

## 基本資訊

- 發布日期：2026-11-30
- 研究主題：大型語言模型與自然語言處理 / LLM & NLP
- 主要來源：https://arxiv.org/abs/2611.40944

## 概要

研究團隊提出 LDV-RSI，首個完全在消費級 Apple Silicon (M5 Max) 上運行的 LLM 代理人遞歸自我改進 (RSI) 迴路。使用 8B 開源模型作為提議者、4B 模型作為執行者，並以凍結的確定性驗證器（純函數、無模型 token 成本）作為保留/回滾閘門。在 9 次迴路運行中，通過閘門的運行相對基線提升 2.5-3.1 倍（0.650 → 1.6-2.0，oracle 上限 2.0），單次改進約 21 分鐘，零雲端調用。確定性閘門在 11 個誘餌測試中 0/11 被欺騙，顯著優於 LLM-judge 閘門（8/11 被欺騙）。

## 核心價值

打破 RSI 必須依賴雲端前沿模型與 LLM-judge 的假設，證明純本地、確定性驗證器可實現更安全、更廉價、無對抗脆弱性的自我改進；釋出純標準庫循環核心與統一記憶體約束下的預算核算。

## 應用情境與實務影響

為邊緣裝置、隱私敏感場景、離線環境下的代理人自我優化提供可行範本；消除雲端成本與延遲，降低 RSI 研究門檻；確定性閘門設計原理可推廣至其他本地優化任務。

## 補充細節

arXiv:2611.40944v1 [cs.LG]，2026-11-30 提交。實驗平台：Apple M5 Max（統一記憶體）。循環核心釋出為 pure-stdlib library。對比基線包括 SICA (SWE-bench 17%→53%)、Darwin Gödel Machine (20%→50%)。三組負面結果驗證確定性閘門的必要性。

## 維護紀錄

- 收錄日期：2026-12-07
- 最後更新：2026-12-07
