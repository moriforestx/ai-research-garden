---
title: "AgentWorld: Benchmarking Long-Horizon Collaboration of Multi-agent LLMs"
type: paper
research_topic: "AI 代理人 / AI Agents"
published_date: "2026-09-25"
organization: "多機構合作（UPenn 等）"
source_url: "https://arxiv.org/abs/2609.31590"
date_collected: "2026-12-09"
date_updated: "2026-12-09"
tags:
  - ai
  - paper
---

# AgentWorld: Benchmarking Long-Horizon Collaboration of Multi-agent LLMs

## 基本資訊

- 發布日期：2026-09-25
- 研究主題：AI 代理人 / AI Agents
- 主要來源：https://arxiv.org/abs/2609.31590

## 概要

Raphael Shu 等 10 位作者於 2026/09/25 發表 arXiv:2609.31590v1（COLM 2026 採披），推出 AgentWorld——首個專門針對長時程、多代理真實協作能力的基準測試。基準包含 100 个人工標註任務（含 100 擴增變體），涵蓋 8 大類別（戰鬥、製造、採集、交易、探索、生存、建造、協調），需 3–20 個異質角色代理在 MMORPG 沙箱中進行 25–55 輪黑盒協作，透過高階 API 工具抽象化底層控制。實驗測試 Gemini 3 Flash、Claude Haiku 4.5、GPT-5 Mini、DeepSeek R1-70B 四大前沿模型，最佳模型任務成功率僅 52.0%，因果協作效能（CCE）指標揭示不足 1/3 的代理行動真正因果貢獻於任務完成（最佳模型 CCE=0.320），系統性失敗模式包含通訊崩解、角色混淆、共享計劃跨輪維持失敗。全開源釋出環境、驗證器、評測腳本與標註平台。

## 核心價值

填補多代理評測中「長時程真實協作」的空白，引入 CCE 因果指標量化協作實質貢獻，揭示現有前沿模型在持續協調上的共同短板。

## 應用情境與實務影響

企業評估多代理架構可行性時，不再依賴短程或競爭型基準；研究者可用開源沙箱與 CCE 指標針對性改進通訊協議、角色一致性與長程規劃機制。

## 補充細節

作者單位涵蓋多所大學與研究機構（含 UPenn、Google DeepMind 等）。分類 cs.MA、cs.AI。程式碼與資料開源釋出。

## 維護紀錄

- 收錄日期：2026-12-09
- 最後更新：2026-12-09
