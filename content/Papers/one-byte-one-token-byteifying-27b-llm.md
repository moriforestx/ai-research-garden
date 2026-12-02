---
title: "One Byte, One Token: Byteifying a 27B Hybrid-Attention LLM with Self-Generated Data"
type: paper
research_topic: "大型語言模型與自然語言處理 / LLM & NLP"
published_date: "2026-11-15"
organization: "Qwen / Alibaba Cloud (基座模型來源)"
source_url: "https://arxiv.org/abs/2611.13607"
date_collected: "2026-12-03"
date_updated: "2026-12-03"
tags:
  - ai
  - paper
---

# One Byte, One Token: Byteifying a 27B Hybrid-Attention LLM with Self-Generated Data

## 基本資訊

- 發布日期：2026-11-15
- 研究主題：大型語言模型與自然語言處理 / LLM & NLP
- 主要來源：https://arxiv.org/abs/2611.13607

## 概要

該論文探討將已訓練的 27B 子詞模型（Qwen3.8-27B，含 48 層 Gated DeltaNet 與 16 層全注意力）直接轉換為純位元級模型（一位元一 token），無需分塊結構或局部編碼器。將詞表從 248,320 縮減至 384，以自產生資料續訓 178.6 小時（8×H200）。結果顯示：在 MATH-500、HumanEval+、MMLU-Pro、非思考模式 GSM8K 上與原模型差距落在統計區間內；字元級任務（CUTE 75.2→84.0、EXECUTE-zho 81.6→93.9）顯著優於原模型；代價是吞吐量下降（中文字元/秒約 1/4、prefill 64K 位元慢 6.5 倍），並記錄四種位元模型失效模式及修正方法。

## 核心價值

證明大型混合注意力模型可在有限續訓預算下直接位元化，保留大多數能力並獲得字元級操作優勢，為多語言、無分詞器 LLM 研究提供實證基準。

## 應用情境與實務影響

適用於中文/多語言 LLM 部署、字元級推理任務、無分詞器架構研究；提供開源評測腳本、中文字符題集、判分與 bootstrap 代碼。

## 補充細節

作者團隊包含中英雙語完整論文。arXiv:2611.13607v2（v1 為 2026-11 提交）。模型架構：Qwen3.8-27B 基座，48 Gated DeltaNet + 16 全注意力層。續訓 FLOPs 約 1e21。開源資源：評測腳本、自建中文字符題集、判分/自助法代碼。

## 維護紀錄

- 收錄日期：2026-12-03
- 最後更新：2026-12-03
