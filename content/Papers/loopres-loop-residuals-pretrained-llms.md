---
title: "LoopRes：以迴圈殘差釋放預訓練 LLM 潛能，2× 算力提升 29.1%"
type: paper
research_topic: "大型語言模型與自然語言處理 / LLM & NLP"
published_date: "2026-12-03"
organization: "National University of Singapore"
source_url: "https://arxiv.org/abs/2611.31094v3"
date_collected: "2026-12-14"
date_updated: "2026-12-14"
tags:
  - ai
  - paper
---

# LoopRes：以迴圈殘差釋放預訓練 LLM 潛能，2× 算力提升 29.1%

## 基本資訊

- 發布日期：2026-12-03
- 研究主題：大型語言模型與自然語言處理 / LLM & NLP
- 主要來源：https://arxiv.org/abs/2611.31094v3

## 概要

研究提出 LoopRes，將預訓練 LLM 轉為迴圈架構時，透過「迴圈感知鍵值」與「殘差視窗」機制，讓每層能直接關注先前迴圈輸出，解決迭代輸出難以區分與過早收斂問題。實驗跨 3 模型家族、6 個預訓練主幹（1.7B–30B）、9 基準測試：2× 算力下 Qwen3-1.7B-Base 比 SFT 提升 29.1%，增益隨規模陡增，4B 迴圈模型超越 8B SFT 基線，並展現更優的測試時擴展曲線與長輸出 token 效率。

## 核心價值

證明「不增參數、僅微調」即可將靜態 Transformer 轉為高效迴圈模型，以極低成本獲 2–4× 算力當量增益，並打破模型尺寸與效能的線性綁定。

## 應用情境與實務影響

部署端可直接套用於現有開源權重（Qwen、Llama、Mistral 等家族），無需從頭預訓練即獲得推理階段可控的算力–效能權衡；對邊緣裝置、長上下文推理、預算受限微調具高實務價值。

## 補充細節

作者團隊由 NUS（Yang You 實驗室）主導。核心創新：(1) Loop-aware keys：為每個迴圈分配可學習鍵值編碼結構身份，解決同層多次迭代輸出語意相近導致的注意力混淆；(2) Residual window W：限制每層僅關注最近 W 個迴圈，強制增量式建構，避免跳層與梯度稀釋。消融實驗證實兩機制缺一不可。基準涵蓋 MMLU、GSM8K、HumanEval、MBPP、BBH 等 9 項數學/程式/推理任務。v3 版於 2026-12-03 提交 arXiv（原 v1 2026-11-24）。程式碼將開源。

## 維護紀錄

- 收錄日期：2026-12-14
- 最後更新：2026-12-14
