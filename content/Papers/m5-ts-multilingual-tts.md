---
title: "M5-TTS：支援多語言、中文多方言與零樣本語音克隆的輕量級語音合成模型"
type: paper
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-11-20"
organization: "arXiv (作者單位待確認)"
source_url: "https://arxiv.org/abs/2611.10162"
date_collected: "2026-12-07"
date_updated: "2026-12-07"
tags:
  - ai
  - paper
---

# M5-TTS：支援多語言、中文多方言與零樣本語音克隆的輕量級語音合成模型

## 基本資訊

- 發布日期：2026-11-20
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://arxiv.org/abs/2611.10162

## 概要

研究團隊發布 M5-TTS，一個僅 50M 參數（不含語音編碼器）的緊湊型 TTS 系統，支援多語言、中文多方言合成、零樣本語音克隆、講者特定多語言生成與 CPU 串流推理。模型結合時序骨幹與跨 16 個 codebook 的局部多 token 預測模組，經 GRPO 後訓練融合全局講者相似度、停頓回饋與 token 級 CER 流程優勢。於 Intel Xeon Gold 6530 達即時因子 0.653、首塊延遲 225ms。十人聽測顯示講者相似度與可懂度優於 MOSS-TTS-Nano，自然度略低。CER 在 Seed-ZH 1.37%、WER 在 Seed-EN 2.91%，分別比 MOSS-TTS-Nano 降低 62.2%、35.3%，且語言模型參數量僅一半。

## 核心價值

極小參數量下達成產品級串流與多方言能力，證明多 token 預測與 GRPO 結合可大幅壓縮模型同時保持高品質；承諾釋出訓練、後訓練、推理代碼與檢查點，推動端側語音交互可復現研究。

## 應用情境與實務影響

適用於手機、嵌入式裝置、離線語音助理等資源受限場景；零樣本克隆與多方言支援擴展中文語境下的應用廣度；開源代碼與檢查點降低部署門檻。

## 補充細節

arXiv:2611.10162v1，2026-11-20 提交（v1 於 2026-11-20 發布）。對應作者：Zhi Zeng、Shuwu Zhang、Shuo Chen。16 頁、5 圖、12 表。評測涵蓋 Seed-ZH、Seed-EN、MiniMax 六語言。硬體：四顆 Intel Xeon Gold 6530 核心。基線對比：MOSS-TTS-Nano。

## 維護紀錄

- 收錄日期：2026-12-07
- 最後更新：2026-12-07
