Copy the block below into your repository’s root `README.md`:

````markdown
# 12-Month (4-Quarter) Master Execution Timeline

```text
==========================================================================================
QUARTER 1: LAYER 0 — THE ZERO-TO-ONE ENGINEERING FOUNDATION
Months 1 to 3 (Weeks 1–12)
==========================================================================================

GOAL: Eliminate all fear of coding, Linux command lines, analytical SQL, and AWS Cloud
      before touching big data or AI tools.

------------------------------------------------------------------------------------------
MONTH 1 (WEEKS 1–4) — LINUX, NETWORKING & ADVANCED ANALYTICAL SQL
Layers 0A, 0B, 0C
------------------------------------------------------------------------------------------

WEEKS 1–2:
  - Set up Ubuntu via WSL2 on your laptop.
  - Master Bash scripting, SSH tunnels, ports/firewalls (curl, nc).
  - Learn REST API fundamentals: GET / POST / PUT and JSON payloads.

WEEKS 3–4:
  - Install PostgreSQL 16 + DBeaver.
  - Move beyond DBA SQL into Data Engineering SQL:
      * Common Table Expressions (CTEs)
      * Window Functions: ROW_NUMBER(), RANK(), LAG(), LEAD()
      * Star Schema modeling: Fact vs. Dimension tables

------------------------------------------------------------------------------------------
MONTH 2 (WEEKS 5–8) — PYTHON PROGRAMMING FROM SCRATCH
Layer 0D
------------------------------------------------------------------------------------------

WEEKS 5–6:
  - Python core syntax:
      * Lists
      * Dictionaries (crucial because JSON = Python Dict)
      * Sets
      * Functions
      * Loops
      * Exception Handling (try/except)
      * Virtual environments (venv)

WEEKS 7–8:
  - Practical Data Python:
      * Reading/writing CSV, JSON, and Parquet files
      * Using the requests library to call REST APIs
      * Manipulating tables with Pandas

------------------------------------------------------------------------------------------
MONTH 3 (WEEKS 9–12) — AWS CLOUD CORE, GIT, DOCKER + 2-WEEK BUFFER
Layers 0E, 0F
------------------------------------------------------------------------------------------

WEEKS 9–10:
  - Create an AWS Free Tier account.
  - Master IAM (Roles/Policies), VPC basics, EC2, and AWS S3:
      * Buckets
      * Lifecycle policies
      * Uploading files via Python boto3
  - Learn Git/GitHub: clone, commit, push, branches.
  - Learn Docker Compose for running containers locally.

WEEKS 11–12 (BUFFER & MINI-PROJECT):
  - Spend 2 full weeks revising Python + SQL.
  - Build a small script in Docker that:
      1. Pulls live JSON data from a public REST API.
      2. Cleans it with Python.
      3. Uploads it to an AWS S3 bucket.

==========================================================================================
QUARTER 2: LAYERS 1 TO 3 — MODERN CDC & EVENT STREAMING BACKBONE
Months 4 to 6 (Weeks 13–24)
==========================================================================================

GOAL: Upgrade your 4 years of Classic OGG knowledge to OGG 26ai Microservices,
      add open-source Debezium, and master Apache Kafka.

------------------------------------------------------------------------------------------
MONTH 4 (WEEKS 13–16) — MODERNIZING YOUR CORE:
ORACLE 26ai, POSTGRES & OGG 26ai MICROSERVICES
Layers 1 & 2A
------------------------------------------------------------------------------------------

WEEKS 13–14:
  - Spin up Oracle AI Database 26ai Free and PostgreSQL 16 in Docker.
  - Configure Oracle CDB/PDB supplemental logging:
      * ADD TRANDATA
      * ADD SCHEMATRANDATA
  - Configure Postgres logical replication:
      * wal_level = logical

WEEKS 15–16:
  - Master Oracle GoldenGate 26ai Microservices Architecture:
      * Unified Console
      * Service Manager
      * Admin Server
      * Distribution Server
      * Receiver Server
  - Automate Extract/Replicat creation using OGG REST APIs and Python
    instead of manual GGSCI commands.
  - Explore OGG 26ai's new Automatic Schema Evolution and Data Streams.

------------------------------------------------------------------------------------------
MONTH 5 (WEEKS 17–20) — OPEN-SOURCE CDC (DEBEZIUM) + BUFFER
Layer 2B
------------------------------------------------------------------------------------------

WEEKS 17–18:
  - Deploy Debezium in Docker to capture real-time INSERT / UPDATE / DELETE events
    from PostgreSQL.
  - Compare how Debezium JSON payloads mirror GoldenGate LCR trail records:
      * before
      * after
      * op
      * ts_ms

WEEKS 19–20 (BUFFER & LAB CONSOLIDATION):
  - Build Capstone Project #1:
      * A unified Docker lab where both Oracle (via OGG 26ai) and Postgres
        (via Debezium) stream live transactional changes simultaneously.
      * Automate the lab via a Python health-check script.

  ✅ At the end of Month 5, your resume is already ready for
     ₹20–34 LPA Cloud Migration & CDC Architect roles.

------------------------------------------------------------------------------------------
MONTH 6 (WEEKS 21–24) — DISTRIBUTED EVENT STREAMING WITH APACHE KAFKA
Layer 3
------------------------------------------------------------------------------------------

WEEKS 21–22:
  - Master Apache Kafka fundamentals:
      * Brokers
      * Topics
      * Partitions
      * Offsets
      * Consumer Groups
      * Retention policies
  - Understand why partitioning by Primary Key guarantees strict transaction ordering.

WEEKS 23–24:
  - Configure Schema Registry (Avro/JSON Schema).
  - Configure Dead-Letter Queues (DLQ).
  - Connect GoldenGate Big Data Kafka Handler and Debezium so every database
    change lands cleanly in Kafka topics.

==========================================================================================
QUARTER 3: LAYERS 4 TO 6 — PYSPARK STREAMING & CLOUD LAKEHOUSE MASTERY
Months 7 to 9 (Weeks 25–38)
==========================================================================================

GOAL: Master the exact skills tested in 90% of Senior Data Engineer interviews:
      PySpark Structured Streaming, Delta Lake, Snowflake/Databricks, and dbt.

------------------------------------------------------------------------------------------
MONTH 7 (WEEKS 25–29) — STREAM PROCESSING & PII MASKING WITH PYSPARK
Layer 4
------------------------------------------------------------------------------------------

WEEKS 25–26:
  - Apache Spark architecture:
      * Driver
      * Executors
      * Partitions
      * Lazy Evaluation
  - PySpark DataFrame API transformations.

WEEKS 27–28:
  - PySpark Structured Streaming:
      * Reading live CDC streams from Kafka
      * Handling late-arriving data with Watermarking
      * Stateful deduplication using Oracle SCN/CSN
      * Writing Python UDFs to mask sensitive PII in flight:
          - Aadhaar
          - PAN
          - Credit Card
          - Phone

WEEK 29 (BUFFER WEEK):
  - Extra week dedicated purely to PySpark coding challenges and debugging
    checkpointing/memory issues.

------------------------------------------------------------------------------------------
MONTH 8 (WEEKS 30–33) — CLOUD STORAGE & OPEN TABLE FORMATS:
AWS S3 + DELTA LAKE
Layer 5
------------------------------------------------------------------------------------------

WEEKS 30–31:
  - Understand why plain Parquet files fail for CDC:
      * No UPDATE or DELETE support
  - Learn how Delta Lake adds ACID transactions and Time-Travel on top of AWS S3.

WEEKS 32–33:
  - Write PySpark MERGE INTO (Upsert) logic that takes GoldenGate/Debezium
    I, U, and D operations from Kafka and applies them accurately into
    Delta Lake tables on S3.
  - Learn Partitioning and Compaction:
      * OPTIMIZE
      * ZORDER

------------------------------------------------------------------------------------------
MONTH 9 (WEEKS 34–38) — CLOUD LAKEHOUSE & MEDALLION MODELING:
DATABRICKS / SNOWFLAKE + DBT
Layer 6
------------------------------------------------------------------------------------------

WEEKS 34–35:
  - Set up Databricks Free Edition and Snowflake 30-Day Free Trial.
  - Design a Medallion Architecture:
      * Bronze: Raw CDC history
      * Silver: Deduplicated, PII-masked current state
      * Gold: Business-ready Star Schema aggregations
  - Enable Change Data Feed (CDF) on Gold tables.

WEEKS 36–37:
  - Master dbt Core (Data Build Tool):
      * Building modular SQL transformations
      * Automated data quality tests: not_null, unique
      * Documentation
      * SCD Type 2 historical tracking

WEEK 38 (BUFFER & CAPSTONE #2):
  - Build Capstone Project #2:
      * An end-to-end Real-Time FinTech Streaming Lakehouse:
        Postgres/Oracle -> CDC -> Kafka -> PySpark PII Masking ->
        S3 Delta Lake -> dbt Gold Tables.

  ✅ At the end of Month 9, you are 100% job-ready for
     ₹24–38 LPA Senior Streaming Data Engineer roles.

==========================================================================================
QUARTER 4: LAYERS 7 TO 10 — REAL-TIME AI VECTOR PIPELINES, RAG & JOB SWITCH
Months 10 to 12 (Weeks 39–52)
==========================================================================================

GOAL: Attach the Real-Time AI & Vector Search layer to your Lakehouse,
      automate with Airflow, and execute a targeted job switch into
      Tier-1 GCCs and Product Companies.

------------------------------------------------------------------------------------------
MONTH 10 (WEEKS 39–42) — CONTEXT ENGINEERING, EMBEDDINGS & VECTOR DATABASES
Layers 7 & 8
------------------------------------------------------------------------------------------

WEEKS 39–40 (LAYER 7):
  - Write a Python pipeline that listens to newly updated rows in your Gold Table
    or uses Oracle GoldenGate 26ai's new built-in AI Microservice.
  - Combine structured columns + customer notes into semantic text chunks.
  - Generate vector embeddings using:
      * Google Gemini API (Free)
      * Local HuggingFace models

WEEKS 41–42 (LAYER 8):
  - Store and index vectors in:
      * Oracle 26ai AI Vector Search
          - Native VECTOR data type
          - VECTOR_DISTANCE SQL function
      * Pinecone / ChromaDB
  - Master the hardest enterprise problem: Real-Time Vector Sync.
      * When GoldenGate captures an UPDATE or DELETE in the source database,
        the corresponding vector in the Vector DB must be updated or deleted
        within seconds.

------------------------------------------------------------------------------------------
MONTH 11 (WEEKS 43–47) — REAL-TIME RAG, FASTAPI & AIRFLOW ORCHESTRATION
Layers 9 & 10
------------------------------------------------------------------------------------------

WEEKS 43–44 (LAYER 9):
  - Build a Retrieval-Augmented Generation (RAG) application using:
      * LangChain
      * FastAPI
      * Streamlit
  - Test it live:
      1. Update a customer's transaction status in Oracle/Postgres.
      2. Watch it flow through CDC -> Vector DB in 3 seconds.
      3. Ask the AI chatbot about that customer to get an instant,
         hallucination-free answer.

WEEKS 45–46 (LAYER 10):
  - Spin up Apache Airflow in Docker to orchestrate your batch/micro-batch
    dbt and embedding pipelines.
  - Set up a basic GitHub Actions CI/CD workflow.

WEEK 47 (BUFFER & CAPSTONE #3):
  - Polish Capstone Project #3:
      * The Full Hybrid Layer 1-to-10 Real-Time Enterprise RAG Pipeline.
  - Publish it on GitHub with:
      * An architecture diagram
      * A 3-minute Loom video demo

------------------------------------------------------------------------------------------
MONTH 12 (WEEKS 48–52) — RESUME REPOSITIONING, MOCK INTERVIEWS & OFFER NEGOTIATION
------------------------------------------------------------------------------------------

WEEKS 48–49:
  - Rewrite your resume and LinkedIn profile from:
      * "Oracle GoldenGate Administrator"
    to:
      * "Senior Real-Time Data & AI Pipeline Engineer
        (OGG 26ai | Kafka | PySpark | Lakehouse | Real-Time RAG)"

WEEKS 50–52:
  - Apply across all 3 buckets:
      * Streaming Data Engineer
      * AI Data Engineer
      * Cloud CDC Architect
  - Target locations:
      * Pune
      * Bengaluru
      * Hyderabad
      * Remote
  - Clear SQL / Python / System Design interview rounds.
  - Negotiate multiple offers.
```
````
