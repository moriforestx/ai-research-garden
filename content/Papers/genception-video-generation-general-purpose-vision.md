---
title: "GenCeption：Google DeepMind 以視頻生成預訓練統一六大視覺任務，實現單步前饋感知"
type: paper
research_topic: "電腦視覺 / Computer Vision"
published_date: "2026-07-15"
organization: "Google DeepMind"
source_url: "https://arxiv.org/abs/2607.09024"
date_collected: "2026-12-15"
date_updated: "2026-12-15"
tags:
  - ai
  - paper
---

# GenCeption：Google DeepMind 以視頻生成預訓練統一六大視覺任務，實現單步前饋感知

## 基本資訊

- 發布日期：2026-07-15
- 研究主題：電腦視覺 / Computer Vision
- 主要來源：https://arxiv.org/abs/2607.09024

## 概要

Google DeepMind 提出 GenCeption，將預訓練視頻擴散模型 (WAN 2.1, 14B) 轉化為單步前饋感知模型，統一處理深度、表面法線、相機位姿估計、表達引導分割、3D 關鍵點預測等六大任務。在匹配或超越專用 SOTA (DepthAnything3, SAM3, D4RT, VGGT-Omega 等) 的同時，僅需 1/7 到 1/500 訓練資料，並展現合成到真實的零樣本泛化與跨類別泛化。

## 核心價值

證明大規模文生視頻預訓練是通用視覺智能的關鍵催化劑；單步前饋架構讓生成主幹適用於即時機器人感知。

## 應用情境與實務影響

為具身 AI、自駕、機器人提供單一高效感知主幹；極高資料效率大幅降低標註成本；專案頁面、代碼與模型已開源。

## 補充細節

作者：Letian Wang, Chuhan Zhang, Rishabh Kabra 等（Google DeepMind, Oxford, 等）；arXiv:2607.09024 (2026-07 提交)；ECCV 2026 正式發表；專案頁：https://genception.github.io。

## 維護紀錄

- 收錄日期：2026-12-15
- 最後更新：2026-12-15
