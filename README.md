你好，我是 **阿斯温月**（[9Ashwin](https://github.com/9Ashwin)）👋

Hi — I build open-source AI agent systems and engineering tooling in Go and TypeScript, focusing on predictable tool execution, hybrid retrieval, and human-in-the-loop workflows.

## ✨ Featured Project

### [Vera](https://github.com/9Ashwin/vera) — 开源的 AI 智能客服与售后工作台框架

An open-source AI customer support & after-sales workbench framework built with **Go 1.26**, **Microsoft Agent Framework for Go (MAF Go)**, **PostgreSQL 17 (ParadeDB BM25 + pgvector)**, **Redis 7**, and **React 19**.

- **双阶段混合 RAG 与知识库**：ParadeDB 中文 Jieba BM25 + `pgvector` 向量语义检索 + RRF 融合 + Cross-Encoder Reranker，支持多格式文档（含中文 PDF / DOCX / XLSX / CSV / Markdown）、结构化 FAQ、分块编辑与版本回滚。
- **两级审批与双键幂等账本**：≤ ¥500 访客自确认、> ¥500 坐席审批；所有资金与退换货写操作走 PostgreSQL 双键幂等账本，上游超时标记 `uncertain` 严禁自动重试。
- **人机协同与多渠道工作台**：访客端 H5 / 嵌入式挂件（`/widget.js`）+ 坐席工作台（会话接管、AI Copilot、SLA 工单、知识挖掘、企业级 4 级 RBAC 团队权限）。
- **评测与可观测性**：内置 Eval Studio（91 题多语回归集 + A/B 对比 + 双层硬门禁）、流式 TTFT / SSE 并发压测与可选 OpenTelemetry / Langfuse 追踪。

📖 文档站：[9ashwin.github.io/vera](https://9ashwin.github.io/vera/) · 📦 仓库：[github.com/9Ashwin/vera](https://github.com/9Ashwin/vera)

## ⚙️ Tech stack

[![Tech stack](https://skillicons.dev/icons?i=go,ts,react,postgres,redis,python)](https://skillicons.dev)

Go · TypeScript · React · PostgreSQL · Redis · Python

## 📫 Contact

- **X:** [@NarcissusWWWWWW](https://x.com/NarcissusWWWWWW)
- **GitHub:** [github.com/9Ashwin](https://github.com/9Ashwin)
