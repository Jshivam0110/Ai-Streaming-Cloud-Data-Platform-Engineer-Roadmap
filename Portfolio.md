# 🚀 FinStream-AI: Enterprise Real-Time CDC Streaming, Medallion Lakehouse & AI Vector RAG Platform

### **A 10-Layer Production Blueprint Bridging Operational Databases (`Oracle 26ai` & `PostgreSQL 16`) to Cloud Lakehouses (`Kafka`, `PySpark`, `Delta Lake`, `dbt`) and Real-Time GenAI Copilots (`Vector Search`, `LangChain`, `FastAPI`)**

![Platform Status](https://img.shields.io/badge/PLATFORM-FINSTREAM--AI%2010--LAYER%20ARCHITECTURE-2ea44f?style=for-the-badge&labelColor=1f2428)
![CI/CD Gate](https://img.shields.io/badge/GITHUB%20ACTIONS%20CI%2FCD-4%20QUALITY%20GATES%20PASSING-2cbe4e?style=for-the-badge&labelColor=1f2428)
![Privacy Gate](https://img.shields.io/badge/DPDP%20PII%20GOVERNANCE-%5BAADHAAR%20REDACTED%5D%20VERIFIED-007ec6?style=for-the-badge&labelColor=1f2428)
![Latency SLA](https://img.shields.io/badge/END--TO--END%20CDC%20TO%20RAG%20SLA-%3C%203%20SECONDS-e05d44?style=for-the-badge&labelColor=1f2428)

#### 🎨 Color-Encoded Technology Stack by Architectural Phase

![Phase 0 Foundation](https://img.shields.io/badge/PHASE%200%20FOUNDATION-LINUX%20%7C%20BASH%20%7C%20SQL%20%7C%20PYTHON%203.12%20%7C%20AWS%20%7C%20DOCKER-4b5563?style=flat-square&labelColor=1f2937)
![Phase I CDC Ingestion](https://img.shields.io/badge/PHASE%20I%20CDC%20INGESTION-ORACLE%2026AI%20%7C%20POSTGRES%2016%20%7C%20OGG%2026AI%20REST%20%7C%20DEBEZIUM-d97706?style=flat-square&labelColor=78350f)
![Phase II Streaming Lakehouse](https://img.shields.io/badge/PHASE%20II%20LAKEHOUSE-KAFKA%20KRAFT%20%7C%20PYSPARK%20%7C%20S3%20DELTA%20LAKE%20%7C%20SNOWFLAKE%2FDATABRICKS%20%7C%20DBT-059669?style=flat-square&labelColor=064e3b)
![Phase III Real-Time AI & RAG](https://img.shields.io/badge/PHASE%20III%20AI%20%26%20RAG-GEMINI%2FHUGGINGFACE%20%7C%20ORACLE%2026AI%20VECTOR%20%7C%20CHROMADB%20%7C%20LANGCHAIN%20%7C%20FASTAPI-7c3aed?style=flat-square&labelColor=4c1d95)
![Phase IV Orchestration & CI/CD](https://img.shields.io/badge/PHASE%20IV%20DATAOPS%20%26%20MLOPS-APACHE%20AIRFLOW%20%7C%20GITHUB%20ACTIONS%20%7C%20PYTEST%20%7C%20CRON-2563eb?style=flat-square&labelColor=1e3a8a)

---

## 📌 1. Executive Summary: What Problem Does `FinStream-AI` Solve?

In modern banking, fintech, and e-commerce enterprises, data engineering and AI teams face two critical production failures:
1. **Fragmented Batch Pipelines & Duplicate Events:** Traditional ETL jobs poll operational databases hours late, miss hard `DELETE` operations, and duplicate transactions during network retries.
2. **Hallucinating Static AI Systems:** Most enterprise Retrieval-Augmented Generation (RAG) chatbots index static PDF snapshots. When a customer's failed UPI transaction is refunded in **Oracle 26ai** or their account balance updates in **PostgreSQL 16**, static vector databases continue serving stale, inaccurate answers—and fail to purge deleted customer data under right-to-be-forgotten privacy laws.

**`FinStream-AI`** solves both challenges in a single **10-Layer Event-Driven Streaming & Real-Time AI Platform**:
* Captures row-level `INSERT`, `UPDATE`, and `DELETE` changes in sub-seconds from **Oracle AI Database 26ai** (via **Oracle GoldenGate 26ai Microservices REST APIs**) and **PostgreSQL 16** (via **Debezium Logical WAL CDC**).
* Buffers and governs schema evolution through **Apache Kafka (KRaft) + Confluent Schema Registry**, deduplicates retries by monotonic **Oracle Commit $\text{SCN}$** in **PySpark Structured Streaming**, and scrubs sensitive Indian PII (`[Aadhaar Redacted]`, PAN, Phone) in memory before a single byte touches disk.
* Applies atomic `MERGE INTO` upserts onto **AWS S3 / MinIO Delta Lake** tables, transforms them into **Medallion Gold Star-Schema & Customer 360 marts** via **`dbt Core`**, and incrementally synchronizes unit-normalized vector embeddings ($\Vert\mathbf{v}\Vert_2 = 1.0$) into **Oracle 26ai AI Vector Search (`HNSW`)** and **ChromaDB**.
* Serves a zero-hallucination **LangChain + FastAPI + Streamlit Banking Copilot** that answers customer support and risk queries using operational data from **$3\text{ seconds}$ ago**—citing the exact **Oracle Commit $\text{SCN}$** in every response.

---

## 🗺️ 2. Master Executive Architecture Diagram (Layers 00 $\rightarrow$ 10)

```
=========================================================================================================
  PHASE 0 [SLATE]: ZERO-TO-ONE ENGINEERING FOUNDATION (LAYER-00)
  Ubuntu Linux (WSL2) | /etc (chmod 600) & /opt (chmod 750) | Cron | Adv SQL | Python 3.12 | AWS | Docker
=========================================================================================================
                                                    │
                                                    ▼
=========================================================================================================
  PHASE I [AMBER]: ENTERPRISE OLTP SOURCES & REAL-TIME LOG-BASED CDC INGESTION (LAYERS 01 - 02)
=========================================================================================================
  +-------------------------------------------------+   +-----------------------------------------------+
  | LAYER-01A/B: ORACLE AI DATABASE 26ai FREE       |   | LAYER-01A/B: POSTGRESQL 16 OLTP               |
  | • Tables: UPI_TRANSACTIONS, SUPPORT_TICKETS     |   | • Tables: finstream.customers, accounts       |
  | • ARCHIVELOG + FORCE LOGGING + ALL COLS SUP LOG |   | • wal_level=logical + REPLICA IDENTITY FULL   |
  +------------------------+------------------------+   +-----------------------+-----------------------+
                           │ (Redo Log Mining | Commit SCN)                     │ (pgoutput Slot | LSN)
                           ▼                                                    ▼
  +-------------------------------------------------+   +-----------------------------------------------+
  | LAYER-02A: ORACLE GOLDENGATE 26ai MICROSERVICES |   | LAYER-02B: DEBEZIUM KAFKA CONNECT (:8083)     |
  | • Zero-Touch Python REST API (/services/v2/)    |   | • Initial Snapshot + Live WAL Streaming       |
  | • Integrated Extract (EXT_FIN) + Kafka Handler  |   | • 10s Heartbeat Query (Prevents WAL Bloat)    |
  +------------------------+------------------------+   +-----------------------+-----------------------+
                           │                                                    │
                           └─────────────────────────┬──────────────────────────┘
                                                     ▼ (JSON/Avro LCR Streams Keyed by Primary Key)
=========================================================================================================
  PHASE II [EMERALD]: STREAMING BACKBONE & MEDALLION CLOUD LAKEHOUSE (LAYERS 03 - 06)
=========================================================================================================
  +-----------------------------------------------------------------------------------------------------+
  | LAYER-03A/B: APACHE KAFKA (KRAFT) + CONFLUENT SCHEMA REGISTRY (:9092 / :8081)                       |
  | • 3A: Enforces BACKWARD Schema Compatibility on Online DDL | Quarantines bad payloads to DLQ        |
  | • 3B: Hashes Primary Key (hash(PK) % 3) across 3 partitions -> Strict I -> U -> D SCN Ordering      |
  +--------------------------------------------------+--------------------------------------------------+
                                                     │
                                                     ▼
  +-----------------------------------------------------------------------------------------------------+
  | LAYER-04A/B: PYSPARK STRUCTURED STREAMING ENGINE (/opt/spark)                                       |
  | • 4A: 10-Min Event-Time Watermark + Two-Stage Oracle SCN Deduplication (ROW_NUMBER() BY scn DESC)   |
  | • 4B: Native Catalyst In-Flight PII Masking ([Aadhaar Redacted], AB*****34F, SHA-256 Tokenization)  |
  +--------------------------------------------------+--------------------------------------------------+
                                                     │
                                                     ▼
  +-----------------------------------------------------------------------------------------------------+
  | LAYER-05A/B: AWS S3 / MINIO OBJECT STORAGE + DELTA LAKE ACID ENGINE (s3a://finstream-lakehouse/)    |
  | • 5A: Immutable Date-Partitioned Bronze Audit Trail (Columnar Snappy Parquet)                       |
  | • 5B: Silver DeltaTable.merge() (DELETE on 'D', UPDATE when source.scn > target.scn) + CDF Enabled  |
  +--------------------------------------------------+--------------------------------------------------+
                                                     │
                                                     ▼
  +-----------------------------------------------------------------------------------------------------+
  | LAYER-06A/B: UNIFIED MEDALLION LAKEHOUSE (SNOWFLAKE / DATABRICKS / DUCKDB) + DBT CORE (/opt/dbt)    |
  | • 6A/B: Staging Views -> SCD Type 2 Customer Snapshot (`dbt snapshot`) -> SCN-Incremental Fact Mart |
  | • Builds `gold_customer_360_ai_context` + `context_md5_hash` + `assert_no_unmasked_pii_in_gold`     |
  +--------------------------------------------------+--------------------------------------------------+
                                                     │
                                                     ▼ (Triggers on Modified context_md5_hash / CDF)
=========================================================================================================
  PHASE III [PURPLE]: REAL-TIME AI CONTEXT, HYBRID VECTOR DB & RAG SERVING (LAYERS 07 - 09)
=========================================================================================================
  +-----------------------------------------------------------------------------------------------------+
  | LAYER-07A/B: INCREMENTAL CONTEXT CHUNKER & DUAL EMBEDDING ENGINE (/opt/ai_pipeline)                 |
  | • 7A: MD5 Delta Gate (80%+ Cost Savings) + Parent-Header Recursive Chunker + Pre-Embedding PII Gate |
  | • 7B: Generates Unit L2-Normalized (||v||_2 = 1) Vectors via Local HuggingFace or Google Gemini API |
  +--------------------------------------------------+--------------------------------------------------+
                                                     │
                                                     ▼
  +-----------------------------------------------------------------------------------------------------+
  | LAYER-08A/B: DUAL HYBRID VECTOR SEARCH ENGINE (ORACLE 26ai AI VECTOR SEARCH + CHROMADB)             |
  | • 8A: Real-Time CDC Vector Sync (SCN-Guarded Atomic MERGE/Upsert & Right-to-be-Forgotten Delete)    |
  | • 8B: Sub-10ms Hybrid Retrieval (HNSW Cosine Similarity VECTOR_DISTANCE + SQL WHERE Pre-Filters)    |
  +--------------------------------------------------+--------------------------------------------------+
                                                     │
                                                     ▼
  +-----------------------------------------------------------------------------------------------------+
  | LAYER-09A/B: REAL-TIME LANGCHAIN LCEL RAG PIPELINE + FASTAPI (:8090) + STREAMLIT COPILOT (:8501)    |
  | • 9A: Auto-Filter Extraction + Closed-World Grounding + Mandatory [Chunk_ID | SCN=...] Citations    |
  | • 9B: Async FastAPI REST Microservice + Interactive Streamlit Banking Support & Risk Chat UI        |
  +--------------------------------------------------+--------------------------------------------------+
                                                     ▲
                                                     │ (Orchestrated, Tested & Deployed Continuously)
=========================================================================================================
  PHASE IV [ROYAL BLUE]: PRODUCTION ORCHESTRATION & CI/CD AUTOMATION (LAYER-10)
  • 10A: Apache Airflow Master DAG (`finstream_ai_master_pipeline`) running every 15 mins (*/15 * * * 1-5)
  • 10B: GitHub Actions 4-Gate CI/CD (`ruff`, `pytest` PII/SCN, `dbt` CI build, Airflow `DagBag` check)
=========================================================================================================
```

---

## 🧭 3. Master Navigation Matrix: All 10 Layer Roadmaps & 10 Capstone Projects

Every layer in this repository contains two companion documents:
1. **📘 Curated Learning Path (`LAYER_X_ROADMAP.md`):** Chronological syllabus, handpicked visual video tutorials, official documentation, and 1-to-1 architectural mappings from Oracle GoldenGate to modern Data & AI Engineering.
2. **🏆 Master Capstone Project (`LAYER_X_CAPSTONE_PROJECT.md`):** Complete, production-hardened Docker, SQL, Python, Bash, and `pytest` codebase connecting directly to the preceding and succeeding layers.

| Phase Badge | Layer | Architectural Domain | Primary Technology Stack | Curated Learning Roadmap Link | Master Capstone Codebase Link | Key Engineering Deliverable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ![Phase 0](https://img.shields.io/badge/PHASE_0-FOUNDATION-4b5563?style=flat-square) | **Layer-00** | **Zero-to-One Engineering Foundation** | Git, Ubuntu WSL2, Bash, OS, 3NF vs. Star Schema, Adv SQL, Python 3.12, Networking, AWS S3, Docker | [📘 `LAYER_0_ROADMAP.md`](./LAYER_0_ROADMAP.md) | [🏆 `LAYER_0_CAPSTONE_PROJECT.md`](./LAYER_0_CAPSTONE_PROJECT.md) | Containerized Python banking simulator, Postgres window-function views, Linux `ogg_system_watchdog.sh` cron job & Boto3 S3 loader. |
| ![Phase I](https://img.shields.io/badge/PHASE_I-OLTP_SOURCES-d97706?style=flat-square) | **Layer-01** | **Enterprise OLTP Databases & Log Internals** | `Oracle AI Database 26ai Free`, `PostgreSQL 16`, `python-oracledb` (Thin Mode), `psycopg2` | [📘 `LAYER_1_ROADMAP.md`](./LAYER_1_ROADMAP.md) | [🏆 `LAYER_1_CAPSTONE_PROJECT.md`](./LAYER_1_CAPSTONE_PROJECT.md) | Dual-engine OLTP cluster with Oracle `ARCHIVELOG`/Supplemental Logging (`ALL` cols) & Postgres `wal_level=logical` + `REPLICA IDENTITY FULL`. |
| ![Phase I](https://img.shields.io/badge/PHASE_I-CDC_INGESTION-d97706?style=flat-square) | **Layer-02** | **Real-Time Change Data Capture (CDC) Hub** | `Oracle GoldenGate 26ai Microservices`, `Debezium`, REST APIs (`/services/v2/` & `:8083`) | [📘 `LAYER_2_ROADMAP.md`](./LAYER_2_ROADMAP.md) | [🏆 `LAYER_2_CAPSTONE_PROJECT.md`](./LAYER_2_CAPSTONE_PROJECT.md) | Zero-touch Python provisioner for OGG 26ai Integrated Extract (`EXT_FIN`) + Debezium `pgoutput` connector + self-healing CDC watchdog. |
| ![Phase II](https://img.shields.io/badge/PHASE_II-STREAMING-059669?style=flat-square) | **Layer-03** | **Distributed Event Streaming & Schema Governance** | `Apache Kafka (KRaft Mode)`, `Confluent Schema Registry`, `Kafka UI`, `confluent-kafka` | [📘 `LAYER_3_ROADMAP.md`](./LAYER_3_ROADMAP.md) | [🏆 `LAYER_3_CAPSTONE_PROJECT.md`](./LAYER_3_CAPSTONE_PROJECT.md) | 3-partition primary-key-hashed topics (`hash(PK) % 3`), `BACKWARD` JSON Schema evolution enforcement, and Dead-Letter Queue (`finstream.cdc.dlq`). |
| ![Phase II](https://img.shields.io/badge/PHASE_II-STREAM_PROC-059669?style=flat-square) | **Layer-04** | **Stream Processing, SCN Deduplication & PII Masking** | `Apache Spark 3.5`, `PySpark Structured Streaming`, Catalyst Regex & `SHA-256` | [📘 `LAYER_4_ROADMAP.md`](./LAYER_4_ROADMAP.md) | [🏆 `LAYER_4_CAPSTONE_PROJECT.md`](./LAYER_4_CAPSTONE_PROJECT.md) | 10-minute Event-Time Watermark, two-stage Oracle $\text{SCN}$ deduplication, broadcast watchlist join, and in-flight `[Aadhaar Redacted]` PII scrubber. |
| ![Phase II](https://img.shields.io/badge/PHASE_II-STORAGE_ACID-059669?style=flat-square) | **Layer-05** | **Data Lake Storage & Open Table Formats** | `AWS S3` / `MinIO`, `Delta Lake` (`_delta_log`), Columnar Snappy `Parquet` | [📘 `LAYER_5_ROADMAP.md`](./LAYER_5_ROADMAP.md) | [🏆 `LAYER_5_CAPSTONE_PROJECT.md`](./LAYER_5_CAPSTONE_PROJECT.md) | Immutable Bronze audit tables + Silver `DeltaTable.merge()` (`DELETE` on `'D'`, $\text{SCN}$-guarded `UPDATE`), Time Travel, CDF, and `OPTIMIZE`/`ZORDER`. |
| ![Phase II](https://img.shields.io/badge/PHASE_II-LAKEHOUSE_DBT-059669?style=flat-square) | **Layer-06** | **Cloud Lakehouse & Medallion Data Modeling** | `Snowflake` / `Databricks SQL` / `DuckDB`, `dbt Core`, `dbt_utils` | [📘 `LAYER_6_ROADMAP.md`](./LAYER_6_ROADMAP.md) | [🏆 `LAYER_6_CAPSTONE_PROJECT.md`](./LAYER_6_CAPSTONE_PROJECT.md) | Automated `dim_customers_scd2` snapshot, $\text{SCN}$-incremental `fact_upi_transactions`, `gold_customer_360_ai_context` + `context_md5_hash` & PII test gate. |
| ![Phase III](https://img.shields.io/badge/PHASE_III-AI_EMBEDDINGS-7c3aed?style=flat-square) | **Layer-07** | **Context Preparation & Vector Embedding Pipeline** | `Python 3.12`, `Google Gemini API` (`text-embedding-004`), `HuggingFace` (`all-MiniLM-L6-v2`) | [📘 `LAYER_7_ROADMAP.md`](./LAYER_7_ROADMAP.md) | [🏆 `LAYER_7_CAPSTONE_PROJECT.md`](./LAYER_7_CAPSTONE_PROJECT.md) | Incremental MD5 delta gate (80%+ token savings), Parent-Header Recursive Chunker, Pre-Embedding PII Guardrail, and unit $L_2$-normalized embeddings. |
| ![Phase III](https://img.shields.io/badge/PHASE_III-VECTOR_DB-7c3aed?style=flat-square) | **Layer-08** | **Vector Database & Real-Time Hybrid Indexing** | `Oracle 26ai AI Vector Search` (`VECTOR`), `ChromaDB` / `Pinecone`, `HNSW` Graph Index | [📘 `LAYER_8_ROADMAP.md`](./LAYER_8_ROADMAP.md) | [🏆 `LAYER_8_CAPSTONE_PROJECT.md`](./LAYER_8_CAPSTONE_PROJECT.md) | $\text{SCN}$-guarded atomic vector `MERGE INTO`/upserts, tombstone `DELETE` purges, and $< 10\text{ ms}$ Hybrid Search (`VECTOR_DISTANCE` + SQL `WHERE`). |
| ![Phase III](https://img.shields.io/badge/PHASE_III-REALTIME_RAG-7c3aed?style=flat-square) | **Layer-09** | **Real-Time RAG & AI Agent Microservice Serving** | `LangChain (LCEL)`, `FastAPI`, `Streamlit`, `Gemini 2.5 Flash` / `Ollama` | [📘 `LAYER_9_ROADMAP.md`](./LAYER_9_ROADMAP.md) | [🏆 `LAYER_9_CAPSTONE_PROJECT.md`](./LAYER_9_CAPSTONE_PROJECT.md) | Closed-world RAG chain with mandatory `[Chunk_ID \| SCN=...]` citations, bi-directional PII scrubber, FastAPI (`:8090`), and Streamlit Copilot (`:8501`). |
| ![Phase IV](https://img.shields.io/badge/PHASE_IV-AIRFLOW_CICD-2563eb?style=flat-square) | **Layer-10** | **Production Orchestration & CI/CD Automation** | `Apache Airflow 2.10`, `GitHub Actions CI/CD`, `pytest`, `ruff`, Linux Cron | [📘 `LAYER_10_ROADMAP.md`](./LAYER_10_ROADMAP.md) | [🏆 `LAYER_10_CAPSTONE_PROJECT.md`](./LAYER_10_CAPSTONE_PROJECT.md) | 6-stage `finstream_ai_master_pipeline` Airflow DAG + 4-gate GitHub Actions CI/CD pipeline (`ruff`, PII/SCN `pytest`, `DagBag` check, Docker smoke test). |

---

## 🛡️ 4. Core Production Engineering & Mathematical Guarantees

What separates `FinStream-AI` from toy portfolio projects is its adherence to strict production engineering invariants across all 10 layers:

### 4.1 Monotonic Commit $\text{SCN}$ Ordering & Idempotency (Zero Duplicates, Zero Stale Overwrites)
Every change captured from **Oracle 26ai** carries its monotonically increasing **Commit System Change Number ($\text{SCN}$)** (and PostgreSQL changes carry their **Log Sequence Number ($\text{LSN}$)**). Across **Layer-04 (PySpark)**, **Layer-05 (Delta Lake)**, **Layer-06 (`dbt Core`)**, and **Layer-08 (Vector DB)**, updates are strictly guarded by:

$$\text{Apply Update} \iff \text{SCN}_{\text{incoming}} > \text{SCN}_{\text{target}}$$

If a network partition or Kafka Connect retry delivers an out-of-order stale message ($\text{SCN}_{\text{incoming}} \le \text{SCN}_{\text{target}}$), both the Delta Lake Silver table and the HNSW Vector Index deterministically reject the stale overwrite.

### 4.2 Unit $L_2$-Normalized Vector Space & Sub-10ms Hybrid Search
In **Layer-07**, every $d$-dimensional embedding vector $\mathbf{v} \in \mathbb{R}^d$ ($d = 384$ for `all-MiniLM-L6-v2` or $d = 768$ for `text-embedding-004`) is normalized to unit length on the hypersphere:

$$\hat{\mathbf{v}} = \frac{\mathbf{v}}{\Vert\mathbf{v}\Vert_2} = \frac{\mathbf{v}}{\sqrt{\sum_{i=1}^{d} v_i^2}}, \quad \text{such that } \Vert\hat{\mathbf{v}}\Vert_2 = 1.0$$

In **Layer-08**, **Oracle 26ai AI Vector Search** and **ChromaDB** pre-filter candidate chunks using B-Tree metadata indexes (`WHERE customer_id = :cid AND customer_tier = :tier`) before ranking the surviving vectors in $O(\log N)$ time via an in-memory **HNSW (Hierarchical Navigable Small World)** graph using Cosine Distance:

$$\text{Cosine Distance}(\hat{\mathbf{u}}, \hat{\mathbf{v}}) = 1 - \cos(\theta) = 1 - (\hat{\mathbf{u}} \cdot \hat{\mathbf{v}})$$

### 4.3 Multi-Layer DPDP & Banking PII Governance (`[Aadhaar Redacted]`)
Sensitive Indian personal identifiers are protected through **4 independent security gates**:
1. **In-Flight Catalyst Masking (Layer-04B):** Native Spark SQL regex & cryptographic hashing scrub 12-digit national IDs into `[Aadhaar Redacted]`, mask PAN numbers into `AB*****34F` (while preserving a deterministic 64-character SHA-256 join token `pan_token_sha256`), and mask phone numbers (`+91-******2233`) in RAM before writing to S3.
2. **Medallion Gold SQL Assertion (Layer-06B):** Custom singular test `tests/assert_no_unmasked_pii_in_gold.sql` halts `dbt build` if any Gold row lacks `[Aadhaar Redacted]`.
3. **Pre-Embedding Pydantic Gate (Layer-07A):** Blocks any chunk containing raw Aadhaar, PAN, or 10-digit mobile numbers from reaching external Embedding APIs.
4. **Bi-Directional RAG Chat Guardrail (Layer-09A):** Scrubs accidental PII in user chat prompts before LLM invocation.

### 4.4 Linux File System Hardening & Cron Automation (`Layer-0A` Standard)
All containers and host nodes enforce standard Linux FHS directory isolation and octal permissions:

| Linux Path | Octal Code | Symbolic String | Owner : Group | Architectural Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `/etc/pipeline/*.key` | `chmod 600` | `-rw-------` | `data_eng:analytics` | Secret API keys (`gemini_api.key`, `s3_credentials.env`, `warehouse.key`) readable **only** by `data_eng`. |
| `/opt/{spark,dbt,airflow}/scripts/*.sh` | `chmod 750` | `-rwxr-x---` | `data_eng:analytics` | Production automation scripts executable by `data_eng` and `analytics` group; zero access for `others`. |
| `/var/log/finstream/*.log` | `chmod 640` | `-rw-r-----` | `data_eng:analytics` | Centralized runtime, compaction, and watchdog audit logs appended via `crontab` (`*/15` & `*/30 * * * 1-5`). |

---

## 💼 5. High-Impact Resume Bullet Points (Ready to Copy-Paste for ₹20–48 LPA Roles)

Use these metric-driven bullet points on your resume and LinkedIn profile as you hit each career ramp milestone:

### 🟠 Milestone #1 Bullet Points: Cloud CDC & Real-Time Migration Architect (`₹20 – ₹34 LPA` | After Layer-03)
* **Hybrid Enterprise & Open-Source CDC Hub:** Architected a zero-data-loss, real-time Change Data Capture (CDC) ingestion platform streaming sub-second `INSERT`, `UPDATE`, and `DELETE` transactions from **Oracle AI Database 26ai** (via **Oracle GoldenGate 26ai Microservices** Integrated Extract) and **PostgreSQL 16** (via **Debezium `pgoutput` Logical WAL**).
* **Zero-Touch GoldenGate REST Automation:** Eliminated manual `GGSCI` administration by building a Python provisioning and self-healing observability daemon using **OGG 26ai REST APIs (`/services/v2/`)** and **Kafka Connect REST APIs (`:8083`)**, auto-restarting abended extracts and preventing PostgreSQL WAL disk bloat via automated heartbeat queries.
* **Schema-Governed Kafka KRaft Backbone:** Engineered a ZooKeeper-less **Apache Kafka (KRaft)** event backbone with **Confluent Schema Registry (`BACKWARD` compatibility)**, primary-key Murmur2 partition routing (`hash(PK) % N`) guaranteeing strict per-transaction $\text{SCN}$/$\text{LSN}$ chronological ordering, and automated Dead-Letter Queue (`DLQ`) quarantine routing.

### 🟢 Milestone #2 Bullet Points: Senior Streaming & Cloud Lakehouse Data Engineer (`₹24 – ₹38 LPA` | After Layer-06)
* **Stateful PySpark Stream Processing & In-Flight PII Governance:** Built a fault-tolerant **PySpark Structured Streaming** pipeline consuming partitioned Kafka CDC topics with 10-minute Event-Time Watermarking, two-stage **Oracle Commit $\text{SCN}$** deduplication, broadcast lookup enrichment, and native Catalyst regex/SHA-256 PII masking (`[Aadhaar Redacted]`, PAN tokenization) at $50,000+\text{ rows/sec}$.
* **ACID Cloud Lakehouse on AWS S3 & Delta Lake:** Designed a multi-tier **AWS S3 / MinIO + Delta Lake** storage engine executing atomic `DeltaTable.merge()` (`MERGE INTO`) upserts and tombstone deletes guarded by monotonic source $\text{SCN}$ watermarks ($\text{SCN}_{\text{source}} > \text{SCN}_{\text{target}}$), paired with automated `OPTIMIZE`, `ZORDER BY`, and `VACUUM` compaction jobs.
* **Automated Medallion Modeling with `dbt Core`:** Developed modular **Bronze $\rightarrow$ Silver $\rightarrow$ Gold** transformations in **`dbt Core`** (across **Databricks SQL / Snowflake / DuckDB**), implementing automated **SCD Type 2** customer history snapshots (`dbt snapshot`), $\text{SCN}$-incremental fact merges (`is_incremental()`), and 20+ automated schema and singular PII compliance gates (`dbt test`).

### 🟣 Milestone #3 Bullet Points: Real-Time AI & Streaming Data Platform Engineer (`₹28 – ₹48 LPA` | After Layer-10)
* **Incremental AI Vector Embedding Pipeline (80%+ Cost Reduction):** Engineered an event-driven Python embedding pipeline (**Google Gemini `text-embedding-004`** & local **HuggingFace `sentence-transformers`**) that tracks deterministic `context_md5_hash` watermarks from Gold Customer 360 tables to chunk and embed **only** newly modified customer profiles with Parent-Header Recursive Chunking.
* **CDC-Synchronized Dual Hybrid Vector Search (`Oracle 26ai` & `ChromaDB`):** Implemented real-time vector lifecycle synchronization (`SCN`-guarded atomic vector `MERGE INTO` and Right-to-be-Forgotten tombstone purges) across **Oracle 26ai AI Vector Search (`VECTOR(384, FLOAT32)` HNSW Graph Index)** and **ChromaDB**, achieving $< 10\text{ ms}$ hybrid retrieval combining `VECTOR_DISTANCE(..., COSINE)` with SQL metadata pre-filters.
* **Zero-Hallucination LangChain RAG Copilot & End-to-End DataOps/MLOps:** Deployed an asynchronous **LangChain LCEL + FastAPI + Streamlit** Banking Support & Risk Copilot answering queries from live operational changes captured **$3\text{ seconds}$ ago** with mandatory `[Chunk_ID | SCN=...]` citations, orchestrated by **Apache Airflow** (`*/15 * * * 1-5`) and gated by a 4-stage **GitHub Actions CI/CD** pipeline (`ruff`, `pytest`, `dbt` CI, `DagBag` validation).

---

## ⚡ 6. Master Quick-Start Runbook (Run the Full Verification Suite in 3 Minutes)

```bash
# 1. Clone the Master Repository & Enforce Layer-0A Linux Octal Security (750 / 600)
git clone https://github.com/<your-github-username>/finstream-ai-data-platform.git
cd finstream-ai-data-platform
chmod 750 finstream-layer10-orchestration-cicd/scripts/*.sh
./finstream-layer10-orchestration-cicd/scripts/setup_linux_security.sh

# 2. Execute the Automated Multi-Layer Pytest & Governance Suite (Layers 4 -> 10)
pytest finstream-layer4-pyspark-streaming/tests/ \
       finstream-layer5-delta-lakehouse/tests/ \
       finstream-layer7-ai-embedding-pipeline/tests/ \
       finstream-layer8-hybrid-vector-db/tests/ \
       finstream-layer9-realtime-rag-agent/tests/ \
       finstream-layer10-orchestration-cicd/tests/ -v

# 3. Launch the Real-Time RAG Copilot (FastAPI :8090 + Streamlit UI :8501) & Airflow (:8080)
cd finstream-layer9-realtime-rag-agent && docker compose up -d --build
cd ../finstream-layer10-orchestration-cicd && docker compose up -d --build
```

* **Interactive Streamlit Banking Copilot UI:** `http://localhost:8501`
* **FastAPI OpenAPI / Swagger Documentation:** `http://localhost:8090/docs`
* **Apache Airflow Master DAG Control Plane:** `http://localhost:8080`
* **Kafka UI Cluster & Schema Registry Dashboard:** `http://localhost:8085`
* **MinIO S3 Lakehouse Console (`Bronze` / `Silver` Delta):** `http://localhost:9001`