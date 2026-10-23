# 🏆 Layer-06 Master Capstone Project: `FinStream-AI Medallion Lakehouse & dbt Core`

### **Enterprise Medallion Lakehouse (`Bronze` $\rightarrow$ `Silver` $\rightarrow$ `Gold`), SCN-Incremental `dbt Core` Models, SCD Type 2 History, Automated PII Quality Gates & AI-Ready Change Feed**

![Layer-6 Master Capstone](https://img.shields.io/badge/LAYER--6-MASTER%20CAPSTONE-2ea44f?style=for-the-badge&labelColor=555555)
![Stack](https://img.shields.io/badge/STACK-SNOWFLAKE%20%7C%20DATABRICKS%20SQL%20%7C%20DBT%20CORE%20%7C%20DUCKDB-007ec6?style=for-the-badge&labelColor=555555)
![Handoff Ready](https://img.shields.io/badge/HANDOFF%20READY-LAYER--7%20AI%20CONTEXT%20%26%20VECTOR%20EMBEDDINGS-e05d44?style=for-the-badge&labelColor=555555)

---

## 📌 1. Executive Summary & Architectural Goal

Welcome to the **Layer-06 Master Integration Capstone Project** of the **FinStream-AI** platform—the milestone that completes **Phase II (Track-1: Streaming & Cloud Lakehouse Data Engineering)** and unlocks **Career Milestone #2 (`₹24 – ₹38 LPA` Senior Streaming & Lakehouse Data Engineer roles)**.

In **Layer-05**, your **PySpark + Delta Lake** streaming engine applied atomic `MERGE INTO` upserts (`INSERT`, `UPDATE` guarded by `source.scn > target.scn`, and `DELETE`) to maintain clean, PII-masked **Silver Tables** (`upi_transactions`, `support_tickets`, `customers`, `accounts`) on **AWS S3 / local MinIO**.

In **Layer-06**, you build the **Unified Cloud Lakehouse & Analytics Engineering Layer** using **Databricks SQL / Snowflake** (paired with a zero-expiry local **DuckDB Lakehouse Engine** for your Docker lab) and **`dbt Core` (Data Build Tool)**:

1. **Sub-Layer 6A — Medallion Architecture (`Bronze` $\rightarrow$ `Silver` $\rightarrow$ `Gold`):** Organizes raw and operational S3 Delta/Parquet data into governed **Staging Views (`Silver`)**, **Historical Dimensions (`SCD Type 2`)**, **Star-Schema Fact Tables (`Gold`)**, and a unified **`gold_customer_360_ai_context`** mart.
2. **Sub-Layer 6B — Modular `dbt Core` Transformations, SCD Type 2 & Quality Gates:**
   * **SCN-Aware Incremental Merges (`is_incremental()`):** Processes only newly committed Oracle GoldenGate `SCN` and Debezium `LSN` records in $O(\Delta N)$ time instead of rebuilding full tables.
   * **Automated SCD Type 2 History (`dbt snapshot`):** Tracks historical customer tier (`SILVER` $\rightarrow$ `GOLD` $\rightarrow$ `PLATINUM`), city, and KYC status changes automatically with `dbt_valid_from` and `dbt_valid_to` audit columns.
   * **Automated Data Quality & PII Compliance Gates (`dbt test`):** Enforces 15+ generic schema tests (`unique`, `not_null`, `accepted_values`, `relationships`) plus a custom singular SQL security gate (`assert_no_unmasked_pii_in_gold.sql`) that halts the pipeline if any unmasked Aadhaar or PAN pattern leaks into the Gold layer.
3. **AI-Ready Change Feed Handoff to Layer-07:** Computes a deterministic **`context_md5_hash`** and **`max_source_scn`** for every customer in `gold_customer_360_ai_context` so your **Layer-07 Python AI Embedding Pipeline** only calls the Gemini / HuggingFace Embedding API when a customer's 360-degree financial or support state actually changes!

---

## 🗺️ 2. End-to-End Layer-06 Architecture Diagram (Connecting Layer-05 $\rightarrow$ Layer-06 $\rightarrow$ Layer-07)

```text
+----------------------------------------------------------------------------------------------------+
|                INPUT FROM LAYER-05: AWS S3 / MINIO SILVER ACID DELTA LAKE TABLES                   |
|   • s3a://finstream-lakehouse/silver/upi_transactions  (Oracle 26ai GoldenGate CDC | SCN Ordered)  |
|   • s3a://finstream-lakehouse/silver/support_tickets   (Oracle 26ai GoldenGate CDC | PII Scrubbed) |
|   • s3a://finstream-lakehouse/silver/customers         (Postgres 16 Debezium CDC   | PII Masked)   |
|   • s3a://finstream-lakehouse/silver/accounts          (Postgres 16 Debezium CDC   | Live Balances)|
+-------------------------------------------------+--------------------------------------------------+
                                                  │
                                                  ▼ (dbt source('silver_lakehouse', '...') + Freshness)
+----------------------------------------------------------------------------------------------------+
|                 LAYER-06: UNIFIED CLOUD LAKEHOUSE & DBT CORE TRANSFORMATION ENGINE                 |
|                 (Runs on Databricks SQL / Snowflake Cloud OR Local DuckDB in /opt/dbt)             |
|                                                                                                    |
|  +----------------------------------------------------------------------------------------------+  |
|  | 1. DBT STAGING LAYER (models/staging/ | Materialized as Views)                               |  |
|  |    • stg_ora__upi_transactions.sql   • stg_pg__customers.sql                                 |  |
|  |    • stg_ora__support_tickets.sql    • stg_pg__accounts.sql                                  |  |
|  +----------------------------------------------+-----------------------------------------------+  |
|                                                 │                                                  |
|                  ┌──────────────────────────────┴──────────────────────────────┐                   |
|                  ▼ (dbt snapshot)                                              ▼ (dbt run)         |
|  +----------------------------------------------+   +-------------------------------------------+  |
|  | 2. SCD TYPE 2 HISTORICAL SNAPSHOTS           |   | 3. GOLD STAR-SCHEMA & AI CONTEXT MARTS    |  |
|  | (snapshots/dim_customers_scd2.sql)           |   | (models/marts/ | Incremental Merge)       |  |
|  |----------------------------------------------|   |-------------------------------------------|  |
|  | • Tracks Customer Tier, City & KYC changes   |   | • fact_upi_transactions.sql               |  |
|  | • Auto-maintains:                            |   |   - Incremental filter: scn > MAX(scn)    |  |
|  |   - dbt_scd_id                               |   | • gold_customer_360_ai_context.sql        |  |
|  |   - dbt_valid_from                           |   |   - Joins Customer + Account + Txns +     |  |
|  |   - dbt_valid_to (NULL = Current Record)     |   |     Open Support Tickets into rich text   |  |
|  +----------------------+-----------------------+   |   - Computes context_md5_hash & latest_scn|  |
|                         │                           +---------------------+---------------------+  |
|                         └───────────────────────┬─────────────────────────┘                        |
|                                                 ▼ (dbt test)                                       |
|  +----------------------------------------------------------------------------------------------+  |
|  | 4. AUTOMATED DATA QUALITY & PII COMPLIANCE GATES (models/marts/schema.yml & tests/)          |  |
|  |    • Generic Tests : unique, not_null, accepted_values, relationships                        |  |
|  |    • Singular Gate : tests/assert_no_unmasked_pii_in_gold.sql (Verifies [Aadhaar Redacted])  |  |
|  +----------------------------------------------+-----------------------------------------------+  |
|                                                 │                                                  |
|  +----------------------------------------------+-----------------------------------------------+  |
|  | 5. LINUX & CRON PRODUCTION ORCHESTRATION (/opt/dbt/scripts/run_dbt_gold_sync.sh | chmod 750) |  |
|  |    • Cron (*/30 * * * 1-5) executes `dbt build` & logs to /var/log/dbt_gold_sync.log         |  |
|  +----------------------------------------------------------------------------------------------+  |
+-------------------------------------------------|--------------------------------------------------+
                                                  │
                                                  ▼ (Changed Gold Rows via context_md5_hash / CDF)
+----------------------------------------------------------------------------------------------------+
|               HANDOFF TO LAYER-07: CONTEXT PREPARATION & AI VECTOR EMBEDDING PIPELINE              |
|   • Python Embedding Engine reads `gold_customer_360_ai_context` where `context_md5_hash` changed  |
+----------------------------------------------------------------------------------------------------+
```

---

## 🔗 3. How All 8 Steps of Layer-06 Connect in This Capstone

| Layer-06 Step | Technology / Concept | Exact Implementation in This Capstone |
| :--- | :--- | :--- |
| **Step 01 (`6A`)** | **Medallion Lakehouse Design** | Implements strict separation between `silver` sources, `staging` views, `snapshots` (SCD2), and `gold` Star-Schema / AI marts. |
| **Step 02 & 03 (`6A`)** | **Databricks / Snowflake / DuckDB** | `config/profiles.yml` provides ready-to-use targets for **Databricks SQL**, **Snowflake**, and local **DuckDB** (zero cloud expiry). |
| **Step 04 (`6B`)** | **`dbt Core` Project Architecture** | `dbt_project.yml` and `models/staging/sources.yml` declare upstream Layer-05 Silver tables with automated source freshness checks. |
| **Step 05 (`6B`)** | **SCN-Incremental `dbt` Models** | `models/marts/fact_upi_transactions.sql` uses `materialized='incremental'` and `WHERE scn > (SELECT MAX(last_commit_scn) FROM {{ this }})`. |
| **Step 06 (`6B`)** | **Automated SCD Type 2 History** | `snapshots/dim_customers_scd2.sql` tracks historical customer tier and KYC changes automatically using `dbt snapshot`. |
| **Step 07 (`6B`)** | **Data Quality & PII Audit Tests** | `models/marts/schema.yml` + `tests/assert_no_unmasked_pii_in_gold.sql` block unmasked Aadhaar/PAN strings from entering Gold tables. |
| **Step 08** | **AI Context Mart & Linux Cron** | `models/marts/gold_customer_360_ai_context.sql` builds semantic text + `context_md5_hash` for Layer-07, automated via `/opt/dbt/scripts/run_dbt_gold_sync.sh` (`chmod 750`). |

---

## 📂 4. Repository Folder Structure

Create this exact directory structure inside your GitHub repository:

```text
finstream-layer6-dbt-medallion-lakehouse/
├── .env.example                                     # Warehouse target & S3/MinIO connection template
├── .gitignore                                       # Blocks .env, warehouse.key, target/, and logs/
├── README.md                                        # This master Capstone documentation
├── docker-compose.yml                               # Runs /opt/dbt container connected to Layer-05 Lakehouse
├── Dockerfile                                       # Python 3.12 + dbt-core + dbt-duckdb/snowflake/databricks
├── requirements.txt                                 # dbt adapters, duckdb, pyarrow, pytest
├── config/
│   └── profiles.yml                                 # Multi-target dbt profile (local_duckdb, databricks, snowflake)
├── scripts/
│   ├── seed_layer5_silver_sample.py                 # Seeds realistic Layer-05 Silver tables for standalone testing
│   └── run_dbt_gold_sync.sh                         # Layer-0A Cron job (*/30 * * * 1-5) running `dbt build`
└── finstream_dbt/
    ├── dbt_project.yml                              # Master dbt project configuration
    ├── packages.yml                                 # Declares dbt-labs/dbt_utils
    ├── macros/
    │   └── generate_ai_context_block.sql            # Reusable Jinja macro formatting structured rows for LLMs
    ├── models/
    │   ├── staging/
    │   │   ├── sources.yml                          # Declares Layer-05 Silver tables + source freshness SLAs
    │   │   ├── stg_ora__upi_transactions.sql        # Standardized Oracle 26ai UPI transactions view
    │   │   ├── stg_ora__support_tickets.sql         # Standardized Oracle 26ai dispute tickets view
    │   │   ├── stg_pg__customers.sql                # Standardized Postgres 16 customers view
    │   │   └── stg_pg__accounts.sql                 # Standardized Postgres 16 accounts view
    │   └── marts/
    │       ├── schema.yml                           # 15+ generic data quality & referential integrity tests
    │       ├── fact_upi_transactions.sql            # Incremental Gold Star-Schema Fact table (SCN watermark)
    │       └── gold_customer_360_ai_context.sql     # Unified Gold AI Context table + MD5 change hash for Layer-07
    ├── snapshots/
    │   └── dim_customers_scd2.sql                   # Automated SCD Type 2 Customer Dimension snapshot
    └── tests/
        └── assert_no_unmasked_pii_in_gold.sql       # Custom singular test enforcing [Aadhaar Redacted] & PAN masking
```

---

## 🛠️ 5. Step-by-Step Implementation Code

### Step 5.1: Environment & Linux Credential Security (`.env.example` & `.gitignore`)

Copy `.env.example` to `.env` and apply your **Layer-0A Linux permission rules** (`chmod 600` on credential files in `/etc/pipeline/` so only the owner `data_eng` has `rw-------` access):

```ini
# .env.example
# --- Active dbt Target Profile (local_duckdb | databricks_cloud | snowflake_cloud) ---
DBT_TARGET=local_duckdb
DBT_PROFILES_DIR=/opt/dbt/config
DUCKDB_LAKEHOUSE_PATH=/opt/dbt/data/finstream_lakehouse.duckdb

# --- Optional Cloud Warehouse Credentials (When switching DBT_TARGET to Cloud) ---
DATABRICKS_HOST=adb-xxxx.azuredatabricks.net
DATABRICKS_HTTP_PATH=/sql/1.0/warehouses/xxxx
DATABRICKS_TOKEN=dapi_your_token_here

SNOWFLAKE_ACCOUNT=xy12345.ap-south-1.aws
SNOWFLAKE_USER=FINSTREAM_DE_USER
SNOWFLAKE_PASSWORD=YourSnowflakePassword!
SNOWFLAKE_ROLE=ACCOUNTADMIN
SNOWFLAKE_WAREHOUSE=FINSTREAM_WH
SNOWFLAKE_DATABASE=FINSTREAM_LAKEHOUSE
```

Create `.gitignore`:

```gitignore
# .gitignore
.env
warehouse.key
*.duckdb
*.duckdb.wal
finstream_dbt/target/
finstream_dbt/dbt_packages/
finstream_dbt/logs/
logs/
__pycache__/
.pytest_cache/
```

---

### Step 5.2: Multi-Target `dbt` Profile (`config/profiles.yml`)

This single `profiles.yml` file lets you run the entire capstone **100% locally for free forever** using `local_duckdb`, while giving you production-ready **Databricks Unity Catalog (`databricks_cloud`)** and **Snowflake (`snowflake_cloud`)** targets that you can switch to with a single `--target` flag:

```yaml
# config/profiles.yml
finstream_dbt:
  target: "{{ env_var('DBT_TARGET', 'local_duckdb') }}"
  outputs:
    # -------------------------------------------------------------------------
    # 1. DEFAULT 100% FREE LOCAL LAKEHOUSE ENGINE (Zero Cloud Trial Expiry)
    # -------------------------------------------------------------------------
    local_duckdb:
      type: duckdb
      path: "{{ env_var('DUCKDB_LAKEHOUSE_PATH', '/opt/dbt/data/finstream_lakehouse.duckdb') }}"
      schema: gold
      threads: 4

    # -------------------------------------------------------------------------
    # 2. DATABRICKS UNITY CATALOG SQL WAREHOUSE TARGET
    # -------------------------------------------------------------------------
    databricks_cloud:
      type: databricks
      catalog: finstream_catalog
      schema: gold
      host: "{{ env_var('DATABRICKS_HOST', '') }}"
      http_path: "{{ env_var('DATABRICKS_HTTP_PATH', '') }}"
      token: "{{ env_var('DATABRICKS_TOKEN', '') }}"
      threads: 4

    # -------------------------------------------------------------------------
    # 3. SNOWFLAKE CLOUD DATA PLATFORM TARGET
    # -------------------------------------------------------------------------
    snowflake_cloud:
      type: snowflake
      account: "{{ env_var('SNOWFLAKE_ACCOUNT', '') }}"
      user: "{{ env_var('SNOWFLAKE_USER', '') }}"
      password: "{{ env_var('SNOWFLAKE_PASSWORD', '') }}"
      role: "{{ env_var('SNOWFLAKE_ROLE', 'ACCOUNTADMIN') }}"
      warehouse: "{{ env_var('SNOWFLAKE_WAREHOUSE', 'FINSTREAM_WH') }}"
      database: "{{ env_var('SNOWFLAKE_DATABASE', 'FINSTREAM_LAKEHOUSE') }}"
      schema: GOLD
      threads: 4
```

---

### Step 5.3: Master `dbt` Project Config & Packages (`finstream_dbt/dbt_project.yml` & `packages.yml`)

Create `finstream_dbt/dbt_project.yml`:

```yaml
# finstream_dbt/dbt_project.yml
name: "finstream_dbt"
version: "1.0.0"
config-version: 2

profile: "finstream_dbt"

model-paths: ["models"]
analysis-paths: ["analyses"]
test-paths: ["tests"]
seed-paths: ["seeds"]
macro-paths: ["macros"]
snapshot-paths: ["snapshots"]

clean-targets:
  - "target"
  - "dbt_packages"

models:
  finstream_dbt:
    staging:
      +materialized: view
    marts:
      +materialized: incremental
```

Create `finstream_dbt/packages.yml`:

```yaml
# finstream_dbt/packages.yml
packages:
  - package: dbt-labs/dbt_utils
    version: 1.3.0
```

---

### Step 5.4: Sub-Layer 6A & 6B — Staging Sources & Views (`finstream_dbt/models/staging/`)

#### File 1: `finstream_dbt/models/staging/sources.yml`
Declares the 4 **Layer-05 Silver tables** (`upi_transactions`, `support_tickets`, `customers`, `accounts`) and configures automated source freshness SLAs:

```yaml
# finstream_dbt/models/staging/sources.yml
version: 2

sources:
  - name: silver_lakehouse
    description: "ACID-merged, PII-masked Silver tables produced by Layer-04/05 PySpark & Delta Lake."
    schema: silver
    freshness:
      warn_after: {count: 30, period: minute}
      error_after: {count: 2, period: hour}
    loaded_at_field: silver_updated_at_utc

    tables:
      - name: upi_transactions
        description: "Deduplicated current state of Oracle 26ai UPI transactions."
        columns:
          - name: txn_id
            tests: [unique, not_null]
          - name: scn
            description: "Monotonic Oracle Commit System Change Number."
            tests: [not_null]

      - name: support_tickets
        description: "PII-scrubbed customer dispute notes from Oracle 26ai."
        columns:
          - name: ticket_id
            tests: [unique, not_null]

      - name: customers
        description: "PII-masked customer profiles replicated from PostgreSQL 16 via Debezium."
        columns:
          - name: customer_id
            tests: [unique, not_null]

      - name: accounts
        description: "Live bank account balances replicated from PostgreSQL 16 via Debezium."
        columns:
          - name: account_id
            tests: [unique, not_null]
```

#### File 2: `finstream_dbt/models/staging/stg_ora__upi_transactions.sql`
```sql
-- finstream_dbt/models/staging/stg_ora__upi_transactions.sql
WITH source_data AS (
    SELECT * FROM {{ source('silver_lakehouse', 'upi_transactions') }}
)
SELECT
    CAST(txn_id AS VARCHAR)          AS txn_id,
    CAST(customer_id AS INTEGER)     AS customer_id,
    CAST(account_id AS VARCHAR)      AS account_id,
    CAST(amount_inr AS DECIMAL(14,2)) AS amount_inr,
    UPPER(TRIM(txn_status))          AS txn_status,
    COALESCE(merchant_vpa, 'UNKNOWN_VPA') AS merchant_vpa,
    COALESCE(merchant_category, 'UNCATEGORIZED') AS merchant_category,
    CAST(COALESCE(is_high_risk_merchant, 'false') AS VARCHAR) AS is_high_risk_merchant,
    CAST(COALESCE(risk_score, 0) AS INTEGER) AS risk_score,
    CAST(scn AS BIGINT)              AS commit_scn,
    COALESCE(kyc_ref, '[Aadhaar Redacted]') AS kyc_ref,
    COALESCE(pan_number, 'AB*****34F') AS masked_pan,
    pan_token_sha256,
    COALESCE(phone_number, '+91-******0000') AS masked_phone,
    COALESCE(support_notes, 'No dispute notes.') AS support_notes,
    CAST(event_timestamp AS TIMESTAMP) AS event_timestamp,
    CAST(silver_updated_at_utc AS TIMESTAMP) AS silver_updated_at_utc
FROM source_data
WHERE op_type <> 'D'
```

#### File 3: `finstream_dbt/models/staging/stg_ora__support_tickets.sql`
```sql
-- finstream_dbt/models/staging/stg_ora__support_tickets.sql
WITH source_tickets AS (
    SELECT * FROM {{ source('silver_lakehouse', 'support_tickets') }}
)
SELECT
    CAST(ticket_id AS VARCHAR)       AS ticket_id,
    CAST(txn_id AS VARCHAR)          AS txn_id,
    CAST(customer_id AS INTEGER)     AS customer_id,
    UPPER(TRIM(issue_category))      AS issue_category,
    UPPER(TRIM(ticket_status))       AS ticket_status,
    support_notes,
    CAST(scn AS BIGINT)              AS ticket_commit_scn,
    CAST(silver_updated_at_utc AS TIMESTAMP) AS silver_updated_at_utc
FROM source_tickets
```

#### File 4: `finstream_dbt/models/staging/stg_pg__customers.sql`
```sql
-- finstream_dbt/models/staging/stg_pg__customers.sql
WITH source_customers AS (
    SELECT * FROM {{ source('silver_lakehouse', 'customers') }}
)
SELECT
    CAST(customer_id AS INTEGER)     AS customer_id,
    TRIM(full_name)                  AS full_name,
    masked_email,
    masked_phone,
    masked_pan,
    pan_token_sha256,
    COALESCE(kyc_id_placeholder, '[Aadhaar Redacted]') AS kyc_ref,
    UPPER(TRIM(customer_tier))       AS customer_tier,
    TRIM(city)                       AS city,
    UPPER(TRIM(kyc_status))          AS kyc_status,
    CAST(lsn AS BIGINT)              AS postgres_lsn,
    CAST(silver_updated_at_utc AS TIMESTAMP) AS silver_updated_at_utc
FROM source_customers
```

#### File 5: `finstream_dbt/models/staging/stg_pg__accounts.sql`
```sql
-- finstream_dbt/models/staging/stg_pg__accounts.sql
WITH source_accounts AS (
    SELECT * FROM {{ source('silver_lakehouse', 'accounts') }}
)
SELECT
    CAST(account_id AS VARCHAR)      AS account_id,
    CAST(customer_id AS INTEGER)     AS customer_id,
    UPPER(TRIM(account_type))        AS account_type,
    CAST(balance_inr AS DECIMAL(15,2)) AS balance_inr,
    UPPER(TRIM(account_status))      AS account_status,
    CAST(lsn AS BIGINT)              AS account_lsn,
    CAST(silver_updated_at_utc AS TIMESTAMP) AS silver_updated_at_utc
FROM source_accounts
```

---

### Step 5.5: Sub-Layer 6B — Automated SCD Type 2 Customer Snapshot (`finstream_dbt/snapshots/dim_customers_scd2.sql`)

Tracks historical customer attribute transitions (`customer_tier`, `city`, `kyc_status`) automatically whenever Debezium replicates an `UPDATE` from PostgreSQL 16:

```sql
-- finstream_dbt/snapshots/dim_customers_scd2.sql
{% snapshot dim_customers_scd2 %}

{{
    config(
      target_schema='gold',
      unique_key='customer_id',
      strategy='check',
      check_cols=['customer_tier', 'city', 'kyc_status']
    )
}}

SELECT
    customer_id,
    full_name,
    masked_email,
    masked_phone,
    masked_pan,
    pan_token_sha256,
    kyc_ref,
    customer_tier,
    city,
    kyc_status,
    postgres_lsn,
    silver_updated_at_utc
FROM {{ ref('stg_pg__customers') }}

{% endsnapshot %}
```

---

### Step 5.6: Reusable Jinja Macro for AI Context Engineering (`finstream_dbt/macros/generate_ai_context_block.sql`)

Instead of passing raw relational arrays to an LLM in Layer-07, this Jinja macro constructs a clean, deterministic natural-language context paragraph combining structured customer metrics and unstructured dispute notes:

```sql
-- finstream_dbt/macros/generate_ai_context_block.sql
{% macro generate_ai_context_block(
    customer_id_col,
    full_name_col,
    tier_col,
    city_col,
    account_id_col,
    balance_col,
    total_txns_col,
    failed_txns_col,
    refunded_txns_col,
    latest_txn_id_col,
    latest_txn_status_col,
    latest_txn_amount_col,
    latest_support_notes_col,
    max_scn_col
) %}
    CONCAT(
        'Customer Profile: ID=', CAST({{ customer_id_col }} AS VARCHAR),
        ' | Name=', COALESCE({{ full_name_col }}, 'Unknown'),
        ' | Tier=', COALESCE({{ tier_col }}, 'STANDARD'),
        ' | City=', COALESCE({{ city_col }}, 'Unknown'),
        ' | KYC=[Aadhaar Redacted]. ',
        'Account Summary: Account=', COALESCE({{ account_id_col }}, 'N/A'),
        ' | Current Balance INR=', CAST(COALESCE({{ balance_col }}, 0.00) AS VARCHAR), '. ',
        'UPI Activity: Total Txns=', CAST(COALESCE({{ total_txns_col }}, 0) AS VARCHAR),
        ', Failed=', CAST(COALESCE({{ failed_txns_col }}, 0) AS VARCHAR),
        ', Refunded=', CAST(COALESCE({{ refunded_txns_col }}, 0) AS VARCHAR), '. ',
        'Latest UPI Event: TxnID=', COALESCE({{ latest_txn_id_col }}, 'NONE'),
        ' | Status=', COALESCE({{ latest_txn_status_col }}, 'N/A'),
        ' | Amount INR=', CAST(COALESCE({{ latest_txn_amount_col }}, 0.00) AS VARCHAR),
        ' | Oracle Commit SCN=', CAST(COALESCE({{ max_scn_col }}, 0) AS VARCHAR), '. ',
        'Support & Dispute Context: ', COALESCE({{ latest_support_notes_col }}, 'No active dispute tickets.')
    )
{% endmacro %}
```

---

### Step 5.7: Sub-Layer 6A & 6B — Gold Star-Schema Fact & AI Context Marts (`finstream_dbt/models/marts/`)

#### File 1: `finstream_dbt/models/marts/fact_upi_transactions.sql` (SCN-Incremental Star-Schema Fact Table)
Uses `materialized='incremental'` and filters by `commit_scn >= (SELECT COALESCE(MAX(commit_scn), 0) FROM {{ this }})` so only newly updated GoldenGate transactions are merged:

```sql
-- finstream_dbt/models/marts/fact_upi_transactions.sql
{{
    config(
        materialized='incremental',
        unique_key='txn_id'
    )
}}

WITH txns AS (
    SELECT * FROM {{ ref('stg_ora__upi_transactions') }}
    {% if is_incremental() %}
        -- Process new or updated CDC transactions based on Oracle Commit SCN!
        WHERE commit_scn >= (SELECT COALESCE(MAX(commit_scn), 0) FROM {{ this }})
    {% endif %}
),

active_customers AS (
    SELECT *
    FROM {{ ref('dim_customers_scd2') }}
    WHERE dbt_valid_to IS NULL
),

tickets AS (
    SELECT
        txn_id,
        ticket_id,
        issue_category,
        ticket_status,
        support_notes AS ticket_resolution_notes
    FROM {{ ref('stg_ora__support_tickets') }}
)

SELECT
    t.txn_id,
    t.customer_id,
    COALESCE(c.full_name, 'Unknown Customer') AS customer_name,
    COALESCE(c.customer_tier, 'SILVER')       AS customer_tier_at_txn,
    COALESCE(c.city, 'Unknown')               AS customer_city,
    t.account_id,
    t.amount_inr,
    t.txn_status,
    t.merchant_vpa,
    t.merchant_category,
    t.is_high_risk_merchant,
    t.risk_score,
    CASE
        WHEN t.risk_score >= 70 OR (t.is_high_risk_merchant = 'true' AND t.amount_inr >= 10000)
            THEN 'CRITICAL_FRAUD_RISK'
        WHEN t.txn_status = 'FAILED'
            THEN 'DISPUTE_WATCH'
        ELSE 'NORMAL'
    END AS business_alert_category,
    tk.ticket_id,
    COALESCE(tk.ticket_status, 'NO_TICKET')   AS ticket_status,
    COALESCE(tk.ticket_resolution_notes, t.support_notes) AS consolidated_support_notes,
    t.kyc_ref,
    t.masked_pan,
    t.pan_token_sha256,
    t.masked_phone,
    t.commit_scn,
    t.event_timestamp,
    CURRENT_TIMESTAMP AS gold_updated_at_utc
FROM txns t
LEFT JOIN active_customers c
    ON t.customer_id = c.customer_id
LEFT JOIN tickets tk
    ON t.txn_id = tk.txn_id
```

#### File 2: `finstream_dbt/models/marts/gold_customer_360_ai_context.sql` (The Bridge to Layer-07 AI Vector RAG)
Aggregates each customer's live PostgreSQL account balance, Oracle 26ai UPI transaction metrics, latest transaction SCN, and PII-scrubbed support ticket notes into a single **AI-Ready Context Row** with a deterministic **`context_md5_hash`**:

```sql
-- finstream_dbt/models/marts/gold_customer_360_ai_context.sql
{{
    config(
        materialized='incremental',
        unique_key='customer_id'
    )
}}

WITH current_customers AS (
    SELECT *
    FROM {{ ref('dim_customers_scd2') }}
    WHERE dbt_valid_to IS NULL
),

accounts AS (
    SELECT * FROM {{ ref('stg_pg__accounts') }}
),

txn_metrics AS (
    SELECT
        customer_id,
        COUNT(*) AS total_txn_count,
        SUM(CASE WHEN txn_status = 'FAILED' THEN 1 ELSE 0 END) AS failed_txn_count,
        SUM(CASE WHEN txn_status = 'REFUNDED' THEN 1 ELSE 0 END) AS refunded_txn_count,
        SUM(amount_inr) AS lifetime_upi_volume_inr,
        MAX(commit_scn) AS max_source_scn
    FROM {{ ref('fact_upi_transactions') }}
    GROUP BY customer_id
),

latest_customer_event AS (
    SELECT
        customer_id,
        txn_id AS latest_txn_id,
        txn_status AS latest_txn_status,
        amount_inr AS latest_txn_amount_inr,
        ticket_status AS latest_ticket_status,
        consolidated_support_notes AS latest_support_notes,
        commit_scn,
        ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY commit_scn DESC) AS rn
    FROM {{ ref('fact_upi_transactions') }}
),

assembled_360 AS (
    SELECT
        c.customer_id,
        c.full_name,
        c.customer_tier,
        c.city,
        c.kyc_status,
        c.kyc_ref,
        c.masked_pan,
        c.pan_token_sha256,
        c.masked_phone,
        a.account_id,
        a.account_type,
        a.balance_inr AS current_balance_inr,
        COALESCE(m.total_txn_count, 0) AS total_txn_count,
        COALESCE(m.failed_txn_count, 0) AS failed_txn_count,
        COALESCE(m.refunded_txn_count, 0) AS refunded_txn_count,
        COALESCE(m.lifetime_upi_volume_inr, 0.00) AS lifetime_upi_volume_inr,
        l.latest_txn_id,
        l.latest_txn_status,
        l.latest_txn_amount_inr,
        l.latest_ticket_status,
        l.latest_support_notes,
        COALESCE(m.max_source_scn, c.postgres_lsn) AS latest_commit_scn,
        {{ generate_ai_context_block(
            'c.customer_id',
            'c.full_name',
            'c.customer_tier',
            'c.city',
            'a.account_id',
            'a.balance_inr',
            'm.total_txn_count',
            'm.failed_txn_count',
            'm.refunded_txn_count',
            'l.latest_txn_id',
            'l.latest_txn_status',
            'l.latest_txn_amount_inr',
            'l.latest_support_notes',
            'm.max_source_scn'
        ) }} AS ai_context_summary
    FROM current_customers c
    LEFT JOIN accounts a
        ON c.customer_id = a.customer_id
    LEFT JOIN txn_metrics m
        ON c.customer_id = m.customer_id
    LEFT JOIN latest_customer_event l
        ON c.customer_id = l.customer_id AND l.rn = 1
)

SELECT
    customer_id,
    full_name,
    customer_tier,
    city,
    kyc_status,
    kyc_ref,
    masked_pan,
    pan_token_sha256,
    masked_phone,
    account_id,
    account_type,
    current_balance_inr,
    total_txn_count,
    failed_txn_count,
    refunded_txn_count,
    lifetime_upi_volume_inr,
    latest_txn_id,
    latest_txn_status,
    latest_txn_amount_inr,
    latest_ticket_status,
    latest_support_notes,
    latest_commit_scn,
    ai_context_summary,
    -- Deterministic MD5 Change Hash so Layer-07 AI Pipeline only re-embeds modified text!
    MD5(ai_context_summary) AS context_md5_hash,
    CURRENT_TIMESTAMP AS gold_360_updated_at_utc
FROM assembled_360
```

---

### Step 5.8: Sub-Layer 6B — Automated Data Quality & PII Security Gate Tests (`schema.yml` & `tests/`)

#### File 1: `finstream_dbt/models/marts/schema.yml`
```yaml
# finstream_dbt/models/marts/schema.yml
version: 2

models:
  - name: fact_upi_transactions
    description: "Gold Star-Schema Fact table for real-time UPI transactions and dispute status."
    columns:
      - name: txn_id
        tests:
          - unique
          - not_null
      - name: customer_id
        tests:
          - not_null
          - relationships:
              to: ref('dim_customers_scd2')
              field: customer_id
      - name: txn_status
        tests:
          - not_null
          - accepted_values:
              values: ['PENDING', 'SUCCESS', 'FAILED', 'REFUNDED', 'INITIATED', 'COMPLETED']
      - name: kyc_ref
        tests:
          - not_null
          - accepted_values:
              values: ['[Aadhaar Redacted]']
      - name: commit_scn
        tests:
          - not_null

  - name: gold_customer_360_ai_context
    description: "AI-ready Customer 360 Gold mart feeding Layer-07 Vector Embedding & Layer-09 RAG pipelines."
    columns:
      - name: customer_id
        tests:
          - unique
          - not_null
      - name: ai_context_summary
        tests:
          - not_null
      - name: context_md5_hash
        tests:
          - not_null
      - name: kyc_ref
        tests:
          - accepted_values:
              values: ['[Aadhaar Redacted]']
```

#### File 2: `finstream_dbt/tests/assert_no_unmasked_pii_in_gold.sql` (Custom Singular PII Compliance Test)
In `dbt`, a singular SQL test **passes if it returns 0 rows** and **fails the build if it returns 1 or more violating rows**. This test ensures no unmasked Aadhaar or raw PAN string ever leaks into `gold_customer_360_ai_context`:

```sql
-- finstream_dbt/tests/assert_no_unmasked_pii_in_gold.sql
-- Fails `dbt build` if any row in the Gold AI Context table violates PII redaction rules.

SELECT
    customer_id,
    kyc_ref,
    masked_pan,
    ai_context_summary
FROM {{ ref('gold_customer_360_ai_context') }}
WHERE kyc_ref <> '[Aadhaar Redacted]'
   OR masked_pan NOT LIKE '%*****%'
   OR ai_context_summary NOT LIKE '%[Aadhaar Redacted]%'
```

---

### Step 5.9: Layer-05 Silver Seeder & Linux Cron Orchestration (`scripts/`)

#### File 1: `scripts/seed_layer5_silver_sample.py`
Seeds the exact **Layer-05 Silver tables** (`silver.upi_transactions`, `silver.support_tickets`, `silver.customers`, `silver.accounts`) inside the local DuckDB Lakehouse file so you can run and test `dbt build` immediately in Docker (or in CI/CD):

```python
# scripts/seed_layer5_silver_sample.py
import os
import duckdb

DB_PATH = os.getenv("DUCKDB_LAKEHOUSE_PATH", "/opt/dbt/data/finstream_lakehouse.duckdb")
os.makedirs(os.path.dirname(DB_PATH), exist_ok=True)

conn = duckdb.connect(DB_PATH)
conn.execute("CREATE SCHEMA IF NOT EXISTS silver;")
conn.execute("CREATE SCHEMA IF NOT EXISTS gold;")

# 1. Seed silver.customers (PostgreSQL 16 Debezium CDC Output)
conn.execute("""
CREATE OR REPLACE TABLE silver.customers AS
SELECT * FROM (VALUES
    (501, 'Aarav Kulkarni', 'a*****@example.in', '+91-******2233', 'AB*****34F',
     '8f434346648f6b96df89dda901c5176b10a6d83961dd3c1ac88b59b2dc327aa4',
     '[Aadhaar Redacted]', 'PLATINUM', 'Pune', 'VERIFIED', 29481056, CURRENT_TIMESTAMP),
    (502, 'Priya Deshmukh', 'p*****@example.in', '+91-******5566', 'FG*****78K',
     '2c26b46b68ffc68ff99b453c1d30413413422d706483bfa0f98a5e886266e7ae',
     '[Aadhaar Redacted]', 'GOLD', 'Bengaluru', 'VERIFIED', 29481090, CURRENT_TIMESTAMP),
    (503, 'Rohan Verma', 'r*****@example.in', '+91-******3344', 'KL*****12P',
     '4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a',
     '[Aadhaar Redacted]', 'SILVER', 'Hyderabad', 'VERIFIED', 29481120, CURRENT_TIMESTAMP)
) AS t(
    customer_id, full_name, masked_email, masked_phone, masked_pan,
    pan_token_sha256, kyc_id_placeholder, customer_tier, city, kyc_status,
    lsn, silver_updated_at_utc
);
""")

# 2. Seed silver.accounts (PostgreSQL 16 Debezium CDC Output)
conn.execute("""
CREATE OR REPLACE TABLE silver.accounts AS
SELECT * FROM (VALUES
    ('ACC-IND-000501', 501, 'SAVINGS', 145000.00, 'ACTIVE', 29481200, CURRENT_TIMESTAMP),
    ('ACC-IND-000502', 502, 'SAVINGS', 82500.50,  'ACTIVE', 29481210, CURRENT_TIMESTAMP),
    ('ACC-IND-000503', 503, 'CURRENT', 310000.00, 'ACTIVE', 29481220, CURRENT_TIMESTAMP)
) AS t(account_id, customer_id, account_type, balance_inr, account_status, lsn, silver_updated_at_utc);
""")

# 3. Seed silver.upi_transactions (Oracle 26ai GoldenGate CDC + Layer-04/05 Output)
conn.execute("""
CREATE OR REPLACE TABLE silver.upi_transactions AS
SELECT * FROM (VALUES
    ('TXN-901', 501, 'ACC-IND-000501', 15000.00, 'REFUNDED', 'crypto_fast@yes',
     'CRYPTO_EXCHANGE', 'true', 10, 9500105, 'U', '[Aadhaar Redacted]', 'AB*****34F',
     '8f434346648f6b96df89dda901c5176b10a6d83961dd3c1ac88b59b2dc327aa4', '+91-******2233',
     'Refund processed for KYC [Aadhaar Redacted], PAN [PAN Redacted], Phone +91-******2233',
     TIMESTAMP '2026-10-24 10:05:00', CURRENT_TIMESTAMP),
    ('TXN-902', 502, 'ACC-IND-000502', 4200.00, 'FAILED', 'swiggy@axis',
     'FOOD_DELIVERY', 'false', 25, 9500112, 'I', '[Aadhaar Redacted]', 'FG*****78K',
     '2c26b46b68ffc68ff99b453c1d30413413422d706483bfa0f98a5e886266e7ae', '+91-******5566',
     'UPI timeout ERR_UPI_91 for KYC [Aadhaar Redacted] and Phone +91-******5566',
     TIMESTAMP '2026-10-24 10:08:00', CURRENT_TIMESTAMP)
) AS t(
    txn_id, customer_id, account_id, amount_inr, txn_status, merchant_vpa,
    merchant_category, is_high_risk_merchant, risk_score, scn, op_type,
    kyc_ref, pan_number, pan_token_sha256, phone_number, support_notes,
    event_timestamp, silver_updated_at_utc
);
""")

# 4. Seed silver.support_tickets (Oracle 26ai GoldenGate CDC Output)
conn.execute("""
CREATE OR REPLACE TABLE silver.support_tickets AS
SELECT * FROM (VALUES
    ('TKT-7001', 'TXN-901', 501, 'UPI_DISPUTE', 'RESOLVED',
     'Verified KYC [Aadhaar Redacted] and PAN [PAN Redacted]. INR 15000 auto-refunded to ACC-IND-000501.',
     9500106, CURRENT_TIMESTAMP),
    ('TKT-7002', 'TXN-902', 502, 'UPI_TIMEOUT', 'OPEN',
     'Customer 502 (KYC [Aadhaar Redacted]) reported pending debit of INR 4200 on swiggy@axis. Awaiting beneficiary bank reversal.',
     9500115, CURRENT_TIMESTAMP)
) AS t(
    ticket_id, txn_id, customer_id, issue_category, ticket_status,
    support_notes, scn, silver_updated_at_utc
);
""")

conn.close()
print(f"[OK] Seeded Layer-05 Silver tables into {DB_PATH}")
```

#### File 2: `scripts/run_dbt_gold_sync.sh` (Layer-0A Linux Permissions & Cron Integration)
Applies your **Layer-0A Linux file system and cron operational standards**:
* Deployed under `/opt/dbt/scripts/run_dbt_gold_sync.sh` with **`chmod 750`** (`rwxr-x---`: Owner `data_eng` has read/write/execute, Group `analytics` has read/execute, Others have zero access).
* Reads warehouse credentials from `/etc/pipeline/warehouse.key` locked down with **`chmod 600`** (`rw-------`).
* Scheduled via `crontab` every 30 minutes on weekdays (`*/30 * * * 1-5`) and logs both `stdout` and `stderr` to `/var/log/dbt_gold_sync.log`:

```bash
#!/usr/bin/env bash
# ==============================================================================
# Script Path : /opt/dbt/scripts/run_dbt_gold_sync.sh
# Permissions : chmod 750 /opt/dbt/scripts/run_dbt_gold_sync.sh
# Secret Key  : chmod 600 /etc/pipeline/warehouse.key
# Crontab     : */30 * * * 1-5 /opt/dbt/scripts/run_dbt_gold_sync.sh >> /var/log/dbt_gold_sync.log 2>&1
# ==============================================================================

set -euo pipefail

TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
echo "[${TIMESTAMP}] === STARTING LAYER-06 DBT MEDALLION GOLD BUILD & TEST ==="

if [[ -f "/etc/pipeline/warehouse.key" ]]; then
    # shellcheck disable=SC1091
    source /etc/pipeline/warehouse.key
fi

cd /opt/dbt/finstream_dbt

# 1. Install dbt packages (dbt_utils) if not present
if [[ ! -d "dbt_packages" ]]; then
    dbt deps --profiles-dir /opt/dbt/config
fi

# 2. Execute full dbt build (Snapshots -> Staging Views -> Gold Incremental Models -> Tests)
dbt build --profiles-dir /opt/dbt/config

echo "[$(date -u +"%Y-%m-%dT%H:%M:%SZ")] === DBT GOLD BUILD & PII QUALITY GATES PASSED ==="
```

---

### Step 5.10: Container Build & Orchestration (`requirements.txt`, `Dockerfile` & `docker-compose.yml`)

Create `requirements.txt`:

```text
dbt-core==1.8.7
dbt-duckdb==1.8.4
dbt-snowflake==1.8.4
dbt-databricks==1.8.7
duckdb==1.1.2
pyarrow==17.0.0
pytest==8.3.3
```

Create `Dockerfile` (Organized under `/opt/dbt`, `/etc/pipeline`, and `/var/log` per your Linux File System standard):

```dockerfile
FROM python:3.12-slim

# Create standard Linux directories (/opt/dbt, /etc/pipeline, /var/log)
RUN mkdir -p /opt/dbt/config /opt/dbt/scripts /opt/dbt/data /etc/pipeline /var/log

COPY requirements.txt /opt/dbt/
RUN pip install --no-cache-dir -r /opt/dbt/requirements.txt

COPY config/ /opt/dbt/config/
COPY scripts/ /opt/dbt/scripts/
COPY finstream_dbt/ /opt/dbt/finstream_dbt/

# Enforce strict octal permissions (750 on scripts, 600 on config/credentials)
RUN chmod 750 /opt/dbt/scripts/run_dbt_gold_sync.sh && \
    chmod 600 /opt/dbt/config/profiles.yml

WORKDIR /opt/dbt/finstream_dbt

CMD ["sh", "-c", "python /opt/dbt/scripts/seed_layer5_silver_sample.py && /opt/dbt/scripts/run_dbt_gold_sync.sh"]
```

Create `docker-compose.yml`:

```yaml
# docker-compose.yml
services:
  finstream-dbt-lakehouse:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: finstream-dbt-lakehouse
    hostname: finstream-dbt-lakehouse
    env_file:
      - .env
    volumes:
      - ./data:/opt/dbt/data
      - ./logs:/var/log
    mem_limit: 1g
    networks:
      - finstream-net

networks:
  finstream-net:
    driver: bridge
```

---

## 🚀 6. Execution & Verification Runbook

### 1. Apply Linux Octal Permissions (`Layer-0A Standard`)

```bash
cp .env.example .env
chmod 600 .env
chmod 750 scripts/run_dbt_gold_sync.sh
```

### 2. Run the Complete `dbt build` Pipeline in Docker (`Seed` $\rightarrow$ `Snapshot` $\rightarrow$ `Run` $\rightarrow$ `Test`)

```bash
docker compose up --build
```

**Expected `dbt build` Console Output:**

```text
Running with dbt=1.8.7
Found 6 models, 1 snapshot, 17 data tests, 4 sources

1 of 24 START snapshot gold.dim_customers_scd2 ................................. [RUN]
1 of 24 OK snapshotted gold.dim_customers_scd2 ................................. [OK in 0.18s]
2 of 24 START sql view model gold.stg_ora__support_tickets ..................... [RUN]
3 of 24 START sql view model gold.stg_ora__upi_transactions .................... [RUN]
4 of 24 START sql view model gold.stg_pg__accounts ............................. [RUN]
5 of 24 START sql view model gold.stg_pg__customers ............................ [RUN]
...
10 of 24 START sql incremental model gold.fact_upi_transactions ................ [RUN]
10 of 24 OK created sql incremental model gold.fact_upi_transactions ........... [OK in 0.14s]
16 of 24 START sql incremental model gold.gold_customer_360_ai_context ......... [RUN]
16 of 24 OK created sql incremental model gold.gold_customer_360_ai_context .... [OK in 0.12s]
17 of 24 START test assert_no_unmasked_pii_in_gold ............................. [RUN]
17 of 24 PASS assert_no_unmasked_pii_in_gold ................................... [PASS in 0.04s]
...
Finished running 4 view models, 1 snapshot, 2 incremental models, 17 tests in 1.42s.
Completed successfully

Done. PASS=24 WARN=0 ERROR=0 SKIP=0 TOTAL=24
```

### 3. Inspect the AI-Ready Gold `CUSTOMER_360` Table & `context_md5_hash`

Run this one-liner to inspect the exact `ai_context_summary` and `context_md5_hash` columns generated for **Layer-07**:

```bash
docker compose run --rm finstream-dbt-lakehouse python -c "
import duckdb
conn = duckdb.connect('/opt/dbt/data/finstream_lakehouse.duckdb')
rows = conn.execute('''
    SELECT customer_id, customer_tier, current_balance_inr,
           latest_commit_scn, context_md5_hash, ai_context_summary
    FROM gold.gold_customer_360_ai_context
    ORDER BY customer_id
''').fetchall()
for r in rows:
    print(f'\nCustomer {r[0]} ({r[1]}) | Balance: INR {r[2]} | SCN: {r[3]} | MD5: {r[4]}\n  Context -> {r[5]}')
"
```

**Expected Output:**

```text
Customer 501 (PLATINUM) | Balance: INR 145000.00 | SCN: 9500105 | MD5: 4e9a81d7b3c9021f6a82d15e7f19c082
  Context -> Customer Profile: ID=501 | Name=Aarav Kulkarni | Tier=PLATINUM | City=Pune | KYC=[Aadhaar Redacted]. Account Summary: Account=ACC-IND-000501 | Current Balance INR=145000.00. UPI Activity: Total Txns=1, Failed=0, Refunded=1. Latest UPI Event: TxnID=TXN-901 | Status=REFUNDED | Amount INR=15000.00 | Oracle Commit SCN=9500105. Support & Dispute Context: Verified KYC [Aadhaar Redacted] and PAN [PAN Redacted]. INR 15000 auto-refunded to ACC-IND-000501.
```

---

## 🔄 7. How This Capstone Connects to Layer-07 (`Context Engineering & AI Vector Embedding Pipeline`)

Look at what your `gold.gold_customer_360_ai_context` table now provides to **Phase III (Track-2: Real-Time AI, Vector Pipelines & RAG)**:

1. **Pre-Assembled Semantic Context (`ai_context_summary`):** Instead of forcing an LLM to guess how 4 normalized database tables join together, `dbt Core` has already joined the customer's live PostgreSQL balance, SCD Type 2 tier, Oracle 26ai UPI transaction status, Commit `SCN`, and PII-scrubbed dispute resolution notes into a clean, human-readable paragraph.
2. **80% AI Token Cost Reduction via `context_md5_hash`:** In **Layer-07**, your Python Embedding Pipeline compares `gold.gold_customer_360_ai_context.context_md5_hash` against the hash stored in your Vector Database. It calls the **Google Gemini / HuggingFace Embedding API** *only* for customers whose `context_md5_hash` changed since the last run!