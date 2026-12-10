# Hi, I'm Qianmu 👋

I'm a **Software Engineering M.S. student at South China Normal University (Class of 2028)**.

I focus on **LLM application development, AI Agents, Multi-Agent systems, and backend engineering**, with an interest in building reliable, practical, and evidence-grounded AI applications.

My projects cover multi-agent research workflows, Agent Skills, MCP-based system integration, sandboxed data analysis, enterprise RAG, and reliable asynchronous task processing.

My research focuses on multimodal visual question answering, document understanding, and parameter-efficient fine-tuning.

## 🚀 Featured Projects

### 1. [ResearchPilot: Multi-Agent Research & Analysis Platform](https://github.com/qianmu233/research-pilot)

**ResearchPilot：多技能、多智能体自主调研与分析平台**

`Python` `FastAPI` `LangChain` `LangGraph` `Multi-Agent` `Agent Skills` `MCP` `Function Calling` `Sandbox` `RAG` `BGE` `PgVector` `SQLite`

- Developed a **Supervisor-Worker multi-agent architecture** supporting dynamic task decomposition, parallel subgraphs, evidence assessment, report generation, and citation verification.
- Implemented reusable Agent Skills with skill discovery, routing, progressive loading, and version-aware recovery. Integrated atomic shared model-call budgets and persistent subtask-level crash recovery.
- Expanded the knowledge base to **533 public technical documents and 13,648 chunks**. On an independent retrieval benchmark, English BGE improved Recall@5 from **65.38% to 75.00%** and MRR@5 from **50.70% to 59.10%** over BM25.
- Integrated a Python MCP Client with a Java ERP MCP Server backed by **1,033,036 historical retail transactions**. DeepSeek selected the correct tools in 29/30 evaluation tasks, with **35/35 executed MCP calls successful** and 213 business numeric fields matching independent SQL results.
- Implemented Docker-based isolated data analysis using registered scripts and resource restrictions. Across 30 paired CSV/Excel tasks, improved numeric accuracy from **78.5% to 97.3%** while reducing total token consumption by **35.7%**, with an increase in end-to-end P95 latency from 0.91 s to 3.27 s.
- Validated million-row batch processing across 52 data partitions using two parallel containers. Processed **1,033,036 rows in 66.50 s and 69.22 s** across two runs, with aggregate results matching independent SQL calculations.
- Integrated a DeerFlow-based frontend and validated task recovery, MCP integration, sandbox execution, report export, and **157 automated regression tests**.

### 2. [Enterprise Knowledge Base & ERP Q&A Platform](https://github.com/qianmu233/enterprise-rag-erp-assistant)

**企业知识库与 ERP 智能问答平台**

`Java 17` `Spring Boot` `Spring AI` `RAG` `Function Calling` `MCP` `PgVector` `MySQL` `Redis` `SSE`

- Extended an existing Spring AI application to combine enterprise document retrieval with structured business queries, including sales, inventory, orders, and sales rankings.
- Integrated **RAG and Function Calling** with role-based and data-level authorization. Improved SSE streaming through cross-chunk buffering and incremental sanitization while preserving business fields.
- Implemented an MCP Server exposing four read-only business tools through Streamable HTTP, reusing existing Java services and business authorization logic.
- Imported **1,033,036 historical retail transaction records** and optimized deep pagination using database indexes and cursor-based pagination, reducing P95 query latency from **53.35 ms to 8.55 ms** and scanned rows from 20,025 to 25.
- Implemented Redis caching using the Cache Aside pattern, with post-commit cache invalidation and database fallback. Under 50 concurrent clients, sales-ranking query throughput increased by **57.1%**, while P95 latency decreased by 45.2%.
- On an independent 350-question retrieval benchmark, improved Recall@5 from **55.14% to 73.93%** through hybrid retrieval and term-coverage reranking.
- Integrated a RAGFlow-based frontend supporting document citations, business queries, role-based access control, and MCP tool demonstrations. Passed **434 automated regression tests**.

Based on [ly1836/spring-ai-rag-demo](https://github.com/ly1836/spring-ai-rag-demo), with additional business functionality, retrieval optimization, performance improvements, and integration work.

### 3. [Asynchronous AI Task Processing Platform](https://github.com/qianmu233/async-ai-task-platform)

**大模型异步任务处理平台**

`Java 17` `Spring Boot` `MySQL` `RabbitMQ` `Redis` `Lua` `Transactional Outbox` `CAS`

- Built an asynchronous task processing platform for long-running LLM requests, decoupling task acceptance, background execution, and result retrieval.
- Implemented idempotent submission, Transactional Outbox, RabbitMQ publisher confirms and returns, manual acknowledgements, CAS-based execution claims, execution-token validation, timeout protection, and Redis Lua rate limiting.
- Instrumented task execution stages to identify an Outbox dispatch bottleneck. Optimized dispatch through **batch claiming, per-message publisher confirmation, and batched state updates**, while preserving concurrency control and retry mechanisms.
- In a controlled **50,000-task benchmark** using real MySQL, RabbitMQ, and Redis, two workers, and identical 20–50 ms HTTP Mock model delays:
  - Reduced end-to-end P95 latency from **189.80 s to 190.32 ms** by eliminating sustained dispatch backlog.
  - Increased task completion throughput from **51.26 to 64.99 tasks/s (+26.8%)**.
  - Reduced the sampled peak of pending Outbox events from **9,503 to 8**.
- Validated concurrent idempotent submissions, duplicate-message handling, timeout protection, and late-result rejection.
- Integrated a Shadcn Admin-based monitoring frontend supporting task submission, execution timelines, result retrieval, and historical benchmark comparisons. Passed **151 automated regression tests**.

### 4. [Agent Tool Invocation Security Gateway](https://github.com/qianmu233/agent-security-gateway)

**Agent 工具调用安全授权网关**

`Java 17` `Spring Security` `MCP` `LangGraph` `RBAC`

- Built an MCP security gateway integrating a Python LangGraph Agent with a Java backend, enforcing identity mapping, role-based access control, tenant isolation, resource authorization, and audit logging.
- Implemented a one-time **Write Intent** mechanism with a 60-second expiration and synchronized authorization consumption to prevent concurrent replay within a single JVM.
- Validated 24 MCP HTTP security scenarios, with **8/8 authorized requests accepted and 16/16 unauthorized requests rejected**. Additional concurrency tests covered 280 requests, including 220 rejected replay attempts.

## 📊 Selected Engineering Results

| Project | Metric | Baseline | Optimized |
|---|---|---:|---:|
| ResearchPilot | Retrieval Recall@5 | 65.38% | **75.00%** |
| ResearchPilot | Tabular numeric accuracy | 78.5% | **97.3%** |
| ResearchPilot | Tabular analysis token consumption | Baseline | **−35.7%** |
| Enterprise ERP | Deep pagination P95 | 53.35 ms | **8.55 ms** |
| Enterprise ERP | Sales-ranking query throughput | Baseline | **+57.1%** |
| Async AI Platform | End-to-end P95 | 189.80 s | **190.32 ms** |
| Async AI Platform | Task completion throughput | 51.26/s | **64.99/s** |
| Async AI Platform | Outbox sampled backlog peak | 9,503 | **8** |

All results are based on project-specific benchmarks and controlled evaluation settings. Detailed configurations, measurement methods, and limitations are documented in the corresponding repositories.

## 🛠️ Tech Stack

- **Languages:** Python · Java · SQL · C++
- **LLM Application Development:** LangChain · Spring AI · Function Calling · MCP · SSE
- **Agent Engineering:** LangGraph · Multi-Agent · Agent Skills · Supervisor-Worker · Parallel Subgraphs · Conditional Routing · Checkpointing
- **Context Engineering:** Progressive Disclosure · Evidence Management · Token Budgeting · Persistent Task States
- **Tool Execution:** MCP Client/Server · Docker-based Sandbox · Structured Tool Calling · Pydantic
- **RAG & Retrieval:** BGE · Embedding · BM25 · RRF · Reranking · PostgreSQL · PgVector · ONNX Runtime
- **Backend Engineering:** FastAPI · Spring Boot · Spring Security · MySQL · RabbitMQ · Redis · SQLite · REST API
- **Reliability & Performance:** Transactional Outbox · Idempotency · CAS · Redis Lua · Cache Aside · SQL Optimization
- **Testing & Infrastructure:** pytest · JUnit 5 · Docker · Docker Compose · Maven · Git · Linux
- **AI Research:** PyTorch · Multimodal Learning · Visual Question Answering · LoRA

## 🔬 Research Interests

- OCR-Rich Visual Question Answering
- Multimodal Document Understanding
- Parameter-Efficient Fine-Tuning
- Multimodal Large Language Models
- Evidence-Grounded LLM Applications

First author of two research papers:

- **PRICAI:** Accepted.
- **ICASSP:** Under review.

## 🎯 Career Interests

Open to internship opportunities in:

- LLM Application Development
- AI Agent & Multi-Agent Development
- AI Application Engineering
- Java Backend Engineering
- AI Platform Engineering

**Availability:** 5+ days per week · 6+ months · Available immediately

Thanks for visiting my profile! 👋
