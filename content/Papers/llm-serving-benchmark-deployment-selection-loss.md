---
title: "較廉價 LLM 服務基準會否誤導部署選擇？預註冊實證測試揭示扁平化風險"
type: paper
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-12-02"
organization: "Independent Research"
source_url: "https://arxiv.org/abs/2612.04608"
date_collected: "2026-12-14"
date_updated: "2026-12-14"
tags:
  - ai
  - paper
---

# 較廉價 LLM 服務基準會否誤導部署選擇？預註冊實證測試揭示扁平化風險

## 基本資訊

- 發布日期：2026-12-02
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://arxiv.org/abs/2612.04608

## 概要

針對 LLM 服務基準常將多呼叫應用扁平化為獨立請求的問題，作者提出「部署選擇品質」指標，區分分數保真度與實際部署決策損失。預註冊協議下，跨 2 個 7B 模型（Qwen、Mistral）、2 引擎、多延遲截止線，於 RTX A6000 實測 GSM8K 新題。發現扁平化導致 Qwen 部署在 vLLM/SGLang 上分別產生 23.8/30.8 個百分點的超額選擇損失（45.4 s 截止線），但平均傷害假設（>5 pp）於確認階段失效，探索性均值從 11.9 pp 縮至 4.2 pp；Mistral 則無顯著超額損失。

## 核心價值

首創 tie-aware excess selection loss 指標，量化基準扁平化對實際部署決策的風險；證實「分數相近」不等於「選擇無害」，呼籲以選擇損失跨截止線評估基準。

## 應用情境與實務影響

為 MLOps 團隊提供科學依據：選型時不可只看平均吞吐/延遲排行，須在業務 SLA 截止線下實測選擇損失；推動服務基準向「部署決策品質」演進。

## 補充細節

作者 Prashant Kumar Pathak。實驗設計：8 配置 × 多截止線 × 2 階段（探索/確認），冰凍協議避免 p-hacking。指標：tie-aware excess selection loss（平手感知超額選擇損失），比較基準推薦與 live-calibration replay 的部署差異。關鍵發現：(1) 扁平化在特定截止線下會誤導 Qwen 部署；(2) 確認階段平均效應顯著縮水，提醒單一基準不可過度解讀；(3) Mistral 在兩引擎皆無顯著超額損失，顯示模型特性影響基準可靠度。10 頁、5 圖，arXiv:2612.04608v1 (cs.PF)，提交 2026-12-02 20:38 UTC。

## 維護紀錄

- 收錄日期：2026-12-14
- 最後更新：2026-12-14
