---
title: "Irodori-TTS v5：開放日語 TTS 擴散 Transformer 支援零樣本語音克隆與四步蒸餾推理"
type: paper
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-12-15"
organization: "Aratako"
source_url: "https://arxiv.org/abs/2612.20156"
date_collected: "2026-12-18"
date_updated: "2026-12-18"
tags:
  - ai
  - paper
---

# Irodori-TTS v5：開放日語 TTS 擴散 Transformer 支援零樣本語音克隆與四步蒸餾推理

## 基本資訊

- 發布日期：2026-12-15
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://arxiv.org/abs/2612.20156

## 概要

Irodori-TTS v5 發布開放日語文字轉語音模型，採用流匹配訓練的擴散 Transformer（RF-DiT），在音訊 VAE（DAC）潛在空間生成連續潛在向量。模型約 1.19B 參數，支援零樣本語音克隆、聲音設計、風格與局部控制、續生等五種條件輸入。在常用漢字讀音基準上達 95.1% 準確率（無參考音訊條件下最高）。同步釋出 MeanFlow 蒸餾版本，四步採樣即可接近 40 步模型的讀音準確度與講者相似度，且無需 classifier-free guidance。代碼與權重以 MIT 授權釋出於 Hugging Face（Aratako/Irodori-TTS-v5-Small）與 GitHub。

## 核心價值

首個開源日語 TTS 同時達成高讀音準確度、細粒度演技控制（7 類範圍標籤 + 自由標籤）、零樣本克隆與極速四步推理，展示流匹配 DiT 在語音合成的完整落地能力。

## 應用情境與實務影響

內容創作者、語音應用開發者可直接下載權重在消費級 GPU/CPU 上即時合成高品質日語語音；MIT 授權允許商業使用；MeanFlow 版本單句推理 <0.3 秒（RTX 2080），適合即時互動場景。

## 補充細節

arXiv:2612.20156 [cs.SD; eess.AS]，Hugging Face Papers 頁面顯示 2026-12-15 發布。訓練資料約 123,000 小時，標題與標籤由微調音訊語言模型生成。架構繼承 Echo-TTS：RF-DiT 生成 DACVAE latents，編碼器解碼為波形。v5-Small 40 步 FP32 RTFx 約 2.5-3.3；v5-Small-MF（MeanFlow）4 步 RTFx 7.6-12。

## 維護紀錄

- 收錄日期：2026-12-18
- 最後更新：2026-12-18
