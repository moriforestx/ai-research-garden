---
title: "求解器進步超越選擇器：自演化代理人中的驗證高原與 RVD"
type: paper
research_topic: "AI 代理人 / AI Agents"
published_date: "2026-12-08"
organization: "Multi-institution (authors from 5 affiliations)"
source_url: "https://arxiv.org/abs/2612.12902"
date_collected: "2026-12-19"
date_updated: "2026-12-19"
tags:
  - ai
  - paper
---

# 求解器進步超越選擇器：自演化代理人中的驗證高原與 RVD

## 基本資訊

- 發布日期：2026-12-08
- 研究主題：AI 代理人 / AI Agents
- 主要來源：https://arxiv.org/abs/2612.12902

## 概要

論文發現自演化代理人（透過重寫技能、提示、記憶、工作流改進求解器）存在「驗證高原」：隨著求解器演化，Oracle Coverage 持續上升，但固定驗證器下的 Realized Accuracy 嚴重滯後。在 AppWorld 十輪演化中，兩者差距從 8.7 擴大至 23.8 點。作者提出回顧性驗證器蒸餾（RVD），將提交後的執行、測試、狀態、工具證據轉為組內排序監督訓練輕量驗證器，凍結求解器、保留模糊證據、每次驗證器更新需通過一次性門控切片。實驗顯示 RVD 在同質候選池下，較成對提示選擇器顯著提升 AppWorld 4.7 點、LiveCodeBench 4.1 點，並逼近閉源 GPT-5.5 判斷器（38M 參數適配器）。三基準（AppWorld、LiveCodeBench、SWE-bench Verified）均驗證 RVD 配合求解器演化達到最高實現準確率。已接受 AAAI 2027。

## 核心價值

首次形式化定義並量化自演化代理人中的「驗證高原」現象，證明單純強化生成端不足以轉化為任務成功，提出 RVD 以輕量驗證器蒸餾回顧證據、解耦生成與選擇瓶頸，為自演化系統評估建立 Coverage/Realized Accuracy 雙指標新範式。

## 應用情境與實務影響

自演化代理人開發者需同時追蹤 Coverage 與 Realized Accuracy，避免誤判生成為唯一瓶頸；RVD 提供可落地的選擇器改進路徑，適用於 AppWorld、LiveCodeBench、SWE-bench 等可審計環境；38M 參數適配器成本極低，易於集成現有演化循環。

## 補充細節

作者：ZhenDong Zhang*、Ziqian Wang*、Zhaorong Wang、Yu Jing、Zhen Shen†、Gang Xiong（多機構合作）。提交：2026-12-08 (v1)。基準：AppWorld（工具使用代理人）、LiveCodeBench（程式生成）、SWE-bench Verified（軟體工程）。核心指標：Coverage C（候選池含正確軌跡機率）、Realized Accuracy R（選中軌跡正確機率）、Verification Plateau Δ = C - R。RVD 訓練：事後證據→組內排序對→輕量驗證器；門控切片防止驗證器過擬合。消融：證據可審計性與組內排序為主要增益來源。

## 維護紀錄

- 收錄日期：2026-12-19
- 最後更新：2026-12-19
