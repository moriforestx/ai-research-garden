---
title: "SFA: A Statistical Physics-Inspired Diffusion Transformer for Efficient and High-Quality Image Generation"
type: paper
research_topic: "電腦視覺 / Computer Vision"
published_date: "2026-11-01"
organization: "Peking University (北京大學)"
source_url: "https://arxiv.org/abs/2611.00027"
date_collected: "2026-12-30"
date_updated: "2026-12-30"
tags:
  - ai
  - paper
---

# SFA: A Statistical Physics-Inspired Diffusion Transformer for Efficient and High-Quality Image Generation

## 基本資訊

- 發布日期：2026-11-01
- 研究主題：電腦視覺 / Computer Vision
- 主要來源：https://arxiv.org/abs/2611.00027

## 概要

受統計物理中尺度自由定律啟發，提出 Scale-Free Attention (SFA)，以多尺度空間層級保留精細局部交互、將遠距區域以逐漸粗糙尺度摘要，達到 O(N log N) 前向與反向複雜度。Triton 實作在 262,144 tokens 達到 357.3× 前向、265.6× 反向加速（對比 FlashAttention）。從頭訓練 40 epochs PixelFlow 在 ImageNet 256×256 上，FID-50k 從 13.25 降至 12.51，超越全注意力與三種高效注意力基線；Stable Diffusion 3.5 Medium 替換注意力後保持生成品質。

## 核心價值

首個在擴散 Transformer 上同時實現亞二次複雜度、超越全注意力生成品質、且無額外參數/超參數的注意力機制；揭示預訓練模型注意力呈現冪律衰減（指數 1.414, R²=0.974）的物理關聯。

## 應用情境與實務影響

為高解析度圖像/視頻生成提供可直接替換的高效注意力模組；Triton 核心開源，可整合進現有 DiT 與 SD 架構大幅降低訓練與推理成本。

## 補充細節

作者：Zixuan Huang、Tianhao You、Guozhang Chen（北京大學）。arXiv:2611.00027v1 提交於 2026-11-01。在 ImageNet、FFHQ、Stable Diffusion 3.5 Medium 上實驗驗證。代碼與 Triton 核心已釋出。

## 維護紀錄

- 收錄日期：2026-12-30
- 最後更新：2026-12-30
