---
title: "JEPAGeneralist：以影片世界模型獎勵泛化動作條件潛在世界模型"
type: paper
research_topic: "電腦視覺 / Computer Vision"
published_date: "2026-12-08"
organization: "NeurIPS 2026"
source_url: "https://arxiv.org/abs/2612.19163v1"
date_collected: "2026-12-18"
date_updated: "2026-12-18"
tags:
  - ai
  - paper
---

# JEPAGeneralist：以影片世界模型獎勵泛化動作條件潛在世界模型

## 基本資訊

- 發布日期：2026-12-08
- 研究主題：電腦視覺 / Computer Vision
- 主要來源：https://arxiv.org/abs/2612.19163v1

## 概要

JEPAGeneralist 針對 JEPA 風格潛在世界模型的關鍵瓶頸：動作條件預測器通常僅在窄域具身資料集訓練，難以泛化。作者提出將大規模影片世界模型作為離線「動作相同」環境隨機化器，從生成的同動作軌跡中提取 patch-level 時序差分作為運動獎勵，僅監督動作誘導的動力學分量，而真實未來潛在向量錨定內容延續。推論階段完全保留在輕量潛在空間，無需影片生成或解碼。在 EgoDex（111 類別、102 未見類別）、BAIR 機器人推擠與 Physion 三大基準上，顯著提升潛在預測 MSE、動作敏感度、動作可恢復性與物理接觀讀出。

## 核心價值

展示如何以凍結影片世界模型提供離線運動獎勵，解耦「內容延續」與「動作動力學」，在不犧牲推理效率下大幅提升跨任務、跨具身、跨動作空間的泛化能力。

## 應用情境與實務影響

為機器人操作、自我監督視覺預測與具身 AI 提供可直接部署的輕量預測器架構；代碼即將釋出，運動獎勵銀行構建流程可複現於其他具身基準。

## 補充細節

arXiv:2612.19163v1 [cs.CV]，提交日期 2026-12-08，接受於 NeurIPS 2026（第 40 屆）。作者包含 Zhang Haichao 等人，專案頁面 https://www.zhanghaichao.xyz/GeneralistJEPA。評估指標涵蓋潛在 MSE、R@1、Shuffle、IDM-based action recoverability、contact readout。

## 維護紀錄

- 收錄日期：2026-12-18
- 最後更新：2026-12-18
