---
title: "NVIDIA NIM Tuning Delivers Up to 2x Throughput for Open Models"
type: technical-development
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-12-04"
organization: "NVIDIA"
source_url: "https://developer.nvidia.com/blog/nvidia-nim-tuning-delivers-up-to-2x-throughput-for-open-models"
date_collected: "2027-01-02"
date_updated: "2027-01-02"
tags:
  - ai
  - technical-development
---

# NVIDIA NIM Tuning Delivers Up to 2x Throughput for Open Models

## 基本資訊

- 發布日期：2026-12-04
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://developer.nvidia.com/blog/nvidia-nim-tuning-delivers-up-to-2x-throughput-for-open-models

## 概要

NVIDIA 於 2026 年 12 月 4 日發布技術部落格，宣佈透過代理式、測量閘控的 NIM 調優工作流，將開源模型在相同 GPU 上的輸出 token 吞吐量最高提升 2 倍。跨 37 個開源模型、58 個模型-GPU 組合（B200、H200、GB300 NVL72），幾何平均增益達 1.39x。優化涵蓋 KV cache 精度、批次大小、CUDA Graph、核心後端與推測式解碼，不變更模型權重或精度。

## 核心價值

純運行時配置優化即可大幅提升推理吞吐，降低部署成本；自動化調優工作流確保僅在同時擊敗基線與既有 NIM 設定檔時才出貨。

## 應用情境與實務影響

企業部署開源 LLM 時可直接套用經驗證的 NIM 設定檔，獲得更高吞吐與更低延遲，無需自行調優；支援 vLLM 等主流引擎替代方案。

## 補充細節

測試條件：平均 token 間延遲 ≤ 20 ms、相同模型權重、精度、GPU 拓撲與上下文長度。優化空間涵蓋 KV-cache dtype、批次策略、CUDA Graph 捕獲、核心選擇、推測式解碼。NVIDIA LLM NIM tuning 來自 2.1.6 版本；Certified NIM: LLM & VLM 收錄 37 模型。所有基準數據來自 NVIDIA 官方測試，發布於 2026-12-04 17:49 UTC。

## 維護紀錄

- 收錄日期：2027-01-02
- 最後更新：2027-01-02
