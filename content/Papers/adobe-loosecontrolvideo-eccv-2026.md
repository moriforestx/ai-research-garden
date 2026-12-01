---
title: "LooseControlVideo：以稀疏 3D 方塊實現直觀的文字生成視訊導演控制"
type: paper
research_topic: "電腦視覺 / Computer Vision"
published_date: "2026-06-17"
organization: "Adobe Research"
source_url: "https://arxiv.org/abs/2606.19495"
date_collected: "2026-12-02"
date_updated: "2026-12-02"
tags:
  - ai
  - paper
---

# LooseControlVideo：以稀疏 3D 方塊實現直觀的文字生成視訊導演控制

## 基本資訊

- 發布日期：2026-06-17
- 研究主題：電腦視覺 / Computer Vision
- 主要來源：https://arxiv.org/abs/2606.19495

## 概要

arXiv:2606.19495（2026-06-17 提出，於 ECCV 2026 發表）提出 LooseControlVideo (LCV) 框架，解決文字生成視訊中精確 3D 空間編排的難題。現有深度條件模型需逐幀精確引導，撰寫成本高；LCV 以稀疏、有向 3D 方塊作為「blocking」代理，讓使用者以直觀介面編寫高層級佈局與軌跡，再由視訊生成模型（微調 Wan 2.2 backbone）合成真實遮擋、動態與互動。作者建立 DNOCS 編碼表示 3D 尺寸、朝向與深度序遮擋，並在多物體動態場景上驗證 LCV 顯著優於現有方法。專案頁面：https://shariqfarooq123.github.io/LooseControlVideo。

## 核心價值

首次以極簡單的 3D 方塊介面取代複雜深度建模，將專業級視訊導演能力（軌跡、旋轉、遮擋、相機移動、局部編輯）下放至一般創作者，大幅降低可控視訊生成的使用門檻。

## 應用情境與實務影響

視訊創作者、動畫師、遊戲開發者可透過拖拉 3D 方塊快速原型化複雜多物體動態場景，無需逐幀標註；技術可整合進 Adobe Firefly、Premiere Pro 等產品線，加速專業視訊製作工作流。

## 補充細節

基座模型：Wan 2.2；資料標註：DNOCS 編碼（3D 尺寸、朝向、深度序遮擋）；評估：多物體動態場景下的空間忠實度與控制精度；會議：ECCV 2026（瑞典馬爾摩）；作者：Shariq Farooq Bhat、Niloy J. Mitra、Kalyan Sunkavalli（Adobe Research）。arXiv 提交日期 2026-06-17，距今 168 天，符合 183 天窗口。

## 維護紀錄

- 收錄日期：2026-12-02
- 最後更新：2026-12-02
