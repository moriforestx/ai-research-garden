---
title: "Google 發布 Gemini Transcribe 1 與 Transcribe Live 1：新一代語音轉文字模型，支援 93 語言與 8 小時長音訊"
type: technical-development
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-12-10"
organization: "Google DeepMind"
source_url: "https://ai.google.dev/gemini-api/docs/changelog"
date_collected: "2026-12-31"
date_updated: "2026-12-31"
tags:
  - ai
  - technical-development
---

# Google 發布 Gemini Transcribe 1 與 Transcribe Live 1：新一代語音轉文字模型，支援 93 語言與 8 小時長音訊

## 基本資訊

- 發布日期：2026-12-10
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://ai.google.dev/gemini-api/docs/changelog

## 概要

Google 於 2026 年 12 月 10 日同步發布 Gemini Transcribe 1 (`gemini-transcribe-1`) 與 Gemini Transcribe Live 1 (`gemini-transcribe-live-1`)，全面取代 2026 年 8 月發布的 Gemini 3.5 Transcribe 系列。Transcribe 1 面向批次處理，支援最長 8 小時錄音、逐字時間戳、8 人講者分離 (15 分鐘內)、1,000 自訂詞彙、93 語言；Transcribe Live 1 面向即時串流，支援 88 語言、更低輪替延遲、8/16 kHz 電話音訊優化、10 分鐘跨會話語音編輯。兩者皆在 Gemini API、AI Studio 同步上線，付費方案定價較舊模型降 37%。

## 核心價值

首批採用 Google 新命名規範的 Gemini Audio 模型；Transcribe 1 非串流 WER 2.2%、Transcribe Live 1 串流 WER 2.6% (Artificial Analysis)，大幅降低錯誤率。

## 應用情境與實務影響

開發者可無縫遷移既有 gemini-3.5-transcribe 應用；YouTube 自動字幕、Gemini App 語音功能同步升級；企業級語音代理、會議紀錄、電話客服系統可直接受益於更低 WER、自訂詞彙與多講者支援。

## 補充細節

Transcribe 1：Interactions API 與 generateContent API，音訊輸入 → 文字與詞級標註輸出，1,048,576 tokens 輸入上限、262,144 tokens 輸出上限，標記 Stable。Transcribe Live 1：Gemini Live API，即時串流轉錄，支援智慧轉錄與多輪語音編輯。官方部落格由 Parisa Haghani (Principal Software Engineer) 與 Anton Beckerman (Research Product Manager) 發文。定價：付費方案 $1.25/百萬音訊輸入、$7.50/百萬文字輸出，較 3.5 Transcribe 降 37%。

## 維護紀錄

- 收錄日期：2026-12-31
- 最後更新：2026-12-31
