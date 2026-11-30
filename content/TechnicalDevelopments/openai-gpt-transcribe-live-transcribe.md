---
title: "OpenAI 發布 GPT-Transcribe 與 GPT-Live-Transcribe：雙軌語音轉文字新世代"
type: technical-development
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-07-28"
organization: "OpenAI"
source_url: "https://community.openai.com/t/gpt-live-transcribe-and-gpt-transcribe-two-new-transcription-models-in-the-api/1388318"
date_collected: "2026-12-01"
date_updated: "2026-12-01"
tags:
  - ai
  - technical-development
---

# OpenAI 發布 GPT-Transcribe 與 GPT-Live-Transcribe：雙軌語音轉文字新世代

## 基本資訊

- 發布日期：2026-07-28
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://community.openai.com/t/gpt-live-transcribe-and-gpt-transcribe-two-new-transcription-models-in-the-api/1388318

## 概要

OpenAI 於 2026-07-28 同步發布兩款新一代語音轉文字模型，取代 Whisper 系列：`gpt-transcribe` 針對非同步檔案與批次作業（$0.0045/分鐘），`gpt-live-transcribe` 針對低延遲即時串流（$0.017/分鐘）。兩模型均支援免費文本上下文、關鍵字提示、多語言提示，並可輸出偵測語言。基準測試：Common Voice 22 語言 WER 3.31%（gpt-transcribe），較 gpt-4o-transcribe 降 0.7 點；Real-World Audio 9 語言 WER 9.60%（gpt-live-transcribe），較 GPT-Realtime-Whisper-1 降 2 點。Context-Aware ASR 基準上，免費上下文使語義準確率從 38.5% 提升至 44.6%。舊模型將於 2027-02-26 棄用。Microsoft Azure Foundry 於 7/30 整合上線。

## 核心價值

OpenAI 將語音轉文字拆分為「檔案/批次」與「即時串流」兩條專用軌，並引入上下文感知機制，大幅降低真實場景 WER，確立新一代轉錄基礎設施。

## 應用情境與實務影響

開發者可依場景選擇專用模型：會議紀錄、字幕生產用 gpt-transcribe；即時語音助理、直播字幕用 gpt-live-transcribe。關鍵字與上下文提示顯著改善專有名詞、數字、口音與雜訊場景表現。遷移指南與 Cookbook 已發布，Azure 用戶可無縫切換。

## 補充細節

作者：OpenAI Developers；發布管道：OpenAI Developer Community 官方公告；API 端點：v1/audio/transcriptions（gpt-transcribe）、v1/realtime/transcription_sessions（gpt-live-transcribe）；定價：$0.0045/分 vs $0.017/分；棄用時間表：whisper-1、gpt-4o-transcribe 等將於 2027-02-26 移除；支援格式：PCM 24kHz、WebRTC、多種音訊容器。

## 維護紀錄

- 收錄日期：2026-12-01
- 最後更新：2026-12-01
