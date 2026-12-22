---
title: "Optimizing AI Inference Across the Deployment Stack"
type: paper
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-07-01"
organization: "作者團隊"
source_url: "https://arxiv.org/abs/2609.10550"
date_collected: "2026-12-23"
date_updated: "2026-12-23"
tags:
  - ai
  - paper
---

# Optimizing AI Inference Across the Deployment Stack

## 基本資訊

- 發布日期：2026-07-01
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://arxiv.org/abs/2609.10550

## 概要

研究者提出跨部署堆疊的統一推理優化分析框架，指出相同 ResNet-152 在 Jetson AGX Orin 上跨五大推理框架延遲相差 125 倍（TensorRT 2.3 ms vs ONNX Runtime 285 ms），準確度差 4.6 個百分點。建立三層分類：模型層（量化、剪枝、蒸餾）、編譯器層（圖融合、佈局優化、核心自動調優）、系統層（動態批次、准入控制、記憶體分層）。將部署形式化為多目標受限優化問題，引入具備 Pareto 單調性與尺度不變性的部署排序函數。

## 核心價值

首個跨堆疊統一分析框架，量化部署配置空間中 Pareto 最優解，為生產環境推理優化提供理論與實證依據。

## 應用情境與實務影響

ML 工程師可依框架系統化搜尋最優部署配置；雲端供應商優化服務層級；硬體廠商針對記憶體頻寬層級調優編譯器後端。

## 補充細節

arXiv:2609.10550v1，發布日期 2026-07-01。屬 cs.SE (Software Engineering) 分類。實驗涵蓋 TensorRT、ONNX Runtime、PyTorch、TVM、IREE 五大框架。Roofline 模型與排隊論模型分別解釋記憶體頻寬邊界與負載下響應時間放大效應。

## 維護紀錄

- 收錄日期：2026-12-23
- 最後更新：2026-12-23
