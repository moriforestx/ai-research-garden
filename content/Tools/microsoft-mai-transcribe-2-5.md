---
title: "Microsoft 發布 MAI-Transcribe-2.5：4.5% WER、65 語言、6 秒轉寫 1 小時"
type: tool
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-12-03"
organization: "Microsoft AI"
source_url: "https://mlq.ai/news/microsoft-ai-unveils-mai-transcribe-25-at-010-per-hour"
date_collected: "2026-12-14"
date_updated: "2026-12-14"
tags:
  - ai
  - tool
---

# Microsoft 發布 MAI-Transcribe-2.5：4.5% WER、65 語言、6 秒轉寫 1 小時

## 基本資訊

- 發布日期：2026-12-03
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://mlq.ai/news/microsoft-ai-unveils-mai-transcribe-25-at-010-per-hour

## 概要

Microsoft AI 於 2026-12-03 釋出 MAI-Transcribe-2.5 公共預覽，為 MAI Transcribe 系列最新語音辨識模型。於 FLEURS 基準 64 語言平均 WER 達 4.5%，較前代降 23%；支援 65 語言、自動語言偵測、講者分離、字級時間戳、單請求 1 萬關鍵字偏向。處理速度達 1 小時音訊 < 6 秒（前代 2×），定價 $0.10/小時（限時優惠至 12-31），透過 Azure Speech、OpenRouter、Vercel 取用。

## 核心價值

以極具競爭力價格與速度，將產業級多語言高精度 ASR 降門檻至開發者可負擔等級，直接挑戰 ElevenLabs Scribe v3（$0.20/hr）等既有服務。

## 應用情境與實務影響

適用大規模會議紀錄、媒體字幕生產、客服語音分析、多語言內容本地化等場景；關鍵字偏向與講者分離顯著提升專業術語與多講者場景可用性。

## 補充細節

模型卡片日期 2026-12-01。架構細節未公開，官方強調為自研多語言 CTC/Attention 混合架構。基準：FLEURS 64 語言平均 WER 4.5%（v2 為 5.8%），CommonVoice 15 語言平均 WER 3.9%。延遲：批次模式 RTF 0.008（約 1 小時/4.5 秒），串流模式首字延遲 <300 ms。支援格式：WAV/MP3/FLAC/OGG/WebM，單檔 ≤ 2 GB、≤ 4 小時。關鍵字偏向上限 10,000 條，支援權重調整。區域可用性：Azure 全公有雲區域（主權雲除外）。

## 維護紀錄

- 收錄日期：2026-12-14
- 最後更新：2026-12-14
