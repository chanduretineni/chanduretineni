# Chandu Retineni

**Backend & AI Software Engineer | Python, FastAPI, Distributed Systems & Production LLM Agents**

[![Portfolio](https://img.shields.io/badge/Portfolio-chanduretineni.github.io-0A66C2?style=for-the-badge)](https://chanduretineni.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/chandu-retineni-64864819a/)
[![Email](https://img.shields.io/badge/Email-chanduretineni%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:chanduretineni@gmail.com)

## About

AI & Backend Software Engineer with 4+ years at IBM building async Python/FastAPI microservices and distributed backends.
I put deterministic backend guardrails around enterprise LLM agents: RBAC, validation, approvals and data scoping live in code, not in prompts.
I care about measurable production reliability: latency percentiles, tool-call success and cost.

## Production Highlights

- **Talent-review agent at scale:** led a ReAct talent-review agent and FastAPI backend serving **27k managers**, cutting errors by **90%**.
- **Agent reliability:** own observability for **6 live enterprise agents** at **98.9% tool-call reliability**, with weekly P50/P95/P99 latency and LLM cost tuning.
- **Distributed scheduling:** multi-pod scheduler built on MongoDB lease locks, plus BFS manager-chain delegation with duplicate-action prevention.
- **Access control and data residency:** DB-driven RBAC and ContextVar data-residency filtering across **6 microservices**.

## Featured Systems

### Multi-Tenant Agentic RAG & Document Intelligence Platform
*In active development — public release coming soon*

- FastAPI + LangGraph agent with Postgres checkpointing (`AsyncPostgresSaver`) and human-in-the-loop `interrupt()` approvals for idempotent writes.
- Hybrid search: pgvector HNSW + PostgreSQL full-text search, fused with RRF and cross-encoder reranking.
- Tenant/role ACLs enforced in SQL through a request-scoped ContextVar, not in prompts.
- Redis Lua rate limiting and version-keyed cache invalidation.
- Celery + S3 ingestion with idempotent jobs and a dead-letter queue.
- Automated evals and Langfuse tracing.

### Production LLM Gateway & Model Router
*In active development — public release coming soon*

- OpenAI-compatible async FastAPI proxy.
- Redis circuit breakers and pre-first-byte failover across providers.
- Complexity-based model routing and tenant-isolated semantic caching.
- Atomic Redis Lua USD budget controls and PII / prompt-injection guardrails.
- Kafka (Redpanda) telemetry feeding Prometheus and Grafana.

## Core Stack

- **AI & LLM Systems:** LLM Agents (ReAct, Tool Calling), LangGraph, RAG (Hybrid Search, Reranking), Model Routing, Semantic Caching, Guardrails, Automated Evals, Langfuse, OpenTelemetry
- **Backend & Distributed:** Python, FastAPI, asyncio, Pydantic, Microservices, REST / OpenAPI, Redis, Celery, Circuit Breakers, Distributed Locking, Idempotency, RBAC, OAuth 2.0 / JWT
- **Data & Messaging:** PostgreSQL (pgvector, FTS), MongoDB, IBM Db2, SQLAlchemy, Alembic, Apache Kafka, SQL
- **Cloud, Infra & Testing:** AWS (EC2, RDS, S3), Docker, Kubernetes / OpenShift, GitHub Actions CI/CD, Prometheus, Grafana, pytest, Locust

## Currently Focused On

- Production AI infrastructure
- Hybrid retrieval evaluations
- Distributed systems engineering
