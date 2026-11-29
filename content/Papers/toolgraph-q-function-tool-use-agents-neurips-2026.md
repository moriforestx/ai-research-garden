---
title: "ToolGraph：將工具依賴圖作為 Q 函數，實現工具使用代理的測試時擴展，獲 NeurIPS 2026 接收"
type: paper
research_topic: "AI 代理人 / AI Agents"
published_date: "2026-11-16"
organization: "多機構合作"
source_url: "https://arxiv.org/abs/2611.20569"
date_collected: "2026-11-30"
date_updated: "2026-11-30"
tags:
  - ai
  - paper
---

# ToolGraph：將工具依賴圖作為 Q 函數，實現工具使用代理的測試時擴展，獲 NeurIPS 2026 接收

## 基本資訊

- 發布日期：2026-11-16
- 研究主題：AI 代理人 / AI Agents
- 主要來源：https://arxiv.org/abs/2611.20569

## 概要

論文提出 ToolGraph，將部署工具目錄的依賴結構編譯為有向加權圖，節點為工具及其介面，邊記錄工具間的輸入輸出依賴與實證支援。不同於既有作法僅用於檢索或路徑搜尋，ToolGraph 被重鑄為目標條件動作價值函數 Q(s,a,g)，透過三種估計器（實體集合動態規劃、GraphSAGE 蒸餾估計器、條件圖證據的 LLM 評分器）組合多步工具路徑為價值，再由 verbalizer 回饋給原代理保留最終決策權。在兩個工具使用基準、三種骨幹模型上，LLM 估計器比個性化 PageRank 檢索平均提升 8.3 分，純結構估計器則不及檢索基線。圖構建為一次性成本，論文單獨報告而非攤銷。獲 NeurIPS 2026 主會接收。

## 核心價值

首創將靜態工具依賴圖轉化為可組合的多步價值函數，證明「檢索結構 ≠ 價值結構」，為工具使用代理的測試時擴展提供理論與實證新基線。

## 應用情境與實務影響

適用於任何具備工具目錄的代理系統（如程式碼生成、資料分析、自動化運維）；圖構建與估計器可即插即用於既有 LLM 代理，無需微調模型參數。代碼與基準開源。

## 補充細節

arXiv:2611.20569，2026-11-16 提交。NeurIPS 2026 虛擬海報頁：https://neurips.cc/virtual/2026/161941。作者：Ke Shen, Ankita Bhaumik, Li Dong 等。兩大基準：API-Bank、ToolBench；三骨幹：GPT-4o、Claude-3.5-Sonnet、Llama-3.1-405B。

## 維護紀錄

- 收錄日期：2026-11-30
- 最後更新：2026-11-30
