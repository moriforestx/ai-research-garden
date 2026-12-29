---
title: "Errors Have Dependents, Not Successors: Dependency-Preserving Repair for Verifier-Guided LLM Reasoning"
type: paper
research_topic: "大型語言模型與自然語言處理 / LLM & NLP"
published_date: "2026-12-07"
organization: "未於摘要明確列出機構"
source_url: "https://arxiv.org/abs/2612.10690"
date_collected: "2026-12-30"
date_updated: "2026-12-30"
tags:
  - ai
  - paper
---

# Errors Have Dependents, Not Successors: Dependency-Preserving Repair for Verifier-Guided LLM Reasoning

## 基本資訊

- 發布日期：2026-12-07
- 研究主題：大型語言模型與自然語言處理 / LLM & NLP
- 主要來源：https://arxiv.org/abs/2612.10690

## 概要

提出 SPLICE 修復機制：當驗證器拒絕 LLM 推理步驟時，傳統回溯會丟棄錯誤步驟之後的所有步驟，但許多步驟實際上不依賴該錯誤決策。SPLICE 僅移除錯誤決策及其「依賴錐」（讀取該決策的步驟），保留獨立步驟及其驗證結果，並可修訂任何被牽連決策而非僅最新決策。決策宣告讀寫關係，檢查失敗時免額外驗證成本即得衝突解釋（核心集），以「工作量/故障機率」比率規則選擇修訂目標，證明在合理假設下安全、完整、終止且期望修復成本最小。

## 核心價值

首個在驗證器引導 LLM 推理中實現「依賴而非後繼」修復的理論框架與實作，證明錐形修復保留驗證判定、比率規則最小化期望成本；Qwen2.5-7B 實驗達 73.6% 宏準確率，較衝突導向回跳高 5.9 分、少 35.9% tokens 與 36.5% 驗證器調用。

## 應用情境與實務影響

大幅降低 LLM 推理搜尋的 Token 成本與驗證器負載；可直接整合至現有結構化推理格式（如 CoT、Tree-of-Thought、程式碼生成），提升數學推理、程式合成等需驗證任務的效率。

## 補充細節

作者：Shiyu Xu 等。arXiv:2612.10690v1 提交於 2026-12-07。實驗任務含四項具認證檢查的基準、MATH-500、HumanEval。基線為 conflict-directed backjumping (CBJ) 與後綴重生。代碼與日誌已釋出。

## 維護紀錄

- 收錄日期：2026-12-30
- 最後更新：2026-12-30
