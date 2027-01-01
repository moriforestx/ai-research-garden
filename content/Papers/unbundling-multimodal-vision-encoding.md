---
title: "Unbundling Multimodal Vision Encoding"
type: paper
research_topic: "電腦視覺 / Computer Vision"
published_date: "2026-11-13"
organization: "Meta AI (FAIR) & New York University"
source_url: "https://ai.meta.com/research/publications/unbundling-multimodal-vision-encoding"
date_collected: "2027-01-02"
date_updated: "2027-01-02"
tags:
  - ai
  - paper
---

# Unbundling Multimodal Vision Encoding

## 基本資訊

- 發布日期：2026-11-13
- 研究主題：電腦視覺 / Computer Vision
- 主要來源：https://ai.meta.com/research/publications/unbundling-multimodal-vision-encoding

## 概要

Meta FAIR 與 NYU 合作發表研究，將視覺編碼器拆解為三項可獨立評估的設計選擇：視覺先驗（預訓練歷史）、專用視覺容量、預融合位置。透過 200 多個從頭訓練的模型實驗發現，專用視覺容量與早期融合位置是關鍵，而預訓練歷史可被聯合訓練取代。

## 核心價值

證明多模態模型中視覺編碼器的預訓練並非必要，專用容量與早期融合位置才是核心，可大幅簡化架構並降低訓練成本。

## 應用情境與實務影響

為多模態模型架構設計提供實證指導，推動更高效的視覺-語言模型訓練範式。

## 補充細節

實驗涵蓋多種骨幹大小，並在將編碼器預訓練視為免費、或從預訓練語言模型啟動等條件下驗證結論一致性。發現將視覺容量移入 LLM 前 8 層並聯合訓練，可達到與傳統預訓練編碼器相當甚至更優的效果。作者包括 Ellis Brown、Chris Hoang、Shang-Wen Li、Mike Lewis、Lucas Beyer、Mengye Ren、Jakob Verbeek、Saining Xie 等。

## 維護紀錄

- 收錄日期：2027-01-02
- 最後更新：2027-01-02
