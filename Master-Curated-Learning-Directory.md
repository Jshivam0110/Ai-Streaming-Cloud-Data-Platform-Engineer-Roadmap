Copy the block below into your repository’s root `README.md`:

````markdown
# 📚 Master Curated Learning Directory

**Best-in-Class Verified Links**

Every resource below has been hand-picked for:

- Crystal-clear, plain-English explanations.
- Visual whiteboard/iPad architecture diagrams before coding.
- 100% hands-on project execution.

---

## 🟢 Phase 0: The Zero-to-One Prerequisite Foundation

**Months 1–3 | Weeks 1–12**

| Layer | Skill / Tech Stack | Primary Instructor | Verified YouTube Course / Playlist | Official Documentation & Free Practice Lab | Why This Is the #1 Gold-Standard Resource |
|---|---|---|---|---|---|
| **0A** | Linux OS & Bash Scripting | Abhishek Veeramalla | [Linux Zero to Hero Playlist](https://www.youtube.com/playlist?list=PLdpzxOOAlwvIBIRWcReRV-m2kgIW6V6gr) <br> [Shell Scripting for DevOps](https://www.youtube.com/playlist?list=PLdpzxOOAlwvIZ7u-gtpX_bozrspUbTQ1S) | [Ubuntu on WSL2 Guide](https://ubuntu.com/wsl) <br> [GNU Bash Manual](https://www.gnu.org/software/bash/manual/) | Teaches production Linux directories (`/etc`, `/var/log`, `/opt`), permissions, `grep`/`awk`/`sed`, and real log-cleanup shell scripts in plain Indian English. |
| **0B** | Networking, VPC & REST APIs | Abhishek Veeramalla & Kunal Kushwaha | [AWS VPC & Networking in 30 Mins — Playlist Day 4](https://www.youtube.com/playlist?list=PLdpzxOOAlwvLNOxX0RfndiYSt1Le9azze) | [MDN HTTP & REST Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP) <br> [Postman Learning Center](https://learning.postman.com/) | Visually breaks down private vs. public subnets, ports, firewalls, DNS, SSH tunneling, and REST APIs without dry textbook theory. |
| **0C** | RDBMS Internals & Analytical SQL | Thoufiq Mohammed (techTFQ) & Ankit Bansal | [SQL Window Functions Clearly Explained — techTFQ](https://www.youtube.com/watch?v=Ww71knvhQ-s) <br> [SQL Frame Clause & Advanced Windowing](https://www.youtube.com/watch?v=zAmJPdZu8Rg) | [PostgreSQL Window Functions Docs](https://www.postgresql.org/docs/current/tutorial-window.html) <br> [StrataScratch Free SQL Problems](https://www.stratascratch.com/) | techTFQ visually animates how `ROW_NUMBER()`, `RANK()`, `LAG()`, and `LEAD()` process partitions row-by-row—essential for deduplicating GoldenGate CDC streams. |
| **0D** | Python for Data & AI Engineering | Ansh Lamba & Dhaval Patel (codebasics) | [Python Full Course for Data Engineers — 6+ Hours](https://www.youtube.com/watch?v=ZvU7lupoXQE) | [Official Python 3.12 Tutorial](https://docs.python.org/3/tutorial/) <br> [Pandas User Guide](https://pandas.pydata.org/docs/user_guide/index.html) | Unlike generic web-development Python courses, Ansh Lamba focuses 100% on Data Engineering Python: nested JSON dictionaries, REST API ingestion, Pandas, and Parquet files. |
| **0E** | AWS Cloud Core: IAM, VPC, EC2, S3 | Abhishek Veeramalla | [AWS Zero to Hero — AWS Simplified Playlist](https://www.youtube.com/playlist?list=PLdpzxOOAlwvLNOxX0RfndiYSt1Le9azze) | [AWS S3 Documentation](https://docs.aws.amazon.com/s3/) <br> [Boto3 AWS Python SDK Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) | The clearest free hands-on AWS course on YouTube—covers IAM Roles, S3 bucket partitioning, EC2, and Python `boto3` automation on the AWS Free Tier. |
| **0F** | Git, GitHub & Docker Containers | Nana Janashia (TechWorld with Nana) | [Docker Tutorial for Beginners — Full Course](https://www.youtube.com/watch?v=3c-iBn73dDE) <br> [Docker Crash Course for Beginners](https://www.youtube.com/watch?v=pg19Z8LL06w) | [Docker Compose Documentation](https://docs.docker.com/compose/) <br> [GitHub Skills Interactive Lab](https://skills.github.com/) | Nana’s animated diagrams make Docker Images vs. Containers, volume mounts, bridge networks, and `docker-compose.yml` crystal clear in one afternoon. |

---

## 🔵 Phase I: Enterprise Source & Real-Time CDC Capture

**Months 4–5 | Weeks 13–20**

| Layer | Skill / Tech Stack | Primary Instructor | Verified YouTube Course / Video | Official Documentation & Free Container Images | Why This Is the #1 Gold-Standard Resource |
|---|---|---|---|---|---|
| **1** | Oracle 23ai/26ai Free & PostgreSQL 16 CDC Prep | Oracle Learning & Ansh Lamba | [Oracle Database 23ai/26ai Overview & Architecture](https://www.youtube.com/watch?v=TRDDsStoMxc) | [Oracle AI Database 26ai Free Container Image](https://container-registry.oracle.com/) <br> [Postgres Logical Replication Docs](https://www.postgresql.org/docs/current/logical-replication.html) | Official technical walkthrough of Multitenant CDB/PDB setup, `ADD TRANDATA` supplemental logging, and Postgres `wal_level = logical`. |
| **2A** | Oracle GoldenGate 23ai/26ai Microservices | Ashish Agarwal & Oracle GoldenGate Team | [Intro to Oracle GoldenGate 23ai Architecture & Features](https://www.youtube.com/watch?v=AGF-yi7sqDU) <br> [OGG Microservices Architecture Deep Dive](https://www.youtube.com/watch?v=fVo1GIKlx0Y) <br> [OGG 23ai New WebUI Experience](https://www.youtube.com/watch?v=WXb0SlzLQJI) <br> [OGG Free 23ai DB Connection Setup](https://www.youtube.com/watch?v=tX8Pb3WbqTE) | [Oracle GoldenGate 23ai/26ai REST API Docs](https://docs.oracle.com/en/middleware/goldengate/core/23.1/oggra/) | Ashish Agarwal and the official Oracle Product Management team explain how to upgrade from Classic GGSCI to the Microservices Hub: Service Manager, Admin/Distribution Server, and REST API automation. |
| **2B** | Debezium — Open-Source CDC | Confluent Developer & Krish Dinesh | [How to Stream Data from PostgreSQL to Kafka](https://www.youtube.com/watch?v=Uoas9E8Luo8) <br> [Ultimate Guide to CDC Setup: Kafka, Debezium & PostgreSQL](https://www.youtube.com/watch?v=eQPtuLwJxHA) | [Debezium PostgreSQL Connector Docs](https://debezium.io/documentation/reference/stable/connectors/postgresql.html) | Directly bridges your GoldenGate knowledge to the open-source world by showing how Postgres WAL changes become Debezium JSON envelopes: `before`, `after`, `op`, and `ts_ms`. |

---

## 🟣 Phase II: Distributed Streaming & Cloud Lakehouse Backbone

**Months 6–9 | Weeks 21–38**

| Layer | Skill / Tech Stack | Primary Instructor | Verified YouTube Course / Video | Official Documentation & Free Practice Lab | Why This Is the #1 Gold-Standard Resource |
|---|---|---|---|---|---|
| **3** | Apache Kafka & Schema Registry | Darshil Parmar | [Learn Kafka in 10 Minutes — Visual Architecture](https://www.youtube.com/watch?v=Ydts27Qa8H0) <br> [Stock Market Real-Time Data Pipeline Using Kafka & AWS](https://www.youtube.com/watch?v=KerNf0NANMo) <br> [Fundamentals of Data Engineering Masterclass](https://www.youtube.com/watch?v=hf2go3E2m8g) | [Apache Kafka Documentation](https://kafka.apache.org/documentation/) <br> [Confluent Schema Registry Docs](https://docs.confluent.io/platform/current/schema-registry/index.html) | Darshil Parmar draws every Kafka Broker, Topic, Partition, Offset, and Consumer Group on an iPad before building a live real-time Python + Kafka streaming pipeline. |
| **4** | PySpark & Structured Streaming | Ansh Lamba | [PySpark Tutorial — Full Course, From Zero to Pro, 6 Hours](https://www.youtube.com/watch?v=94w6hPk7nkM) <br> [PySpark Optimization Full Course — Step-by-Step](https://www.youtube.com/watch?v=CY_WaxCxJco) | [Spark Structured Streaming Programming Guide](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html) | Widely considered the #1 PySpark course on YouTube—covers Lazy Evaluation, Catalyst Optimizer, DataFrame transformations, Streaming Watermarks, and interview optimizations. |
| **5** | AWS S3 & Delta Lake — ACID Table Format | Ansh Lamba | [Delta Lake — The Ultimate Guide, 3+ Hours](https://www.youtube.com/watch?v=HQvAl0Bwpu8) <br> [Delta Lake Databricks & PySpark — Zero to Pro in 4 Hours](https://www.youtube.com/watch?v=O18afGTGoIU) | [Delta Lake Official Documentation](https://docs.delta.io/latest/index.html) <br> [Delta Lake MERGE INTO Upsert Guide](https://docs.delta.io/latest/delta-update.html#upsert-into-a-table-using-merge) | Opens the actual `_delta_log` JSON files on screen so you see exactly how ACID transactions, Time Travel, `OPTIMIZE`, and GoldenGate CDC `MERGE INTO` upserts work on S3. |
| **6** | Databricks / Snowflake + dbt Core | Ansh Lamba | [Databricks Tutorial — From Zero to Hero Masterclass](https://www.youtube.com/watch?v=7pee6_Sq3VY) <br> [dbt — The Ultimate Guide with CI/CD](https://www.youtube.com/watch?v=B8uwFmVt4sU) <br> [Airbnb End-to-End Project: dbt + Snowflake + AWS](https://www.youtube.com/watch?v=3SZSDKEZqoA) | [dbt Core Developer Hub](https://docs.getdbt.com/) <br> [Databricks Medallion Architecture Guide](https://www.databricks.com/glossary/medallion-architecture) | Covers both Databricks and Snowflake alongside dbt Core—teaching you how to build Bronze → Silver → Gold tables, SCD Type 2 snapshots, and Change Data Feeds. |

---

## 🟠 Phase III: Real-Time AI, Vector Pipelines & Enterprise RAG

**Months 10–11 | Weeks 39–44**

| Layer | Skill / Tech Stack | Primary Instructor | Verified YouTube Course / Video | Official Documentation & Free APIs | Why This Is the #1 Gold-Standard Resource |
|---|---|---|---|---|---|
| **7** | Context Engineering & Vector Embeddings | Krish Naik | [Introduction to Understanding RAG & Embeddings](https://www.youtube.com/watch?v=fZM3oX4xEyg) <br> [Build RAG Pipeline From Scratch: Data Ingestion to Vector DB](https://www.youtube.com/watch?v=MykcjWPJ6T4) | [Google Gemini Embeddings API — Free Tier](https://ai.google.dev/gemini-api/docs/embeddings) <br> [HuggingFace Sentence-Transformers](https://sbert.net/) | Krish Naik explains semantic chunking, tokenization, and embedding generation with zero math intimidation—showing how raw data turns into vector arrays in Python. |
| **8** | Vector Databases: Oracle 26ai Vector Search & Chroma/Pinecone | Oracle Product Management & Krish Naik | [What Is AI Vector Search? — Oracle Database 23ai/26ai](https://www.youtube.com/watch?v=qexj2nhdxAU) <br> [Vector Search in Oracle Database 23ai/26ai — Live Demo](https://www.youtube.com/watch?v=eyCnDd8b7xc) | [Oracle AI Vector Search User’s Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/vecse/) <br> [ChromaDB Open-Source Docs](https://docs.trychroma.com/) | Shows how to store `VECTOR` data types directly inside Oracle 23ai/26ai alongside relational tables and query them using `VECTOR_DISTANCE` and HNSW indexes. |
| **9** | Real-Time RAG, LangChain, FastAPI & Streamlit | Krish Naik | [Complete RAG Crash Course With LangChain in 2 Hours](https://www.youtube.com/watch?v=o126p1QN_RI) <br> [Complete Agentic AI & RAG Masterclass: LangChain, Guardrails, Evals](https://www.youtube.com/watch?v=rV3HJ4LEZ7k) | [LangChain Python Documentation](https://python.langchain.com/docs/introduction/) <br> [FastAPI Official Tutorial](https://fastapi.tiangolo.com/) | Takes you from a basic notebook script to a production-grade Retrieval-Augmented Generation (RAG) service with hallucination guardrails and citation tracking. |

---

## 🔴 Phase IV: Production Orchestration, DataOps & CI/CD

**Months 11–12 | Weeks 45–52**

| Layer | Skill / Tech Stack | Primary Instructor | Verified YouTube Course / Video | Official Documentation & Templates | Why This Is the #1 Gold-Standard Resource |
|---|---|---|---|---|---|
| **10A** | Workflow Orchestration — Apache Airflow | Ansh Lamba & Darshil Parmar | [Airflow Tutorial for Beginners — Full 6-Hour Course](https://www.youtube.com/watch?v=IiczxlbQb8s) <br> [Learn Apache Airflow in 10 Minutes — Quick Overview](https://www.youtube.com/watch?v=5peQThvQmQk) | [Apache Airflow Docker Compose Quickstart](https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html) | Step-by-step hands-on guide to running Airflow in Docker, writing Python DAGs, scheduling Lakehouse/AI jobs, and handling retries. |
| **10B** | End-to-End Integration & CI/CD Automation | Ansh Lamba | [Walmart Data Engineering End-to-End Project — Airflow + dbt + Databricks](https://www.youtube.com/watch?v=ZEE-jNAthB0) | [GitHub Actions Documentation](https://docs.github.com/en/actions) | Connects the complete Layer 0–10 pipeline into a production-style workflow and demonstrates automated testing and deployment using GitHub Actions. |
````
