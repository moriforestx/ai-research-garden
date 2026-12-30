---
title: "阿里巴巴 Qwen 團隊釋出 Qwen4-35B-A3B：首個開放權重的 Qwen4 系列模型，支援 1M 上下文與多模態輸入"
type: technical-development
research_topic: "大型語言模型與自然語言處理 / LLM & NLP"
published_date: "2026-12-04"
organization: "Alibaba Qwen Team"
source_url: "https://huggingface.co/Qwen/Qwen4-35B-A3B"
date_collected: "2026-12-31"
date_updated: "2026-12-31"
tags:
  - ai
  - technical-development
---

# 阿里巴巴 Qwen 團隊釋出 Qwen4-35B-A3B：首個開放權重的 Qwen4 系列模型，支援 1M 上下文與多模態輸入

## 基本資訊

- 發布日期：2026-12-04
- 研究主題：大型語言模型與自然語言處理 / LLM & NLP
- 主要來源：https://huggingface.co/Qwen/Qwen4-35B-A3B

## 概要

阿里巴巴 Qwen 團隊於 2026 年 12 月 4 日在 Hugging Face 釋出 Qwen4-35B-A3B，為 Qwen4 系列首個開放權重模型，採 Apache 2.0 授權。模型採原生多模態混合專家架構，總參數 35B、每 token 活躍 3B，原生支援 1,048,576 tokens 上下文視窗，可處理文字、圖像與視訊輸入。

## 核心價值

首個將 1M-token 原生上下文與多模態 (文字/圖像/視訊) 輸入結合的開放權重 MoE 模型，且活躍參數僅 3B，可在 8GB GPU + 32GB RAM 消費級硬體上運行。

## 應用情境與實務影響

開發者可本地部署具備百萬級上下文的多模態模型，適用於長文件分析、程式碼庫理解、視訊內容問答等場景。Hugging Face、ModelScope 同步上線，transformers、llama.cpp、vLLM、SGLang、MLX、Ollama 首日支援。

## 補充細節

架構包含 35B 主參數 (3B active)、20B 每層 n-gram embedding table、2B Multi-Token Prediction (MTP) head。同步釋出 FP8 量化版 (Qwen4-35B-A3B-FP8)。官方基準宣稱 StealthMark 45.7，僅次於 Qwen3.8-27B。MTP 預測頭於 12 月 7 日更新，輸出速度提升 1.2-1.4 倍，需 llama.cpp 2026-12-06 版本以上。

## 維護紀錄

- 收錄日期：2026-12-31
- 最後更新：2026-12-31
