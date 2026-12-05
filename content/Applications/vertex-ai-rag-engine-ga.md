---
title: "Vertex AI RAG Engine 正式上線：全託管 RAG 部署服務支援多模型、多向量庫彈性組合"
type: application
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-11-01"
organization: "Google Cloud"
source_url: "https://cloud.google.com/blog/products/ai-machine-learning/introducing-vertex-ai-rag-engine"
date_collected: "2026-12-05"
date_updated: "2026-12-05"
tags:
  - ai
  - application
---

# Vertex AI RAG Engine 正式上線：全託管 RAG 部署服務支援多模型、多向量庫彈性組合

## 基本資訊

- 發布日期：2026-11-01
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://cloud.google.com/blog/products/ai-machine-learning/introducing-vertex-ai-rag-engine

## 概要

Google Cloud 於 2026 年 11 月宣佈 Vertex AI RAG Engine 正式上線（GA），提供全託管的 RAG 實作與部署服務。支援任意架構組合：可自由選擇 Model Garden 中的 Gemini、Llama、Claude 等數百種 LLM，搭配 Pinecone、Weaviate、Vertex AI Vector Search 或全託管向量庫；內建智能分塊策略、可配置檢索參數、多引擎並行評估。服務隨需求自動擴縮容，並整合 Gemini Tool Calling 以便在推理時直接調用 RAG。

## 核心價值

首個雲原生、全託管且模型/向量庫無綁定的企業級 RAG 部署服務，將複雜的索引、檢索、生成基礎設施抽象為可組合 API，大幅降低生產級 RAG 上線門檻。

## 應用情境與實務影響

企業可在不管理底層向量資料庫與分塊管線的前提下，以統一 API 快速構建、評估、部署多租戶 RAG 應用；法務、金融、醫療等高合規場景受益於可審計的檢索鏈與私有資料隔離；開發者可直接在 Gemini 提示詞中掛載 RAG Engine 作為工具。

## 補充細節

發布於 Google Cloud 官方部落格，列於「What's new in AI infrastructure and orchestration in November」專區，日期可驗證為 2026-11 期間。核心功能：解析（多策略分塊）、檢索（多向量庫適配）、生成（Model Garden 百模型支援）、評估（多配置並行比較）、Gemini Tool 整合。計費：解析與固定分塊免費，嵌入/生成 token 計費，託管 Spanner 實例按小時計費。

## 維護紀錄

- 收錄日期：2026-12-05
- 最後更新：2026-12-05
