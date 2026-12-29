---
title: "IC-Atlas: Benchmarking AI Agents for Chip Design from Specifications to Physical Layout"
type: paper
research_topic: "AI 代理人 / AI Agents"
published_date: "2026-11-25"
organization: "未於摘要明確列出機構"
source_url: "https://arxiv.org/abs/2612.04375"
date_collected: "2026-12-30"
date_updated: "2026-12-30"
tags:
  - ai
  - paper
---

# IC-Atlas: Benchmarking AI Agents for Chip Design from Specifications to Physical Layout

## 基本資訊

- 發布日期：2026-11-25
- 研究主題：AI 代理人 / AI Agents
- 主要來源：https://arxiv.org/abs/2612.04375

## 概要

推出 IC-Atlas 基準，專為評估 AI Agent 在晶片設計全流程（規格至佈局）能力而設計。包含 24 項數位與 9 項類比任務，Agent 在 EDA 沙箱中探索微架構、類比拓撲、元件尺寸與實作流程，獨立評估器執行功能測試、電氣與物理檢查（數位含佈局後時序/功耗分析，類比含寄生參數萃取模擬）。提出 Optimization Trajectory Quality (OTQ) 指標，整合歸一化累積 CPU 工作量下的最佳驗證品質，並以歷史檢查點通過率折扣，獎勵更早改進與持續有效設計。396 次六 Agent 實驗顯示，25.0% 數位與 35.2% 類比最終提交通過驗證，成功案例透過架構與物理優化獲顯著增益。

## 核心價值

首個結合獨立物理驗證、交付設計品質與優化軌跡品質（OTQ）的晶片設計 Agent 基準；揭示跨階段交互、可行候選保留與故障修復為自主晶片設計核心挑戰。

## 應用情境與實務影響

為 AI 輔助 EDA、自主晶片設計提供標準化評估框架與公開基準；OTQ 指標可推廣至其他長時程優化 Agent 評估。代碼與基準已開源。

## 補充細節

作者團隊未於摘要明確列出機構。arXiv:2612.04375v1 提交於 2026-11-25。屬 cs.AR（硬體架構）類。基準含 33 項任務、六種基線 Agent、完整評估腳本與 EDA 沙箱環境。

## 維護紀錄

- 收錄日期：2026-12-30
- 最後更新：2026-12-30
