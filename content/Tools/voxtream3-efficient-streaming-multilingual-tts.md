---
title: "VoXtream3: Efficient Streaming Multilingual TTS"
type: tool
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-12-04"
organization: "KTH Royal Institute of Technology"
source_url: "https://arxiv.org/abs/2612.07804"
date_collected: "2026-12-17"
date_updated: "2026-12-17"
tags:
  - ai
  - tool
---

# VoXtream3: Efficient Streaming Multilingual TTS

## 基本資訊

- 發布日期：2026-12-04
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://arxiv.org/abs/2612.07804

## 概要

VoXtream3 是一個零樣本多語言流式 TTS 模型，支援 80 種語言，同時流式輸入文本與輸出音訊。僅用 10.33 萬小時訓練資料（同級系統需 60 萬至 1000 萬小時）、0.47B 參數量，即在英、中、多語言與跨語言零樣本基準上達到具競爭力表現。FLEURS 72 語言中有 71 語言 CER 低於 10%。RTX 3090 上達到 11 倍實時生成、首包延遲 20 ms；8-bit 版本在 Apple M4 單核心達 4 倍實時。長語音合成達 3.5 分鐘保持可懂度與說話人相似度。代碼與模型權重開源。

## 核心價值

以極小資料量與模型規模，實現具部署價值的多語言流式零樣本 TTS，打破「大模型、大資料、高延遲」的三重困境。

## 應用情境與實務影響

即時語音助理、多語言客服、邊緣裝置語音合成、低資源語言 TTS 部署。開源代碼與權重可直接整合至產品線。

## 補充細節

混合頭架構：32 個 Mimi codebook 中 3 個自回歸預測、其餘 28 個單步預測潛在表示。使用共享根音素的 IPA 音素表示與語言嵌入。共享文本詞表使模型能從少量資料學習 80 語言。作者：Nikita Torgashov, Gustav Eje Henter, Gabriel Skantze（KTH Royal Institute of Technology）。技術報告 23 頁、16 表。

## 維護紀錄

- 收錄日期：2026-12-17
- 最後更新：2026-12-17
