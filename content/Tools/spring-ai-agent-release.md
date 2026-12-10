---
title: "Spring AI Agent 實驗性框架發布"
type: tool
research_topic: "AI 代理人 / AI Agents"
published_date: "2026-12-03"
organization: "Spring Team (VMware/Broadcom) & JetBrains"
source_url: "https://github.com/spring-projects-experimental/spring-ai-agent"
date_collected: "2026-12-11"
date_updated: "2026-12-11"
tags:
  - ai
  - tool
---

# Spring AI Agent 實驗性框架發布

## 基本資訊

- 發布日期：2026-12-03
- 研究主題：AI 代理人 / AI Agents
- 主要來源：https://github.com/spring-projects-experimental/spring-ai-agent

## 概要

Spring 團隊與 JetBrains 於 2026-12-03 聯合發布 Spring AI Agent（版本 0.8.0），為 JVM 生態引入類型安全的 AI 代理框架。建構於 Spring AI 2.1 之上，提供 Agent<I,O> 泛型抽象、ModelGraphAgent/GraphAgent 類型安全圖編排、基於虛擬線程的 stream-source 命令式流式消費介面。同步宣布 JetBrains Koog 框架停止新增功能，核心演進合併至此專案，計劃於 2027-05 隨 Spring AI 3.0 併入主幹。代碼孵化於 spring-projects-experimental/spring-ai-agent。

## 核心價值

Spring 生態官方代理框架起點，JetBrains 合作保證 Kotlin 體驗，虛擬線程流式模型簡化 JVM 非同步編寫。

## 應用情境與實務影響

Java/Kotlin 後端團隊可在 Spring Boot 內原生構建結構化代理，避免 Reactor 強制綁定；Koog 現有用戶有明確遷移路徑。

## 補充細節

官方公告日期 2026-12-03。版本 0.8.0 為孵化狀態，Maven 坐標 spring-ai-agent:0.8.0。文件說明 Guardrail 僅作用於完整輸出，不攔截流式增量。

## 維護紀錄

- 收錄日期：2026-12-11
- 最後更新：2026-12-11
