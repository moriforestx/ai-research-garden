---
title: "Value Locality in Specialized Vision Transformers"
type: paper
research_topic: "電腦視覺 / Computer Vision"
published_date: "2026-12-02"
organization: "The Hebrew University"
source_url: "https://arxiv.org/abs/2612.03809"
date_collected: "2026-12-17"
date_updated: "2026-12-17"
tags:
  - ai
  - paper
---

# Value Locality in Specialized Vision Transformers

## 基本資訊

- 發布日期：2026-12-02
- 研究主題：電腦視覺 / Computer Vision
- 主要來源：https://arxiv.org/abs/2612.03809

## 概要

希伯來大學研究團隊發現，通用 Vision Transformer (ViT) 在專用視覺任務上展現出強烈的「數值局域性」——深層注意力塊的輸出張量數值分佈高度集中且可預測。這項特性可構建專用視覺 Transformer (S-ViT)，透過結構轉換而非重新訓練，實現免訓練壓縮並保持準確率。論文已獲 ICSEE 2026 接受。

## 核心價值

揭示 ViT 專用部署時的結構性冗餘，為免訓練模型壓縮提供理論基礎與新範式。

## 應用情境與實務影響

針對邊緣裝置、即時推理、記憶體受限環境的 ViT 部署優化，提供無需重訓的結構化壓縮路徑。

## 補充細節

實驗使用 PTQ4ViT 量化後的 ViT 在 ImageNet 上測試，專用群組（貓/狗，各 200 張）在第 8、11 層展現顯著更低方差與更尖峰分佈。查詢、鍵、值矩陣同樣呈現局域性。作者指出此發現與 CNN 早期觀察一致，但未實作具體壓縮方案，留待後續研究。

## 維護紀錄

- 收錄日期：2026-12-17
- 最後更新：2026-12-17
