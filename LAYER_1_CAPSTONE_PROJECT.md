# 🗄️ Layer-01 Master Capstone Project: `finstream-layer1-oltp-cluster`
### Dual-Engine CDC-Ready Enterprise OLTP Cluster (Oracle 26ai Free + PostgreSQL 16) with Live Transaction Generator

> **Phase I — Layer 01 Deliverable:** Connects your Layer-0 containerized Python simulator to a production-grade **Dual-Engine OLTP Database Cluster** running **Oracle AI Database 26ai Free** and **PostgreSQL 16**. Both engines are configured at the transaction-log level (Oracle Redo/Supplemental Logging & Postgres Logical WAL Decoding) to feed sub-second Change Data Capture (CDC) into Layer-02 (Oracle GoldenGate 26ai Microservices & Debezium).

---

## 🏗️ 1. End-to-End Layer-01 Architecture & Data Flow

```text
+--------------------------------------------------------------------------------------------------+
|                             DOCKER BRIDGE NETWORK: finstream-net                                 |
|                                                                                                  |
|   +------------------------------------------------------------------------------------------+   |
|   |  CONTAINER 1: finstream-oltp-generator (Python 3.12 + python-oracledb + psycopg2)        |   |
|   |  • Fires continuous banking CRUD ops (INSERT / UPDATE / DELETE) every 3 seconds          |   |
|   +--------------------------------------------+---------------------------------------------+   |
|                                                |                                                 |
|                     +--------------------------+--------------------------+                      |
|                     | (Port 1521 - Thin Mode)                             | (Port 5432)          |
|                     ▼                                                     ▼                      |
|   +-----------------------------------------+           +------------------------------------+   |
|   | CONTAINER 2: oracle-26ai-free           |           | CONTAINER 3: postgres-16-oltp      |   |
|   | • CDB: FREE | PDB: FREEPDB1             |           | • DB: finstream_db                 |   |
|   | • Schema: FINSTREAM_OLTP                |           | • Schema: finstream                |   |
|   | • Tables: UPI_TRANSACTIONS,             |           | • Tables: customers,               |   |
|   |           SUPPORT_TICKETS               |           |           accounts                 |   |
|   |-----------------------------------------|           |------------------------------------|   |
|   | LAYER 1B CDC LOG PREP:                  |           | LAYER 1B CDC LOG PREP:             |   |
|   | ✓ ARCHIVELOG & FORCE LOGGING Enabled    |           | ✓ wal_level = logical              |   |
|   | ✓ ENABLE_GOLDENGATE_REPLICATION = TRUE  |           | ✓ REPLICA IDENTITY FULL (Before/   |   |
|   | ✓ Supplemental Logging (PK/Unique/FK)   |           |   After images on UPDATE/DELETE)   |   |
|   | ✓ C##GGADMIN Privilege Grants           |           | ✓ Publication: finstream_pub       |   |
|   +--------------------+--------------------+           +-----------------+------------------+   |
|                        |                                                  |                      |
+------------------------|--------------------------------------------------|----------------------+
                         ▼ (Redo Logs + SCNs)                               ▼ (Logical WAL + LSNs)
          [ Ready for Layer-2A: OGG 26ai ]                   [ Ready for Layer-2B: Debezium ]
```

---

## 📂 2. Repository Folder Structure

Create this exact directory structure inside your GitHub repository:

```text
finstream-layer1-oltp-cluster/
├── README.md                              # This documentation file
├── .env.example                           # Environment variables template
├── .gitignore                             # Excludes .env and local volumes
├── docker-compose.yml                     # Orchestrates Oracle 26ai, Postgres 16 & Python
├── sql/
│   ├── oracle/
│   │   ├── 01_oracle_cdc_prep.sql         # CDB/PDB ArchiveLog, Supplemental Logs & C##GGADMIN
│   │   └── 02_oracle_oltp_schema.sql      # FREEPDB1 FINSTREAM_OLTP tables & supplemental groups
│   └── postgres/
│       └── 01_postgres_wal_and_schema.sql # Logical WAL setup, REPLICA IDENTITY FULL & Publication
├── src/
│   ├── Dockerfile                         # Python 3.12 Thin-Mode workload container
│   ├── requirements.txt                   # python-oracledb, psycopg2-binary, pydantic
│   └── dual_oltp_simulator.py             # Live INSERT/UPDATE/DELETE generator for both DBs
└── scripts/
    └── verify_cdc_readiness.sh            # Bash health & log-mining verification script
```

---

## ⚙️ 3. Step-by-Step Implementation Code

### Step 3.1: `.env.example` & `.gitignore`

Copy `.env.example` to `.env` before starting the cluster (`cp .env.example .env`):

```ini
# .env.example
# --- Oracle 26ai Free Configuration ---
ORACLE_HOST=oracle-26ai-free
ORACLE_PORT=1521
ORACLE_CDB_SERVICE=FREE
ORACLE_PDB_SERVICE=FREEPDB1
ORACLE_SYS_PASSWORD=Welcome_Oracle26ai!
ORACLE_APP_USER=finstream_oltp
ORACLE_APP_PASSWORD=FinStream_Ora26!
ORACLE_GG_USER=C##GGADMIN
ORACLE_GG_PASSWORD=GGAdmin_Secret26!

# --- PostgreSQL 16 Configuration ---
POSTGRES_HOST=postgres-16-oltp
POSTGRES_PORT=5432
POSTGRES_DB=finstream_db
POSTGRES_USER=finstream_admin
POSTGRES_PASSWORD=FinStream_Pg16!

# --- Workload Generator Settings ---
BATCH_INTERVAL_SECONDS=3
```

Create `.gitignore`:

```gitignore
# .gitignore
.env
__pycache__/
*.pyc
oracle_data/
postgres_data/
logs/
```

---

### Step 3.2: `docker-compose.yml` (Dual-Engine OLTP Cluster)

> **Laptop RAM Optimization Note:** Instead of the 10GB+ enterprise image, we use the official lightweight `gvenzl/oracle-free:23-slim` (or `container-registry.oracle.com/database/free:latest`) capped at `4g` RAM and `postgres:16-alpine` capped at `1g` RAM so the entire cluster runs smoothly on a standard 16GB RAM laptop.

```yaml
# docker-compose.yml
version: "3.9"

services:
  # ---------------------------------------------------------------------------
  # 1. ORACLE AI DATABASE 23ai/26ai FREE (Enterprise Core Banking OLTP)
  # ---------------------------------------------------------------------------
  oracle-26ai-free:
    image: gvenzl/oracle-free:23-slim
    container_name: oracle-26ai-free
    hostname: oracle-26ai-free
    ports:
      - "1521:1521"
    environment:
      ORACLE_PASSWORD: ${ORACLE_SYS_PASSWORD}
      APP_USER: ${ORACLE_APP_USER}
      APP_USER_PASSWORD: ${ORACLE_APP_PASSWORD}
    volumes:
      - oracle_oltp_data:/opt/oracle/oradata
      - ./sql/oracle/01_oracle_cdc_prep.sql:/container-entrypoint-initdb.d/01_oracle_cdc_prep.sql:ro
      - ./sql/oracle/02_oracle_oltp_schema.sql:/container-entrypoint-initdb.d/02_oracle_oltp_schema.sql:ro
    mem_limit: 4g
    networks:
      - finstream-net
    healthcheck:
      test: ["CMD", "healthcheck.sh"]
      interval: 20s
      timeout: 10s
      retries: 15
      start_period: 60s

  # ---------------------------------------------------------------------------
  # 2. POSTGRESQL 16 (Cloud-Native Customer & Account OLTP with Logical WAL)
  # ---------------------------------------------------------------------------
  postgres-16-oltp:
    image: postgres:16-alpine
    container_name: postgres-16-oltp
    hostname: postgres-16-oltp
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    # CRITICAL LAYER 1B CONFIG: Enable logical WAL decoding for Debezium CDC
    command:
      - "postgres"
      - "-c"
      - "wal_level=logical"
      - "-c"
      - "max_wal_senders=10"
      - "-c"
      - "max_replication_slots=10"
      - "-c"
      - "wal_keep_size=512MB"
    volumes:
      - postgres_oltp_data:/var/lib/postgresql/data
      - ./sql/postgres/01_postgres_wal_and_schema.sql:/docker-entrypoint-initdb.d/01_postgres_wal_and_schema.sql:ro
    mem_limit: 1g
    networks:
      - finstream-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ---------------------------------------------------------------------------
  # 3. PYTHON DUAL-ENGINE OLTP WORKLOAD SIMULATOR (Layer 1A CRUD Generator)
  # ---------------------------------------------------------------------------
  finstream-oltp-generator:
    build:
      context: ./src
      dockerfile: Dockerfile
    container_name: finstream-oltp-generator
    env_file:
      - .env
    depends_on:
      oracle-26ai-free:
        condition: service_healthy
      postgres-16-oltp:
        condition: service_healthy
    networks:
      - finstream-net
    restart: unless-stopped

volumes:
  oracle_oltp_data:
  postgres_oltp_data:

networks:
  finstream-net:
    driver: bridge
```

---

### Step 3.3: Oracle 26ai CDC Log Prep & Schema Scripts (`sql/oracle/`)

#### File 1: `sql/oracle/01_oracle_cdc_prep.sql`
Configures `ARCHIVELOG` mode, `FORCE LOGGING`, `ENABLE_GOLDENGATE_REPLICATION=TRUE`, database-level Supplemental Logging, and the `C##GGADMIN` common user for GoldenGate 26ai Integrated Extract:

```sql
-- sql/oracle/01_oracle_cdc_prep.sql
-- Executed automatically as SYSDBA in CDB$ROOT on first container startup

WHENEVER SQLERROR EXIT SQL.SQLCODE;

PROMPT === [1/5] Enabling GoldenGate Replication Parameter in CDB$ROOT ===
ALTER SYSTEM SET ENABLE_GOLDENGATE_REPLICATION=TRUE SCOPE=BOTH;

PROMPT === [2/5] Switching Database to ARCHIVELOG & FORCE LOGGING Mode ===
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
ALTER DATABASE FORCE LOGGING;

-- Open Pluggable Database FREEPDB1 automatically
ALTER PLUGGABLE DATABASE FREEPDB1 OPEN;
ALTER PLUGGABLE DATABASE FREEPDB1 SAVE STATE;

PROMPT === [3/5] Enabling Minimal & Key Supplemental Logging at CDB Level ===
ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;
ALTER DATABASE ADD SUPPLEMENTAL LOG DATA (PRIMARY KEY, UNIQUE, FOREIGN KEY) COLUMNS;
ALTER SYSTEM SWITCH LOGFILE;

PROMPT === [4/5] Creating Common GoldenGate Admin User (C##GGADMIN) ===
CREATE USER C##GGADMIN IDENTIFIED BY "GGAdmin_Secret26!" CONTAINER=ALL;
GRANT CONNECT, RESOURCE, DBA TO C##GGADMIN CONTAINER=ALL;
GRANT UNLIMITED TABLESPACE TO C##GGADMIN CONTAINER=ALL;

BEGIN
  DBMS_GOLDENGATE_AUTH.GRANT_ADMIN_PRIVILEGE(
    grantee => 'C##GGADMIN',
    privilege_type => 'CAPTURE',
    grant_select_privileges => TRUE,
    do_grants => TRUE,
    container => 'ALL'
  );
END;
/

PROMPT === [5/5] Enabling Supplemental Logging inside FREEPDB1 ===
ALTER SESSION SET CONTAINER = FREEPDB1;
ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;
ALTER DATABASE ADD SUPPLEMENTAL LOG DATA (PRIMARY KEY, UNIQUE, FOREIGN KEY) COLUMNS;

EXIT;
```

#### File 2: `sql/oracle/02_oracle_oltp_schema.sql`
Creates the `UPI_TRANSACTIONS` and `SUPPORT_TICKETS` tables inside `FREEPDB1` and enables table-level `ALL COLUMNS` supplemental logging (equivalent to `ADD TRANDATA` in GoldenGate):

```sql
-- sql/oracle/02_oracle_oltp_schema.sql
ALTER SESSION SET CONTAINER = FREEPDB1;

-- Grant privileges to application user created by container environment
GRANT CONNECT, RESOURCE, UNLIMITED TABLESPACE TO finstream_oltp;

-- 1. Core Banking UPI Transactions Table (OLTP 3NF)
CREATE TABLE finstream_oltp.upi_transactions (
    txn_id              VARCHAR2(36) PRIMARY KEY,
    customer_id         NUMBER(10) NOT NULL,
    account_id          VARCHAR2(24) NOT NULL,
    amount_inr          NUMBER(12, 2) NOT NULL,
    txn_type            VARCHAR2(20) NOT NULL, -- 'UPI_P2P', 'UPI_MERCHANT', 'IMPS'
    txn_status          VARCHAR2(20) NOT NULL, -- 'PENDING', 'SUCCESS', 'FAILED', 'REFUNDED'
    merchant_vpa        VARCHAR2(100),
    failure_code        VARCHAR2(30),
    created_at          TIMESTAMP DEFAULT SYSTIMESTAMP NOT NULL,
    updated_at          TIMESTAMP DEFAULT SYSTIMESTAMP NOT NULL,
    -- Enable ALL COLUMNS Supplemental Logging for GoldenGate CDC Before/After Images
    SUPPLEMENTAL LOG DATA (ALL) COLUMNS
);

CREATE INDEX finstream_oltp.idx_upi_cust_id ON finstream_oltp.upi_transactions(customer_id);
CREATE INDEX finstream_oltp.idx_upi_status  ON finstream_oltp.upi_transactions(txn_status);

-- 2. Customer Support & Dispute Tickets Table (Feeds AI Vector RAG in Layer 7-9)
CREATE TABLE finstream_oltp.support_tickets (
    ticket_id           VARCHAR2(36) PRIMARY KEY,
    txn_id              VARCHAR2(36) NOT NULL,
    customer_id         NUMBER(10) NOT NULL,
    issue_category      VARCHAR2(50) NOT NULL,
    ticket_status       VARCHAR2(20) NOT NULL, -- 'OPEN', 'INVESTIGATING', 'RESOLVED'
    support_notes       VARCHAR2(1000) NOT NULL,
    updated_at          TIMESTAMP DEFAULT SYSTIMESTAMP NOT NULL,
    CONSTRAINT fk_ticket_txn FOREIGN KEY (txn_id)
        REFERENCES finstream_oltp.upi_transactions(txn_id) ON DELETE CASCADE,
    SUPPLEMENTAL LOG DATA (ALL) COLUMNS
);

EXIT;
```

---

### Step 3.4: PostgreSQL 16 WAL & Logical Replication Script (`sql/postgres/01_postgres_wal_and_schema.sql`)

Configures the `finstream` schema (`customers` and `accounts`), sets **`REPLICA IDENTITY FULL`** (so Postgres writes full `BEFORE` and `AFTER` tuple images into the WAL on every `UPDATE` and `DELETE`), and creates the Debezium publication:

```sql
-- sql/postgres/01_postgres_wal_and_schema.sql
CREATE SCHEMA IF NOT EXISTS finstream;

-- 1. Digital Banking Customers Table (3NF OLTP)
CREATE TABLE finstream.customers (
    customer_id         SERIAL PRIMARY KEY,
    full_name           VARCHAR(100) NOT NULL,
    email               VARCHAR(120) UNIQUE NOT NULL,
    phone_number        VARCHAR(20) NOT NULL,
    pan_number          VARCHAR(10) NOT NULL,
    kyc_id_placeholder  VARCHAR(50) DEFAULT '[Aadhaar Redacted]' NOT NULL,
    customer_tier       VARCHAR(20) DEFAULT 'SILVER' NOT NULL, -- 'SILVER', 'GOLD', 'PLATINUM'
    city                VARCHAR(50) NOT NULL,
    kyc_status          VARCHAR(20) DEFAULT 'VERIFIED' NOT NULL,
    created_at          TIMESTAMPTZ DEFAULT NOW() NOT NULL,
    updated_at          TIMESTAMPTZ DEFAULT NOW() NOT NULL
);

-- 2. Customer Bank Accounts Table
CREATE TABLE finstream.accounts (
    account_id          VARCHAR(24) PRIMARY KEY,
    customer_id         INT NOT NULL REFERENCES finstream.customers(customer_id),
    account_type        VARCHAR(20) NOT NULL, -- 'SAVINGS', 'CURRENT'
    balance_inr         NUMERIC(14, 2) NOT NULL,
    account_status      VARCHAR(20) DEFAULT 'ACTIVE' NOT NULL,
    updated_at          TIMESTAMPTZ DEFAULT NOW() NOT NULL
);

-- CRITICAL LAYER 1B CONFIG: Set REPLICA IDENTITY FULL for Complete Before/After CDC Images
ALTER TABLE finstream.customers REPLICA IDENTITY FULL;
ALTER TABLE finstream.accounts  REPLICA IDENTITY FULL;

-- Create Publication for Layer-02 Debezium Connector
CREATE PUBLICATION finstream_pub FOR TABLE finstream.customers, finstream.accounts;

-- Create a Logical Replication Slot for WAL Inspection & Testing
SELECT pg_create_logical_replication_slot('finstream_test_slot', 'pgoutput');

-- Seed Initial Customer & Account Records
INSERT INTO finstream.customers (customer_id, full_name, email, phone_number, pan_number, kyc_id_placeholder, customer_tier, city)
VALUES
    (501, 'Aarav Kulkarni', 'aarav.k@example.in', '+91-9820112233', 'ABCDE1234F', '[Aadhaar Redacted]', 'PLATINUM', 'Pune'),
    (502, 'Priya Deshmukh', 'priya.d@example.in', '+91-9820445566', 'FGHIJ5678K', '[Aadhaar Redacted]', 'GOLD', 'Bengaluru'),
    (503, 'Rohan Verma',    'rohan.v@example.in', '+91-9811223344', 'KLMNO9012P', '[Aadhaar Redacted]', 'SILVER', 'Hyderabad');

INSERT INTO finstream.accounts (account_id, customer_id, account_type, balance_inr)
VALUES
    ('ACC-IND-000501', 501, 'SAVINGS', 145000.00),
    ('ACC-IND-000502', 502, 'SAVINGS', 82500.50),
    ('ACC-IND-000503', 503, 'CURRENT', 310000.00);
```

---

### Step 3.5: Python Dual-Engine OLTP Workload Simulator (`src/`)

#### File 1: `src/requirements.txt`
```text
oracledb==2.4.1
psycopg2-binary==2.9.9
pydantic==2.9.2
```

#### File 2: `src/Dockerfile`
```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY dual_oltp_simulator.py .
CMD ["python", "-u", "dual_oltp_simulator.py"]
```

#### File 3: `src/dual_oltp_simulator.py`
Uses **`python-oracledb` (Thin Mode)** and **`psycopg2`** to execute realistic `INSERT`, `UPDATE`, and `DELETE` transactions across both databases simultaneously:

```python
# src/dual_oltp_simulator.py
import os
import time
import uuid
import random
import logging
import oracledb
import psycopg2

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s"
)

def get_oracle_connection():
    """Connects to Oracle 26ai FREEPDB1 using Thin Mode (no Instant Client needed)."""
    dsn = f"{os.getenv('ORACLE_HOST')}:{os.getenv('ORACLE_PORT')}/{os.getenv('ORACLE_PDB_SERVICE')}"
    return oracledb.connect(
        user=os.getenv("ORACLE_APP_USER"),
        password=os.getenv("ORACLE_APP_PASSWORD"),
        dsn=dsn
    )

def get_postgres_connection():
    """Connects to PostgreSQL 16 OLTP database."""
    return psycopg2.connect(
        host=os.getenv("POSTGRES_HOST"),
        port=os.getenv("POSTGRES_PORT"),
        dbname=os.getenv("POSTGRES_DB"),
        user=os.getenv("POSTGRES_USER"),
        password=os.getenv("POSTGRES_PASSWORD")
    )

def simulate_dual_oltp_cycle(ora_conn, pg_conn, active_txns):
    ora_cur = ora_conn.cursor()
    pg_cur = pg_conn.cursor()

    customer_id = random.choice([501, 502, 503])
    account_id = f"ACC-IND-000{customer_id}"
    amount = round(random.uniform(250.0, 25000.0), 2)
    txn_id = f"TXN-{uuid.uuid4().hex[:10].upper()}"
    merchants = ["swiggy@axis", "amazon@icici", "zomato@hdfc", "irctc@sbi"]

    # -------------------------------------------------------------------------
    # 1. INSERT Operation (New UPI Transaction in Oracle + Balance Debit in PG)
    # -------------------------------------------------------------------------
    status = random.choice(["PENDING", "SUCCESS", "FAILED"])
    failure_code = "ERR_UPI_TIMEOUT_91" if status == "FAILED" else None

    ora_cur.execute("""
        INSERT INTO upi_transactions (
            txn_id, customer_id, account_id, amount_inr, txn_type,
            txn_status, merchant_vpa, failure_code
        ) VALUES (:1, :2, :3, :4, 'UPI_MERCHANT', :5, :6, :7)
    """, (txn_id, customer_id, account_id, amount, status, random.choice(merchants), failure_code))

    # If failed or pending, open a support ticket with mock PII for Layer-4/7
    if status in ("FAILED", "PENDING"):
        ticket_id = f"TKT-{uuid.uuid4().hex[:8].upper()}"
        note = (
            f"Customer {customer_id} reported {status} UPI debit of INR {amount}. "
            f"Verified PAN ABCDE1234F and KYC ref [Aadhaar Redacted]. Investigating."
        )
        ora_cur.execute("""
            INSERT INTO support_tickets (
                ticket_id, txn_id, customer_id, issue_category, ticket_status, support_notes
            ) VALUES (:1, :2, :3, 'UPI_DISPUTE', 'OPEN', :4)
        """, (ticket_id, txn_id, customer_id, note))

    # Update Postgres Account Balance (triggers Postgres Logical WAL UPDATE record)
    pg_cur.execute("""
        UPDATE finstream.accounts
        SET balance_inr = balance_inr - %s, updated_at = NOW()
        WHERE account_id = %s
    """, (amount, account_id))

    active_txns.append(txn_id)
    logging.info(f"[INSERT] Oracle TXN {txn_id} ({status}, INR {amount}) & Postgres Account {account_id} debited.")

    # -------------------------------------------------------------------------
    # 2. UPDATE Operation (Simulate Status Resolution for Existing Transaction)
    # -------------------------------------------------------------------------
    if len(active_txns) >= 3:
        target_txn = random.choice(active_txns)
        new_status = random.choice(["SUCCESS", "REFUNDED"])
        ora_cur.execute("""
            UPDATE upi_transactions
            SET txn_status = :1, updated_at = SYSTIMESTAMP
            WHERE txn_id = :2
        """, (new_status, target_txn))

        ora_cur.execute("""
            UPDATE support_tickets
            SET ticket_status = 'RESOLVED',
                support_notes = support_notes || ' | Resolution: Auto-' || :1,
                updated_at = SYSTIMESTAMP
            WHERE txn_id = :2
        """, (new_status, target_txn))
        logging.info(f"[UPDATE] Oracle TXN {target_txn} transitioned to {new_status} (Generates Before/After Redo).")

    # -------------------------------------------------------------------------
    # 3. DELETE Operation (Purge Cancelled/Old Test Transaction to Test CDC Delete)
    # -------------------------------------------------------------------------
    if len(active_txns) > 8:
         purge_txn = active_txns.pop(0)
        ora_cur.execute("DELETE FROM upi_transactions WHERE txn_id = :1", (purge_txn,))
        logging.info(f"[DELETE] Oracle TXN {purge_txn} deleted (Generates CDC Delete Tombstone).")

    ora_conn.commit()
    pg_conn.commit()
    ora_cur.close()
    pg_cur.close()

def main():
    interval = int(os.getenv("BATCH_INTERVAL_SECONDS", "3"))
    logging.info("Starting Layer-01 Dual-Engine OLTP Workload Generator...")
    ora_conn = get_oracle_connection()
    pg_conn = get_postgres_connection()
    active_txns = []

    while True:
        try:
            simulate_dual_oltp_cycle(ora_conn, pg_conn, active_txns)
            time.sleep(interval)
        except Exception as exc:
            logging.error(f"Transaction cycle error: {exc}")
            time.sleep(5)

if __name__ == "__main__":
    main()
```

---

### Step 3.6: Real-Time Redo & WAL Verification Script (`scripts/verify_cdc_readiness.sh`)

Run this Bash script (`chmod 750 scripts/verify_cdc_readiness.sh`) to verify that both databases are properly logging CDC events:

```bash
#!/bin/bash
# scripts/verify_cdc_readiness.sh
set -e

echo "=================================================================="
echo " 1. VERIFYING ORACLE 26ai ARCHIVELOG, SUPPLEMENTAL LOGS & SCN     "
echo "=================================================================="
docker exec -i oracle-26ai-free sqlplus -s sys/Welcome_Oracle26ai!@localhost:1521/FREE as sysdba <<EOF " "" ## & 'FULL 'd' 'default 'f' (Complete (PK (`LAYER_2_ROADMAP.md` * **Expected **Initialize **Layer-02 **Start **Verify **Watch + --- --build -U -d -f -i ./scripts/verify_cdc_readiness.sh .env .env.example / 1. 16 160 2. 26ai 3. 4. 50 750 ; <<EOF ALTER ALWAYS AND APIs AS Banking Before/After CASE CDC)** COLUMN CONTAINER="FREEPDB1;" CURRENT_SCN Capstone Cluster:** Curated DBA_LOG_GROUPS DELETE` Debezium Dual-Engine END EOF Environment Execution FORCE_LOGGING, FROM GoldenGate IDENTITY Images)' Images)` JOIN LINESIZE LOGGING` LOGICAL LOG_GROUP_TYPE, LOG_MODE, Layer-01 Learning Live Logging Logical Microservices NAME, OLTP ON OWNER="FINSTREAM_OLTP" OWNER, Oracle Output:** PAGESIZE POSTGRESQL Path Permissions:** Postgres Project** REPLICA REST Readiness:** Redo/Supplemental Runbook SELECT SESSION SET SHOW SLOTS SUPPLEMENTAL_LOG_DATA_MIN, SUPPLEMENTAL_LOG_DATA_PK, TABLE_NAME, THEN UPDATE VERIFYING V\$DATABASE; Verification WAL WAL, WHEN WHERE Workload:** Would `ALL `FORCE_LOGGING="YES`," `INSERT `LOG_MODE="ARCHIVELOG`," `SUPPLEMENTAL_LOG_DATA_PK="YES`," `SUPPORT_TICKETS`. `UPI_TRANSACTIONS` ``` ```` ```bash `accounts`, `customers` `replica_identity="FULL" `wal_level="logical`," active active, and by c c.relkind="r" chmod cluster? compose confirmed_flush_lsn connecting cp directly docker echo exec finstream-oltp-generator finstream_admin finstream_db followed its like logical logs me n n.nspname="finstream" n.oid="c.relnamespace" next, on only)' pg_class pg_namespace pg_replication_slots; plugin, postgres-16-oltp prepare psql relname relreplident replica_identity replication scripts/verify_cdc_readiness.sh slot. slot_name, slot_type, table_name, the this to up wal_level; you — 🚀>
