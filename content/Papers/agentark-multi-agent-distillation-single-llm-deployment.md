---
title: "AgentArk：將多代理智慧蒸餾至單一 LLM，實現高效推理部署"
type: paper
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-11-19"
organization: "NeurIPS 2026 / AIFrontierLab"
source_url: "https://arxiv.org/abs/2602.03955v4"
date_collected: "2026-12-18"
date_updated: "2026-12-18"
tags:
  - ai
  - paper
---

# AgentArk：將多代理智慧蒸餾至單一 LLM，實現高效推理部署

## 基本資訊

- 發布日期：2026-11-19
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://arxiv.org/abs/2602.03955v4

## 概要

AgentArk 針對多代理系統（MAS）在實際部署時面臨的高推理成本與錯誤傳播問題，提出將多代理辯論的推理動態蒸餾進單一模型權重的框架。透過三層級蒸餾策略——推理增強 SFT（R-SFT）、推理軌跡資料增強（DA）、過程感知蒸餾（PAD）——將集體推理的計算負擔從推理期前移至訓練期。實驗顯示蒸餾模型在保持單代理推理效率的同時，展現多代理級別的推理、自我修正、魯棒性與泛化能力，並在多樣推理任務上超越基線。代碼開源於 GitHub（AIFrontierLab/AgentArk）。

## 核心價值

首個系統性研究「推理期→訓練期」計算轉移的多代理蒸餾範式，證明無需手工交互設計即可將 MAS 智慧內化為單模型隱式能力，直接解決生產環境部署的成本與穩定性痛點。

## 應用情境與實務影響

企業部署可直接採用蒸餾後的單一模型，無需編排多代理管線，大幅降低推理延遲與 GPU 成本；開源實作支援多種骨幹模型與任務，便於落地與二次開發。

## 補充細節

arXiv:2602.03955v4 [cs.AI; cs.MA]，v1 提交 2026-02-03，v4 更新 2026-11-19（Accepted by NeurIPS 2026）。作者 Yiqiao Jin 等（Georgia Tech 等機構）。三階段蒸餾：R-SFT 學習推理模式、DA 增強軌跡多樣性、PAD 對齊過程分布。評估涵蓋數學、邏輯、程式碼生成等推理基準；消融驗證各階段貢獻。

## 維護紀錄

- 收錄日期：2026-12-18
- 最後更新：2026-12-18
