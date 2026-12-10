---
title: "OpenEuroLLM Prelude 9B 開源基礎模型釋出"
type: tool
research_topic: "大型語言模型與自然語言處理 / LLM & NLP"
published_date: "2026-12-03"
organization: "OpenEuroLLM Consortium"
source_url: "https://openeurollm.eu/prelude-9b"
date_collected: "2026-12-11"
date_updated: "2026-12-11"
tags:
  - ai
  - tool
---

# OpenEuroLLM Prelude 9B 開源基礎模型釋出

## 基本資訊

- 發布日期：2026-12-03
- 研究主題：大型語言模型與自然語言處理 / LLM & NLP
- 主要來源：https://openeurollm.eu/prelude-9b

## 概要

OpenEuroLLM 歐洲聯盟於 2026-12-03 釋出 Prelude 9B，為該聯盟首個官方模型。採密集 decoder-only 架構（參考 Qwen 3 9B 配置），約 9B 參數，於 Leonardo 超級電腦（CINECA）以 1,024 張 GPU 訓練約 10 兆 tokens，涵蓋 35 種語言，支援 256k context window。完整釋出權重、訓練資料、代碼、中間檢查點、W&B 訓練日誌與評測結果，採 Apache 2.0 授權。為基礎模型，未經指令微調與安全對齊。

## 核心價值

首個歐洲主導的完全開源基礎模型，連同訓練全棧（資料、代碼、日誌、檢查點）以 Apache 2.0 釋出，透明度極高。

## 應用情境與實務影響

為歐洲多語言下游微調提供乾淨、可審計的基礎模型；研究者可直接基於原始檢查點進行續訓或分析訓練動態。

## 補充細節

官方公告日期 2026-12-03。模型卡標示 knowledge cutoff 為 2025 年底。Hugging Face 模型頁面：OpenEuroLLM/Prelude-9B。後續 instruct 版本規劃於數週內釋出。

## 維護紀錄

- 收錄日期：2026-12-11
- 最後更新：2026-12-11
