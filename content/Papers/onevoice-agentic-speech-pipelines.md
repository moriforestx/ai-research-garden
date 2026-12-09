---
title: "OneVoice: An Intermediate Representation for Agentic Speech Pipelines"
type: paper
research_topic: "音訊與語音 / Audio & Speech"
published_date: "2026-09-16"
organization: "作者隸屬機構見 arXiv 頁面"
source_url: "https://arxiv.org/abs/2609.31673"
date_collected: "2026-12-10"
date_updated: "2026-12-10"
tags:
  - ai
  - paper
---

# OneVoice: An Intermediate Representation for Agentic Speech Pipelines

## 基本資訊

- 發布日期：2026-09-16
- 研究主題：音訊與語音 / Audio & Speech
- 主要來源：https://arxiv.org/abs/2609.31673

## 概要

針對代理語音系統需交換說者身分、時序、音素資訊、行為標註等非文本訊號，卻常因工具專屬格式不相容導致代理間交接脆弱的問題，提出 OneVoice——輕量、JSON 原生的中介表示。OneVoice 將異質語音證據組織為經驗證的會話記錄，提供穩定識別符、分層逐字稿、顯式時序關係與來源追溯。於事件聚合與聲學-音素時序鏈接兩類多代理工作流、跨三大語言模型評估，顯著優於隱式代理定義交接，大幅提升聚合可靠度與時序關係保真度。

## 核心價值

填補 MCP、A2A 等代理協定未定義的「語音內容層」，以結構化、可驗證的中介表示統一代理間語音證據交換，為多代理語音管線奠定互通基礎。

## 應用情境與實務影響

適用於語音助理、會議分析、呼叫中心自動化等多代理語音場景；JSON 原生易於整合現有工具鏈，Schema 驗證器（結構、時序、參照）開源可直接採用。

## 補充細節

作者：Vipul Charugundla, Dancheng Liu, Jinjun Xiong。arXiv:2609.31673v1 [eess.AS] 2026-09-16 提交。主題標籤：Audio and Speech Processing (eess.AS)、Multiagent Systems (cs.MA)、Multimedia (cs.MM)、Sound (cs.SD)。程式碼與 Schema 驗證器見論文連結。

## 維護紀錄

- 收錄日期：2026-12-10
- 最後更新：2026-12-10
