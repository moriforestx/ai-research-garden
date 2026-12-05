---
title: "Multimodal Knowledge Agent (MKA) 基準測試發布：評估代理人跨視覺複雜檔案的推理能力"
type: technical-development
research_topic: "AI 代理人 / AI Agents"
published_date: "2026-11-10"
organization: "Google DeepMind"
source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/multimodal-knowledge-agent-benchmark"
date_collected: "2026-12-05"
date_updated: "2026-12-05"
tags:
  - ai
  - technical-development
---

# Multimodal Knowledge Agent (MKA) 基準測試發布：評估代理人跨視覺複雜檔案的推理能力

## 基本資訊

- 發布日期：2026-11-10
- 研究主題：AI 代理人 / AI Agents
- 主要來源：https://blog.google/innovation-and-ai/models-and-research/gemini-models/multimodal-knowledge-agent-benchmark

## 概要

Google DeepMind 聯手 Artificial Analysis 於 2026-11-10 發布 MKA 基準測試，針對 AI 代理人在真實知識工作中跨藍圖、示意圖、試算表、簡報等視覺複雜多檔案進行多步推理與�出交付物的能力進行評估。基準包含 200 個多步任務，橫跨 10 大產業垂直領域與 83 項職業；每項任務配備專家撰寫約 70 條是/否評分規準（75% 事實正確性、25% 視覺設計）。所有模型在統一開源代理人執行器 Stirrup 中運行，相同工具、沙箱、回合預算；由非 Google 模型構建的自動評分器逐檔案渲染驗證，專家複核一致率 96%。Gemini 4 Carbon 於品質排名第二，成本為榜首模型 1/6。

## 核心價值

首個針對「視覺知識工作」端到端代理人能力的大規模基準，填補純文字 QA 與多模態理解之間的評估鴻溝；統一執行器與私有任務集設計有效防洩漏並確保可重現性。

## 應用情境與實務影響

企業可依 MKA 選型代理人模型；研究者獲得標準化評估代理人多檔案推理、工具鏈呼叫、長時程任務規劃的框架；10 組公開任務已上傳 Hugging Face 供即時測試。

## 補充細節

作者：Rohan Doshi、Ben Caine（Google DeepMind）。發布於 Google 官方部落格，日期可驗證為 2026-11-10。同日 Gemini 4 Carbon 正式上線。任務涵蓋：Business、Construction、Education、Engineering、Finance、Healthcare、Law & government、Logistics & mapping、Science、Software & data。執行環境：Stirrup harness、統一工具鏈、固定 turn budget。評分機制：自動評分器（外部模型）+ 專家抽樣複核。

## 維護紀錄

- 收錄日期：2026-12-05
- 最後更新：2026-12-05
