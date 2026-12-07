---
title: "Noise Is Cheap, Truncation Is Not: Retraining-Free Compression and Edge Deployment of a Transformer-to-Gradient-Boosting Emergency Triage Model under a Non-Inferiority Rule"
type: paper
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-12-02"
organization: "arXiv"
source_url: "https://arxiv.org/abs/2612.04455"
date_collected: "2026-12-08"
date_updated: "2026-12-08"
tags:
  - ai
  - paper
---

# Noise Is Cheap, Truncation Is Not: Retraining-Free Compression and Edge Deployment of a Transformer-to-Gradient-Boosting Emergency Triage Model under a Non-Inferiority Rule

## 基本資訊

- 發布日期：2026-12-02
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://arxiv.org/abs/2612.04455

## 概要

在法語急診分流模型 (FlauBERT + XGBoost) 上系統評估 10 種免重訓壓縮配置 (線程調優、序列截斷、INT8 量化、INT4 模擬、結構化剪枝、表徵蒸餾等)，以預設非劣效規則 (paired-bootstrap 95% 上界 < 0.05) 裁決。6 通過、4 失敗；保留配置僅損失 0.011 weighted kappa、400 例中 6 例分級變動一級，實測中位延遲降 2.0-3.9x、單次預測能耗降 2.9-6.0x、4-core 下吞吐增 5.4x。關鍵發現：Transformer-to-Tree 管線中權重噪音 (INT4) 通過、截斷輸入失效——移除資訊比擾動更有害；準確率差異不足為部署決策，需配合先驗邊界與配對不確定度。附 PRISMA 2020 系統性回顧 30 篇邊緣部署論文，揭露僅 2 文報 CPU 負載、3 文測抗攻擊。

## 核心價值

首個在臨床 NLP 真實硬體上，以嚴格非劣效統計框架量化免重訓壓縮與邊緣部署權衡，證明「噪音廉價、截斷昂貴」，為邊緣 AI 落地提供可複製的評估範式。

## 應用情境與實務影響

直接適用於醫療、工業、物聯網等資源受限場景的模型部署決策；非劣效規則與配對 bootstrap 可納入 MLOps 流程，確保壓縮不犧牲關鍵指標。系統性回顧揭露現有文獻報導盲區，推動部署評估標準化。

## 補充細節

版本 v1 於 2026-12-02 提交 (arXiv:2612.04455v1)，屬 cs.LG、cs.AI。採 arXiv 標準非獨家授權。作者：Mohammed Berrajaa、Daniel Balouek、Slim Hammadi、Edouard Lansiaux。實驗於 Grid'5000 雙節點 (功率計儀器化) 完成。

## 維護紀錄

- 收錄日期：2026-12-08
- 最後更新：2026-12-08
