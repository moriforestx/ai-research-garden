---
title: "Z.ai GLM-5.4：首個循環 Transformer 旗艦模型開放給編碼方案用戶"
type: tool
research_topic: "大型語言模型與自然語言處理 / LLM & NLP"
published_date: "2026-11-23"
organization: "Z.ai"
source_url: "https://www.online-tech-tips.com/zai-glm-5-4-loop-transformer"
date_collected: "2026-12-04"
date_updated: "2026-12-04"
tags:
  - ai
  - tool
---

# Z.ai GLM-5.4：首個循環 Transformer 旗艦模型開放給編碼方案用戶

## 基本資訊

- 發布日期：2026-11-23
- 研究主題：大型語言模型與自然語言處理 / LLM & NLP
- 主要來源：https://www.online-tech-tips.com/zai-glm-5-4-loop-transformer

## 概要

Z.ai（原智譜 AI）於 2026 年 11 月 23 日發布 GLM-5.4，為其首款採用 Loop Transformer 架構的旗艦模型。模型將 28 層 GLM-5 基礎層重複執行兩次，透過門控與二次快取機制控制算力，約 750B 參數規模，支援 100 萬 token 上下文視窗與視覺編碼能力。

## 核心價值

創新的循環架構以現有參數量達到 2–3 兆參數級別的智能表現，並同步釋出視覺編碼、50% 更多每周編碼配額，直接整合於 ZCode、Z.ai Chat 與 Claude Code/Codex 等開發工具。

## 應用情境與實務影響

GLM Coding Plan 訂閱者可立即在熟悉的編碼環境中使用；通用 API 與開放權重尚在安全強化中，暫無確切釋出時間表。基準測試分數未公開，性能宣稱來自廠方自述，獨立驗證尚待進行。

## 補充細節

Loop Transformer 讓第二遍前向傳播能修飾第一遍輸出，Z.ai 宣稱在程式碼生成、遊戲開發、GLSL 著色器、FreeCAD 機械臂設計等任務表現優異。模型有時會陷入過長的「馬拉松式思考」迴圈。發布管道：Z.ai 官方部落格《Toward Generalized Coding with Our First Loop Transformer》、ZCode、Z.ai Chat、Claude Code (glm-5.4[1m])、Codex (glm-5.4)。

## 維護紀錄

- 收錄日期：2026-12-04
- 最後更新：2026-12-04
