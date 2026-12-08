---
title: "EmoPilot: Label-Free Emotion Cue Prediction for Zero-Shot Text-to-Speech"
type: paper
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-12-03"
organization: "作者單位未於摘要明示（arXiv 提交資訊）"
source_url: "https://arxiv.org/abs/2612.05671"
date_collected: "2026-12-09"
date_updated: "2026-12-09"
tags:
  - ai
  - paper
---

# EmoPilot: Label-Free Emotion Cue Prediction for Zero-Shot Text-to-Speech

## 基本資訊

- 發布日期：2026-12-03
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://arxiv.org/abs/2612.05671

## 概要

Mehrdad Naderi 等人於 2026/12/03 發表 arXiv:2612.05671v1，提出 EmoPilot——首個無需顯式情感標籤、VAD 數值或自然語言情感描述即可預測 TTS 情感嵌入的框架。模型從配對音頻嵌入中學習，支援音頻提示檢索與直接潛在空間條件化。在 MSP-Podcast 配合 IndexTTS2 實驗達到 0.81 Prompt-CoS 與 3.42 G-MOS，逼近 3.67 的 Ground-truth 上界。將表達式 TTS 控制分為三層：手動提示選擇、符號預測、與直接嵌入空間預測，EmoPilot 實現第三層，移除標籤瓶頸並保持可檢視性。

## 核心價值

消除零樣本 TTS 中對情感標註資料的依賴，直接在嵌入空間預測情感線索，大幅降低長文本 TTS 的逐句人工提示成本。

## 應用情境與實務影響

有聲書、語音助手、配音本地化等長篇幅合成場景可自動化情感風格控制；對低資源語言無法獲得情感標註資料的情況尤具價值。

## 補充細節

作者 Mehrdad Naderi、Mohammadreza Molavi、Mohammadsadegh Safari、Hossein Zeinali。分類 eess.AS、cs.SD、cs.CL。程式碼與樣本同步發布。基座模型為 IndexTTS2。

## 維護紀錄

- 收錄日期：2026-12-09
- 最後更新：2026-12-09
