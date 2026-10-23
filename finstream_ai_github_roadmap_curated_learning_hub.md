# 🚀 FinStream-AI: Real-Time CDC, Lakehouse & GenAI RAG Platform

### **12-Month Career Transition Roadmap & Master Learning Hub (Layer 0 to Layer 10)**

## 📌 Executive Overview

This repository documents the end-to-end engineering journey and architecture for **FinStream-AI**—an enterprise-grade **Real-Time Banking Fraud & Customer Intelligence Platform**.

Designed specifically to bridge **4+ years of Oracle GoldenGate (CDC) domain expertise** with the modern **Streaming Lakehouse (Kafka + PySpark + Delta Lake + Databricks/Snowflake + dbt)** and **Enterprise GenAI (Vector Embeddings + Oracle 26ai Vector Search + Real-Time LangChain RAG)** ecosystems, this roadmap progresses chronologically from **Layer 0 (Core Engineering Prerequisites)** to **Layer 10 (DataOps & CI/CD)**.

### 🎯 Target Roles Unlocked Across Milestones

1. **Milestone 1 (End of Month 5 — Layers 0 to 2):** Cloud Migration & Real-Time CDC Architect (`₹20 – ₹34 LPA`)

2. **Milestone 2 (End of Month 9 — Layers 0 to 6):** Senior Streaming & Lakehouse Data Engineer (`₹24 – ₹38 LPA`)

3. **Milestone 3 (End of Month 12 — Layers 0 to 10):** AI Data Engineer / Real-Time RAG Platform Engineer (`₹30 – ₹50+ LPA`)

```text

## 🏗️ End-to-End Chronological System Architecture (`Layer 0` $\rightarrow$ `Layer 10`)


[ LAYER 0: CORE ENGINEERING PREREQUISITES (Weeks 1–12) ]
  Linux & Bash (0A) ──► Networking & APIs (0B) ──► Analytical SQL (0C) ──► Python (0D) ──► AWS Core (0E) ──► Git & Docker (0F)
                                                        │
                                                        ▼ (Containerized Python Workload Generator)
[ LAYER 1: OLTP SOURCE DATABASES (Weeks 13–15) ]
  Oracle AI Database 26ai Free (Redo Logs / SCN)  +  PostgreSQL 16 (WAL Logical Replication)
                                                        │
                                                        ▼ (Sub-Second Non-Invasive Log Mining)
[ LAYER 2: REAL-TIME CDC INGESTION ENGINE (Weeks 16–20) ]
  Oracle GoldenGate 23ai/26ai Microservices (REST APIs)  +  Debezium (Open-Source Kafka Connect)
                                                        │
                                                        ▼ (JSON / Avro Logical Change Records)
[ LAYER 3: DISTRIBUTED EVENT STREAMING BACKBONE (Weeks 21–24) ]
  Apache Kafka (KRaft Mode)  +  Confluent Schema Registry  +  Dead-Letter Queues (DLQ)
                                                        │
                                                        ▼ (Continuous Partitioned Event Stream)
[ LAYER 4: STREAM PROCESSING & PII GOVERNANCE (Weeks 25–29) ]
  PySpark Structured Streaming (Watermarking, SCN Deduplication, Live Aadhaar/PAN PII Masking)
                                                        │
                                                        ▼ (Clean, Privacy-Compliant Micro-Batches)
[ LAYER 5: CLOUD DATA LAKE STORAGE & OPEN TABLE FORMATS (Weeks 30–33) ]
  AWS S3 Object Storage  +  Delta Lake (ACID Transactions, Time-Travel, CDC MERGE INTO Upserts)
                                                        │
                                                        ▼ (Raw & Silver ACID Delta Tables)
[ LAYER 6: UNIFIED CLOUD LAKEHOUSE & MEDALLION MODELING (Weeks 34–38) ]
  Databricks / Snowflake  +  dbt Core (Bronze -> Silver -> Gold Star Schema + Change Data Feed)
                                                        │
                                                        ▼ (Triggers on Newly Modified "Gold" Rows)
[ LAYER 7: CONTEXT ENGINEERING & EMBEDDING PIPELINE (Weeks 39–40) ]
  Python Context Serializer  +  Google Gemini Embedding API / HuggingFace Sentence-Transformers
                                                        │
                                                        ▼ (768/1536-Dim Vectors + Relational Metadata)
[ LAYER 8: VECTOR DATABASE & HYBRID SEARCH INDEXING (Weeks 41–42) ]
  Oracle 26ai AI Vector Search (HNSW Index)  +  ChromaDB / Pinecone (Real-Time CDC Vector Sync)
                                                        │
                                                        ▼ (Millisecond Hybrid Context Retrieval)
[ LAYER 9: CONSUMPTION — REAL-TIME RAG & AI AGENT SERVING (Weeks 43–44) ]
  LangChain RAG Pipeline  +  FastAPI REST Backend  +  Streamlit Live Executive Copilot UI
                                                        │
                                                        ▼ (Automated Scheduling, Testing & CI/CD)
[ LAYER 10: DATAOPS, ORCHESTRATION & CI/CD AUTOMATION (Weeks 45–47) ]
  Apache Airflow DAGs  +  GitHub Actions CI/CD  +  Pytest & dbt Data Quality Gates

```
```text
## 📚 Master Curated Learning Directory (Best-in-Class Verified Links)

> **Why these specific instructors?** Every resource below has been hand-picked for **crystal-clear, plain English explanation**, **visual whiteboard/iPad architecture diagrams before coding**, and **100% hands-on project execution**.

### 🟢 PHASE 0: The Zero-to-One Prerequisite Foundation (Months 1–3 | Weeks 1–12)

| 

| **Layer** | **Skill / Tech Stack** | **Primary Instructor** | **Verified YouTube Course / Playlist Link** | **Official Documentation & Free Practice Lab** | **Why This is the #1 Gold-Standard Resource** | 
| **0A** | **Linux OS & Bash Scripting** | **Abhishek Veeramalla** | [Linux Zero to Hero Playlist](https://www.youtube.com/playlist?list=PLdpzxOOAlwvIBIRWcReRV-m2kgIW6V6gr)    [Shell Scripting for DevOps](https://www.youtube.com/playlist?list=PLdpzxOOAlwvIZ7u-gtpX_bozrspUbTQ1S) | [Ubuntu on WSL2 Guide](https://ubuntu.com/wsl)    [GNU Bash Manual](https://www.gnu.org/software/bash/manual/) | Teaches production Linux directories (`/etc`, `/var/log`, `/opt`), permissions, `grep`/`awk`/`sed`, and real log-cleanup shell scripts in plain Indian English. | 
| **0B** | **Networking, VPC & REST APIs** | **Abhishek Veeramalla** & **Kunal Kushwaha** | [AWS VPC & Networking in 30 Mins (Playlist Day-4)](https://www.youtube.com/playlist?list=PLdpzxOOAlwvLNOxX0RfndiYSt1Le9azze) | [MDN HTTP & REST Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP)    [Postman Learning Center](https://learning.postman.com/) | Visually breaks down Private vs. Public Subnets, Ports, Firewalls, DNS, SSH Tunneling, and REST APIs without dry textbook theory. | 
| **0C** | **RDBMS Internals & Analytical SQL** | **Thoufiq Mohammed (`techTFQ`)** & **Ankit Bansal** | [SQL Window Functions Clearly Explained (`techTFQ`)](https://www.youtube.com/watch?v=Ww71knvhQ-s)    [SQL Frame Clause & Advanced Windowing](https://www.youtube.com/watch?v=zAmJPdZu8Rg) | [PostgreSQL Window Functions Docs](https://www.postgresql.org/docs/current/tutorial-window.html)    [StrataScratch Free SQL Problems](https://www.stratascratch.com/) | **techTFQ** visually animates how `ROW_NUMBER()`, `RANK()`, `LAG()`, and `LEAD()` process partitions row-by-row—essential for deduplicating GoldenGate CDC streams. | 
| **0D** | **Python for Data & AI Engineering** | **Ansh Lamba** & **Dhaval Patel (`codebasics`)** | [Python Full Course For Data Engineers (6+ Hours)](https://www.youtube.com/watch?v=ZvU7lupoXQE) | [Official Python 3.12 Tutorial](https://docs.python.org/3/tutorial/)    [Pandas User Guide](https://pandas.pydata.org/docs/user_guide/index.html) | Unlike generic web-dev Python courses, **Ansh Lamba** focuses 100% on Data Engineering Python: nested JSON dictionaries, REST API ingestion, Pandas, and Parquet files. | 
| **0E** | **AWS Cloud Core (IAM, VPC, EC2, S3)** | **Abhishek Veeramalla** | [AWS Zero to Hero - AWS Simplified Playlist](https://www.youtube.com/playlist?list=PLdpzxOOAlwvLNOxX0RfndiYSt1Le9azze) | [AWS S3 Documentation](https://docs.aws.amazon.com/s3/)    [Boto3 (AWS Python SDK) Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) | The clearest free hands-on AWS course on YouTube—covers IAM Roles, S3 bucket partitioning, EC2, and Python `boto3` automation on the AWS Free Tier. | 
| **0F** | **Git, GitHub & Docker Containers** | **Nana Janashia (`TechWorld with Nana`)** | [Docker Tutorial for Beginners (Full Course)](https://www.youtube.com/watch?v=3c-iBn73dDE)    [Docker Crash Course for Beginners](https://www.youtube.com/watch?v=pg19Z8LL06w) | [Docker Compose Documentation](https://docs.docker.com/compose/)    [GitHub Skills Interactive Lab](https://skills.github.com/) | Nana's animated diagrams make Docker Images vs. Containers, Volume mounts, Bridge Networks, and `docker-compose.yml` crystal clear in one afternoon. | 

### 🔵 PHASE I: Enterprise Source & Real-Time CDC Capture (Months 4–5 | Weeks 13–20)

| **Layer** | **Skill / Tech Stack** | **Primary Instructor** | **Verified YouTube Course / Video Link** | **Official Documentation & Free Container Images** | **Why This is the #1 Gold-Standard Resource** | 
| **1** | **Oracle 23ai/26ai Free & PostgreSQL 16 CDC Prep** | **Oracle Learning** & **Ansh Lamba** | [Oracle Database 23ai/26ai Overview & Architecture](https://www.youtube.com/watch?v=TRDDsStoMxc) | [Oracle AI Database 26ai Free Container Image](https://container-registry.oracle.com)    [Postgres Logical Replication Docs](https://www.postgresql.org/docs/current/logical-replication.html) | Official technical walkthrough of Multitenant CDB/PDB setup, `ADD TRANDATA` supplemental logging, and Postgres `wal_level = logical`. | 
| **2A** | **Oracle GoldenGate 23ai/26ai Microservices** | **Ashish Agarwal** & **Oracle GoldenGate Team** | [Intro to Oracle GoldenGate 23ai Architecture & Features](https://www.youtube.com/watch?v=AGF-yi7sqDU)    [OGG Microservices Architecture Deep Dive](https://www.youtube.com/watch?v=fVo1GIKlx0Y)    [OGG 23ai New WebUI Experience](https://www.youtube.com/watch?v=WXb0SlzLQJI)    [OGG Free 23ai DB Connection Setup](https://www.youtube.com/watch?v=tX8Pb3WbqTE) | [Oracle GoldenGate 23ai/26ai REST API Docs](https://docs.oracle.com/en/middleware/goldengate/core/23.1/oggra/) | **Ashish Agarwal** and the official **Oracle Product Management** team explain how to upgrade from Classic `GGSCI` to the Microservices Hub (Service Manager, Admin/Distribution Server, and REST API automation). | 
| **2B** | **Debezium (Open-Source CDC)** | **Confluent Developer** & **Krish Dinesh** | [How to Stream Data from PostgreSQL to Kafka](https://www.youtube.com/watch?v=Uoas9E8Luo8)    [Ultimate Guide to CDC Setup: Kafka, Debezium & PostgreSQL](https://www.youtube.com/watch?v=eQPtuLwJxHA) | [Debezium PostgreSQL Connector Docs](https://debezium.io/documentation/reference/stable/connectors/postgresql.html) | Directly bridges your GoldenGate knowledge to the open-source world by showing how Postgres WAL changes become Debezium JSON envelopes (`before`, `after`, `op`, `ts_ms`). | 

### 🟣 PHASE II: Distributed Streaming & Cloud Lakehouse Backbone (Months 6–9 | Weeks 21–38)

| **Layer** | **Skill / Tech Stack** | **Primary Instructor** | **Verified YouTube Course / Video Link** | **Official Documentation & Free Practice Lab** | **Why This is the #1 Gold-Standard Resource** | 
| **3** | **Apache Kafka & Schema Registry** | **Darshil Parmar** | [Learn Kafka in 10 Minutes (Visual Architecture)](https://www.youtube.com/watch?v=Ydts27Qa8H0)    [Stock Market Real-Time Data Pipeline Using Kafka & AWS](https://www.youtube.com/watch?v=KerNf0NANMo)    [Fundamentals of Data Engineering Masterclass](https://www.youtube.com/watch?v=hf2go3E2m8g) | [Apache Kafka Documentation](https://kafka.apache.org/documentation/)    [Confluent Schema Registry Docs](https://docs.confluent.io/platform/current/schema-registry/index.html) | **Darshil Parmar** draws every Kafka Broker, Topic, Partition, Offset, and Consumer Group on an iPad before building a live real-time Python + Kafka streaming pipeline. | 
| **4** | **PySpark & Structured Streaming** | **Ansh Lamba** | [PySpark Tutorial | Full Course (From Zero to Pro - 6 Hours)](https://www.youtube.com/watch?v=94w6hPk7nkM)    [PySpark Optimization Full Course (Step-By-Step)](https://www.youtube.com/watch?v=CY_WaxCxJco) | [Spark Structured Streaming Programming Guide](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html) | Widely considered the #1 PySpark course on YouTube—covers Lazy Evaluation, Catalyst Optimizer, DataFrame transformations, Streaming Watermarks, and interview optimizations. | 
| **5** | **AWS S3 & Delta Lake (ACID Table Format)** | **Ansh Lamba** | [Delta Lake - The Ultimate Guide (3+ Hours)](https://www.youtube.com/watch?v=HQvAl0Bwpu8)    [Delta Lake Databricks & PySpark (Zero to Pro in 4 Hours)](https://www.youtube.com/watch?v=O18afGTGoIU) | [Delta Lake Official Documentation](https://docs.delta.io/latest/index.html)    [Delta Lake `MERGE INTO` Upsert Guide](https://docs.delta.io/latest/delta-update.html#upsert-into-a-table-using-merge) | Opens the actual `_delta_log` JSON files on screen so you see exactly how ACID transactions, Time Travel, `OPTIMIZE`, and GoldenGate CDC `MERGE INTO` upserts work on S3. | 
| **6** | **Databricks / Snowflake + dbt Core** | **Ansh Lamba** | [Databricks Tutorial (From Zero to Hero Masterclass)](https://www.youtube.com/watch?v=7pee6_Sq3VY)    [dbt (Data Build Tool) - The Ultimate Guide with CI/CD](https://www.youtube.com/watch?v=B8uwFmVt4sU)    [Airbnb End-to-End Project (dbt + Snowflake + AWS)](https://www.youtube.com/watch?v=3SZSDKEZqoA) | [dbt Core Developer Hub](https://docs.getdbt.com/)    [Databricks Medallion Architecture Guide](https://www.databricks.com/glossary/medallion-architecture) | Covers both **Databricks** and **Snowflake** alongside **dbt Core**—teaching you how to build Bronze $\rightarrow$ Silver $\rightarrow$ Gold tables, SCD Type 2 snapshots, and Change Data Feeds. | 

### 🟠 PHASE III: Real-Time AI, Vector Pipelines & Enterprise RAG (Months 10–11 | Weeks 39–44)

| **Layer** | **Skill / Tech Stack** | **Primary Instructor** | **Verified YouTube Course / Video Link** | **Official Documentation & Free APIs** | **Why This is the #1 Gold-Standard Resource** | 
| **7** | **Context Engineering & Vector Embeddings** | **Krish Naik** | [Introduction to Understanding RAG & Embeddings](https://www.youtube.com/watch?v=fZM3oX4xEyg)    [Build RAG Pipeline From Scratch: Data Ingestion to Vector DB](https://www.youtube.com/watch?v=MykcjWPJ6T4) | [Google Gemini Embeddings API (Free Tier)](https://ai.google.dev/gemini-api/docs/embeddings)    [HuggingFace Sentence-Transformers](https://sbert.net/) | **Krish Naik** explains semantic chunking, tokenization, and embedding generation with zero math intimidation—showing how raw data turns into vector arrays in Python. | 
| **8** | **Vector Databases (Oracle 26ai Vector Search & Chroma/Pinecone)** | **Oracle Product Management** & **Krish Naik** | [What is AI Vector Search? | Oracle Database 23ai/26ai](https://www.youtube.com/watch?v=qexj2nhdxAU)    [Vector Search in Oracle Database 23ai/26ai: Live Demo](https://www.youtube.com/watch?v=eyCnDd8b7xc) | [Oracle AI Vector Search User's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/vecse/)    [ChromaDB Open-Source Docs](https://docs.trychroma.com/) | Shows how to store `VECTOR` data types directly inside Oracle 23ai/26ai alongside relational tables and query them using `VECTOR_DISTANCE` and HNSW indexes. | 
| **9** | **Real-Time RAG, LangChain, FastAPI & Streamlit** | **Krish Naik** | [Complete RAG Crash Course With LangChain In 2 Hours](https://www.youtube.com/watch?v=o126p1QN_RI)    [Complete Agentic AI & RAG Masterclass (LangChain, Guardrails, Evals)](https://www.youtube.com/watch?v=rV3HJ4LEZ7k) | [LangChain Python Documentation](https://python.langchain.com/docs/introduction/)    [FastAPI Official Tutorial](https://fastapi.tiangolo.com/) | Takes you from a basic notebook script to a production-grade Retrieval-Augmented Generation (RAG) service with hallucination guardrails and citation tracking. | 

### 🔴 PHASE IV: Production Orchestration, DataOps & CI/CD (Months 11–12 | Weeks 45–52)

| **Layer** | **Skill / Tech Stack** | **Primary Instructor** | **Verified YouTube Course / Video Link** | **Official Documentation & Templates** | **Why This is the #1 Gold-Standard Resource** | 
| **10A** | **Workflow Orchestration (Apache Airflow)** | **Ansh Lamba** & **Darshil Parmar** | [Airflow Tutorial For Beginners (Full 6-Hour Course)](https://www.youtube.com/watch?v=IiczxlbQb8s)    [Learn Apache Airflow in 10 Minutes (Quick Overview)](https://www.youtube.com/watch?v=5peQThvQmQk) | [Apache Airflow Docker Compose Quickstart](https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html) | Step-by-step hands-on guide to running Airflow in Docker, writing Python DAGs, scheduling Lakehouse/AI jobs, and handling retries. | 
| **10B** | **End-to-End Integration & CI/CD Automation** | **Ansh Lamba** | [WALMART Data Engineering End-To-End Project (Airflow + dbt + Databricks)](https://www.youtube.com/watch?v=ZEE-jNAthB0) | [GitHub Actions Documentation](https://docs.github.com/en/actions) | Connects orchestration, transformation, and automated CI/CD deployment into a single production portfolio blueprint. | 

## 🛠️ 52-Week Hands-On Lab & Capstone Execution Tracker

Use the interactive checkboxes below to track your weekly progress directly on GitHub:

### Quarter 1: Layer 0 — The Core Engineering Prerequisites (Weeks 1–12)

* \[ \] **Weeks 1–2 (`Layer 0A`):** Install Ubuntu WSL2; build **Mini-Project 0A** (`ogg_log_watchdog.sh` cron script parsing `ABEND`/`ERROR` logs).

* \[ \] **Week 3 (`Layer 0B`):** Master TCP/IP, ports, SSH tunnels, and Postman; build **Mini-Project 0B** (automated port & REST API health checker).

* \[ \] **Week 4 (`Layer 0C`):** Master CTEs and Window Functions (`ROW_NUMBER`, `LAG`, `LEAD`); build **Mini-Project 0C** (SQL CDC deduplication query by `commit_scn`).

* \[ \] **Weeks 5–8 (`Layer 0D`):** Complete Python for Data Engineers; build **Mini-Project 0D** (Python REST API ingestor with `Pydantic` validation & Parquet output).

* \[ \] **Weeks 9–10 (`Layer 0E`):** Set up AWS Free Tier + \$1 Budget Alert; build **Mini-Project 0E** (Python `boto3` partitioned S3 uploader).

* \[ \] **Week 11 (`Layer 0F`):** Master Git & Docker Compose; build **Mini-Project 0F** (Multi-container Python + Postgres bridge network setup).

* \[ \] **🏆 Week 12 (`Layer 0 Capstone`):** Deploy the **Containerized Banking Transaction Simulator & S3 Landing Engine**.

### Quarter 2: Layers 1 to 3 — Modern CDC & Event Streaming Backbone (Weeks 13–24)

* \[ \] **Weeks 13–15 (`Layer 1`):** Spin up `Oracle 26ai Free` & `PostgreSQL 16` in Docker; enable `ARCHIVELOG`, `ADD TRANDATA`, and `wal_level = logical`.

* \[ \] **🏆 Week 15 (`Layer 1 Capstone`):** Connect Layer 0 Simulator to Oracle 26ai & Postgres 16 to generate live `INSERT/UPDATE/DELETE` Redo/WAL logs.

* \[ \] **Weeks 16–17 (`Layer 2A`):** Deploy `Oracle GoldenGate Free` Microservices container; automate Extract creation via **OGG REST APIs** in Python.

* \[ \] **Weeks 18–19 (`Layer 2B`):** Deploy `Debezium` Kafka Connect container; capture live Postgres WAL changes and test dynamic schema evolution.

* \[ \] **🏆 Week 20 (`Layer 2 Capstone — Milestone 1`):** Complete the **Zero-Touch Hybrid CDC Ingestion Hub** *(Unlocks ₹20–34 LPA Cloud CDC Architect roles)*.

* \[ \] **Weeks 21–24 (`Layer 3`):** Deploy **Apache Kafka (KRaft)** + **Schema Registry** + **Kafka UI**; route OGG & Debezium streams into PK-partitioned topics with DLQ.

* \[ \] **🏆 Week 24 (`Layer 3 Capstone`):** Complete the **Fault-Tolerant Enterprise CDC Event Backbone**.

### Quarter 3: Layers 4 to 6 — PySpark Streaming & Cloud Lakehouse Mastery (Weeks 25–38)

* \[ \] **Weeks 25–28 (`Layer 4`):** Master **PySpark Structured Streaming**; implement Watermarking, SCN deduplication, and in-flight Aadhaar/PAN PII masking.

* \[ \] **🏆 Week 29 (`Layer 4 Capstone`):** Complete the **Real-Time Stateful CDC Stream Processor & PII Compliance Engine**.

* \[ \] **Weeks 30–33 (`Layer 5`):** Master **AWS S3 + Delta Lake**; write PySpark `foreachBatch` + `MERGE INTO` logic to apply CDC `I/U/D` operations with ACID guarantees.

* \[ \] **🏆 Week 33 (`Layer 5 Capstone`):** Complete the **Zero-Data-Loss ACID Cloud Data Lakehouse on AWS S3**.

* \[ \] **Weeks 34–37 (`Layer 6`):** Master **Databricks / Snowflake + dbt Core**; build Bronze $\rightarrow$ Silver $\rightarrow$ Gold models, data quality tests, and enable Change Data Feed (CDF).

* \[ \] **🏆 Week 38 (`Layer 6 Capstone — Milestone 2`):** Complete the **Enterprise Medallion Lakehouse** *(Unlocks ₹24–38 LPA Senior Streaming Data Engineer roles)*.

### Quarter 4: Layers 7 to 10 — Real-Time AI Vector Pipelines, RAG & Career Launch (Weeks 39–52)

* \[ \] **Weeks 39–40 (`Layer 7`):** Build Python Context Serializer + **Google Gemini / HuggingFace Embedding Pipeline** with content-hash cost optimization.

* \[ \] **🏆 Week 40 (`Layer 7 Capstone`):** Complete the **Event-Driven Context Engineering & Embedding Pipeline**.

* \[ \] **Weeks 41–42 (`Layer 8`):** Configure **Oracle 26ai AI Vector Search (`VECTOR` type + HNSW Index)** & **ChromaDB**; build real-time CDC Vector Upsert/Delete sync.

* \[ \] **🏆 Week 42 (`Layer 8 Capstone`):** Complete the **CDC-Synchronized Hybrid Vector Search Engine** (< 3-second vector freshness).

* \[ \] **Weeks 43–44 (`Layer 9`):** Build **LangChain RAG Pipeline + FastAPI Backend + Streamlit UI** with source SCN citations and hallucination guardrails.

* \[ \] **🏆 Week 44 (`Layer 9 Capstone`):** Complete the **FinStream-AI Live Banking Copilot Portal**.

* \[ \] **Weeks 45–47 (`Layer 10`):** Orchestrate end-to-end pipeline with **Apache Airflow DAGs** and automate testing with **GitHub Actions CI/CD**.

* \[ \] **🏆 Week 47 (`Layer 10 Master Capstone — Milestone 3`):** Publish the complete **FinStream-AI Layer 0–10 Repository** + 4-minute Loom Demo *(Unlocks ₹30–50+ LPA AI Data Engineer roles)*.

* \[ \] **Weeks 48–52 (`Career Launch`):** Execute Resume/LinkedIn transformation, drill top 50 hybrid interview questions, and apply across all 3 role buckets.

## ⏰ Locked Weekly Study Rhythm (9 Hours / Week — Zero Burnout)

* **Monday – Thursday (1 Hour / Day = 4 Hours):** Watch 20–30 minutes of the curated concept video for the current layer + spend 30 minutes practicing commands/notes. *No heavy debugging on tired weekday nights.*

* **Friday Evening:** **100% Rest & Recharge.**

* **Saturday (3 Hours — Deep Lab Session):** Spin up the local Docker Compose lab and build the week's Hands-On Lab and Mini-Project.

* **Sunday (2 Hours — Git & Documentation):** Push code to GitHub, check off the README milestone box, and document key learnings.
