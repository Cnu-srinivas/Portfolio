# Interview Prep Pack: Python AI/ML Engineer – GenAI & LLM Systems
**Precision Technologies Corp → client: FactSet** · prepared 23 Nov 2026

About **1,311 questions with answers** in 10 guides, plus 19 live-coding problems, 16 SQL problems, 23 questions for you to ask, and 6 full system designs.

Every topic in every guide is laid out the same way:
**Definition** (say it word for word) → **Drill-down** (sub-concepts, each term defined, how it works, variants, comparison tables, when to use or not, pros and cons) → **Theoretical example** (worked step by step with small numbers, timelines or diagrams, plus an analogy) → **Code** (short, after the theory) → **Common traps** → **Q&A** (Basic / Intermediate / Advanced / Scenario).
Each guide starts with a **Glossary** and ends with a **Cheat sheet** and a **Top 15–20 most likely questions** list.

---

## 1. The guides

| # | File | What's inside | Q&As |
|---|------|---------------|------|
| 00 | [00-company-role-and-behavioral.md](00-company-role-and-behavioral.md) | FactSet, Precision, Arionix (researched with sources), glossary of finance terms, FactSet AI products explained, your intro (60 s and 2 min), STAR project stories, HR/manager questions, questions to ask, day-before checklist | 51 + 23 to ask |
| 01 | [01-python-core-and-concurrency.md](01-python-core-and-concurrency.md) | Data model, dicts, generators, decorators, OOP/MRO, typing, memory · GIL, threads, processes, asyncio, TaskGroup, queues, semaphores, backpressure, timeouts, cancellation, retries + jitter, token bucket, circuit breaker, graceful shutdown, profiling · **19 live-coding problems** | 110 |
| 02 | [02-fastapi-and-api-engineering.md](02-fastapi-and-api-engineering.md) | ASGI, async vs def, Pydantic v2, dependency injection, API contracts, pagination, pooling, caching, SSE streaming, p95/p99, auth/JWT, serving LLMs, pytest, contract tests, deployment · full runnable example service with tests | 136 |
| 03 | [03-large-scale-data-and-unstructured-data.md](03-large-scale-data-and-unstructured-data.md) | SQL (window functions, keyset, upserts) + **16 SQL problems** · ETL/ELT, CDC, backfills · Pandas, Polars, Spark (shuffle, skew, salting), DuckDB · Parquet, Iceberg · PDFs, emails, entity resolution, schema evolution, SCD2 · data quality, lineage · choosing databases | 129 |
| 04 | [04-rag-and-vector-databases.md](04-rag-and-vector-databases.md) | Chunking, embeddings, flat/IVF/HNSW/PQ, vector DB comparison, metadata filtering, index refresh, BM25 + hybrid + RRF, rerankers, HyDE, GraphRAG, text-to-SQL vs RAG, Recall@K/MRR/nDCG by hand, RAGAS, entitlements · full design exercise | 126 |
| 05 | [05-llm-fundamentals-and-fine-tuning.md](05-llm-fundamentals-and-fine-tuning.md) | Tokens/BPE, attention, KV cache, MoE, reasoning models, decoding, prompting + injection, structured outputs, hallucinations, LLM evaluation, vLLM/serving · **SFT, LoRA, QLoRA, DPO, GPU memory math, dataset curation, prompt vs RAG vs fine-tune** · responsible AI in finance | 148 |
| 06 | [06-langchain-langgraph-and-ai-agents.md](06-langchain-langgraph-and-ai-agents.md) | Agent patterns, ReAct, tool calling, MCP · LangChain 1.x (`create_agent`, middleware, LCEL) · LangGraph (state, reducers, Send, Command, checkpointers, time travel, interrupt/human approval) · multi-agent, reliability, LangSmith evaluation, cost, deployment · 2 full code examples + analyst-copilot design | 163 |
| 07 | [07-aws-for-genai-and-data.md](07-aws-for-genai-and-data.md) | IAM, VPC endpoints, S3, KMS · Lambda, ECS, EKS, GPU instances · API Gateway, SQS, Step Functions · **Bedrock** (Converse, quotas, prompt caching, routing, Guardrails, Knowledge Bases, AgentCore), SageMaker · OpenSearch, pgvector, S3 Vectors · Glue, Athena, EMR, DynamoDB · CDK/Terraform, security, cost · 2 architecture walkthroughs | 141 |
| 08 | [08-production-reliability-cost-and-system-design.md](08-production-reliability-cost-and-system-design.md) | Testing, CI/CD, IaC, observability (OpenTelemetry, SLOs, error budgets), incidents and root-cause analysis, resilience patterns, OWASP + OWASP LLM Top 10 · **AI cost: prompt/response/semantic caching, model routing, batching, token budgets** · **6 system designs** (incl. Arionix-style SDLC context assistant) | 162 |
| 09 | [09-ml-and-deep-learning-fundamentals.md](09-ml-and-deep-learning-fundamentals.md) | Bias–variance, leakage, imbalance, trees/boosting, metrics by hand, gradient descent, backprop, transformers bridge, FinBERT vs LLM, finance time series (walk-forward), MLOps and drift, statistics | 145 |

---

## 2. Where each JD section is covered

| JD section | Main guide | Also in |
|---|---|---|
| Key responsibilities (scalable Python, async pipelines, APIs, RAG, agents, cost, reliability) | 08 §I (system design) | all |
| 1. Python concurrency & performance | 01 Part B | 02 §B, §F |
| 2. FastAPI | 02 | 01 B14, 07 §B–C |
| 3. Large-scale data processing | 03 §1–7 | 07 §F |
| 4. Structured & unstructured data | 03 §8–10 | 04 §B |
| 5. Vector databases & retrieval | 04 | 07 §E |
| 6. GenAI – LangChain & LangGraph | 06 | 05 §4, 04 §G |
| 7. Engineering practices & reliability | 08 §A–F | 02 §I–J, 07 §G–H |
| 8. AI cost optimization & caching | 08 §G–H | 07 §J, 06 §J |
| LLM training & fine-tuning | 05 §8–9 | 07 §D |
| "AI/ML" basics (not in the JD text, but likely asked) | 09 | — |
| Company, role, behavioral | 00 | 08 §I.6 (Arionix) |

---

## 3. Study plan

**If you have 3 days**
- **Day 1 (morning):** 00 (read fully, rehearse your intro and 4 stories aloud) · **(afternoon):** 06 and 04, definitions, theory examples and Top 20 only.
- **Day 2:** 01 Part B + 5 live-coding problems (C3 async crawler, C4 retry decorator, C7 merge intervals, C10 producer-consumer, C16 RAG chunker) · 02 sections B, C, D, F · 08 section G (AI cost).
- **Day 3:** 05 §8 (fine-tuning) · 03 §5 Spark + §6 Parquet (your weakest area) · 07 §D Bedrock · then every guide's **Cheat sheet + Top questions** as a final pass.

**If you have 7 days:** one guide per day in this order: 06 → 04 → 01 → 02 → 05 → 03 + 09 → 07 + 08. Do 00 first and again the night before.

**Night before:** 00 (intro, stories, questions to ask) + all Cheat sheets. Nothing new.

---

## 4. The 25 must-know items (if they ask only one thing per topic)

1. GIL: what it blocks, why threads still help for I/O, and when to use processes (01 B1–B2)
2. Bounded concurrency with `asyncio.Semaphore` for 10,000 LLM calls (01 B9)
3. Retries with exponential backoff + jitter, and why jitter (01 B11)
4. Backpressure via bounded queues (01 B8)
5. `async def` vs `def` endpoints in FastAPI, and the blocking-call trap (02 §B)
6. Dependency injection with `yield` (02 §D)
7. Cursor vs offset pagination (02 §E)
8. p95/p99: what they mean and how to compute them (02 §F)
9. SSE streaming of LLM tokens (02 §H)
10. Spark shuffle + skew + salting (03 §5)
11. Parquet + partitioning + predicate pushdown (03 §6)
12. Idempotent backfill (03 §2)
13. Chunking strategies and trade-offs (04 §B)
14. HNSW vs IVF (04 §D)
15. Hybrid search + RRF + reranking (04 §F)
16. Recall@K / MRR / nDCG by hand (04 §H)
17. Pre- vs post-filtering, and document permissions (entitlements) (04 §E, §I)
18. Attention, KV cache, temperature (05 §1–2)
19. Prompt vs RAG vs fine-tune decision (05 §8)
20. LoRA vs QLoRA + GPU memory math (05 §8)
21. ReAct loop + tool calling under the hood (06 §A–B)
22. LangGraph state, reducers, checkpointer, `interrupt()` (06 §D–F)
23. Supervisor multi-agent + loop guards (06 §G–H)
24. Semantic caching + model routing + cost per request (08 §G)
25. Bedrock throttling + VPC endpoints for keeping data private (07 §D, §A)

---

## 5. Before the interview

- **Fill in the placeholders.** Search every file for `[your` and replace each one with your real numbers and stories. Nothing about your own work was made up. If you don't have a number, use a qualitative answer instead.
- **Check "verify" marks** on fast-moving facts (library versions, AWS limits, prices).
- **Risks the research flagged** (details in 00):
  - "Why leave Bridgetown after ~6 months?"
  - Explain your side roles (Masai TA, Walker Sands via Balihans, ShaktyAI) one consistent way, because background checks look for overlapping jobs.
  - Describe your LLaMA work as continued pretraining with LoRA, not instruction tuning (SFT).
  - Spark/Polars is your thinnest area.
  - Confirm the location and level with the recruiter.
  - Precision also runs paid training-and-placement programs, so confirm there's no fee or bond in the offer.
- **Know FactSet's AI story in one breath:**
  - first Chief AI Officer (Mar 2026)
  - MCP server for AI-ready data (Dec 2025, 650+ clients engaged)
  - an AI beta rolled out to 85k+ users, plus AI Document Search
  - an internal client-assist agent that resolves 30%+ of requests with no human involved
  - managing token spend across multiple clouds

  Sources are in 00.
