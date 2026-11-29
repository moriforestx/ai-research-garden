---
title: "WaveGen：首個達到 SOTA 的真正端到端波形 TTS，獲 NeurIPS 2026 接收"
type: paper
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-11-09"
organization: "Ajou University & KT Corp. Frontier AI Lab"
source_url: "https://arxiv.org/abs/2611.12527"
date_collected: "2026-11-30"
date_updated: "2026-11-30"
tags:
  - ai
  - paper
---

# WaveGen：首個達到 SOTA 的真正端到端波形 TTS，獲 NeurIPS 2026 接收

## 基本資訊

- 發布日期：2026-11-09
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://arxiv.org/abs/2611.12527

## 概要

WaveGen 提出 Spectral Forcing 架構，在單一模型內聯合學習內部頻譜軌跡與目標波形軌跡，實現真正端到端的文本到波形生成。不依賴獨立訓練的音頻編碼器、梅爾頻譜聲碼器、VAE 潛在模型、時長預測器、BERT/Wav2Vec2 等自監督表示或語義蒸餾。採用解耦擴散頭與多尺度頻譜 v-loss，模型規模從 0.1B 擴展至 0.6B 驗證可擴展性。在 Emilia 資料集上，WaveGen 達到 WER 1.39%（英文）、CER 1.65%（中文），超越 WavTTS、BareWave 等波形擴散 TTS 基線，為 Emilia 上 SOTA。代碼與檢查點已開源。論文獲 NeurIPS 2026 接收。

## 核心價值

證明「單一架構、開源資料、一階段訓練、零外部模組」即可達到波形級 TTS SOTA，大幅簡化 TTS 管線，為端到端語音生成確立新範式。

## 應用情境與實務影響

可直接部署於即時語音合成、語音助手、有聲書生成、無障礙通訊等場景；4-step Flash 版本延遲極低，適合邊緣裝置與串流應用。開源權重與代碼加速社群二次開發。

## 補充細節

arXiv:2611.12527，2026-11-09 提交。作者：Sang-Hoon Lee (Ajou Univ.)、Ha-Yeong Choi (KT Corp. Frontier AI Lab)。GitHub: https://github.com/sh-lee-prml/WaveGen。NeurIPS 2026 主會接收。

## 維護紀錄

- 收錄日期：2026-11-30
- 最後更新：2026-11-30
