---
title: "BabelArena: A Large-Scale Multilingual Benchmark for LLM Agents"
type: paper
research_topic: "大型語言模型與自然語言處理 / LLM & NLP"
published_date: "2026-09-20"
organization: "作者隸屬機構見 arXiv 頁面"
source_url: "https://arxiv.org/abs/2609.23490"
date_collected: "2026-12-10"
date_updated: "2026-12-10"
tags:
  - ai
  - paper
---

# BabelArena: A Large-Scale Multilingual Benchmark for LLM Agents

## 基本資訊

- 發布日期：2026-09-20
- 研究主題：大型語言模型與自然語言處理 / LLM & NLP
- 主要來源：https://arxiv.org/abs/2609.23490

## 概要

提出 BabelFlow——一個基準通用的代理工作流，透過分析執行時依賴、協調結構保持翻譯、多層驗證與人工審查，將現有代理基準適配至新語言並保持任務與評估語義。以此構建 BabelArena：涵蓋 4 大基準族、13 個領域、23 種語言、702 個規範任務、16,146 個任務實例的大規模多語言代理基準。對五個前沿模型評估發現：無單一模型橫跨基準族佔優；低資源語言呈現獨特失敗模式（工具使用與控制流錯誤佔比較高），且 Token 消耗可達英文雙倍卻無對應互動長度增益，結構化輸出時語言一致性嚴重退化（多切向英文）。

## 核心價值

首個大規模、任務對齊、跨 23 語言的代理基準，配套 BabelFlow 適配流程，揭示低資源語言在工具使用、控制流、Token 效率與語言一致性上的系統性缺口。

## 應用情境與實務影響

為多語言代理研發提供標準化評測床，推動低資源語言代理可靠性研究；BabelFlow 可複用於其他基準的多語言擴展。程式碼與資料已開源。

## 補充細節

作者：Hui Dai, Lina Piao, Nick Merrill, Nadja Flechner, Ezra Karger, Haifeng Xu。arXiv:2609.23490v1 [cs.CL] 2026-09-20 提交；v3 於 2026-11-24 更新。基準族包含 VitaBench、DeepPlanning、τ³-Bench、ClawEval。評估模型涵蓋五大前沿模型（具體名稱見論文）。

## 維護紀錄

- 收錄日期：2026-12-10
- 最後更新：2026-12-10
