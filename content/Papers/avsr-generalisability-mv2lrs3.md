---
title: "Assessing True Generalisability of Audio-Visual Speech Recognisers"
type: paper
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-09-24"
organization: "arXiv"
source_url: "https://arxiv.org/abs/2606.07259"
date_collected: "2026-12-12"
date_updated: "2026-12-12"
tags:
  - ai
  - paper
---

# Assessing True Generalisability of Audio-Visual Speech Recognisers

## 基本資訊

- 發布日期：2026-09-24
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://arxiv.org/abs/2606.07259

## 概要

針對 AVSR 模型在 LRS3 基準達近完美效能、疑似過擬合問題，從龐大 MultiVSR 資料集構建高度受控的未見測試集 MV2LRS3，系統評估 SoTA 模型真實泛化能力。發現所有模型在未見資料上嚴重效能下降，經七因子（時長、年齡、性別、膚色、頭部姿態、SNR、語速）屬性分析隔離退化驅動因子，並發現深層詞彙偏誤、獨特錯誤模式，驚人地發現視聽表現甚至遜於純音訊設定。釋出 MV2LRS3 測試集與中繼資料供未來基準測試。

## 核心價值

首次以大規模受控未見集揭示 AVSR 領域普適性危機：LRS3 飽和掩蓋真實泛化缺口，視聽融合反而可能引入負面干擾，重新校準基準測試標準。

## 應用情境與實務影響

AVSR 模型選型、基準測試設計、多模態語音辨識系統在真實世界部署的可靠性評估。

## 補充細節

v1 於 2026-06-05 提交，v2 於 2026-09-24 更新（215 KB）。接受 Interspeech 2026 Long paper track。9 頁、4 圖。作者：Zhaofeng Lin、Petridis、Pantic、Harte。主題：Audio and Speech Processing (eess.AS); Sound (cs.SD)。評估模型含 AV-HuBERT、Auto-AVSR 等 SoTA 架構。

## 維護紀錄

- 收錄日期：2026-12-12
- 最後更新：2026-12-12
