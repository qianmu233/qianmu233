<div align="center">

# Hi, I'm Qianmu 👋

### AI Agent Engineer · LLM Application Developer · Backend Engineer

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

- **Intelligent Agents:** Dynamic task decomposition, parallel execution, tool orchestration, and automated research workflows.
- **Enterprise AI Applications:** RAG knowledge bases, MCP-based business integration, structured data querying, and collaborative AI assistants.
- **Reliable Backend Systems:** Asynchronous task scheduling, message delivery guarantees, idempotency, concurrency control, and performance optimization.
- **Multimodal AI Systems:** Document understanding, OCR-rich visual question answering, and parameter-efficient model adaptation.

---

# 🚀 Featured Projects

## 1. ResearchPilot — Multi-Agent Research & Analysis Platform

**Python · FastAPI · LangGraph · Agent Skills · MCP · RAG · Docker**

<a href="https://github.com/qianmu233/research-pilot/tree/release/retail-feishu-public-v2">
  <img src="https://img.shields.io/badge/Repository-View%20Project-181717?style=for-the-badge&logo=github" />
</a>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" />
<img src="https://img.shields.io/badge/MCP-6246EA?style=flat-square" />
<img src="https://img.shields.io/badge/RAG-2563EB?style=flat-square" />

A multi-skill, multi-agent research and enterprise analysis platform integrating autonomous research, enterprise knowledge retrieval, business tool invocation, and sandboxed data analysis.

**Key Engineering Contributions**

- Developed a **Supervisor-Worker multi-agent architecture** supporting dynamic task decomposition, parallel subgraphs, evidence assessment, report generation, and citation verification.
- Implemented reusable Agent Skills with skill discovery, routing, progressive loading, and version-aware recovery. Integrated atomic shared model-call budgets and persistent subtask-level crash recovery.
- Expanded the knowledge base to **533 public technical documents and 13,648 chunks**. On an independent retrieval benchmark, English BGE improved Recall@5 from **65.38% to 75.00%** and MRR@5 from **50.70% to 59.10%** over BM25.
- Integrated a Python MCP Client with a Java ERP MCP Server backed by **1,033,036 historical retail transactions**. DeepSeek selected the correct tools in 29/30 evaluation tasks, with **35/35 executed MCP calls successful** and 213 business numeric fields matching independent SQL results.
- Implemented Docker-based isolated data analysis using registered scripts and resource restrictions. Across 30 paired CSV/Excel tasks, improved numeric accuracy from **78.5% to 97.3%** while reducing total token consumption by **35.7%**, with an increase in end-to-end P95 latency from 0.91 s to 3.27 s.
- Validated million-row batch processing across 52 data partitions using two parallel containers. Processed **1,033,036 rows in 66.50 s and 69.22 s** across two runs, with aggregate results matching independent SQL calculations.
- Integrated a DeerFlow-based frontend and validated task recovery, MCP integration, sandbox execution, report export, and **157 automated regression tests**.

**Architecture Highlights**

`Supervisor-Worker` · `Parallel Subgraphs` · `Agent Skills` · `Progressive Disclosure` · `MCP Client/Server` · `Hybrid Retrieval` · `Docker Sandbox` · `SQLite Checkpointing`

---

## 2. Enterprise Knowledge Base & ERP Q&A Platform

**Java 17 · Spring Boot · Spring AI · RAG · MCP · MySQL · Redis · PgVector**

<a href="https://github.com/qianmu233/enterprise-rag-erp-assistant">
  <img src="https://img.shields.io/badge/Repository-View%20Project-181717?style=for-the-badge&logo=github" />
</a>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/Spring%20AI-6DB33F?style=flat-square&logo=spring&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />

An enterprise intelligent assistant combining document-based knowledge retrieval with structured ERP business queries and tool invocation.

**Key Engineering Contributions**

- Extended an existing Spring AI application to combine enterprise document retrieval with structured business queries, including sales, inventory, orders, and sales rankings.
- Integrated **RAG and Function Calling** with role-based and data-level authorization. Improved SSE streaming through cross-chunk buffering and incremental sanitization while preserving business fields.
- Implemented an MCP Server exposing four read-only business tools through Streamable HTTP, reusing existing Java services and business authorization logic.
- Imported **1,033,036 historical retail transaction records** and optimized deep pagination using database indexes and cursor-based pagination, reducing P95 query latency from **53.35 ms to 8.55 ms** and scanned rows from 20,025 to 25.
- Implemented Redis caching using the Cache Aside pattern, with post-commit cache invalidation and database fallback. Under 50 concurrent clients, sales-ranking query throughput increased by **57.1%**, while P95 latency decreased by 45.2%.
- On an independent 350-question retrieval benchmark, improved Recall@5 from **55.14% to 73.93%** through hybrid retrieval and term-coverage reranking.
- Integrated a RAGFlow-based frontend supporting document citations, business queries, role-based access control, and MCP tool demonstrations. Passed **434 automated regression tests**.

**Architecture Highlights**

`Spring AI` · `Hybrid RAG` · `Function Calling` · `MCP Server` · `Streamable HTTP` · `SSE` · `Redis Cache Aside` · `Cursor Pagination`

*Based on [ly1836/spring-ai-rag-demo](https://github.com/ly1836/spring-ai-rag-demo), with additional business functionality, retrieval optimization, performance improvements, and integration work.*

---

## 3. Asynchronous AI Task Processing Platform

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
- Conducted a controlled **50,000-task benchmark** using real MySQL, RabbitMQ, and Redis, two workers, and identical 20–50 ms HTTP Mock model delays:

  - Reduced end-to-end P95 latency from **189.80 s to 190.32 ms** by eliminating sustained dispatch backlog.
  - Increased task completion throughput from **51.26 to 64.99 tasks/s (+26.8%)**.
  - Reduced the sampled peak of pending Outbox events from **9,503 to 8**.

- Validated concurrent idempotent submissions, duplicate-message handling, timeout protection, and late-result rejection.
- Integrated a Shadcn Admin-based monitoring frontend supporting task submission, execution timelines, result retrieval, and historical benchmark comparisons. Passed **151 automated regression tests**.

**Architecture Highlights**

`Transactional Outbox` · `RabbitMQ Confirm/Return` · `Manual ACK` · `CAS` · `Idempotency` · `Redis Lua` · `Retry & Timeout Protection`

---

## 4. Agent Tool Invocation Security Gateway

**Java 17 · Spring Security · MCP · LangGraph · RBAC**

<a href="https://github.com/qianmu233/agent-security-gateway">
  <img src="https://img.shields.io/badge/Repository-View%20Project-181717?style=for-the-badge&logo=github" />
</a>
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" />
<img src="https://img.shields.io/badge/MCP-6246EA?style=flat-square" />

A security gateway connecting Python-based AI Agents with Java enterprise services, enforcing authorization before tool execution.

**Key Engineering Contributions**

- Built an MCP security gateway integrating a Python LangGraph Agent with a Java backend, enforcing identity mapping, role-based access control, tenant isolation, resource authorization, and audit logging.
- Implemented a one-time **Write Intent** mechanism with a 60-second expiration and synchronized authorization consumption to prevent concurrent replay within a single JVM.
- Validated 24 MCP HTTP security scenarios, with **8/8 authorized requests accepted and 16/16 unauthorized requests rejected**.
- Conducted additional concurrency tests covering 280 requests, including 220 rejected replay attempts.

**Architecture Highlights**

`MCP` · `Spring Security` · `RBAC` · `Tenant Isolation` · `Write Intent` · `Replay Protection` · `Audit Logging`

---

# 📊 Selected Engineering Results

| Project | Metric | Baseline | Optimized |
|:---|:---|---:|---:|
| ResearchPilot | Retrieval Recall@5 | 65.38% | **75.00%** |
| ResearchPilot | Tabular Numeric Accuracy | 78.5% | **97.3%** |
| ResearchPilot | Tabular Analysis Token Consumption | Baseline | **−35.7%** |
| Enterprise ERP | Deep Pagination P95 | 53.35 ms | **8.55 ms** |
| Enterprise ERP | Sales-Ranking Query Throughput | Baseline | **+57.1%** |
| Async AI Platform | End-to-End P95 | 189.80 s | **190.32 ms** |
| Async AI Platform | Task Completion Throughput | 51.26/s | **64.99/s** |
| Async AI Platform | Outbox Sampled Backlog Peak | 9,503 | **8** |

All results are based on project-specific benchmarks and controlled evaluation settings. Detailed configurations, measurement methods, and limitations are documented in the corresponding repositories.

---

# 🛠️ Technical Skills

### Programming Languages

<img src="https://skillicons.dev/icons?i=python,java,cpp,mysql" />

- Python · Java · SQL · C++

### LLM Application Development

- LangChain · Spring AI · Function Calling · MCP · SSE
- OpenAI-Compatible APIs · Model Integration · Structured Output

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
