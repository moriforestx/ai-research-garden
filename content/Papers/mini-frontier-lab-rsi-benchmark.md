---
title: "Mini-Frontier-Lab：首個測量 AI 遞歸自我改進的前沿基準，最強代理僅 3.4% 通關率"
type: paper
research_topic: "AI 代理人 / AI Agents"
published_date: "2026-12-10"
organization: "Meta FAIR"
source_url: "https://arxiv.org/abs/2612.17333"
date_collected: "2026-12-14"
date_updated: "2026-12-14"
tags:
  - ai
  - paper
---

# Mini-Frontier-Lab：首個測量 AI 遞歸自我改進的前沿基準，最強代理僅 3.4% 通關率

## 基本資訊

- 發布日期：2026-12-10
- 研究主題：AI 代理人 / AI Agents
- 主要來源：https://arxiv.org/abs/2612.17333

## 概要

Meta FAIR 聯手 Stanford、UC Berkeley、Princeton、UW 發布 Mini-Frontier-Lab (MFL)，首個大規模測量遞歸自我改進 (RSI) 能力的基準。29 項長時程開放任務覆蓋預訓練、中訓、SFT、RL、RLHF 五階段，單任務跑單張 8-GPU 節點 (H100/H200) 3–14 小時，模型 9–36B 參數，採 vLLM/verl/SGLang 真實訓練棧。引入 chain-of-environments 機制：前一任務產出成下一任務輸入，模擬完整 R&D 閉環。8 款前沿模型測試，最佳 pass@1 僅 3.4%，full-loop 設定下 7 個代理從隨機權重啟動 54 小時皆無法解決 2,055 終端任務。開源 MIT 授權。

## 核心價值

將「AI 能否自動化 AI 研究」從口號轉為可量化、可複現、可追蹤的基準，確立 RSI 研究的公開標尺；揭示現狀與完全自主研發的巨大鴻溝。

## 應用情境與實務影響

為代理評測、自動化 ML 研發、AI 安全對齊提供統一測試床；任何實驗室可自行跑同樣 29 任務並對標，推動社群朝真正 RSI 邁進。

## 補充細節

第一作者 Jiacheng Zhu (Meta FAIR)，共 25 位作者含 Joseph E. Gonzalez、Matei Zaharia、Tri Dao、Naila Murray、Luke Zettlemoyer 等知名學者。任務分四類：模型/演算法、資料/環境、訓練系統、推理系統。Frontier bar 由人類專家設定。基準程式碼與環境開源，支援自帶代理評測。arXiv 提交日期 2026-12-10 (v1)。

## 維護紀錄

- 收錄日期：2026-12-14
- 最後更新：2026-12-14
