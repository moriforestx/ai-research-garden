---
title: "Two Birds, One Pass: Unified Prefill and Decode Routing for PD-Disaggregated LLM Serving"
type: technical-development
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-12-09"
organization: "作者單位未於摘要明示"
source_url: "https://arxiv.org/abs/2612.14893"
date_collected: "2026-12-17"
date_updated: "2026-12-17"
tags:
  - ai
  - technical-development
---

# Two Birds, One Pass: Unified Prefill and Decode Routing for PD-Disaggregated LLM Serving

## 基本資訊

- 發布日期：2026-12-09
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://arxiv.org/abs/2612.14893

## 概要

針對預填-解碼分離 (PD-disaggregated) LLM 服務的路由難題，提出 Prism 統一路由框架。預填路由需平衡 KV-cache 重用與負載分佈，解碼路由需應對不可預測的生成需求與記憶體限制。Prism 從單次輕量級預填前向傳播同時導出兩個互補路由信號：語義感知預填路由器以緊湛實例表示聯合優化緩存親和性與負載均衡；長度感知解碼路由器利用預測生成長度進行記憶體感知的請求置放，緩解解碼擁塞。

## 核心價值

單次預填前向傳播同時解決預填與解碼路由，高負載下 E2E P99 延遲降低高達 95.7%，大幅優於現有路由基準。

## 應用情境與實務影響

大規模 LLM 推理服務部署、異構硬體叢集排程、低延遲即時生成應用（如程式碼助手、客服機器人）的成本與效能優化。

## 補充細節

在兩種 LLM、兩種負載、三種路由基準上評估。相比前綴感知基準，Prism 顯著降低路由開鍵同時保持有效 KV-cache 重用。支援異構解碼器實例。作者：Tiancheng Zhang, Yunfeng Zhao, Cheng Zhang, Xiaofei Wang。11 頁、11 圖。分類：cs.DC。

## 維護紀錄

- 收錄日期：2026-12-17
- 最後更新：2026-12-17
