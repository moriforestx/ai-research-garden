---
title: "From Clips to Streams：首個流式手語翻譯統一框架 StreamSLST，獲 NeurIPS 2026 接收"
type: paper
research_topic: "電腦視覺 / Computer Vision"
published_date: "2026-11-01"
organization: "多機構合作"
source_url: "https://arxiv.org/abs/2611.00055"
date_collected: "2026-11-30"
date_updated: "2026-11-30"
tags:
  - ai
  - paper
---

# From Clips to Streams：首個流式手語翻譯統一框架 StreamSLST，獲 NeurIPS 2026 接收

## 基本資訊

- 發布日期：2026-11-01
- 研究主題：電腦視覺 / Computer Vision
- 主要來源：https://arxiv.org/abs/2611.00055

## 概要

論文正式定義「流式手語翻譯」任務，要求從未剪輯的連續影片中自主發現並翻譯語言事件。提出 StreamSLST，首個端到端框架，採用平行解碼策略聯合優化時序分割與翻譯，避免級聯方法的誤差傳播；引入句感知滑動窗口採樣器支援長影片訓練，並設計三模態視覺-語言預訓練對齊姿態動態與文本語義。在 BOBSL、How2Sign 兩個真實流式資料集，以及新建的 Streaming-Phoenix-2014T、Streaming-CSL-Daily 基準上，StreamSLST 持續優於分割-後-翻譯管線。論文已獲 NeurIPS 2026 接收。

## 核心價值

將手語翻譯從預分割片段推進至真實世界的連續串流場景，解決了長期以來的「片段到串流」鴻溝，為無障礙通訊與即時手語翻譯系統奠定技術基礎。

## 應用情境與實務影響

可直接應用於即時手語翻譯 App、視訊會議無障礙字幕、輔助聽障者通訊等場景；平行解碼與句感知採樣器設計對長影片理解、串流動作識別等任務具遷移參考價值。

## 補充細節

arXiv:2611.00055，2026-11-01 提交。作者團隊涵蓋多所大學與研究機構。代碼與基準資料集承諾公開。NeurIPS 2026 主會接收。

## 維護紀錄

- 收錄日期：2026-11-30
- 最後更新：2026-11-30
