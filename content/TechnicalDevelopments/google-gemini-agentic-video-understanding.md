---
title: "Google 發布 Gemini Agentic Video Understanding，大幅降低長影片分析成本"
type: technical-development
research_topic: "電腦視覺 / Computer Vision"
published_date: "2026-09-01"
organization: "Google DeepMind / Google"
source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-agentic-video-in-gemini"
date_collected: "2026-11-29"
date_updated: "2026-11-29"
tags:
  - ai
  - technical-development
---

# Google 發布 Gemini Agentic Video Understanding，大幅降低長影片分析成本

## 基本資訊

- 發布日期：2026-09-01
- 研究主題：電腦視覺 / Computer Vision
- 主要來源：https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-agentic-video-in-gemini

## 概要

Google 於 2026 年 9 月 1 日推出 Gemini 的 Agentic Video Understanding 功能，讓模型能主動決定觀看影片的哪些片段、以何種影格率、透過哪種模態（視覺、音訊、逐字稿），而非被動以固定 1 FPS 解碼整支影片。此功能在標準影片分析基準上將 Token 消耗降低高達 88%、分析成本降低高達 66%、準確率提升高達 7%。首批支援模型為 Gemini 3.7 Flash、3.6 Flash 與 3.5 Flash-Lite，已可透過 Gemini API 與 AI Studio 使用。

## 核心價值

從「被動全量解碼」轉為「主動按需檢索」的影片理解範式，大幅降低長影片處理的算力與成本門檻，並解鎖秒級瞬間檢索、長影片大海撈針、異常偵測、動作/物件計數等新用例。

## 應用情境與實務影響

適用於大量長影片內容的媒體監控、安防分析、體育賽事標註、會議錄影摘要、影片內容審核等場景；開發者可透過 Gemini API 直接啟用 agentic 模式，無需自建複雜的取樣與檢索管線。

## 補充細節

技術細節：模型可先載入逐字稿建立概覽、搜尋候選區間、在感興趣片段提高影格率/解析度、聽取對應音訊、再決定是否回頭細看。支援子秒級瞬間檢索、長影片針狀搜尋、異常偵測、動作/物件計數。相關開發者指南：https://aistudio.google.com/learn/agentic-video-understanding-with-gemini。Google Cloud 產品頁：https://cloud.google.com/discover/agentic-video-understanding。

## 維護紀錄

- 收錄日期：2026-11-29
- 最後更新：2026-11-29
