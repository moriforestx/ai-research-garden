---
title: "AWS SageMaker Studio 整合 HyperPod EKS 工作流"
type: application
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-12-07"
organization: "Amazon Web Services"
source_url: "https://aws.amazon.com/blogs/machine-learning/introducing-training-model-deployment-and-observability-capabilities-for-sagemaker-hyperpod-eks-in-sagemaker-studio/"
date_collected: "2026-12-11"
date_updated: "2026-12-11"
tags:
  - ai
  - application
---

# AWS SageMaker Studio 整合 HyperPod EKS 工作流

## 基本資訊

- 發布日期：2026-12-07
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://aws.amazon.com/blogs/machine-learning/introducing-training-model-deployment-and-observability-capabilities-for-sagemaker-hyperpod-eks-in-sagemaker-studio/

## 概要

AWS 於 2026-12-07 在 Machine Learning Blog 宣布，SageMaker Studio 新增對 HyperPod EKS 叢集的原生支援，將訓練作業提交、模型部署、失效診斷與優先級佇列管理整合進單一網頁介面。資料科學家可透過表單提交 PyTorch/Ray 分散式訓練、從 JumpStart/S3/FSx 部署模型、查看即時 Pod 指標與日誌（取代 Grafana/CloudWatch 切換）、於 Queue 分頁調整優先權，無需撰寫 Kubernetes manifests 或執行 kubectl。功能僅適用於 EKS 編排的 HyperPod 叢集，Slurm 編排不在支援範圍。

## 核心價值

消除大規模生成式 AI 訓練部署的 Kubernetes 操作門檻，以 Studio 統一開發體驗。

## 應用情境與實務影響

ML 平台團隊可降低資料科學家對 K8s 專業知識的依賴，加速從實驗到生產的迭代；企業可集中管控 HyperPod 算力資源與優先權。

## 補充細節

AWS Machine Learning Blog 發布時間 2026-12-07T21:22:00Z。功能於 HyperPod 支援的 EKS 區域可用，無額外定價（叢集費用依舊計算）。先決條件：現有 HyperPod EKS 叢集與 SageMaker Studio 域。相關文檔：SageMaker HyperPod in Studio documentation。

## 維護紀錄

- 收錄日期：2026-12-11
- 最後更新：2026-12-11
