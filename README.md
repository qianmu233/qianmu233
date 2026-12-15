<div align="center">

# Hi, I'm Qianmu 👋

### LLM Application Development · AI Agents · Backend Engineering

**Building Intelligent Applications. Engineering Reliable Systems.**

M.S. Student in Software Engineering  
**South China Normal University · Class of 2028**

<br/>

<a href="https://github.com/qianmu233">
  <img src="https://img.shields.io/badge/GitHub-qianmu233-181717?style=for-the-badge&logo=github" />
</a>
<img src="https://img.shields.io/badge/Focus-AI%20Agents-6C63FF?style=for-the-badge" />
<img src="https://img.shields.io/badge/Focus-LLM%20Engineering-2563EB?style=for-the-badge" />
<img src="https://img.shields.io/badge/Focus-Backend%20Engineering-0F9D8A?style=for-the-badge" />

<br/>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" />
<img src="https://img.shields.io/badge/Spring%20AI-6DB33F?style=flat-square&logo=spring&logoColor=white" />
<img src="https://img.shields.io/badge/MCP-6246EA?style=flat-square" />
<img src="https://img.shields.io/badge/RAG-2563EB?style=flat-square" />

</div>

---

## 👨‍💻 About Me

I'm a **Software Engineering M.S. student at South China Normal University (Class of 2028)**, focusing on LLM application development, AI Agent engineering, and backend systems.

I enjoy turning emerging AI technologies into practical, reliable engineering applications — from multi-agent orchestration and knowledge retrieval to enterprise system integration and distributed task processing.

My engineering interests cover three major areas:

<table>
<tr>
<td width="33%" valign="top">

### 🤖 AI Agent Engineering

- Multi-Agent Systems
- LangGraph & LangChain
- Agent Skills
- MCP Integration
- RAG & Function Calling
- Evidence-Grounded Generation
- Docker Sandbox

</td>
<td width="33%" valign="top">

### ⚙️ Backend Engineering

- Java & Spring Boot
- Spring AI
- MySQL & Redis
- RabbitMQ
- Distributed Systems
- Asynchronous Processing
- Reliability & Performance

</td>
<td width="33%" valign="top">

### 🔬 AI Research

- Multimodal Learning
- Visual Question Answering
- Document Understanding
- OCR-Rich VQA
- Parameter-Efficient Fine-Tuning
- Multimodal LLMs

</td>
</tr>
</table>

### What I Build

- **Intelligent Agents:** Dynamic task decomposition, parallel execution, tool orchestration, and business analysis workflows.
- **Enterprise AI Applications:** RAG knowledge bases, MCP-based business integration, structured data querying, and collaborative AI assistants.
- **Reliable Backend Systems:** Asynchronous task scheduling, message delivery guarantees, idempotency, concurrency control, and performance optimization.
- **Multimodal AI Systems:** Document understanding, OCR-rich visual question answering, and parameter-efficient model adaptation.

---

# 🚀 Featured Projects

## 1. ResearchPilot — Retail Business Analytics Agent with Feishu Integration

**Python · FastAPI · LangGraph · Agent Skills · RAG · MCP · Docker · SQLite · Feishu**

[![Repository](https://img.shields.io/badge/Repository-View%20Project-181717?style=for-the-badge&logo=github)](https://github.com/qianmu233/research-pilot/tree/release/retail-feishu-public-v2)

An AI assistant for e-commerce operations, built on historical retail transaction data to support business metric queries, sales fluctuation analysis, customer segmentation, and business review reports delivered through Feishu (Lark).

**Key Engineering Contributions**

- Standardized business metrics including sales revenue, order count, average order value, and repeat purchase rate. Mapped common natural-language questions to validated SQL queries and routed complex analysis to the Agent workflow.
- Built a LangGraph Supervisor-Worker workflow using Send for parallel task dispatch and reusable Agent Skills for product- and region-level sales attribution, customer RFM analysis, and multidimensional business reviews.
- Implemented hybrid retrieval with BGE, pgvector, BM25, and RRF, supporting citation verification and supplementary retrieval. Integrated read-only Java ERP tools for sales, product rankings, and order queries via MCP.
- Implemented CSV/Excel validation, cleaning, read-only SQL queries, and chart generation. Used Docker sandboxes with file, network, and resource restrictions, plus data partitioning and parallel containers.
- Implemented SQLite-backed long-term memory, cross-session retrieval, context management, query caching, unified local/cloud model interfaces, model-call budgets, and checkpoint-based task recovery.
- Mapped Feishu identities to local business accounts and enforced RBAC for tool invocation, model access, and report delivery, with account-level isolation of tasks, reports, and memory.
- Integrated the official Feishu SDK through a persistent connection, supporting event deduplication, asynchronous processing, human approval, idempotent report publishing, and Bitable registration.

**Evaluation Results**

- On 1,033,036 historical retail transaction rows, all 45 business query cases and 40 sales fluctuation analysis results matched independent SQL calculations.
- Across 12 business query tasks, standardized SQL improved accuracy from 83.33% to 100% and reduced P50 response time from 5.335 s to 32 ms compared with direct LLM-generated SQL.
- Built a knowledge base of 533 documents and 13,648 chunks. On 104 retrieval samples, English BGE achieved 75.00% Recall@5 versus 65.38% for BM25.
- Across 30 business analysis and authorization tasks, MCP tool selection accuracy reached 96.7%; 213 returned numeric fields matched SQL results.
- Across 30 tabular analysis tasks, sandboxed script execution improved numeric accuracy from 78.5% to 97.3% and reduced token consumption by 35.7%.

---

## 2. Asynchronous AI Task Processing Platform

**Java 17 · Spring Boot · MySQL · RabbitMQ · Redis · Lua**

<a href="https://github.com/qianmu233/async-ai-task-platform">
  <img src="https://img.shields.io/badge/Repository-View%20Project-181717?style=for-the-badge&logo=github" />
</a>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />

A reliable asynchronous processing platform for long-running LLM requests, decoupling task acceptance, background execution, and result retrieval.

**Key Engineering Contributions**

- Built an asynchronous task processing platform for long-running LLM requests, decoupling task acceptance, background execution, and result retrieval.
- Implemented idempotent submission, Transactional Outbox, RabbitMQ publisher confirms and returns, manual acknowledgements, CAS-based execution claims, execution-token validation, timeout protection, and Redis Lua rate limiting.
- Instrumented task execution stages to identify an Outbox dispatch bottleneck. Optimized dispatch through **batch claiming, per-message publisher confirmation, and batched state updates**, while preserving concurrency control and retry mechanisms.
- Conducted a controlled **50,000-task benchmark** using real MySQL, RabbitMQ, and Redis, two workers, a submission rate of 65 tasks/s, and identical 20–50 ms HTTP Mock model delays:

  - Reduced end-to-end P95 latency from **189.80 s to 190.32 ms** by eliminating sustained dispatch backlog.
  - Increased task completion throughput from **51.26 to 64.99 tasks/s (+26.8%)**.
  - Reduced the sampled peak of pending Outbox events from **9,503 to 8**.

- Validated concurrent idempotent submissions, duplicate-message handling, timeout protection, and late-result rejection.
- Integrated a Shadcn Admin-based monitoring frontend supporting task submission, execution timelines, result retrieval, and historical benchmark comparisons. Passed **151 automated regression tests**.

**Architecture Highlights**

`Transactional Outbox` · `RabbitMQ Confirm/Return` · `Manual ACK` · `CAS` · `Idempotency` · `Redis Lua` · `Retry & Timeout Protection`

---

## Additional Projects

### Enterprise Knowledge Base & ERP Q&A Platform

[View repository](https://github.com/qianmu233/enterprise-rag-erp-assistant) · Java 17 · Spring Boot · Spring AI · MySQL · Redis · pgvector · MCP

Extended an existing Spring AI application with enterprise document retrieval, structured ERP queries, read-only MCP tools, authorization, caching, and cursor-based pagination. Provides the Java ERP tool service used by ResearchPilot.

Based on [ly1836/spring-ai-rag-demo](https://github.com/ly1836/spring-ai-rag-demo), with additional business functionality, retrieval optimization, performance improvements, and integration work.

### Agent Tool Invocation Security Gateway

[View repository](https://github.com/qianmu233/agent-security-gateway) · Java 17 · Spring Security · MCP · LangGraph

A separate security engineering project exploring identity mapping, RBAC, tenant isolation, resource authorization, audit logging, and single-JVM replay protection through one-time write intents.

---

# 🔬 Research & Publications

- **GSP-LoRA: Grounding-Guided Structure-Preserving Low-Rank Adaptation for OCR-Rich VQA** — First author, ICASSP (under review).
- **BAPO: Bridge-After Parameter-Efficient Optimization for OCR-Rich Visual Question Answering and Document Understanding** — First author, PRICAI (accepted).

Research interests: OCR-rich visual question answering, multimodal document understanding, and parameter-efficient fine-tuning.

---

# 🛠️ Technical Skills

### Programming Languages

<img src="https://skillicons.dev/icons?i=python,java,cpp,mysql" />

- Python · Java · SQL · C++

### LLM Application Development

- LangChain · Spring AI · Function Calling · MCP · SSE
- OpenAI-Compatible APIs · Model Integration · Structured Output · Ollama

### Agent Engineering

- LangGraph · Multi-Agent Systems · Agent Skills
- Supervisor-Worker · Parallel Subgraphs · Conditional Routing
- Checkpointing · Task Recovery · Token Budgeting

### Context & Tool Engineering

- Progressive Disclosure · Evidence Management
- MCP Client/Server · Docker-Based Sandbox
- Structured Tool Calling · Pydantic

### RAG & Information Retrieval

- BGE · Embedding · BM25 · Reciprocal Rank Fusion (RRF)
- Reranking · PostgreSQL · PgVector · ONNX Runtime

### Backend & Distributed Systems

- FastAPI · Spring Boot · Spring Security
- MySQL · RabbitMQ · Redis · SQLite
- REST APIs · Distributed Task Processing

### Reliability & Performance

- Transactional Outbox · Idempotency · CAS
- Redis Lua · Cache Aside · SQL Optimization
- Publisher Confirms · Manual Acknowledgements
- Concurrency Control · Retry & Timeout Protection

### Testing & Infrastructure

- pytest · JUnit 5 · Docker · Docker Compose
- Maven · Git · Linux

### AI Research

- PyTorch · Multimodal Learning
- Visual Question Answering · LoRA · PEFT

---

# 🎯 Career Interests

I'm actively seeking internship opportunities in:

- LLM Application Development
- AI Agent & Multi-Agent Development
- AI Application Engineering
- Java Backend Engineering
- AI Platform Engineering

**Availability**

- 5+ days per week
- 6+ months
- Available immediately

I'm particularly interested in engineering teams building practical AI products, intelligent agents, and reliable backend platforms.

---

<div align="center">

### Thanks for visiting my profile! 👋

**Building with AI. Engineering for Reliability.**

<a href="https://github.com/qianmu233">
  <img src="https://img.shields.io/badge/Follow%20My%20Journey-GitHub-181717?style=for-the-badge&logo=github" />
</a>

</div>
