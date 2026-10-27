==========================================================================================
START (MONTH 0): EXISTING 5-YEAR FOUNDATION (ZERO AI KNOWLEDGE)
==========================================================================================
  [Oracle GoldenGate (Redo/Trail Logs)] + [ACID & Offset Recovery] + [SQL & Linux Basics]
                                            │
                                            ▼
==========================================================================================
STAGE 1 (MONTHS 1–3): AI LITERACY & VECTOR MATH INTUITION (LEVEL 0 — BEGINNER)
==========================================================================================
  ┌─ AI CONCEPTS (FROM SCRATCH) ──────────────────┬─ AI TECH & TOOLS ────────────────────┐
  │ • AI vs ML vs Deep Learning vs GenAI          │ • Python 3.11+ (OOP, Async, APIs)    │
  │ • Vectors (1D Arrays) & Matrices              │ • NumPy (Vector/Matrix Operations)   │
  │ • Cosine Similarity & Dot Product Math        │ • Pandas & Polars (Dataframes)       │
  │ • Mean, Variance, Percentiles (p95/p99 Drift) │ • JupyterLab, Git, Docker, pytest    │
  └───────────────────────────────────────────────┴──────────────────────────────────────┘
  ► DATA PLATFORM ALIGNMENT: Layer 1 (Advanced SQL, dbt, Dockerized Python Pipelines)
  ► STAGE 1 MILESTONE: Write a pure NumPy Cosine Similarity search engine from scratch
                                            │
                                            ▼
==========================================================================================
STAGE 2 (MONTHS 4–6): CLASSICAL ML & TABULAR FEATURE ENGINEERING (LEVEL 1 — FOUNDATION)
==========================================================================================
  ┌─ AI CONCEPTS (FROM SCRATCH) ──────────────────┬─ AI TECH & TOOLS ────────────────────┐
  │ • Supervised vs Unsupervised Learning         │ • Scikit-Learn (Pipelines, Metrics)  │
  │ • Features (Inputs) vs Target Labels (Output) │ • XGBoost & LightGBM (Tabular ML)    │
  │ • Batch Training vs Real-Time Inference       │ • Feast (Feature Definition Basics)  │
  │ • Point-in-Time Correctness & Data Leakage    │ • Redis (Low-Latency Feature Cache)  │
  └───────────────────────────────────────────────┴──────────────────────────────────────┘
  ► DATA PLATFORM ALIGNMENT: Layer 2 (Debezium CDC, Apache Kafka, Schema Registry)
  ► STAGE 2 MILESTONE: Stream CDC events via Kafka to compute rolling ML fraud features
                                            │
                                            ▼
==========================================================================================
STAGE 3 (MONTHS 7–9): DEEP LEARNING, LLMs & EMBEDDINGS (LEVEL 2 — CORE GENAI)
==========================================================================================
  ┌─ AI CONCEPTS (FROM SCRATCH) ──────────────────┬─ AI TECH & TOOLS ────────────────────┐
  │ • Neural Networks & Transformer Self-Attention│ • Hugging Face Sentence-Transformers │
  │ • Tokenization, Context Windows & Token Costs │ • Ollama (Local Llama / Mistral LLMs)│
  │ • Text-to-Vector Embeddings (Semantic Space)  │ • OpenAI / Gemini / AWS Bedrock SDKs │
  │ • System Prompts, Temperature (0.0), JSON Mode│ • Pydantic (Structured JSON Outputs) │
  │ • LLM Tool / Function Calling Mechanics       │ • BAAI/bge & text-embedding-3 Models │
  └───────────────────────────────────────────────┴──────────────────────────────────────┘
  ► DATA PLATFORM ALIGNMENT: Layer 3 (PySpark Structured Streaming, Iceberg, Databricks)
  ► STAGE 3 MILESTONE: PySpark job converting unstructured Iceberg records into Embeddings
                                            │
                                            ▼
==========================================================================================
STAGE 4 (MONTHS 10–12): VECTOR DATABASES, HYBRID RAG & AI PRIVACY (LEVEL 3 — INTERMEDIATE)
==========================================================================================
  ┌─ AI CONCEPTS (FROM SCRATCH) ──────────────────┬─ AI TECH & TOOLS ────────────────────┐
  │ • Why RAG Beats Fine-Tuning for Live Data     │ • Qdrant / Milvus / pgvector         │
  │ • Recursive & Semantic Document Chunking      │ • Databricks Vector Search           │
  │ • Vector Indexing: HNSW & IVF Graph Internals │ • LlamaIndex & LangChain (Ingestion) │
  │ • Hybrid Search (Dense Vector + Sparse BM25)  │ • Cross-Encoder Rerankers (Cohere/HF)│
  │ • Cross-Encoder Reranking & Metadata Filters  │ • Microsoft Presidio (PII Redaction) │
  │ • In-Stream PII Masking & Vector RBAC/ABAC    │ • Guardrails AI / NeMo Guardrails    │
  └───────────────────────────────────────────────┴──────────────────────────────────────┘
  ► DATA PLATFORM ALIGNMENT: Layer 4 (Soda/GX Data Contracts, Unity Catalog, OpenMetadata)
  ► STAGE 4 MILESTONE: DPDP-Compliant Hybrid RAG with PII masking & RBAC metadata filters
                                            │
                                            ▼
==========================================================================================
STAGE 5 (MONTHS 13–15): STREAMING RAG & REAL-TIME FEATURE STORES (LEVEL 4 & 5 — ADVANCED)
==========================================================================================
  ┌─ AI CONCEPTS (FROM SCRATCH) ──────────────────┬─ AI TECH & TOOLS ────────────────────┐
  │ • Event-Driven Streaming RAG (Zero Stale Data)│ • Debezium + Kafka -> Vector Sink    │
  │ • Incremental Re-Embedding on DB CDC Changes  │ • PySpark Streaming / RisingWave     │
  │ • Real-Time Vector Upserts, Deletes & TTL     │ • Feast (Iceberg Offline + Redis     │
  │ • Dual-Store Feature Architecture (<10ms SLA) │   Online Feature Store Sync)         │
  │ • End-to-End Lineage: Source DB -> Vector DB  │ • Unity Catalog / OpenMetadata APIs  │
  └───────────────────────────────────────────────┴──────────────────────────────────────┘
  ► DATA PLATFORM ALIGNMENT: Layer 5 (Full Integration of Roadmap 1 + Roadmap 2 + AI)
  ► STAGE 5 MILESTONE: Live Postgres/Oracle update -> CDC -> PII Gate -> Qdrant in <5 sec
                                            │
                                            ▼
==========================================================================================
STAGE 6 (MONTHS 16–18): PRODUCTION LLMOPS, EVALS & AGENTIC DATA (LEVEL 6 — EXPERT)
==========================================================================================
  ┌─ AI CONCEPTS (FROM SCRATCH) ──────────────────┬─ AI TECH & TOOLS ────────────────────┐
  │ • Quantitative RAG Evaluation (CI/CD Gates)   │ • Ragas (Faithfulness, Context Recall│
  │ • Hallucination, Context Recall & Freshness   │   & Answer Relevance Scoring)        │
  │ • Embedding Drift, Model Drift & Token Cost   │ • MLflow & Langfuse / Arize Phoenix  │
  │ • Semantic Caching & Vector Quantization      │ • Redis Semantic Cache               │
  │ • Agentic Data Access & Stateful Workflows    │ • MCP (Model Context Protocol) Server│
  │ • Containerized AI Infrastructure Deployment  │ • LangGraph, Docker, K8s & Terraform │
  └───────────────────────────────────────────────┴──────────────────────────────────────┘
  ► DATA PLATFORM ALIGNMENT: Layer 6 (Master Capstone, System Design & Interview Prep)
  ► STAGE 6 MILESTONE: Governed Streaming RAG + Feast Platform with Ragas CI & MCP Server
                                            │
                                            ▼
==========================================================================================
END GOAL (MONTH 18): SENIOR AI DATA PLATFORM ENGINEER (6.5 YRS TOTAL EXPERIENCE)
==========================================================================================
  ┌──────────────────────────────────────────────────────────────────────────────────────┐
  │ • IDENTITY: Real-Time Streaming (CDC/Kafka/Iceberg) + Governance + Vector/RAG Infra  │
  │ • TARGET ROLES: AI Data Platform Engineer | Streaming RAG Engineer | DataOps/Gov Eng │
  │ • TARGET COMPENSATION: ₹28–42 LPA (At 18 Months) ──► ₹50–80+ LPA (At 3–5 Years)      │
  └──────────────────────────────────────────────────────────────────────────────────────┘
