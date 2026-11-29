---
title: "CECAR：快取與專家協同感知路由，加速終端裝置 MoE LLM 推理，獲 NeurIPS 2026 接收"
type: paper
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-11-15"
organization: "多機構合作"
source_url: "https://arxiv.org/abs/2611.20119"
date_collected: "2026-11-30"
date_updated: "2026-11-30"
tags:
  - ai
  - paper
---

# CECAR：快取與專家協同感知路由，加速終端裝置 MoE LLM 推理，獲 NeurIPS 2026 接收

## 基本資訊

- 發布日期：2026-11-15
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://arxiv.org/abs/2611.20119

## 概要

針對資源受限裝置上大規模 MoE 模型部署不切實際的問題，論文提出三大關鍵觀察：(a) 即使在 Belady 最優策略下，快取命中率仍有根本上界；(b) 此上界不足以支撐低延遲終端推理；(c) 傳統基於二元快取存在性的快取感知路由會導致路由不穩定。據此提出 CECAR（Cache & Expert Co-Aware Routing），聯合考慮專家路由與快取管理，採用 ML 型快取策略預測各專家的預期再利用距離，優先路由並執行預測再利用距離較小的專家。在 Qwen3-30B-A3B 模型上，CECAR 在僅 16 GB VRAM 的消費級 GPU 上達到 12.5 tokens/s，非駐留專家從 SSD 取回，較傳統 MoE 推理加速 4.5 倍，甚至超越全模型駐留 DRAM 的基線解碼速度。代碼已開源。獲 NeurIPS 2026 主會接收。

## 核心價值

首次證明「專家路由與快取管理可聯合優化」，打破 MoE 終端部署的記憶體牆，讓 30B 級 MoE 模型在消費級 GPU 上實現實用化吞吐。

## 應用情境與實務影響

直接適用於手機、筆電、邊緣裝置上的 LLM 本地部署；可整合至 llama.cpp、MLC-LLM、vLLM 等推理引擎的 MoE 支援中。開源代碼與實驗配置便於產業界快速落地。

## 補充細節

arXiv:2611.20119，2026-11-15 提交。24 頁、5 圖、19 表。NeurIPS 2026 虛擬海報頁：https://neurips.cc/virtual/2026/poster/152287。作者團隊含 Cao、Luyang Niu、Yingsheng Zhang 等。基準模型：Qwen3-30B-A3B。硬體：消費級 GPU (16 GB VRAM) + SSD。

## 維護紀錄

- 收錄日期：2026-11-30
- 最後更新：2026-11-30
