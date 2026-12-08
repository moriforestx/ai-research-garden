---
title: "Understanding Efficient LLM Serving: An Empirical Study of Frameworks, Optimizations Algorithms, and Real-World Adoption"
type: paper
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-11-08"
organization: "作者單位未於摘要明示"
source_url: "https://arxiv.org/abs/2608.03036"
date_collected: "2026-12-09"
date_updated: "2026-12-09"
tags:
  - ai
  - paper
---

# Understanding Efficient LLM Serving: An Empirical Study of Frameworks, Optimizations Algorithms, and Real-World Adoption

## 基本資訊

- 發布日期：2026-11-08
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://arxiv.org/abs/2608.03036

## 概要

作者於 2026/11/08 發表 arXiv:2608.03036v2（v1 於 2026/08/04），首次對開源軟體系統中 LLM 服務框架的實際採用情況進行大規模實證研究。分析五大主流框架（vLLM、SGLang、TensorRT-LLM、LMDeploy、FlashInfer）在 26 個高星標儲存庫中的採用模式，涵蓋框架單獨/組合使用、跨 LLM 類別採用差異、系統架構意圖與部署特徵。關鍵發現：vLLM 為最廣泛採用框架；平行計算、記憶體管理、網路剪枝為最高頻服務方法類別；多框架混用罕見，開發者傾向單一框架，但組合使用時能互補服務堆疊能力。儲存庫層面分析顯示框架支援 RL 推理、多模態、微服務、雲原生部署等實戰場景。

## 核心價值

提供 LLM 服務生態系統首份實證採用圖譜，揭示研究創新到生產落地的實際轉化率與整合模式，為框架維護者與從業者提供數據驅動的決策依據。

## 應用情境與實務影響

部署團隊可依據實證熱門度與組合模式選型；框架開發者可針對低採用但高潛力領域（如跨框架互補、推理階段適配）優先投入；雲廠商可優化對主流框架（vLLM 為首）的基礎設施支援。

## 補充細節

分類 cs.SE、cs.DC、cs.LG。研究方法：GitHub 星標≥500 過濾、人工驗證排除教學/非英文專案，最終 26 個儲存庫深度分析。框架採用與服務方法共現矩陣、LLM 類別交叉表、架構意圖主題模型（12 主題）完整呈現。

## 維護紀錄

- 收錄日期：2026-12-09
- 最後更新：2026-12-09
