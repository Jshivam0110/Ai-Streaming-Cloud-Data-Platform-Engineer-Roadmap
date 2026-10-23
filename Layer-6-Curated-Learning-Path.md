# 🏛️ Layer-06: Cloud Lakehouse & Medallion Data Modeling Roadmap

### Medallion Architecture (Bronze ➔ Silver ➔ Gold), Snowflake / Databricks SQL, Automated `dbt Core` Transformations, SCD Type 2 Snapshots & AI-Ready Change Feeds

![Layer-6 Curated Roadmap](https://img.shields.io/badge/LAYER--6-CLOUD%20LAKEHOUSE%20%26%20DBT%20MODELING-2ea44f?style=for-the-badge&labelColor=555555)
![Stack](https://img.shields.io/badge/STACK-SNOWFLAKE%20%7C%20DATABRICKS%20SQL%20%7C%20DBT%20CORE%20%7C%20DUCKDB-007ec6?style=for-the-badge&labelColor=555555)
![Handoff Ready](https://img.shields.io/badge/HANDOFF%20READY-LAYER--7%20AI%20CONTEXT%20%26%20VECTOR%20EMBEDDINGS-e05d44?style=for-the-badge&labelColor=555555)

---

> **Objective:** Master Cloud Data Lakehouse platforms (**Databricks SQL** & **Snowflake**) and the industry's #1 SQL transformation framework (**dbt Core**) to transform your **Layer-05 (`AWS S3 + Delta Lake`)** tables into governed **Medallion Architecture (`Bronze ➔ Silver ➔ Gold`)** models (`Sub-Layer 6A`) with modular SQL, automated data quality tests, SCD Type 2 history (`Sub-Layer 6B`), and a live Gold Change Feed ready for **Layer-07 (`AI Vector Embedding Pipeline`)**.
> **Target Timeline:** Month 9 (Weeks 34–38 | 4 Weeks Study + 1 Buffer/Milestone #2 Capstone Week | ~9 Hours/Week)
> **100% Free Lab Stack:** `dbt Core` (100% Free Open-Source CLI) + `Databricks Free Edition` / `Snowflake 30-Day Free Trial` + `dbt-duckdb` (100% Free Local Zero-Cloud-Expiry Engine reading local S3/Delta Parquet files)[cite: 2].

---

## 🗺️ Layer-06 Sequential Learning Path Flowchart

```text
    (Input from Layer-05: ACID-Merged Silver Delta Tables & Raw Bronze Parquet on AWS S3 / MinIO)
                                          │
                                          ▼
  [ Step 01 ]  Sub-Layer 6A (Part 1): Medallion Lakehouse Architecture (Bronze ➔ Silver ➔ Gold)
                                          │
                                          ▼
  [ Step 02 ]  Sub-Layer 6A (Part 2): Cloud Lakehouse Compute Engines (Databricks SQL & Snowflake)
                                          │
                                          ▼
  [ Step 03 ]  Connecting Cloud Warehouses to S3/Delta (External Stages, Snowpipe, Unity Catalog)
                                          │
                                          ▼
  [ Step 04 ]  Sub-Layer 6B (Part 1): Introduction to Analytics Engineering & dbt Core Architecture
                                          │
                                          ▼
  [ Step 05 ]  Sub-Layer 6B (Part 2): Modular dbt SQL Models (`ref`, `source`), Materializations & Incremental Loads
                                          │
                                          ▼
  [ Step 06 ]  Sub-Layer 6B (Part 3): Automated SCD Type 2 History (`dbt snapshot`), Jinja Macros & Packages
                                          │
                                          ▼
  [ Step 07 ]  Sub-Layer 6B (Part 4): Data Quality Contracts (`dbt test`), Documentation & DAG Lineage
                                          │
                                          ▼
  [ Step 08 ]  Building the AI-Ready Gold `CUSTOMER_360` Table & Change Data Feed Handoff to Layer-07
                                          │
                                          ▼
        🚀 READY FOR LAYER-07 (Python Context Chunking & Real-Time AI Vector Embeddings)
```

---

## 📚 Master Curated Learning Directory (Layer-06 Complete)

Every reference below is verified and selected for **plain, crystal-clear English**, **interactive iPad/whiteboard visual diagrams**, and **production hands-on Lakehouse + dbt engineering**:

| Step | Skill / Technology Layer | Top Instructor(s) | Curated Video / Playlist Reference (Verified Links) | Official Docs & Free Lab References | Why This Reference is the #1 Pick |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Sub-Layer 6A: Medallion Architecture (`Bronze ➔ Silver ➔ Gold`)** | **Data with Baraa** & **Subham Khandelwal (`Ease With Data`)** | • [SQL Data Warehouse from Scratch \| Full Hands-On Medallion Project (Data with Baraa)](http://www.youtube.com/watch?v=9GVqKuTVANE)<br>• [Design Data Architecture for Your Data Warehouse (Data with Baraa)](http://www.youtube.com/watch?v=shUMovyA1cs)<br>• [25 Medallion Architecture in Data Lakehouse \| Bronze, Silver & Gold Layers (Ease With Data)](http://www.youtube.com/watch?v=29FJvrulEAM)<br>• [Data Warehouse vs Data Lake vs Lakehouse: Which One Should You Build? (Data with Baraa)](http://www.youtube.com/watch?v=Grx95nfsz08) | • [Databricks Medallion Architecture Best Practices](https://www.databricks.com/glossary/medallion-architecture) | **Baraa** and **Subham** use high-clarity visual architecture diagrams to show the exact rules, naming conventions, and transformations belonging in Bronze, Silver, and Gold[cite: 2]. |
| **02** | **Sub-Layer 6A: Databricks Lakehouse & Unity Catalog Mastery** | **Ansh Lamba**, **Dhaval Patel (`codebasics`)** & **Subham Khandelwal (`Ease With Data`)** | • [Databricks Tutorial (From Zero to Hero) \| Masterclass (Ansh Lamba)](http://www.youtube.com/watch?v=7pee6_Sq3VY)<br>• [Databricks Tutorial \| Databricks Free Edition with End-to-End Data + AI Project (Codebasics)](http://www.youtube.com/watch?v=761SQ9Hxbic)<br>• [Databricks - Zero to Hero with Unity Catalog Full Playlist (Ease With Data)](http://www.youtube.com/playlist?list=PL2IsFZBGM_IGiAvVZWAEKX8gg1ItnxEEb) | • [Databricks Free / Community Edition Sign-Up](https://www.databricks.com/learn/free-edition)<br>• [Databricks SQL Documentation](https://docs.databricks.com/en/sql/index.html) | **Dhaval Patel** and **Ansh Lamba** walk step-by-step through the **Databricks Free Edition**[cite: 2], Unity Catalog governance, and SQL Warehouses in plain Indian English. |
| **03** | **Sub-Layer 6A: Snowflake Cloud Data Platform & S3 Integration** | **Darshil Parmar**, **Data Engineer Academy** & **Ansh Lamba** | • [Learn Snowflake in 10 Minutes \| Step-by-Step Hands-On Guide (Darshil Parmar)](http://www.youtube.com/watch?v=VIJH7TZXkaA)<br>• [Learn Snowflake in 2+ Hours \| Step by Step For Beginners (Data Engineer Academy)](http://www.youtube.com/watch?v=mP3QbYURT9k)<br>• [Airbnb End-To-End Data Engineering Project \| DBT + Snowflake + AWS (Ansh Lamba)](http://www.youtube.com/watch?v=3SZSDKEZqoA) | • [Snowflake 30-Day Free Trial ($400 Credits)](https://signup.snowflake.com/)<br>• [Snowflake Virtual Warehouse & Micro-Partitions Docs](https://docs.snowflake.com/en/user-guide/intro-key-concepts) | Explains Snowflake's decoupled 3-layer architecture (Cloud Services, Virtual Warehouses, Micro-Partition Storage), External Stages on AWS S3, Streams, and Time Travel[cite: 2]. |
| **04** | **Sub-Layer 6B: Introduction to `dbt Core` (Data Build Tool)** | **Darshil Parmar** & **Ansh Lamba** | • [Learn DBT (Data Build Tool) in 10 Minutes (Darshil Parmar)](http://www.youtube.com/watch?v=7DtBChRqKbc)<br>• [[Data Build Tool] DBT - The Ultimate Guide \| With CI/CD (Ansh Lamba)](http://www.youtube.com/watch?v=B8uwFmVt4sU) | • [dbt Core Official Documentation](https://docs.getdbt.com/docs/introduction)<br>• [dbt Developer Hub & Quickstarts](https://docs.getdbt.com/) | **Darshil** and **Ansh** visually explain why modern data teams moved from ETL to **ELT** using `dbt Core`[cite: 2] to bring software engineering (`Git`, unit tests, modularity) to SQL. |
| **05** | **Sub-Layer 6B: Modular dbt Models, Incremental Loads & Jinja Macros** | **Ansh Lamba** & **Darshil Parmar** | • [DBT - The Ultimate Guide: Models, Materializations, Incremental & Jinja (Ansh Lamba)](http://www.youtube.com/watch?v=B8uwFmVt4sU)<br>• [Netflix Data Analysis \| DBT Tutorial Course \| End-To-End Project (Darshil Parmar)](http://www.youtube.com/watch?v=zZVQluYDwYY) | • [dbt Incremental Models (`is_incremental()`) Guide](https://docs.getdbt.com/docs/build/incremental-models) | Teaches how to process only newly arrived GoldenGate/Debezium CDC records in `dbt` using `materialized='incremental'`, `unique_key`, and `incremental_strategy='merge'`[cite: 2]. |
| **06** | **Sub-Layer 6B: SCD Type 2 History (`dbt snapshot`), Tests & Documentation** | **Ansh Lamba** | • [DATABRICKS x DBT End-To-End Data Engineering Project [JOB READY] (Ansh Lamba)](http://www.youtube.com/watch?v=vT7Oeu7WqHg)<br>• [Airbnb End-To-End Data Engineering Project \| DBT + Snowflake + AWS (Ansh Lamba)](http://www.youtube.com/watch?v=3SZSDKEZqoA) | • [dbt Snapshots (SCD Type 2) Official Docs](https://docs.getdbt.com/docs/build/snapshots)<br>• [dbt Data Tests & Generic Tests Docs](https://docs.getdbt.com/docs/build/data-tests) | Shows how a 10-line `dbt snapshot` block automatically tracks historical customer tier/address changes (`dbt_valid_from`, `dbt_valid_to`) without writing complex manual SQL triggers! |
| **07** | **Production End-to-End Lakehouse Integration (`Databricks/Snowflake + dbt`)** | **Ansh Lamba** | • [WALMART Data Engineering End-To-End Project [Airflow + DBT + Databricks] (Ansh Lamba)](http://www.youtube.com/watch?v=ZEE-jNAthB0) | • [`dbt-utils` Package Hub](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/) | Connects every piece of Layer-06 together into a single production blueprint that mirrors top banking GCC and product-company architectures. |

---

## 🔍 Step-by-Step Deep Dive: Exact Syllabus, OGG Mapping & Mini-Projects

### Step 01: Sub-Layer 6A (Part 1) — Medallion Architecture (`Bronze ➔ Silver ➔ Gold`) (Week 34 — Part A)
* **Why It Matters:** Every modern Cloud Lakehouse interview (at JPMorgan, Walmart, Target, Mastercard, PhonePe) revolves around designing a **Medallion Architecture**[cite: 2].
* **Exact Architectural Rules for Each Medallion Tier in `FinStream-AI`:**

| Medallion Tier | Purpose & Data State | Table Examples in `FinStream-AI` | Write Strategy & Retention |
| :--- | :--- | :--- | :--- |
| **🥉 Bronze Layer (Raw Ingestion)** | Immutable historical archive of every raw GoldenGate & Debezium CDC event exactly as it arrived from Kafka[cite: 2]. | `bronze_ora_upi_transactions_cdc`<br>`bronze_pg_customers_cdc` | **Append-Only** (`INSERT`). Never modified; allows full pipeline replay from Day 1. |
| **🥈 Silver Layer (Cleaned & Conformed)** | Deduplicated (by Oracle `SCN` / Postgres `LSN`), PII-masked (`[Aadhaar Redacted]`, masked PAN/Phone), schema-enforced current operational state[cite: 2]. | `silver_upi_transactions`<br>`silver_support_tickets`<br>`silver_customers`<br>`silver_accounts` | **ACID `MERGE INTO` (Upsert/Delete)** or **SCD Type 2 (`dbt snapshot`)**[cite: 2]. |
| **🥇 Gold Layer (Business & AI-Ready)** | Denormalized **Star Schema** (`Fact` + `Dimension` tables) and unified `CUSTOMER_360` context tables powering BI Dashboards and **Layer-07 AI Vector RAG**[cite: 2]. | `dim_customers_scd2`<br>`fact_upi_transactions`<br>`gold_customer_360_ai_context` | **Incremental `dbt` Merge (`is_incremental()`)** + **Change Data Feed (`CDF`)** enabled[cite: 2]! |

### Step 02 & Step 03: Sub-Layer 6A (Part 2) — Cloud Lakehouse Engines: Databricks SQL & Snowflake (Week 34 Part B – Week 35)
* **Why You Should Understand Both (While Picking One Primary Lab Engine):**
  In the Indian job market, ~50% of enterprise Lakehouse roles use **Databricks** and ~45% use **Snowflake**[cite: 2]. Because both run ANSI SQL and integrate natively with **AWS S3**, **Delta Lake**, and **dbt Core**, learning how both architectures work under the hood takes only 1 extra week and **doubles your interview calls**[cite: 2]!
* **Exact Topics to Master:**
  * `- [ ]` **Databricks Lakehouse Architecture:** How **Databricks SQL Warehouses (Serverless Photon Engine)** query your **Layer-05 Delta Lake tables** directly in AWS S3 under **Unity Catalog** (`catalog.schema.table` 3-level namespace) with zero data copying[cite: 2].
  * `- [ ]` **Snowflake Cloud Data Platform Architecture:**
    * **Storage Layer:** Immutable compressed columnar **Micro-Partitions** (50MB–500MB uncompressed) with automatic clustering metadata.
    * **Compute Layer (Virtual Warehouses):** Independent T-shirt-sized MPP compute clusters (`X-Small` to `6X-Large`) that auto-suspend after 60 seconds of inactivity and scale horizontally without resource contention.
    * **Cloud Services Layer:** Query optimizer, authentication, metadata manager, and **Zero-Copy Cloning (`CREATE TABLE ... CLONE`)**.
  * `- [ ]` **Connecting Snowflake & Databricks to Your Layer-05 AWS S3 / Delta Lake (`Storage Integration` & `External Tables`):** Reading your Layer-05 S3 Delta/Parquet files directly from Snowflake (`CREATE EXTERNAL TABLE ... USING TEMPLATE`) or loading them continuously via **Snowpipe** / **Snowflake Streams**[cite: 2].
* **Hands-On Mini-Project 6A:** Sign up for **Databricks Free Edition** (or **Snowflake 30-Day Free Trial** — plus local **DuckDB** so your local Docker lab never expires) and mount/query your **Layer-05 Silver Delta Lake tables** (`silver_upi_transactions`, `silver_support_tickets`, `silver_customers`, `silver_accounts`)[cite: 2].

### Step 04: Sub-Layer 6B (Part 1) — Analytics Engineering & `dbt Core` Architecture (Week 36 — Part A)
* **Why `dbt` (Data Build Tool) is Mandatory in 2026:**
  In legacy databases, DBAs wrote 5,000-line `PL/SQL` stored procedures with no version control, no unit tests, and no lineage graphs. In modern Lakehouses, **you never write `CREATE TABLE` or `MERGE INTO` boilerplate by hand in production**—you write a clean `SELECT` query inside a `.sql` file, and **`dbt Core`** compiles and executes the DDL/DML (`VIEW`, `TABLE`, or `INCREMENTAL MERGE`) automatically[cite: 2]!
* **Exact 1-to-1 Mapping (Your Oracle PL/SQL & GoldenGate Experience ➔ `dbt Core`):**

| Your Legacy Oracle / OGG Concept | Modern `dbt Core` Equivalent | Why Engineers Love It |
| :--- | :--- | :--- |
| `TNSNAMES.ORA` / DB Connection Wallet | **`~/.dbt/profiles.yml` (`/etc/pipeline/` secured with `chmod 600`)** | Defines connection targets (`dev` vs. `prod`) outside your code repo[cite: 5]. |
| External/Source Schema Tables (`FINSTREAM_OLTP.*`) | **`models/staging/sources.yml` (`{{ source('silver_lake', 'upi_transactions') }}`)** | Declares upstream Layer-05 Silver tables and checks source data freshness (`dbt source freshness`). |
| Stored Procedures (`PKG_LOAD_GOLD.PRC_MERGE`) | **`models/marts/fact_upi_transactions.sql` (`{{ ref('stg_upi_transactions') }}`)** | Pure modular `SELECT` statement; `dbt` builds the dependency DAG and executes the `MERGE` automatically[cite: 2]! |
| Manual Audit Triggers (`EFFECTIVE_FROM/TO`) | **`snapshots/scd2_customers_snapshot.sql` (`dbt snapshot`)** | Automatically generates **SCD Type 2** historical tracking columns (`dbt_valid_from`, `dbt_valid_to`). |
| Manual Data Validation Queries | **`models/marts/schema.yml` (`dbt test`)** | Runs automated unit tests (`unique`, `not_null`, `accepted_values`, `relationships`) on every build[cite: 2]. |

### Step 05: Sub-Layer 6B (Part 2) — Modular `dbt` Models & Incremental CDC Merges (Week 36 — Part B)
* **Why It Matters:** When your Silver table has 500 million transactions, your Gold `dbt` model cannot rebuild the entire table from scratch every 15 minutes. You must use **dbt Incremental Models (`materialized='incremental'`)** driven by your GoldenGate/Debezium `scn` and `updated_at` watermark[cite: 2]!
* **Exact Topics & Code Pattern to Master:**
  * `- [ ]` **The 3-Layer `dbt` Folder Convention:**
    1. `models/staging/` (`stg_ora__upi_transactions.sql`, `stg_pg__customers.sql` — 1-to-1 light renaming/casting materialized as `view`).
    2. `models/intermediate/` (`int_customer_ticket_enriched.sql` — business joins materialized as `ephemeral`).
    3. `models/marts/` (`fact_upi_transactions.sql`, `dim_customers.sql`, `gold_customer_360_ai_context.sql` — Star Schema & AI context materialized as `incremental` Delta/Snowflake tables)[cite: 2].
  * `- [ ]` **Writing an SCN-Aware Incremental Model in `dbt` (`models/marts/fact_upi_transactions.sql`):**
    ```sql
    {{
        config(
            materialized='incremental',
            unique_key='txn_id',
            incremental_strategy='merge',
            tblproperties={'delta.enableChangeDataFeed': 'true'}
        )
    }}

    SELECT
        t.txn_id,
        t.customer_id,
        c.customer_tier,
        c.city,
        t.account_id,
        t.amount_inr,
        t.txn_status,
        t.merchant_vpa,
        t.failure_code,
        t.risk_score,
        t.scn AS last_commit_scn,
        t.event_timestamp
    FROM {{ ref('stg_ora__upi_transactions') }} t
    LEFT JOIN {{ ref('stg_pg__customers') }} c
        ON t.customer_id = c.customer_id

    {% if is_incremental() %}
        -- Only process rows changed since the highest Oracle SCN already in Gold!
        WHERE t.scn > (SELECT COALESCE(MAX(last_commit_scn), 0) FROM {{ this }})
    {% endif %}
    ```
  * `- [ ]` **Look at that `{% if is_incremental() %}` block:** Because you preserved the **Oracle Commit `SCN`** all the way from **Layer-01 ➔ Layer-02 (OGG 26ai) ➔ Layer-03 (Kafka) ➔ Layer-04 (PySpark) ➔ Layer-05 (Delta Lake)**, your **Layer-06 `dbt` model** can incrementally merge *only* new transactions with 100% mathematical precision[cite: 2]!

### Step 06: Sub-Layer 6B (Part 3) — Automated SCD Type 2 History (`dbt snapshot`) & Jinja Macros (Week 37 — Part A)
* **Why It Matters:** If Customer `501` upgrades from `SILVER` to `PLATINUM` tier in PostgreSQL (Layer-01), an `UPDATE` overwrites their old tier in the current table. What if a banking auditor or ML model asks: *"What tier was Customer 501 in when they made that transaction last month?"* You need **Slowly Changing Dimension Type 2 (SCD Type 2)**!
* **Exact Topics to Master:**
  * `- [ ]` **Implementing SCD Type 2 in 12 Lines with `dbt snapshot` (`snapshots/dim_customers_scd2.sql`):**
    ```sql
    {% snapshot dim_customers_scd2 %}
    {{
        config(
          target_schema='gold',
          unique_key='customer_id',
          strategy='check',
          check_cols=['customer_tier', 'city', 'kyc_status']
        )
    }}
    SELECT * FROM {{ source('silver_lakehouse', 'customers') }}
    {% endsnapshot %}
    ```
  * `- [ ]` When you run `dbt snapshot`, `dbt` automatically expires the old row (`dbt_valid_to = current_timestamp`) and inserts a new active row (`dbt_valid_to = NULL`) whenever a customer's tier, city, or KYC status changes via Debezium CDC!
  * `- [ ]` **Writing Reusable Jinja Macros (`macros/verify_pii_redacted.sql`) & Using `dbt_utils`:** Generating surrogate keys (`dbt_utils.generate_surrogate_key(['customer_id', 'dbt_valid_from'])`) and custom audit macros.

### Step 07: Sub-Layer 6B (Part 4) — Automated Data Quality Tests (`dbt test`) & Lineage Docs (Week 37 — Part B)
* **Why It Matters:** Never let bad data reach an executive dashboard or hallucinate an AI model in Layer-07[cite: 2].
* **Exact Topics to Master:**
  * `- [ ]` **4 Built-In Generic `dbt` Tests (`schema.yml`):**
    1. `unique`: Guarantees zero duplicate `txn_id` or `customer_id` rows in Gold tables.
    2. `not_null`: Guarantees critical fields (`txn_id`, `customer_id`, `amount_inr`, `kyc_ref`) are never null.
    3. `accepted_values`: Enforces that `txn_status` is strictly in `['PENDING', 'SUCCESS', 'FAILED', 'REFUNDED']`.
    4. `relationships`: Enforces referential integrity between `fact_upi_transactions.customer_id` and `dim_customers.customer_id`.
  * `- [ ]` **Custom Singular PII Audit Test (`tests/assert_no_unmasked_pii_in_gold.sql`):**
    A custom SQL test that fails the `dbt build` immediately if any row in `gold_customer_360_ai_context` violates the `[Aadhaar Redacted]` compliance rule or contains an unmasked 10-character PAN string (`[A-Z]{5}[0-9]{4}[A-Z]{1}`)[cite: 2]!
  * `- [ ]` **Auto-Generated Data Catalog & Lineage Graph (`dbt docs generate && dbt docs serve`):** Generating the interactive visual DAG web portal showing how data flows from Oracle/Postgres sources all the way to Gold AI tables.

### Step 08: Building the `GOLD_CUSTOMER_360_AI_CONTEXT` Table & Change Feed for Layer-07 (Week 38 — Buffer & Milestone #2 Capstone)
* **Why It Completes Layer-06 & Bridges Track-1 to Track-2:**
  This step is the **exact bridge between Track 1 (Streaming & Lakehouse Data Engineering) and Track 2 (AI Data Engineering & Real-Time RAG)**[cite: 2]!
* **Exact Topics to Master:**
  * `- [ ]` Creating the `gold_customer_360_ai_context` model in `dbt` that joins:
    * Customer profile & tier from PostgreSQL (`silver_customers`)
    * Live account balance from PostgreSQL (`silver_accounts`)
    * Latest UPI transactions & failure codes from Oracle 26ai (`silver_upi_transactions`)
    * PII-masked customer dispute notes from Oracle 26ai (`silver_support_tickets`)
  * `- [ ]` Constructing a pre-formatted, rich `ai_context_summary` column + `context_md5_hash` column inside the Gold table and enabling **Change Data Feed (`delta.enableChangeDataFeed = true`) / Snowflake Stream** so **Layer-07 (AI Embedding Pipeline)** only vectorizes rows whose `context_md5_hash` actually changed[cite: 2]!
  * `- [ ]` Scheduling `dbt build` (which runs `seed ➔ snapshot ➔ run ➔ test` in dependency order) via a secured Linux script (`/opt/dbt/scripts/run_dbt_gold_sync.sh` with `chmod 750` and `/etc/pipeline/` credentials with `chmod 600`) inside `crontab` (`*/30 * * * 1-5`) logging to `/var/log/dbt_gold_sync.log`[cite: 5].

---

## 🏆 Layer-06 Master Capstone Deliverable (Connecting Layer-05 ➔ Layer-06 ➔ Layer-07)

**Project Name:** `finstream-layer6-dbt-medallion-lakehouse` — *Enterprise Medallion Lakehouse (`Bronze ➔ Silver ➔ Gold`) with Automated `dbt Core` Transformations, SCD Type 2 History, PII Quality Gates & AI-Ready Change Feed*[cite: 2]

### How the Dots Connect Across Layers:
1. **Input from Layer-05:** Reads the ACID-merged, PII-masked **Silver Delta Lake / Parquet tables** (`upi_transactions`, `support_tickets`, `customers`, `accounts`) stored in `s3a://finstream-lakehouse/silver/`[cite: 2].
2. **Execution in Layer-06:**
   * **Sub-Layer 6A (Medallion Lakehouse):** Organizes your Lakehouse into `staging` (Silver views), `snapshots` (`dim_customers_scd2` historical dimension), and `marts` (`fact_upi_transactions`, `gold_customer_360_ai_context`) on **Databricks / Snowflake / DuckDB**[cite: 2].
   * **Sub-Layer 6B (`dbt Core` Automation & Testing):** Executes incremental SCN/LSN-aware merges (`is_incremental()`), validates 15+ schema & custom PII compliance tests (`assert_no_unmasked_pii_in_gold.sql` verifying `[Aadhaar Redacted]` compliance), and generates an interactive lineage portal[cite: 2].
3. **Output to Layer-07:** Publishes the governed **`gold_customer_360_ai_context`** table with a deterministic `context_md5_hash` and active Change Feed—unlocking **Career Milestone #2 (Senior Streaming & Lakehouse Data Engineer — ₹24–38 LPA)** and feeding **Layer-07 (`Context Engineering & AI Vector Embedding Pipeline`)**[cite: 2]!

---

## ✅ Layer-06 Execution Checklist (Weeks 34–38 Tracker)

- [ ] **Week 34 (Part A):** Complete **Step 01 (`Layer 6A`: Medallion Architecture Design)** — Define strict table contracts for Bronze (raw append), Silver (ACID current state), and Gold (Star Schema + AI Context)[cite: 2].
- [ ] **Week 34 (Part B) – Week 35:** Complete **Steps 02 & 03 (`Layer 6A`: Databricks SQL & Snowflake Integration)** — Connect Databricks Free Edition / Snowflake Trial (and local DuckDB) to your Layer-05 S3/MinIO Delta Lake tables[cite: 2].
- [ ] **Week 36 (Part A):** Complete **Step 04 (`Layer 6B`: `dbt Core` Setup & Project Structure)** — Initialize `finstream_dbt`, configure `profiles.yml` with `chmod 600` security in `/etc/pipeline/`[cite: 5], and declare Layer-05 Silver tables in `sources.yml`[cite: 2].
- [ ] **Week 36 (Part B):** Complete **Step 05 (`Layer 6B`: Modular Models & Incremental Merges)** — Build `stg_*` views and `fact_upi_transactions.sql` using `materialized='incremental'` and Oracle `SCN` watermarks[cite: 2].
- [ ] **Week 37 (Part A):** Complete **Step 06 (`Layer 6B`: SCD Type 2 Snapshots & Macros)** — Build `dim_customers_scd2.sql` using `dbt snapshot` to track historical customer tier and KYC changes automatically.
- [ ] **Week 37 (Part B):** Complete **Step 07 (`Layer 6B`: Automated `dbt test` & PII Quality Gate)** — Configure generic tests (`unique`, `not_null`, `accepted_values`, `relationships`) and singular PII compliance tests (`[Aadhaar Redacted]` verification), and run `dbt docs generate`[cite: 2].
- [ ] **Week 38 (Buffer & Milestone #2 Capstone):** Complete **Step 08 & Layer-06 Master Capstone Project** — Build `gold_customer_360_ai_context.sql`, schedule `dbt build` via Linux `cron` (`*/30 * * * 1-5`) in `/opt/dbt`[cite: 5], and verify the AI-ready Gold Change Feed for Layer-07[cite: 2]!
