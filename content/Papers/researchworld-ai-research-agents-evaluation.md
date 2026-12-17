---
title: "ResearchWorld：持久專案世界與可替換編碼代理的 AI 研究代理評估與優化環境"
type: paper
research_topic: "AI 代理人 / AI Agents"
published_date: "2026-12-06"
organization: "NeurIPS 2026"
source_url: "https://arxiv.org/abs/2612.09905"
date_collected: "2026-12-18"
date_updated: "2026-12-18"
tags:
  - ai
  - paper
---

# ResearchWorld：持久專案世界與可替換編碼代理的 AI 研究代理評估與優化環境

## 基本資訊

- 發布日期：2026-12-06
- 研究主題：AI 代理人 / AI Agents
- 主要來源：https://arxiv.org/abs/2612.09905

## 概要

ResearchWorld 提出一個事件驅動的研究環境，將持久的專案世界與八個狀態擁有的同儕角色從可替換的編碼代理工作者中解耦。透過檢查點分支交換工作者，可在不重跑整個專案的情況下測量局部角色表現與下游論文影響；優化器再從角色基準或世界軌跡蒸餾可遷移技能包並就地重新部署。在 10 個污染屏蔽的 NeurIPS 2026 任務上，ResearchWorld 在 Stanford Agentic Reviewer 上平均達源論文 1.08 倍分數（6.77），超越 EvoScientist（6.45）與 AI Scientist-v3（5.48）；以代碼與軌跡審計評審，對 Claude Sonnet 5.5 勝 9-1-0，對 GPT-6.2 Sol 勝 7-1-2。

## 核心價值

首創「持久世界 + 可替換工作者 + 檢查點交換 + 技能蒸餾」四位一體範式，解決 AI 研究代理的評估瓶頸：單軌管線難以歸因、修改元件需全量重跑、PDF 唯一評審忽略代碼缺陷。

## 應用情境與實務影響

為 AI 科學家系統（AI Scientist、EvoScientist 等）提供可直接複現的評估基建；技能包蒸餾機制讓單一代理也能受惠；開源軌跡、生成論文與代碼審計記錄可供社群驗證與二次開發。

## 補充細節

arXiv:2612.09905v1 [cs.AI] 提交 2026-12-06，v2 更新 2026-12-09。作者 Jieke Wu 等。八角色：idea、idea review、story、experiment、figure-and-table、paper、internal review、venue。基準任務從未公開 NeurIPS 2026 論文構建，時界代理屏蔽污染。評審雙軌：Stanford Agentic Reviewer（PDF）與多骨幹包審計（代碼+結果+軌跡）。

## 維護紀錄

- 收錄日期：2026-12-18
- 最後更新：2026-12-18
