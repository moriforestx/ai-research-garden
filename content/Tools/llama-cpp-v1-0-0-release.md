---
title: "llama.cpp v1.0.0 發布：本地推理引擎邁入語義化版本穩定期"
type: tool
research_topic: "AI 應用與部署 / AI Applications & Deployment"
published_date: "2026-11-13"
organization: "ggml-org (Hugging Face)"
source_url: "https://huggingface.co/blog/ggml-org/llama-cpp-v1"
date_collected: "2026-12-01"
date_updated: "2026-12-01"
tags:
  - ai
  - tool
---

# llama.cpp v1.0.0 發布：本地推理引擎邁入語義化版本穩定期

## 基本資訊

- 發布日期：2026-11-13
- 研究主題：AI 應用與部署 / AI Applications & Deployment
- 主要來源：https://huggingface.co/blog/ggml-org/llama-cpp-v1

## 概要

ggml-org 團隊於 2026-11-13 發布 llama.cpp v1.0.0 與 ggml v1.0.0，為 3.5 年發展以來首個穩定大版本，正式確立語義化版本規範：MAJOR 對應公開 C API 破壞性變更（./include 下）、MINOR 向後相容功能與模型支援、PATCH 僅修錯。釋出移除 36 個已棄用函數（含 llama_set_warmup、defrag_thold）、NextN/speculative API 內建入 llama.h、新增 FP8 (E4M3) KV 快取大幅降低大型 MoE 顯存、/v1/audio/speech 端點支援本地 TTS、支援 Kimi-K3.1-Pro、Ripple-65B、xing4_0、drama-3 TTS 等新架構，涵蓋 150+ 模型變體。分發管道擴展至 Homebrew、conda-forge、Winget、Docker、Debian、XCFramework。授權 MIT，硬體支援 NVIDIA/AMD/Qualcomm/Arm/IBM/Intel 全平台。

## 核心價值

本地 AI 推理基建里程碑：v1.0.0 以版本號為契約，向下游數百應用承諾破壞性變更必升大版本，並引入 FP8 KV 快取與統一 TTS 端點，大幅強化生產級部署確定性。

## 應用情境與實務影響

整合者可鎖定 v1.x 系列獲得長期 API 穩定；FP8 KV 快取讓大型 MoE 模型在消費級 GPU 可執行；統一音訊端點簡化語音應用開發；跨平台分發降低部署門檻。遷移需注意移除的 35 函數與 --defrag-thold 選項。

## 補充細節

作者：Georgi Gerganov 等 ggml-org 核心團隊（Hugging Face）；倉庫：ggml-org/llama.cpp、ggml-org/ggml；建置號 b12359；GitHub Stars 134,841+；CI 基礎設施升級採用 HF Buckets/Jobs 擴展自託管測試；官方公告同步於 X (@ggerganov、@huggingface)。

## 維護紀錄

- 收錄日期：2026-12-01
- 最後更新：2026-12-01
