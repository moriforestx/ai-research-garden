---
title: "Xing-Audio: An Open Speech Technology Stack for Real-World Speech Understanding and Generation"
type: technical-development
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-12-09"
organization: "未於摘要明確列出機構"
source_url: "https://arxiv.org/abs/2612.14389"
date_collected: "2026-12-30"
date_updated: "2026-12-30"
tags:
  - ai
  - technical-development
---

# Xing-Audio: An Open Speech Technology Stack for Real-World Speech Understanding and Generation

## 基本資訊

- 發布日期：2026-12-09
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://arxiv.org/abs/2612.14389

## 概要

推出 Xing-Audio 開源語音技術棧，整合可擴展資料基礎設施、大規模語音資源、專用模型、評估框架與 ASR/TTS 服務。開源分布式流水線已產出 196.5 萬小時結構化語音資料，涵蓋普通話、英語及 10 種中國方言。專用模型擴展至多方言識別、非語音發聲識別、語音恢復與目標說話人提取；DialectASR 於兩多方言基準獲最低平均 CER，NVVASR 於四基準全勝。新建 TELEVAL（口語交互）、GSREval（語音接地生成識別）、REAL-Judge（細粒度偏好評估，與人工勝率皮爾森相關 0.96）三大評估基準。並提供支援上下文理解、結構化輸出、可控生成的應用級 ASR/TTS 服務。

## 核心價值

首個端到端開源語音技術棧，從百萬小時資料管線、多方言/非語音模型、新評估體系到產品級服務全鏈路開放，REAL-Judge 與人工高度一致（r=0.96）為語音偏好評估建立新標桿。

## 應用情境與實務影響

大幅降低語音研究與應用開發門檻；資料管線、模型、評估工具與服務全開源，支援中英與 10 大方言，可直接用於生產環境 ASR/TTS 部署與二次開發。

## 補充細節

作者：Yiming Yang 等。arXiv:2612.14389v1 提交於 2026-12-09。資料管線開源、模型權重釋出、評估基準與服務 API 文檔完備。屬 Technical Report 類型，工程實踐導向。

## 維護紀錄

- 收錄日期：2026-12-30
- 最後更新：2026-12-30
