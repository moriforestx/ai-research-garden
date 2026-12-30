---
title: "AWS re:Invent 2026 推出 Bedrock Gateway 與 Smart Routing：企業級 AI 代理部署控制平台進入閘門預覽"
type: tool
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-12-01"
organization: "Amazon Web Services"
source_url: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview"
date_collected: "2026-12-31"
date_updated: "2026-12-31"
tags:
  - ai
  - tool
---

# AWS re:Invent 2026 推出 Bedrock Gateway 與 Smart Routing：企業級 AI 代理部署控制平台進入閘門預覽

## 基本資訊

- 發布日期：2026-12-01
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview

## 概要

AWS 於 2026 年 12 月 1 日 re:Invent 大會上宣佈 Amazon Bedrock Gateway 與 Smart Routing 進入閘門預覽 (gated preview)，同步推出開放權重模型 Amazon Ergo (GA)。Bedrock Gateway 為完全託管控制平面，支援 Okta、Entra ID、IAM 身分整合，可對使用者/群組/角色設定每日/每週/每月美元預算上限、模型存取權限、Fallback 模型；每筆請求自動記錄至 S3 (呼叫者、模型、成本)，並整合 CloudWatch、OpenTelemetry、CloudTrail 可觀測性。Smart Routing 自動將請求路由至最適模型，早期測試顯示同品質下推理成本降 40-50%。

## 核心價值

首個跨供應商 (Bedrock + 外部模型) 的統一 AI 部署治理層：身分基礎的模型預算、成本感知路由、請求級稽核軌跡，解決企業大規模代理艦隊的成本失控與合規盲區。

## 應用情境與實務影響

平台團隊可集中管控全組織 AI 呼叫、強制預算上限、審計每筆推理支出；Smart Routing 影子模式可先評估節省效益再切換；預覽階段支援 Anthropic 與 OpenAI 模型路由。同步 GA 的 Amazon Ergo (1.1T MoE、55B active、$1/$3 per 1M tokens、Trainium3 400+ tok/s) 針對代理工作流優化，開放權重可自建。

## 補充細節

Bedrock Gateway：身分提供者整合、模型存取控制 (IAM/群組)、硬性美元預算 (日/週/月)、Fallback 模型、S3 成本日誌、CloudTrail 稽核。Smart Routing：任務複雜度評估、模型家族內最佳價效比選擇、影子模式驗證。AWS Context (GA) 同步推出，為代理提供企業資料知識圖譜。Greenlight (預覽) 提供代理不可見/不可改的規則引擎。IAM for Agents (宣佈) 賦予代理可驗證身分。

## 維護紀錄

- 收錄日期：2026-12-31
- 最後更新：2026-12-31
