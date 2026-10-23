# 🏆 Layer-0 Master Capstone Project: `FinStream-AI Foundation`

### **Containerized Banking Workload Simulator, Analytical SQL Engine & AWS S3 Cloud Lake Ingestor**

![Layer-0 Status](https://img.shields.io/badge/Layer--0-Master_Capstone-success?style=for-the-badge)
![Tech Stack](https://img.shields.io/badge/Stack-Linux_%7C_SQL_%7C_Python_%7C_AWS_S3_%7C_Docker-blue?style=for-the-badge)
![Next Stage](https://img.shields.io/badge/Handoff_Ready-Layer--1_Oracle_26ai_%26_GoldenGate_CDC-orange?style=for-the-badge)

---

## 📌 1. Executive Summary & Architectural Goal

Welcome to the **Layer-0 Master Integration Capstone Project** of the **FinStream-AI** platform. 

Instead of treating the 10 steps of Layer-0 as isolated tutorials, this project connects **Git, Linux/Bash, OS Internals, RDBMS/Data Modeling, Advanced Analytical SQL, Python for Data Engineering, Networking, AWS Cloud (S3 + IAM), and Docker Containers** into a single production-grade repository.

More importantly, **nothing built here is throwaway code**: the containerized Python banking simulator and PostgreSQL OLTP database you build in this capstone serve as the exact live transaction source for **Layer-1 (Oracle 26ai & PostgreSQL 16)** and **Layer-2 (Oracle GoldenGate 26ai Microservices & Debezium CDC)**.

---

## 🗺️ 2. End-to-End Layer-0 Capstone Architecture Diagram

```text
+---------------------------------------------------------------------------------------------------+
| HOST MACHINE: Ubuntu Linux (WSL2) + Cron Daemon + Git Version Control (Steps 01, 02, 03)          |
|   └── Cron Job (*/15 * * * *): /opt/finstream/scripts/ogg_system_watchdog.sh                      |
|       (Monitors OS RAM/CPU threads, checks TCP ports via nc, parses logs via grep/awk)            |
|                                                                                                   |
|   +-------------------------------------------------------------------------------------------+   |
|   | DOCKER BRIDGE NETWORK: finstream_net (Subnet: 172.28.0.0/16) (Steps 07 & 10)              |   |
|   |                                                                                           |   |
|   |  +-----------------------------------------+     +-------------------------------------+  |   |
|   |  | CONTAINER 1: finstream-app (Python 3.12)|     | CONTAINER 2: finstream-postgres     |  |   |
|   |  | (Step 06: Python Data Engineering)      |     | (Steps 04 & 05: DBMS & Adv SQL)     |  |   |
|   |  |                                         |     |                                     |  |   |
|   |  | 1. Generates live UPI/Banking CRUD txns |     | 1. 3NF OLTP Tables (ACID + B-Tree): |  |   |
|   |  |    with simulated Commit SCNs & PII     |     |    - oltp.customers                 |  |   |
|   |  | 2. Validates schemas via Pydantic       | ===>|    - oltp.accounts                  |  |   |
|   |  | 3. Queries Analytical Views via Pandas  | TCP |    - oltp.upi_transactions          |  |   |
|   |  | 4. Converts micro-batches to Columnar   | 5432|    - oltp.support_tickets           |  |   |
|   |  |    Parquet files via PyArrow            |     | 2. OLAP Star Schema & Window Views: |  |   |
|   |  +--------------------+--------------------+     |    - analytics.vw_dedup_cdc_txns    |  |   |
|   |                       |                          |    - analytics.vw_fraud_velocity    |  |   |
|   |                       | (HTTPS / TLS 443)        |    - analytics.dim_customers_scd2   |  |   |
|   +-----------------------|--------------------------+-------------------------------------+  |   |
+---------------------------|-----------------------------------------------------------------------+
                            ▼
+---------------------------------------------------------------------------------------------------+
| AWS CLOUD (Steps 08 & 09: AWS IAM Least-Privilege Role + Amazon S3 Object Storage)                |
|   └── s3://finstream-raw-landing-zone/transactions/year=2026/month=10/day=24/batch_*.parquet      |
+---------------------------------------------------------------------------------------------------+
```

---

## 🔗 3. How All 10 Steps of Layer-0 Connect in This Project

| Layer-0 Step | Technology / Concept | Exact Implementation in This Capstone |
| :--- | :--- | :--- |
| **Step 01** | **Git & GitHub Tool** | Full repository scaffolding, `.gitignore` protecting `.env` credentials, feature branching, and documentation. |
| **Step 02** | **Linux & Bash Scripting** | Automated watchdog script (`scripts/ogg_system_watchdog.sh`) enforcing octal permissions (`750`/`600`), parsing logs with `grep`/`awk`, and scheduled via `cron` (`*/15 * * * *`). |
| **Step 03** | **OS Fundamentals** | Live inspection of Linux process threads, virtual memory paging (`vmstat`/`free`), disk I/O, and container OOM protection limits (`mem_limit: 512m`). |
| **Step 04** | **DBMS, RDBMS & Data Modeling** | Implements both a normalized **3NF OLTP Schema** (with B-Tree indexes offering $O(\log N)$ lookups) and an **OLAP Star Schema** with **SCD Type 2** history tracking. |
| **Step 05** | **Advanced Analytical SQL** | Uses CTEs, `ROW_NUMBER() OVER (PARTITION BY txn_id ORDER BY commit_scn DESC)` for CDC retry deduplication, and `LAG()` window functions to catch rapid-fire UPI fraud. |
| **Step 06** | **Python for Data Engineers** | Uses `Pydantic` for schema validation, `psycopg2` for database CRUD/OLAP queries, `Pandas` for dataframe transformations, and `PyArrow` to write snappy-compressed `.parquet` files. |
| **Step 07** | **Networking Fundamentals** | Configures a custom Docker bridge subnet (`172.28.0.0/16`), internal DNS hostname resolution (`finstream-postgres:5432`), and TCP socket readiness checks (`nc -zv`). |
| **Step 08** | **Cloud Computing Core** | Separates stateful Block Storage (Docker Volume for Postgres WAL/Heap files) from scalable Cloud Object Storage (Amazon S3 for analytical Parquet files). |
| **Step 09** | **AWS Cloud — Complete** | Implements an AWS IAM least-privilege JSON policy and a Python `boto3` uploader writing Hive-partitioned Parquet files (`year=YYYY/month=MM/day=DD/`) to S3. |
| **Step 10** | **Docker & Containers** | Packages the entire environment using a multi-stage-ready `Dockerfile`, persistent volumes, healthchecks, and a single `docker-compose.yml` orchestration file. |

---

## 📂 4. Repository Folder Structure

Create this exact folder structure in your Ubuntu WSL2 terminal:

```text
finstream-layer0-foundation/
├── .env.example                  # Template for environment variables (Safe to commit)
├── .gitignore                    # Blocks .env, .pem, __pycache__, and local data/ logs/
├── README.md                     # This project documentation
├── docker-compose.yml            # Multi-container orchestration (Step 10)
├── Dockerfile                    # Custom Python 3.12 Data Engineering image (Step 10)
├── requirements.txt              # Python dependencies (Step 06)
├── aws/
│   └── iam_s3_least_privilege.json # AWS IAM Security Policy for S3 Lakehouse (Step 09)
├── scripts/
│   └── ogg_system_watchdog.sh    # Linux + OS + Network health cron script (Steps 02, 03, 07)
├── sql/
│   ├── 01_init_3nf_oltp_schema.sql      # 3NF OLTP tables + B-Tree Indexes (Step 04A)
│   └── 02_init_olap_star_and_views.sql  # SCD Type 2 + Window Function Views (Steps 04B & 05)
└── src/
    ├── config.py                 # Environment configuration loader
    ├── models.py                 # Pydantic data validation models (Step 06)
    ├── s3_uploader.py            # Boto3 Hive-partitioned S3 uploader (Step 09)
    └── main_pipeline.py          # Transaction simulator + Parquet exporter (Step 06)
```

---

## 🛠️ 5. Step-by-Step Implementation Code

### Step 5.1: Git Setup & `.gitignore` (`Step 01`)

Run the following in your Ubuntu WSL2 terminal to initialize your project:

```bash
mkdir -p ~/finstream-layer0-foundation/{aws,scripts,sql,src,logs,data}
cd ~/finstream-layer0-foundation
git init
git branch -M main
```

Create `.gitignore` so secrets and heavy data files never leak to GitHub:

```gitignore
# Environment & Cloud Secrets (CRITICAL)
.env
*.pem
*.key
aws_credentials

# Local Data & Runtime Logs
data/
logs/
*.parquet
*.log

# Python Cache & Virtual Environments
__pycache__/
venv/
.venv/
.pytest_cache/
```

Create `.env.example` (and copy it to `.env` via `cp .env.example .env`):

```ini
# PostgreSQL 16 OLTP Configuration
POSTGRES_HOST=finstream-postgres
POSTGRES_PORT=5432
POSTGRES_DB=finstream_oltp
POSTGRES_USER=de_admin
POSTGRES_PASSWORD=StrongPassword123!

# AWS S3 Data Lake Configuration
AWS_REGION=ap-south-1
AWS_ACCESS_KEY_ID=your_aws_access_key_here
AWS_SECRET_ACCESS_KEY=your_aws_secret_key_here
S3_BUCKET_NAME=finstream-raw-landing-zone-2026
ENABLE_S3_UPLOAD=false
```

---

### Step 5.2: Linux, OS & Networking Watchdog Script (`Steps 02, 03 & 07`)

Create `scripts/ogg_system_watchdog.sh`. This script mimics a production GoldenGate / Streaming Platform reliability script by checking OS memory paging, disk space, TCP port connectivity, and log errors:

```bash
#!/usr/bin/env bash
# ==============================================================================
# Script Name : ogg_system_watchdog.sh
# Purpose     : Monitors OS RAM/Disk (Step 03), TCP Ports (Step 07), and Logs (Step 02)
# Schedule    : */15 * * * * /home/$USER/finstream-layer0-foundation/scripts/ogg_system_watchdog.sh
# ==============================================================================

set -euo pipefail

PROJECT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
LOG_DIR="${PROJECT_DIR}/logs"
REPORT_FILE="${LOG_DIR}/watchdog_health_report.json"
APP_LOG="${LOG_DIR}/pipeline.log"
DB_HOST="localhost"
DB_PORT=5432

mkdir -p "${LOG_DIR}"

# 1. OS Fundamentals Check (Step 03): Available RAM in MB & Root Disk Usage %
FREE_RAM_MB=$(free -m | awk '/^Mem:/ {print $7}')
DISK_USAGE_PCT=$(df -h / | awk 'NR==2 {gsub("%","",$5); print $5}')
ACTIVE_THREADS=$(ps -eo nlwp | tail -n +2 | awk '{num_threads += $1} END {print num_threads}')

# 2. Networking Check (Step 07): Verify TCP Socket on Port 5432
if nc -zv -w 3 "${DB_HOST}" "${DB_PORT}" >/dev/null 2>&1; then
    PORT_STATUS="OPEN"
else
    PORT_STATUS="UNREACHABLE"
fi

# 3. Log Parsing Check (Step 02): Count ERROR or ABEND entries in application log
if [[ -f "${APP_LOG}" ]]; then
    ERROR_COUNT=$(grep -E -c "ERROR|ABEND|CRITICAL" "${APP_LOG}" || true)
else
    ERROR_COUNT=0
fi

# 4. Archive logs older than 7 days
find "${LOG_DIR}" -name "*.log" -type f -mtime +7 -exec gzip -f {} \;

# 5. Output Structured JSON Health Summary
cat <<EOF > "${REPORT_FILE}"
{
  "timestamp": "$(date -u +"%Y-%m-%dT%H:%M:%SZ")",
  "os_metrics": {
    "available_ram_mb": ${FREE_RAM_MB},
    "root_disk_usage_pct": ${DISK_USAGE_PCT},
    "total_os_threads": ${ACTIVE_THREADS}
  },
  "network_check": {
    "postgres_host": "${DB_HOST}",
    "postgres_port": ${DB_PORT},
    "tcp_status": "${PORT_STATUS}"
  },
  "log_audit": {
    "critical_error_count": ${ERROR_COUNT}
  }
}
EOF

echo "[$(date)] Watchdog check completed. TCP=${PORT_STATUS}, FreeRAM=${FREE_RAM_MB}MB, Errors=${ERROR_COUNT}"
```

Lock down the script permissions using Linux octal permissions (`Step 02`):

```bash
# Owner: read/write/execute (7), Group: read/execute (5), Others: no access (0)
chmod 750 scripts/ogg_system_watchdog.sh

# Protect your .env credential file so ONLY owner can read/write (600)
chmod 600 .env
```

---

### Step 5.3: 3NF OLTP Database Schema & B-Tree Indexing (`Step 04A`)

Create `sql/01_init_3nf_oltp_schema.sql`. Notice how we include `commit_scn` (System Change Number) and `op_type` (`I`, `U`, `D`) so this schema directly mirrors Oracle GoldenGate & PostgreSQL WAL CDC structures:

```sql
-- =============================================================================
-- STEP 04A: 3NF OLTP TRANSACTIONAL SCHEMA (ACID + B-TREE INDEXES)
-- =============================================================================

CREATE SCHEMA IF NOT EXISTS oltp;
CREATE SCHEMA IF NOT EXISTS analytics;

-- 1. Customers Table (3NF Normalized Entity)
CREATE TABLE IF NOT EXISTS oltp.customers (
    customer_id      VARCHAR(20) PRIMARY KEY,
    full_name        VARCHAR(100) NOT NULL,
    email            VARCHAR(120) UNIQUE NOT NULL,
    phone_number     VARCHAR(15) NOT NULL,         -- PII (To be masked in Layer 4)
    pan_number       CHAR(10) NOT NULL,            -- PII (To be masked in Layer 4)
    aadhaar_last4    CHAR(4) NOT NULL,
    city             VARCHAR(50) NOT NULL,
    kyc_tier         VARCHAR(20) DEFAULT 'SILVER' CHECK (kyc_tier IN ('SILVER', 'GOLD', 'PLATINUM')),
    created_at       TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at       TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 2. Accounts Table (1:N Relationship with Customers)
CREATE TABLE IF NOT EXISTS oltp.accounts (
    account_id       VARCHAR(25) PRIMARY KEY,
    customer_id      VARCHAR(20) NOT NULL REFERENCES oltp.customers(customer_id),
    account_type     VARCHAR(20) NOT NULL CHECK (account_type IN ('SAVINGS', 'CURRENT')),
    balance_inr      NUMERIC(15, 2) NOT NULL CHECK (balance_inr >= 0),
    account_status   VARCHAR(20) DEFAULT 'ACTIVE' CHECK (account_status IN ('ACTIVE', 'FROZEN', 'CLOSED')),
    updated_at       TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 3. UPI Transactions CDC Event Log Table (Simulates Redo/Trail Records with Retries)
CREATE TABLE IF NOT EXISTS oltp.upi_transactions_cdc_log (
    event_id         BIGSERIAL PRIMARY KEY,
    txn_id           VARCHAR(36) NOT NULL,
    account_id       VARCHAR(25) NOT NULL REFERENCES oltp.accounts(account_id),
    customer_id      VARCHAR(20) NOT NULL REFERENCES oltp.customers(customer_id),
    amount_inr       NUMERIC(12, 2) NOT NULL,
    merchant_category VARCHAR(50) NOT NULL,
    txn_status       VARCHAR(20) NOT NULL CHECK (txn_status IN ('INITIATED', 'COMPLETED', 'FAILED', 'REFUNDED')),
    op_type          CHAR(1) NOT NULL CHECK (op_type IN ('I', 'U', 'D')), -- GoldenGate CDC Flag
    commit_scn       BIGINT NOT NULL,                                     -- Oracle/DB Commit SCN
    support_note     TEXT,                                                -- Unstructured Context for Layer 7 AI
    txn_timestamp    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- B-Tree Indexes for O(log N) Lookup & Window Partitioning Performance
CREATE INDEX IF NOT EXISTS idx_upi_txn_id_scn ON oltp.upi_transactions_cdc_log (txn_id, commit_scn DESC);
CREATE INDEX IF NOT EXISTS idx_upi_cust_ts ON oltp.upi_transactions_cdc_log (customer_id, txn_timestamp);
```

---

### Step 5.4: Dimensional Modeling (SCD Type 2) & Advanced Analytical SQL (`Steps 04B & 05`)

Create `sql/02_init_olap_star_and_views.sql`. This script implements the exact SQL patterns tested in ₹25–45 LPA Data Engineering interviews:

```sql
-- =============================================================================
-- STEP 04B & 05: OLAP STAR SCHEMA (SCD TYPE 2) & ADVANCED ANALYTICAL SQL VIEWS
-- =============================================================================

-- 1. Slowly Changing Dimension Type 2 (SCD2) Table for Customer History
CREATE TABLE IF NOT EXISTS analytics.dim_customers_scd2 (
    surrogate_key        BIGSERIAL PRIMARY KEY,
    customer_id          VARCHAR(20) NOT NULL,
    full_name            VARCHAR(100) NOT NULL,
    city                 VARCHAR(50) NOT NULL,
    kyc_tier             VARCHAR(20) NOT NULL,
    effective_start_date TIMESTAMP NOT NULL,
    effective_end_date   TIMESTAMP DEFAULT '9999-12-31 23:59:59',
    is_current           BOOLEAN DEFAULT TRUE
);

-- 2. Analytical View 1: CDC Deduplication Using ROW_NUMBER() & Commit SCN
--    (Picks only the latest state of every transaction and removes deleted rows)
CREATE OR REPLACE VIEW analytics.vw_deduplicated_current_transactions AS
WITH ranked_cdc_events AS (
    SELECT
        txn_id,
        account_id,
        customer_id,
        amount_inr,
        merchant_category,
        txn_status,
        op_type,
        commit_scn,
        support_note,
        txn_timestamp,
        ROW_NUMBER() OVER (
            PARTITION BY txn_id
            ORDER BY commit_scn DESC, event_id DESC
        ) AS rn
    FROM oltp.upi_transactions_cdc_log
)
SELECT
    txn_id,
    account_id,
    customer_id,
    amount_inr,
    merchant_category,
    txn_status,
    op_type,
    commit_scn,
    support_note,
    txn_timestamp
FROM ranked_cdc_events
WHERE rn = 1
  AND op_type <> 'D';

-- 3. Analytical View 2: Real-Time Fraud Velocity Detection Using LAG() & Rolling Windows
--    (Flags transactions where a customer transacts again within 120 seconds)
CREATE OR REPLACE VIEW analytics.vw_fraud_velocity_alerts AS
WITH customer_txn_sequence AS (
    SELECT
        t.txn_id,
        t.customer_id,
        c.full_name,
        c.kyc_tier,
        t.amount_inr,
        t.merchant_category,
        t.txn_status,
        t.commit_scn,
        t.txn_timestamp,
        LAG(t.txn_timestamp, 1) OVER (
            PARTITION BY t.customer_id
            ORDER BY t.txn_timestamp ASC
        ) AS prev_txn_timestamp,
        LAG(t.amount_inr, 1) OVER (
            PARTITION BY t.customer_id
            ORDER BY t.txn_timestamp ASC
        ) AS prev_txn_amount,
        SUM(t.amount_inr) OVER (
            PARTITION BY t.customer_id
            ORDER BY t.txn_timestamp
            ROWS BETWEEN 4 PRECEDING AND CURRENT ROW
        ) AS rolling_5_txn_spend_inr
    FROM analytics.vw_deduplicated_current_transactions t
    INNER JOIN oltp.customers c
        ON t.customer_id = c.customer_id
)
SELECT
    txn_id,
    customer_id,
    full_name,
    kyc_tier,
    amount_inr,
    prev_txn_amount,
    rolling_5_txn_spend_inr,
    txn_timestamp,
    prev_txn_timestamp,
    EXTRACT(EPOCH FROM (txn_timestamp - prev_txn_timestamp))::INT AS seconds_since_last_txn,
    CASE
        WHEN EXTRACT(EPOCH FROM (txn_timestamp - prev_txn_timestamp)) <= 120
             AND amount_inr >= 10000 THEN 'HIGH_RISK_VELOCITY_FRAUD'
        WHEN amount_inr >= 40000 THEN 'HIGH_VALUE_ALERT'
        ELSE 'NORMAL'
    END AS risk_flag
FROM customer_txn_sequence;
```

---

### Step 5.5: Python Data Engineering & AWS S3 Pipeline (`Steps 06 & 09`)

Create `requirements.txt`:

```text
psycopg2-binary==2.9.9
pydantic==2.9.2
pandas==2.2.3
pyarrow==17.0.0
boto3==1.35.36
python-dotenv==1.0.1
```

Create `src/models.py` to enforce strict schema validation using `Pydantic`:

```python
from datetime import datetime
from typing import Literal, Optional
from pydantic import BaseModel, Field


class UPITransactionCDCEvent(BaseModel):
    txn_id: str
    account_id: str
    customer_id: str
    amount_inr: float = Field(gt=0, description="Transaction amount in INR must be positive")
    merchant_category: str
    txn_status: Literal["INITIATED", "COMPLETED", "FAILED", "REFUNDED"]
    op_type: Literal["I", "U", "D"]
    commit_scn: int = Field(gt=100000)
    support_note: Optional[str] = None
    txn_timestamp: datetime
```

Create `src/s3_uploader.py` (`Step 09: AWS Boto3 S3 Lakehouse Uploader`):

```python
import os
import logging
from datetime import datetime
import boto3
from botocore.exceptions import BotoCoreError, ClientError

logger = logging.getLogger("FinStreamS3Uploader")


def upload_parquet_to_s3(local_file_path: str, bucket_name: str, region: str) -> str:
    """
    Uploads a local Parquet file into AWS S3 using Hive-style date partitioning:
    s3://<bucket>/transactions/year=YYYY/month=MM/day=DD/<filename>.parquet
    """
    now = datetime.utcnow()
    file_name = os.path.basename(local_file_path)
    s3_key = (
        f"transactions/year={now.strftime('%Y')}/"
        f"month={now.strftime('%m')}/"
        f"day={now.strftime('%d')}/{file_name}"
    )

    try:
        s3_client = boto3.client("s3", region_name=region)
        s3_client.upload_file(local_file_path, bucket_name, s3_key)
        s3_uri = f"s3://{bucket_name}/{s3_key}"
        logger.info("Successfully uploaded Parquet micro-batch to %s", s3_uri)
        return s3_uri
    except (BotoCoreError, ClientError) as exc:
        logger.error("AWS S3 upload failed for %s: %s", local_file_path, exc)
        raise
```

Create `src/main_pipeline.py` (Simulates live banking transactions + CDC updates + exports analytical Parquet batches):

```python
import os
import time
import random
import logging
from datetime import datetime, timedelta
import psycopg2
import pandas as pd
from dotenv import load_dotenv
from models import UPITransactionCDCEvent
from s3_uploader import upload_parquet_to_s3

load_dotenv()

os.makedirs("logs", exist_ok=True)
os.makedirs("data", exist_ok=True)

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s",
    handlers=[
        logging.FileHandler("logs/pipeline.log"),
        logging.StreamHandler()
    ]
)
logger = logging.getLogger("FinStreamPipeline")


def get_db_connection():
    return psycopg2.connect(
        host=os.getenv("POSTGRES_HOST", "localhost"),
        port=int(os.getenv("POSTGRES_PORT", "5432")),
        dbname=os.getenv("POSTGRES_DB", "finstream_oltp"),
        user=os.getenv("POSTGRES_USER", "de_admin"),
        password=os.getenv("POSTGRES_PASSWORD", "StrongPassword123!")
    )


def seed_reference_customers_and_accounts(conn):
    customers = [
        ("CUST_101", "Aarav Deshmukh", "aarav.d@example.com", "9876543210", "ABCDE1234F", "4412", "Pune", "PLATINUM"),
        ("CUST_102", "Priya Kulkarni", "priya.k@example.com", "9823011223", "PQRSX5678L", "8891", "Bengaluru", "GOLD"),
        ("CUST_103", "Rohan Verma", "rohan.v@example.com", "9765432109", "LMNOP9012K", "3309", "Hyderabad", "SILVER"),
    ]
    accounts = [
        ("ACC_5001", "CUST_101", "SAVINGS", 250000.00),
        ("ACC_5002", "CUST_102", "SAVINGS", 120000.00),
        ("ACC_5003", "CUST_103", "CURRENT", 85000.00),
    ]
    with conn.cursor() as cur:
        for c in customers:
            cur.execute(
                """
                INSERT INTO oltp.customers (customer_id, full_name, email, phone_number, pan_number, aadhaar_last4, city, kyc_tier)
                VALUES (%s, %s, %s, %s, %s, %s, %s, %s)
                ON CONFLICT (customer_id) DO NOTHING;
                """,
                c
            )
            # Populate SCD Type 2 Dimension Table
            cur.execute(
                """
                INSERT INTO analytics.dim_customers_scd2 (customer_id, full_name, city, kyc_tier, effective_start_date)
                SELECT %s, %s, %s, %s, CURRENT_TIMESTAMP
                WHERE NOT EXISTS (
                    SELECT 1 FROM analytics.dim_customers_scd2 WHERE customer_id = %s AND is_current = TRUE
                );
                """,
                (c[0], c[1], c[6], c[7], c[0])
            )
        for a in accounts:
            cur.execute(
                """
                INSERT INTO oltp.accounts (account_id, customer_id, account_type, balance_inr)
                VALUES (%s, %s, %s, %s)
                ON CONFLICT (account_id) DO NOTHING;
                """,
                a
            )
    conn.commit()
    logger.info("Seeded base 3NF OLTP Customers, Accounts, and SCD Type 2 Dimension records.")


def simulate_cdc_workload_batch(conn, base_scn: int) -> int:
    """
    Generates realistic INSERT ('I') and UPDATE ('U') CDC events, including
    duplicate SCN retry simulations and rapid-fire fraud velocity patterns.
    """
    sample_merchants = ["UPI_P2M_ELECTRONICS", "UPI_JEWELRY", "UPI_GROCERY", "UPI_TRAVEL"]
    account_map = [
        ("ACC_5001", "CUST_101", "9876543210", "ABCDE1234F"),
        ("ACC_5002", "CUST_102", "9823011223", "PQRSX5678L"),
        ("ACC_5003", "CUST_103", "9765432109", "LMNOP9012K"),
    ]

    events_to_insert = []
    now = datetime.utcnow()

    for i in range(6):
        acc_id, cust_id, phone, pan = random.choice(account_map)
        txn_id = f"TXN_{now.strftime('%Y%m%d%H%M')}_{i + 1}"
        amount = round(random.uniform(1500.0, 48000.0), 2)
        merchant = random.choice(sample_merchants)
        base_scn += random.randint(5, 25)

        # 1. Initial INSERT ('I') event
        init_event = UPITransactionCDCEvent(
            txn_id=txn_id,
            account_id=acc_id,
            customer_id=cust_id,
            amount_inr=amount,
            merchant_category=merchant,
            txn_status="INITIATED",
            op_type="I",
            commit_scn=base_scn,
            support_note=f"Customer {cust_id} (Phone: {phone}, PAN: {pan}) initiated UPI transfer of INR {amount}.",
            txn_timestamp=now + timedelta(seconds=i * 20)
        )
        events_to_insert.append(init_event)

        # 2. Simulate an UPDATE ('U') with a higher Commit SCN on the same txn_id
        base_scn += random.randint(2, 10)
        final_status = random.choice(["COMPLETED", "COMPLETED", "FAILED", "REFUNDED"])
        upd_event = UPITransactionCDCEvent(
            txn_id=txn_id,
            account_id=acc_id,
            customer_id=cust_id,
            amount_inr=amount,
            merchant_category=merchant,
            txn_status=final_status,
            op_type="U",
            commit_scn=base_scn,
            support_note=f"Status updated to {final_status} at SCN {base_scn} for Phone {phone}.",
            txn_timestamp=now + timedelta(seconds=(i * 20) + 5)
        )
        events_to_insert.append(upd_event)

    with conn.cursor() as cur:
        for ev in events_to_insert:
            cur.execute(
                """
                INSERT INTO oltp.upi_transactions_cdc_log
                (txn_id, account_id, customer_id, amount_inr, merchant_category, txn_status, op_type, commit_scn, support_note, txn_timestamp)
                VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s);
                """,
                (
                    ev.txn_id, ev.account_id, ev.customer_id, ev.amount_inr,
                    ev.merchant_category, ev.txn_status, ev.op_type, ev.commit_scn,
                    ev.support_note, ev.txn_timestamp
                )
            )
    conn.commit()
    logger.info("Committed %d CDC events (INSERT + UPDATE lifecycle). Latest SCN: %d", len(events_to_insert), base_scn)
    return base_scn


def export_analytical_parquet_and_sync_s3(conn, batch_num: int):
    """
    Queries the deduplicated + velocity-enriched analytical SQL views via Pandas,
    writes a compressed Parquet file, and optionally uploads to AWS S3.
    """
    query = """
        SELECT
            d.txn_id,
            d.account_id,
            d.customer_id,
            d.amount_inr,
            d.merchant_category,
            d.txn_status,
            d.commit_scn,
            d.support_note,
            v.rolling_5_txn_spend_inr,
            v.seconds_since_last_txn,
            v.risk_flag,
            d.txn_timestamp
        FROM analytics.vw_deduplicated_current_transactions d
        LEFT JOIN analytics.vw_fraud_velocity_alerts v
            ON d.txn_id = v.txn_id
        ORDER BY d.commit_scn DESC;
    """
    df = pd.read_sql_query(query, conn)
    timestamp_str = datetime.utcnow().strftime("%Y%m%d_%H%M%S")
    parquet_path = f"data/finstream_cdc_batch_{batch_num}_{timestamp_str}.parquet"

    df.to_parquet(parquet_path, engine="pyarrow", compression="snappy", index=False)
    logger.info("Exported %d deduplicated analytical rows to %s", len(df), parquet_path)

    if os.getenv("ENABLE_S3_UPLOAD", "false").lower() == "true":
        bucket = os.getenv("S3_BUCKET_NAME")
        region = os.getenv("AWS_REGION", "ap-south-1")
        upload_parquet_to_s3(parquet_path, bucket, region)


if __name__ == "__main__":
    logger.info("Starting FinStream-AI Layer-0 Foundation Pipeline...")
    conn = get_db_connection()
    seed_reference_customers_and_accounts(conn)

    current_scn = 900100
    for batch_idx in range(1, 4):
        current_scn = simulate_cdc_workload_batch(conn, current_scn)
        export_analytical_parquet_and_sync_s3(conn, batch_idx)
        time.sleep(3)

    conn.close()
    logger.info("Layer-0 Pipeline Batch Execution Complete!")
```

---

### Step 5.6: AWS IAM Least-Privilege Policy (`Step 09`)

Create `aws/iam_s3_least_privilege.json`. In interviews, senior engineers are expected to grant *only* the exact S3 actions needed (`s3:PutObject`, `s3:GetObject`, `s3:ListBucket`) rather than `AmazonS3FullAccess`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "FinStreamLakehouseBucketList",
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": ["arn:aws:s3:::finstream-raw-landing-zone-2026"]
    },
    {
      "Sid": "FinStreamLakehouseReadWriteObjects",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject"
      ],
      "Resource": ["arn:aws:s3:::finstream-raw-landing-zone-2026/transactions/*"]
    }
  ]
}
```

---

### Step 5.7: Dockerfile & Multi-Container Docker Compose (`Step 10`)

Create `Dockerfile`:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Install netcat-openbsd & procps for networking & OS inspection labs
RUN apt-get update && apt-get install -y --no-install-recommends \
    netcat-openbsd \
    procps \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY src/ ./src/

CMD ["python", "src/main_pipeline.py"]
```

Create `docker-compose.yml`:

```yaml
services:
  finstream-postgres:
    image: postgres:16-alpine
    container_name: finstream-postgres
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "5432:5432"
    # Pre-configured with wal_level=logical so it is 100% ready for Layer-1/2 Debezium CDC!
    command:
      - "postgres"
      - "-c"
      - "wal_level=logical"
      - "-c"
      - "max_wal_senders=10"
      - "-c"
      - "max_replication_slots=10"
    volumes:
      - pg_oltp_data:/var/lib/postgresql/data
      - ./sql/01_init_3nf_oltp_schema.sql:/docker-entrypoint-initdb.d/01_init_3nf_oltp_schema.sql:ro
      - ./sql/02_init_olap_star_and_views.sql:/docker-entrypoint-initdb.d/02_init_olap_star_and_views.sql:ro
    networks:
      - finstream_net
    deploy:
      resources:
        limits:
          memory: 512M
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 5

  finstream-app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: finstream-app
    depends_on:
      finstream-postgres:
        condition: service_healthy
    env_file:
      - .env
    volumes:
      - ./data:/app/data
      - ./logs:/app/logs
    networks:
      - finstream_net
    deploy:
      resources:
        limits:
          memory: 512M

volumes:
  pg_oltp_data:

networks:
  finstream_net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.0.0/16
```

---

## 🚀 6. How to Run & Verify Your Layer-0 Capstone

### 1. Launch the Multi-Container Stack (`Step 10`)
```bash
cp .env.example .env
docker compose up -d --build
docker compose logs -f finstream-app
```

### 2. Verify Analytical SQL Deduplication & Fraud Views (`Steps 04 & 05`)
Run this command to inspect how `ROW_NUMBER()` deduplicated the raw CDC log by `commit_scn` and how `LAG()` calculated fraud velocity:

```bash
docker exec -it finstream-postgres psql -U de_admin -d finstream_oltp -c \
"SELECT txn_id, customer_id, amount_inr, txn_status, commit_scn FROM analytics.vw_deduplicated_current_transactions LIMIT 10;"

docker exec -it finstream-postgres psql -U de_admin -d finstream_oltp -c \
"SELECT txn_id, customer_id, amount_inr, rolling_5_txn_spend_inr, seconds_since_last_txn, risk_flag FROM analytics.vw_fraud_velocity_alerts LIMIT 10;"
```

### 3. Run the Linux, OS & Network Watchdog Script (`Steps 02, 03 & 07`)
```bash
./scripts/ogg_system_watchdog.sh
cat logs/watchdog_health_report.json
```

### 4. Register the Cron Job (`Step 02`)
```bash
(crontab -l 2>/dev/null; echo "*/15 * * * * $(pwd)/scripts/ogg_system_watchdog.sh >> $(pwd)/logs/cron_watchdog.log 2>&1") | crontab -
crontab -l
```

### 5. Commit & Push to GitHub (`Step 01`)
```bash
git add .
git commit -m "feat(layer-0): complete containerized banking OLTP, analytical SQL & S3 lakehouse capstone"
git push -u origin main
```

---

## 🔄 7. How This Capstone Directly Connects to Layer-1 & Layer-2

Notice the three intentional design choices built into this Layer-0 Capstone that make your transition into **Phase I (Layers 1 & 2)** seamless:
1. **`wal_level=logical` Enabled in Postgres:** Your `finstream-postgres` container in `docker-compose.yml` is already configured for logical replication—meaning in **Layer-2**, you simply attach **Debezium** to capture live WAL changes without rebuilding the database.
2. **Oracle SCN & CDC Operation Flags (`op_type`, `commit_scn`):** The `oltp.upi_transactions_cdc_log` table and `src/main_pipeline.py` generator are ready to point simultaneously at **`Oracle AI Database 26ai Free`** in **Layer-1**, where **Oracle GoldenGate 26ai Microservices** will mine the Redo Logs.
3. **Embedded Mock PII in `support_note`:** Every transaction note includes mock Indian Phone and PAN strings so that in **Layer-4 (PySpark Structured Streaming)**, you can test real-time regex PII masking before the data lands in **Layer-5 (Delta Lake)** and **Layer-8 (Oracle 26ai AI Vector Search)**.