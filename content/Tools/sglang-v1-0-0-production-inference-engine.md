---
title: "SGLang v1.0.0：LMSYS 發布生產級開源推理引擎 1.0，引入 Rust 路由器與實驗性前端"
type: tool
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-12-04"
organization: "LMSYS Org"
source_url: "https://www.systemdesign.academy/explained/sglang-1-0"
date_collected: "2026-12-15"
date_updated: "2026-12-15"
tags:
  - ai
  - tool
---

# SGLang v1.0.0：LMSYS 發布生產級開源推理引擎 1.0，引入 Rust 路由器與實驗性前端

## 基本資訊

- 發布日期：2026-12-04
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://www.systemdesign.academy/explained/sglang-1-0

## 概要

LMSYS Org 於 2026-12-04 發布 SGLang v1.0.0，標誌開源推理引擎進入 1.x 穩定線。核心變更：sgl-router 0.1.0（Rust）取代舊有 sgl-model-gateway，支援 PD-disaggregated 部署；新增實驗性 Rust 前端伺服器（sglang-server）覆蓋幾乎全部 HTTP API；移除 0.5 系列棄用選項、拒絕無法兌現的設定、管理路由改為獨立金鑰；統一記憶體池（--enable-unified-memory）。版本範圍含 1,835 PR、418 貢獻者，同步宣布 SGLang Consortium（創始成員：NVIDIA、AMD、Intel、Google、Meta、Cloudflare）。

## 核心價值

以 1.0 版本確立生產級相容性承諾，Rust 服務棧大幅提升吞吐（DeepSeek-V4.1-Flash PD on GB300 +59%）、首 token 延遲（長共享前綴 -49%）。

## 應用情境與實務影響

艦隊運營者獲得明確升級規則與單一路由器；Day-0 支援 12 新模型；容器鏡像內建 sgl-router，降低部署複雜度。

## 補充細節

PyPI 套件：sgl-router、sglang；Docker：lmsysorg/sgl-router:v0.1.0；首屆 SGLang Summit（2026-11-12/13 舊金山）同步揭曉 1.0 計畫與聯盟。

## 維護紀錄

- 收錄日期：2026-12-15
- 最後更新：2026-12-15
