---
title: "NVIDIA 開放模型邀請研究人員跨領域創新：Nemotron-Cascade 獲 NeurIPS 2026 最佳論文、STRATA 氣候模型與 NeMo User Sim 發布"
type: report
research_topic: "AI 綜合動態 / General AI Updates"
published_date: "2026-12-07"
organization: "NVIDIA"
source_url: "https://blogs.nvidia.com/blog/neurips-open-models-research"
date_collected: "2026-12-18"
date_updated: "2026-12-18"
tags:
  - ai
  - report
---

# NVIDIA 開放模型邀請研究人員跨領域創新：Nemotron-Cascade 獲 NeurIPS 2026 最佳論文、STRATA 氣候模型與 NeMo User Sim 發布

## 基本資訊

- 發布日期：2026-12-07
- 研究主題：AI 綜合動態 / General AI Updates
- 主要來源：https://blogs.nvidia.com/blog/neurips-open-models-research

## 概要

NVIDIA 於 2026 年 12 月 7 日在官方部落格發布 NeurIPS 2026 研究總覽，宣布超過 150 項論文、演講與工作坊。核心發布包含：獲 NeurIPS 2026 最佳論文獎的 Nemotron-Cascade 級聯強化學習推理模型家族（14B 版本在編碼基準超越 DeepSeek-R1-0528、達 IOI 2025 銀牌水準，模型與訓練資料已開源）；首個區塊生成擴散語言模型 Nemotron-Labs-Sigma（8B 級、數學與編碼每輪生成超 16 token）；全球 5 公里解析度大氣模擬模型 STRATA（能耗降約 50 倍，代碼權重資料集全開源）；以及基於 800 萬人設的開源代理測試框架 NeMo User Sim。所有資產均已在 Hugging Face 或 GitHub 公開。

## 核心價值

NVIDIA 一次性釋出四大開放研究資產，涵蓋推理模型訓練新範式（級聯 RL）、高效生成架構（擴散/區塊生成）、物理 AI 氣候模擬與代理上線前評測，展示從核心模型到應用基建的完整開放生態。

## 應用情境與實務影響

研究人員可直接下載 Nemotron-Cascade、Sigma、STRATA 模型權重與訓練資料，在自有基建上複現、改良或部署；NeMo User Sim 提供標準化代理壓測管道，降低實際上線風險。開源授權（Apache 2.0 等）允許商業與學術雙向使用。

## 補充細節

部落格由 NVIDIA 研究副總裁 Ming-Yu Liu 撰寫，發布時間 2026-12-07T22:09:17Z。Nemotron-Cascade 採用分域順序級聯 RL（SFT→RLHF→IF-RL→Math→Code→SWE）避免災難性遺忘；Sigma 以連續擴散並行生成區塊達 16+ token/step；STRATA 在 5 公里全球網格達物理一致性；NeMo User Sim 基於 Nemotron-Personas（800 萬普查級人設）與 3,397 工具離線壓測。

## 維護紀錄

- 收錄日期：2026-12-18
- 最後更新：2026-12-18
