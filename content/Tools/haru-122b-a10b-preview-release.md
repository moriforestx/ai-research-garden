---
title: "Haru-122B-A10B-Preview 全雙工語音模型開源釋出"
type: tool
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-12-04"
organization: "higurashi (higurashi-ai)"
source_url: "https://huggingface.co/higurashi-ai/Haru-122B-A10B-Preview"
date_collected: "2026-12-11"
date_updated: "2026-12-11"
tags:
  - ai
  - tool
---

# Haru-122B-A10B-Preview 全雙工語音模型開源釋出

## 基本資訊

- 發布日期：2026-12-04
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://huggingface.co/higurashi-ai/Haru-122B-A10B-Preview

## 概要

日本 AI 公司 higurashi 於 2026-12-04 釋出 Haru-122B-A10B-Preview，為全球最大開源全雙工語音對話模型（Apache 2.0）。基於 Qwen3.5-122B-A10B 持續預訓練，MoE 架構（總參數 122B，每 token 啟用 10B），支援九國語言與聲音克隆，採 VibeVoice 音響 tokenizer（24 kHz、133 ms/frame）。提供 BF16、NVFP4、GGUF 三種權重格式於 Hugging Face，並開放網頁試玩。官方預告 V1 版將於 12 月中旬釋出。

## 核心價值

首個百億級開源全雙工語音模型，Apache 2.0 授權可商用，量化後單張 RTX 4090 即可推理。

## 應用情境與實務影響

語音代理人、即時翻譯、語音助手等需低延遲雙向對話的場景可直接微調部署；研究者可分析大規模語音預訓練動態。

## 補充細節

釋出日期 2026-12-04。模型卡：huggingface.co/higurashi-ai/Haru-122B-A10B-Preview；官網與 Demo：higurashi.ai/haru122b；代碼：github.com/higurashi-ai/Haru（Apache 2.0，音訊編解碼器部分 MIT）。約 4000 萬小時真實語音訓練。

## 維護紀錄

- 收錄日期：2026-12-11
- 最後更新：2026-12-11
