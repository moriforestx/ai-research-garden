---
title: "Optimizing AI Inference Across the Deployment Stack"
type: paper
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-07-01"
organization: "作者隸屬機構見 arXiv 頁面（包含產業界研究人員）"
source_url: "https://arxiv.org/abs/2609.10550"
date_collected: "2026-12-10"
date_updated: "2026-12-10"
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

提出跨部署堆疊的統一推理優化分析框架，建立三層分類：模型層（量化、剪枝、蒸餾）、編譯器層（圖融合、佈局優化、核心自動調優）、系統策略層（動態批次、准入控制、記憶體分級）。將部署形式化為在準確率、延遲、吞吐、記憶體佔用、能耗上的約束多目標優化問題，分析具備 Pareto 單調性與尺度不變性的部署排序泛函。基於屋頂線模型與排隊模型揭示跨精度制約的記憶體頻寬瓶頸與負載下服務時間放大效應。提出證據協議區分測量、推導、解析三類聲明，要求報告硬體、軟體版本、批次語義、熱態。綜合邊緣（Jetson AGX Orin、五推理框架）、資料中心（A100/H100、三 LLM 服務引擎）、Llama-3.1 量化研究實證，證明部署結果由跨層交互決定，單層分析無法預測。最後給出約束感知選擇流程與開放問題（編譯-服務協同優化、跨硬體效能預測、能耗標準化報告）。

## 核心價值

首個系統性整合模型-編譯器-系統三層的推理部署分析框架，提供可操作的約束感知選擇流程與標準化證據協議，解決基準不可比的長期痛點。

## 應用情境與實務影響

為模型部署工程師提供跨層決策指南與可比較的評估規範；屋頂線與排隊模型可直接用於容量規劃；證據協議推動領域向可重現、可比較的基準邁進。程式碼與實驗資料見論文連結。

## 補充細節

作者：Tejinder Singh, John Pflueger, Jeebak Mitra, Robert Lincourt, Mitchell Markow, Bhavesh A. Patel 等。arXiv:2609.10550v1 [cs.SE] 2026-07-01 提交；cs.LG 交叉列表。29 頁、12 圖。關鍵字：AI inference、Deployment optimization、Inference compilers、Hardware acceleration、Serving systems、Roofline model。

## 維護紀錄

- 收錄日期：2026-12-10
- 最後更新：2026-12-10
