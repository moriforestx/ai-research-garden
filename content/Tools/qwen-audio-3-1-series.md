---
title: "阿里雲 Qwen-Audio-3.1 系列發布：全雙工語音交互五模型堆疊"
type: tool
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-09-23"
organization: "Alibaba Cloud / Qwen Team"
source_url: "https://www.ithome.com/1/007/971.htm"
date_collected: "2026-12-04"
date_updated: "2026-12-04"
tags:
  - ai
  - tool
---

# 阿里雲 Qwen-Audio-3.1 系列發布：全雙工語音交互五模型堆疊

## 基本資訊

- 發布日期：2026-09-23
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://www.ithome.com/1/007/971.htm

## 概要

阿里巴巴 Qwen 團隊於 2026 年 9 月 23 日在雲棲大會上發布 Qwen-Audio-3.1 系列，包含 TTS、ASR、ASR-Next、TTS-Next (Audiogen)、Realtime 五大模型，全線上架千問 AI 平台 (Model Studio)。TTS 支援 16 種語言與 20 個中文方言，具跨語言音色迁移、指令級情感/語速/風格控制；Realtime 實現全雙工語音交互、自主工具調用；價格大幅下調，TTS 降約 70%、Realtime 降約 85%、ASR 最高降 95%。

## 核心價值

以單一堆疊提供端到端語音代理能力：從語音識別、合成到全雙工實時對話與音效生成，並大幅降低 API 門檻，加速語音應用落地。

## 應用情境與實務影響

開發者可在阿里雲百鍊平台直接調用 qwen-audio-3.1-tts-flash (串流)、qwen-audio-3.1-tts-next (音效+語音)、qwen-audio-3.1-realtime (全雙工) 等 API；權重暫不開源，僅提供託管服務。獨立基準測試尚缺，廠方宣稱性能優於 ElevenLabs v3 但未經第三方驗證。

## 補充細節

發布會同步開源 Qwen-Audio-Agent、CosyVoice 等輔助模型，GitHub 累計數萬星標。TTS-Next (Audiogen) 能單次生成人聲、音效、環境聲，支援多說話人播客、影視聲景，輸出 48 kHz。Realtime 模型具備低延遲打斷、情緒感應調整語速等類人互動特性。定價以 token 計費取代字符計費，新加坡區 qwen-audio-3.1-tts-flash 為 $0.23/1M 輸入、$1.87/1M 輸出 (2026-09-22 生效)。

## 維護紀錄

- 收錄日期：2026-12-04
- 最後更新：2026-12-04
