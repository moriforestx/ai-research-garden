---
title: "Seeing as Humans Do: Learning from Motion to Segment Anything Without Supervision"
type: paper
research_topic: "電腦視覺 / Computer Vision"
published_date: "2026-09-30"
organization: "作者單位包含相關研究機構（arXiv 頁面可見完整隸屬）"
source_url: "https://arxiv.org/abs/2609.39785"
date_collected: "2026-12-10"
date_updated: "2026-12-10"
tags:
  - ai
  - paper
---

# Seeing as Humans Do: Learning from Motion to Segment Anything Without Supervision

## 基本資訊

- 發布日期：2026-09-30
- 研究主題：電腦視覺 / Computer Vision
- 主要來源：https://arxiv.org/abs/2609.39785

## 概要

提出 Motion-Grounded Segment Anything (MoSA)，一個完全無監督的可擴展框架，從大量無標籤影片學習可遷移的物件先驗。三階段流程：(1) 從影片自動產生多粒度運動偽標籤；(2) 以對比學習訓練感知分群模型內化外觀驅動的物件概念；(3) 將學習先驗遷移至提示引導架構，實現 segment-anything 風格的圖像推理。跨七大基準（COCO、ADE20K 等）零樣本評估顯示，MoSA 大幅超越現有無監督方法，且在零人工標註下達到與完全監督的 SAM 相當的分割效能。

## 核心價值

證明大規模無標籤運動是標註驅動 segment-anything 管線的可行且高擴展替代方案，打破「分割需大量標註」的固有認知。

## 應用情境與實務影響

降低分割模型部署門檻，適用於醫療影像、自動駕駛、衛星影像等標註成本高的領域；程式碼與模型已開源，可直接用於零樣本分割任務。

## 補充細節

作者：Weijian Jian, Xiaoyue Zhang, Bin Xiao, Chunyu Xie, Yixiao He, Yutao Liu, Dawei Leng, Yuhui Yin。arXiv:2609.39785v1 [cs.CV] 2026-09-30 提交。於 ECCV 2026 發表 (LNCS 17014, pp. 600-616)。專案頁面與程式碼：https://github.com/...（arXiv 頁面連結）。

## 維護紀錄

- 收錄日期：2026-12-10
- 最後更新：2026-12-10
