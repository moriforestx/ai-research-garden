---
title: "Objev：統一物件中心決策模型"
type: paper
research_topic: "電腦視覺 / Computer Vision"
published_date: "2026-12-01"
organization: "Fudan University"
source_url: "https://arxiv.org/abs/2612.04416"
date_collected: "2026-12-11"
date_updated: "2026-12-11"
tags:
  - ai
  - paper
---

# Objev：統一物件中心決策模型

## 基本資訊

- 發布日期：2026-12-01
- 研究主題：電腦視覺 / Computer Vision
- 主要來源：https://arxiv.org/abs/2612.04416

## 概要

Fudan 大學團隊於 2026-12-01 發表 Objev，一個統一的物件中心決策模型（arXiv:2612.04416）。模型將影像指稱、推理分割、影片軌跡選擇與物件關聯等任務統一為「在外部給定候選集上做二元決策」，單一前向傳遞即可對所有候選輸出機率。提供 0.8B、4B、9B 三種規模檢查點，基於 Qwen3.5 初始化，於 Objev-Bench 達 64.6% exact-set accuracy，gRefCOCO val 達 77.8 gIoU，超越 RAS-13B 的 68.9。同時釋出 Objev-Bench 基準與專案頁面。

## 核心價值

首個將多樣物件層級任務統一為候選決策的單一模型，參數效率高且推理快 2.2 倍。

## 應用情境與實務影響

適用於需要統一處理指稱、分割、追蹤與關聯的視覺語言系統，可減少部署多模型的複雜度。

## 補充細節

arXiv 提交時間為 2026-12-01T18:59:08 UTC。作者：Kaining Ying、Henghui Ding（Fudan University）。專案頁面、GitHub、Hugging Face 均已上線。模型權重開源可用。

## 維護紀錄

- 收錄日期：2026-12-11
- 最後更新：2026-12-11
