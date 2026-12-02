---
title: "The Beyond Transcription Challenge: End-to-End Long Clinical Audio Summarization"
type: report
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-11-20"
organization: "IEEE SLT 2026 / BeTraC Organizers"
source_url: "https://arxiv.org/abs/2611.39970"
date_collected: "2026-12-03"
date_updated: "2026-12-03"
tags:
  - ai
  - report
---

# The Beyond Transcription Challenge: End-to-End Long Clinical Audio Summarization

## 基本資訊

- 發布日期：2026-11-20
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://arxiv.org/abs/2611.39970

## 概要

該論文提出「Beyond Transcription Challenge (BeTraC)」，一項 IEEE SLT 2026 共享任務，旨在評估端到端音訊模型能否直接從長篇醫師-病患對話音訊生成 SOAP 臨床筆記，而不經由中間轉錄步驟。挑戰揭示現有端到端模型在 Synth-DoPaCo 資料集上產生的臨床陳述有 99–100% 缺乏音訊支持（級聯管線僅 21–23%），指出忠實度是核心瓶頸。提供兩條賽道：輕量級（≤6B 參數）與重量級（≤36B 參數），皆限開放權重模型。資料集含 8,800 合成對話、約 1,329 小時音訊、平均 9 分鐘、66 類環境音。

## 核心價值

建立首個長篇端到端音訊推理標準化評測平台，量化端到端與級聯系統差距，推動可信賴臨床音訊 AI 研究；開放 Synth-DoPaCo 資料集、基線代碼、排行榜。

## 應用情境與實務影響

適用於醫療語音文檔自動化、臨床工作流優化、端到端語音大模型評測基準；為語音-語言模型融合研究提供標準化測試床。

## 補充細節

作者：Jiyun Chun、Samuele Cornell、Syed-Amad Hussain、Leibny Paola Garcia Perera、Ahmed Hassoon、Markus Müller、Thomas Schaaf、Andrew Perrault。arXiv:2611.39970v1（2026-11 提交），accepted at IEEE SLT 2026。挑戰官網：https://betrac.github.io。資料集於 Hugging Face 開放。相關系統論文：TalTech 團隊基於 Voxtral Mini/Small + LoRA + DAPO 強化學習（arXiv:2607.17230）。

## 維護紀錄

- 收錄日期：2026-12-03
- 最後更新：2026-12-03
