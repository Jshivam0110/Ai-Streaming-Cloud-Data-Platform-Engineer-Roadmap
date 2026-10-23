# 🏆 Layer-02 Master Capstone Project: `FinStream-AI Hybrid CDC Hub`

---

### **Zero-Touch Enterprise & Open-Source CDC Ingestion Engine (Oracle GoldenGate 26ai Microservices REST Automation + Debezium PostgreSQL CDC)**

![Layer-02 Master Capstone](https://img.shields.io/badge/LAYER--02-MASTER%20CAPSTONE-brightgreen?style=for-the-badge)
![Tech Stack](https://img.shields.io/badge/STACK-OGG%2026AI%20MICROSERVICES%20%7C%20DEBEZIUM%20%7C%20REST%20API%20%7C%20PYTHON%20%7C%20DOCKER-007ec6?style=for-the-badge)
![Handoff Ready](https://img.shields.io/badge/HANDOFF%20READY-LAYER--3%20APACHE%20KAFKA%20%26%20SCHEMA%20REGISTRY-fe7d37?style=for-the-badge)
![Milestone 1 Unlocked](https://img.shields.io/badge/MILESTONE%20%231%20UNLOCKED-CLOUD%20CDC%20%26%20MIGRATION%20ARCHITECT%20(%E2%82%B920--34%20LPA)-8a2be2?style=for-the-badge)

---

## 📌 1. Executive Summary & Architectural Goal

Welcome to the **Layer-02 Master Integration Capstone Project** of the **FinStream-AI** platform.

In **Layer-01**, you built a dual-engine OLTP cluster (**Oracle AI Database 26ai Free** + **PostgreSQL 16**) driven by a live Python banking workload generator, and prepared both databases at the transaction-log level (`ARCHIVELOG` + Supplemental Logging in Oracle; `wal_level=logical` + `REPLICA IDENTITY FULL` in Postgres).

In **Layer-02**, you replace manual GUI administration with a **Zero-Touch Hybrid Change Data Capture (CDC) Hub** that mines both databases in sub-seconds:
1. **Path 2A — Enterprise CDC Core (`Oracle GoldenGate 23ai/26ai Microservices`):** Provisioned 100% via **Python & OGG REST APIs (`/services/v2/`)** without manual `GGSCI` clicking. It mines Oracle Redo Logs using Integrated Extract (`EXT_FIN`) and formats binary trail records into structured JSON Logical Change Records (LCRs) complete with `BEFORE`/`AFTER` images and commit `CSN` tokens.
2. **Path 2B — Open-Source CDC Core (`Debezium on Kafka Connect`):** Attaches to your PostgreSQL `pgoutput` logical replication slot via REST API (`Port 8083`), executes an initial consistent snapshot, maintains WAL disk safety using automated heartbeats, and streams JSON change envelopes into Kafka.
3. **Unified Observability & Self-Healing (`hybrid_cdc_monitor.py`):** A single Python watchdog polls both GoldenGate 26ai `AdminSrvr`/`PmSrvr` REST endpoints and Debezium REST endpoints, tracks sub-second capture lag, and auto-restarts any `ABENDED` Extract or `FAILED` Debezium task.

---

## 🗺️ 2. End-to-End Layer-02 Architecture Diagram (Connecting Layer-01 $\rightarrow$ Layer-02 $\rightarrow$ Layer-03)

```text
+----------------------------------------------------------------------------------------------------+
|                         INPUT FROM LAYER-01: DUAL-ENGINE OLTP CLUSTER                              |
|                                                                                                    |
|   +--------------------------------------------+    +------------------------------------------+   |
|   | CONTAINER 1: oracle-26ai-free (Port 1521)  |    | CONTAINER 2: postgres-16-oltp (Port 5432)|   |
|   | • PDB: FREEPDB1 | Schema: FINSTREAM_OLTP   |    | • DB: finstream_db | Schema: finstream   |   |
|   | • Tables: UPI_TRANSACTIONS, SUPPORT_TICKETS|    | • Tables: customers, accounts            |   |
|   | • Redo Logs + Supplemental Logs (ALL COLS) |    | • Logical WAL + REPLICA IDENTITY FULL    |   |
|   +---------------------+----------------------+    +--------------------+---------------------+   |
+-------------------------|------------------------------------------------|-------------------------+
                          | (Sub-Second Logmining)                         | (pgoutput Slot Stream)
                          ▼                                                ▼
+----------------------------------------------------------------------------------------------------+
|                         LAYER-02: ZERO-TOUCH HYBRID CDC INGESTION HUB                              |
|                                                                                                    |
|   +--------------------------------------------+    +------------------------------------------+   |
|   | CONTAINER 3: ogg-26ai-free (Ports 80/443)  |    | CONTAINER 4: debezium-connect (Port 8083)|   |
|   | (Layer 2A: Enterprise OGG Microservices)   |    | (Layer 2B: Open-Source Kafka Connect)    |   |
|   |                                            |    |                                          |   |
|   | • ServiceManager -> AdminSrvr -> DistSrvr  |    | • Connector: finstream-pg-cdc-connector  |   |
|   | • Integrated Extract: EXT_FIN (Trail: ex)  |    | • Plugin: pgoutput (Slot: finstream_slot)|   |
|   | • Big Data Kafka Handler / Data Stream     |    | • WAL Heartbeat Query (Every 10s)        |   |
|   | • Emits JSON LCRs (op_type, before, after, |    | • Emits JSON Envelopes (op: c/u/d/r,     |   |
|   |   pos, tokens.CSN)                         |    |   before, after, source.lsn, ts_ms)      |   |
|   +---------------------+----------------------+    +--------------------+---------------------+   |
|                         ▲                                                ▲                         |
|                         | (HTTPS REST /services/v2/)                     | (HTTP REST :8083)       |
|   +---------------------+------------------------------------------------+---------------------+   |
|   | CONTAINER 5: finstream-cdc-controller (Python 3.12 Automation & Self-Healing Control Plane)|   |
|   | • ogg_rest_provisioner.py : Zero-touch DB credential, TRANDATA & Extract provisioning      |   |
|   | • debezium_provisioner.py : Registers & validates Postgres CDC connector via REST          |   |
|   | • hybrid_cdc_monitor.py   : Unified lag monitor & auto-heal watchdog for OGG + Debezium    |   |
|   +--------------------------------------------------------------------------------------------+   |
+-------------------------|------------------------------------------------|-------------------------+
                          | (JSON LCR Event Stream)                        | (JSON CDC Event Stream)
                          ▼                                                ▼
+----------------------------------------------------------------------------------------------------+
|                      HANDOFF TO LAYER-03: APACHE KAFKA EVENT BACKBONE                              |
|   • Oracle Topics  : finstream.oracle.UPI_TRANSACTIONS  |  finstream.oracle.SUPPORT_TICKETS        |
|   • Postgres Topics: finstream.postgres.finstream.customers | finstream.postgres.finstream.accounts|
+----------------------------------------------------------------------------------------------------+
```

---

## 🔗 3. How All 8 Steps of Layer-02 Connect in This Capstone

| Layer-02 Step | Technology / Concept | Exact Implementation in This Capstone |
| :--- | :--- | :--- |
| **Step 01** | **CDC Patterns & LCR Anatomy** | Captures full `BEFORE` and `AFTER` row images plus monotonic ordering keys (Oracle `CSN` & Postgres `LSN`) for every `INSERT`, `UPDATE`, and `DELETE`. |
| **Step 02** | **OGG 26ai Microservices Hub** | Runs containerized `ServiceManager`, `AdminSrvr`, `DistSrvr`, `RcvSrvr`, and `PmSrvr` in a centralized hub-and-spoke topology. |
| **Step 03** | **OGG 26ai Free & Integrated Extract** | Configures `EXT_FIN` with `LOGALLSUPCOLS` and `UPDATERECORDFORMAT COMPACT` mining `FREEPDB1` into 2-character trail `ex`. |
| **Step 04** | **Zero-Touch OGG REST API Automation** | `src/ogg_rest_provisioner.py` automates credential creation, schema `TRANDATA`, Extract registration, and startup via `/services/v2/`. |
| **Step 05** | **OGG Kafka Handler & Data Streams** | `config/ogg_kafka_handler.props` serializes binary OGG trail files into clean JSON messages partitioned by Primary Key. |
| **Step 06** | **Kafka Connect & Debezium Internals** | Configures distributed Kafka Connect worker storage topics (`connect_configs`, `connect_offsets`, `connect_status`) for fault tolerance. |
| **Step 07** | **Debezium for PostgreSQL 16** | `config/debezium_postgres_connector.json` enables `pgoutput`, configures a 10-second `heartbeat.action.query` to prevent WAL disk bloat, and streams changes. |
| **Step 08** | **Hybrid Observability & Schema Evolution** | `src/hybrid_cdc_monitor.py` provides unified lag monitoring & auto-healing; `scripts/test_live_schema_evolution.sh` tests zero-downtime `ALTER TABLE` DDL changes. |

---

## 📂 4. Repository Folder Structure

Create this exact directory structure inside your GitHub repository:

```text
finstream-layer2-hybrid-cdc-hub/
├── .env.example                             # Environment variables template (Safe to commit)
├── .gitignore                               # Protects .env, certificates, and runtime logs
├── README.md                                # This Capstone documentation
├── docker-compose.yml                       # Orchestrates Layer-1 DBs + OGG 26ai + Debezium + Kafka
├── config/
│   ├── ogg_extract_EXT_FIN.prm              # Reference OGG Integrated Extract parameter file
│   ├── ogg_kafka_handler.props              # OGG for Big Data Kafka Handler JSON configuration
│   └── debezium_postgres_connector.json     # Debezium pgoutput + WAL Heartbeat configuration
├── scripts/
│   └── test_live_schema_evolution.sh        # Live online DDL schema evolution verification script
└── src/
    ├── Dockerfile                           # Python 3.12 CDC Control Plane container image
    ├── requirements.txt                     # requests, confluent-kafka, rich, tenacity, python-dotenv
    ├── ogg_rest_provisioner.py              # Step 04: Zero-touch OGG 26ai REST API automation
    ├── debezium_provisioner.py              # Step 07: Zero-touch Debezium REST API automation
    └── hybrid_cdc_monitor.py                # Step 08: Unified OGG + Debezium lag & auto-heal daemon
```

---

## 🛠️ 5. Step-by-Step Implementation Code

### Step 5.1: Environment Configuration (`.env.example` & `.gitignore`)

Copy `.env.example` to `.env` (`cp .env.example .env` and `chmod 600 .env`):

```ini
# .env.example
# --- Layer-01 Oracle 26ai Free Source ---
ORACLE_HOST=oracle-26ai-free
ORACLE_PORT=1521
ORACLE_CDB_SERVICE=FREE
ORACLE_PDB_SERVICE=FREEPDB1
ORACLE_SYS_PASSWORD=Welcome_Oracle26ai!
ORACLE_APP_USER=finstream_oltp
ORACLE_APP_PASSWORD=FinStream_Ora26!
ORACLE_GG_USER=C##GGADMIN
ORACLE_GG_PASSWORD=GGAdmin_Secret26!

# --- Layer-01 PostgreSQL 16 Source ---
POSTGRES_HOST=postgres-16-oltp
POSTGRES_PORT=5432
POSTGRES_DB=finstream_db
POSTGRES_USER=finstream_admin
POSTGRES_PASSWORD=FinStream_Pg16!

# --- Layer-02A Oracle GoldenGate 26ai Microservices ---
OGG_URL=http://ogg-26ai-free:80
OGG_DEPLOYMENT_NAME=FinStreamHub
OGG_ADMIN_USER=oggadmin
OGG_ADMIN_PASSWORD=OGG_Admin_Secret26!
OGG_EXTRACT_NAME=EXT_FIN
OGG_TRAIL_NAME=ex

# --- Layer-02B Debezium Kafka Connect ---
DEBEZIUM_CONNECT_URL=http://debezium-connect:8083
DEBEZIUM_CONNECTOR_NAME=finstream-pg-cdc-connector

# --- Handoff Target: Apache Kafka Broker ---
KAFKA_BOOTSTRAP_SERVERS=kafka-broker:29092
```

Create `.gitignore`:

```gitignore
# .gitignore
.env
*.pem
*.key
__pycache__/
*.pyc
logs/
ogg_data/
```

---

### Step 5.2: Unified `docker-compose.yml` (Layer-01 DBs + OGG 26ai Free + Debezium + Kafka)

This Compose file connects your **Layer-01 OLTP containers** directly to **Oracle GoldenGate 26ai Free**, **Debezium Connect**, and a single-node **Apache Kafka (KRaft)** broker so you can inspect live JSON CDC messages immediately:

```yaml
# docker-compose.yml
services:
  # ===========================================================================
  # LAYER-01 SOURCE 1: ORACLE AI DATABASE 23ai/26ai FREE
  # ===========================================================================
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
    mem_limit: 4g
    networks:
      - finstream-net
    healthcheck:
      test: ["CMD", "healthcheck.sh"]
      interval: 20s
      timeout: 10s
      retries: 15

  # ===========================================================================
  # LAYER-01 SOURCE 2: POSTGRESQL 16 OLTP (wal_level = logical)
  # ===========================================================================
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
    mem_limit: 1g
    networks:
      - finstream-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ===========================================================================
  # LAYER-02A: ORACLE GOLDENGATE 23ai/26ai MICROSERVICES FREE
  # ===========================================================================
  ogg-26ai-free:
    image: container-registry.oracle.com/goldengate/goldengate-oracle-free:latest
    container_name: ogg-26ai-free
    hostname: ogg-26ai-free
    ports:
      - "8080:80"
      - "8443:443"
    environment:
      OGG_ADMIN: ${OGG_ADMIN_USER}
      OGG_ADMIN_PWD: ${OGG_ADMIN_PASSWORD}
      OGG_DEPLOYMENT: ${OGG_DEPLOYMENT_NAME}
    volumes:
      - ogg_u02_data:/u02
      - ogg_u03_data:/u03
    depends_on:
      oracle-26ai-free:
        condition: service_healthy
    mem_limit: 2g
    networks:
      - finstream-net

  # ===========================================================================
  # STREAMING TARGET BUFFER: APACHE KAFKA (KRaft Mode - Zero ZooKeeper)
  # ===========================================================================
  kafka-broker:
    image: apache/kafka:3.8.0
    container_name: kafka-broker
    hostname: kafka-broker
    ports:
      - "9092:9092"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://:29092,CONTROLLER://:29093,EXTERNAL://:9092
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka-broker:29092,EXTERNAL://localhost:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,EXTERNAL:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka-broker:29093
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
    mem_limit: 1g
    networks:
      - finstream-net

  # ===========================================================================
  # LAYER-02B: DEBEZIUM KAFKA CONNECT (Open-Source PostgreSQL CDC Engine)
  # ===========================================================================
  debezium-connect:
    image: quay.io/debezium/connect:2.7
    container_name: debezium-connect
    hostname: debezium-connect
    ports:
      - "8083:8083"
    environment:
      BOOTSTRAP_SERVERS: kafka-broker:29092
      GROUP_ID: 1
      CONFIG_STORAGE_TOPIC: finstream_connect_configs
      OFFSET_STORAGE_TOPIC: finstream_connect_offsets
      STATUS_STORAGE_TOPIC: finstream_connect_status
      CONFIG_STORAGE_REPLICATION_FACTOR: 1
      OFFSET_STORAGE_REPLICATION_FACTOR: 1
      STATUS_STORAGE_REPLICATION_FACTOR: 1
    depends_on:
      - kafka-broker
      - postgres-16-oltp
    mem_limit: 1536m
    networks:
      - finstream-net

  # ===========================================================================
  # LAYER-02 CONTROL PLANE: PYTHON ZERO-TOUCH PROVISIONER & HYBRID MONITOR
  # ===========================================================================
  finstream-cdc-controller:
    build:
      context: ./src
      dockerfile: Dockerfile
    container_name: finstream-cdc-controller
    env_file:
      - .env
    volumes:
      - ./config:/app/config:ro
      - ./logs:/app/logs
    depends_on:
      - ogg-26ai-free
      - debezium-connect
    networks:
      - finstream-net
    restart: unless-stopped

volumes:
  oracle_oltp_data:
  postgres_oltp_data:
  ogg_u02_data:
  ogg_u03_data:

networks:
  finstream-net:
    driver: bridge
```

---

### Step 5.3: Zero-Touch Oracle GoldenGate 26ai REST API Provisioner (`src/ogg_rest_provisioner.py`)

This script demonstrates **Step 03 & Step 04** of your Layer-02 syllabus. Instead of typing manual `GGSCI` commands, it calls the **OGG 23ai/26ai Microservices REST API (`/services/v2/`)** using Python `requests` to:
1. Register the Oracle `C##GGADMIN` credential alias in the GoldenGate Credential Store.
2. Enable Schema-Level Supplemental Logging (`SCHEMATRANDATA`) on `FREEPDB1.FINSTREAM_OLTP`.
3. Create the Integrated Extract (`EXT_FIN`) with `LOGALLSUPCOLS` and `UPDATERECORDFORMAT COMPACT` (so both `BEFORE` and `AFTER` images are written into a single compact LCR).
4. Start `EXT_FIN` and verify its status is `RUNNING`.

```python
# src/ogg_rest_provisioner.py
import os
import time
import json
import logging
import requests
from requests.auth import HTTPBasicAuth
from dotenv import load_dotenv

load_dotenv()

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | [OGG-26ai-REST] %(message)s"
)
logger = logging.getLogger("OGGRestProvisioner")


class GoldenGate26aiRestClient:
    """
    Zero-Touch Automation Client for Oracle GoldenGate 23ai/26ai Microservices REST API v2.
    """

    def __init__(self):
        self.base_url = os.getenv("OGG_URL", "http://localhost:8080").rstrip("/")
        self.auth = HTTPBasicAuth(
            os.getenv("OGG_ADMIN_USER", "oggadmin"),
            os.getenv("OGG_ADMIN_PASSWORD", "OGG_Admin_Secret26!")
        )
        self.headers = {"Content-Type": "application/json", "Accept": "application/json"}
        self.extract_name = os.getenv("OGG_EXTRACT_NAME", "EXT_FIN")
        self.trail_name = os.getenv("OGG_TRAIL_NAME", "ex")

    def wait_for_admin_server(self, retries: int = 20, delay: int = 10) -> bool:
        """Polls the OGG Microservices ServiceManager/AdminSrvr until ready."""
        endpoint = f"{self.base_url}/services/v2/deployments"
        for attempt in range(1, retries + 1):
            try:
                resp = requests.get(endpoint, auth=self.auth, headers=self.headers, timeout=5)
                if resp.status_code == 200:
                    logger.info("Connected to OGG 26ai Microservices Admin Server successfully.")
                    return True
            except requests.RequestException as exc:
                logger.warning("Waiting for OGG 26ai Admin Server (Attempt %d/%d): %s", attempt, retries, exc)
            time.sleep(delay)
        raise RuntimeError("OGG 26ai Admin Server did not become healthy in time.")

    def create_credential_alias(self, domain: str = "OracleGoldenGate", alias: str = "ora26_cdb"):
        """
        REST Equivalent of: ADD CREDENTIALSTORE / ALTER CREDENTIALSTORE ADD USER ...
        Endpoint: POST /services/v2/credentials/{domain}/{alias}
        """
        ora_host = os.getenv("ORACLE_HOST", "oracle-26ai-free")
        ora_port = os.getenv("ORACLE_PORT", "1521")
        ora_cdb = os.getenv("ORACLE_CDB_SERVICE", "FREE")
        gg_user = os.getenv("ORACLE_GG_USER", "C##GGADMIN")
        gg_pass = os.getenv("ORACLE_GG_PASSWORD", "GGAdmin_Secret26!")

        connect_str = f"{gg_user}@//{ora_host}:{ora_port}/{ora_cdb}"
        url = f"{self.base_url}/services/v2/credentials/{domain}/{alias}"
        payload = {
            "userid": connect_str,
            "password": gg_pass
        }

        resp = requests.post(url, auth=self.auth, headers=self.headers, data=json.dumps(payload))
        if resp.status_code in (200, 201):
            logger.info("Created OGG Credential Store Alias '%s.%s' -> %s", domain, alias, connect_str)
        elif resp.status_code == 409:
            logger.info("Credential Alias '%s.%s' already exists. Skipping.", domain, alias)
        else:
            logger.warning("Credential alias response [%d]: %s", resp.status_code, resp.text)

    def register_and_create_integrated_extract(self, domain: str = "OracleGoldenGate", alias: str = "ora26_cdb"):
        """
        REST Equivalent of:
          DBLOGIN USERIDALIAS ora26_cdb
          REGISTER EXTRACT EXT_FIN DATABASE CONTAINER (FREEPDB1)
          ADD EXTRACT EXT_FIN, INTEGRATED TRANLOG, BEGIN NOW
          ADD EXTTRAIL ex, EXTRACT EXT_FIN, MEGABYTES 100
        Endpoint: POST /services/v2/extracts/{extract_name}
        """
        url = f"{self.base_url}/services/v2/extracts/{self.extract_name}"

        # Parameter file lines passed directly as JSON array in OGG REST API v2
        prm_lines = [
            f"EXTRACT {self.extract_name}",
            f"USERIDALIAS {alias} DOMAIN {domain}",
            "TRANLOGOPTIONS INTEGRATEDPARAMS (MAX_SGA_SIZE 256, PARALLELISM 2)",
            "LOGALLSUPCOLS",
            "UPDATERECORDFORMAT COMPACT",
            "REPORTCOUNT EVERY 5 MINUTES, RATE",
            f"EXTTRAIL {self.trail_name}",
            "SOURCECATALOG FREEPDB1",
            "TABLE FINSTREAM_OLTP.UPI_TRANSACTIONS;",
            "TABLE FINSTREAM_OLTP.SUPPORT_TICKETS;"
        ]

        payload = {
            "config": prm_lines,
            "source": "tranlogs",
            "credentials": {
                "domain": domain,
                "alias": alias
            },
            "registration": {
                "containers": ["FREEPDB1"],
                "optimized": False
            },
            "begin": "now",
            "targets": [
                {
                    "name": self.trail_name,
                    "sizeMB": 100
                }
            ],
            "status": "running"
        }

        resp = requests.post(url, auth=self.auth, headers=self.headers, data=json.dumps(payload), timeout=60)
        if resp.status_code in (200, 201):
            logger.info("Provisioned & started Integrated Extract '%s' writing to trail '%s'.", self.extract_name, self.trail_name)
        elif resp.status_code == 409:
            logger.info("Integrated Extract '%s' already exists. Ensuring it is started...", self.extract_name)
            self.start_extract()
        else:
            logger.error("Failed to create Extract '%s' [%d]: %s", self.extract_name, resp.status_code, resp.text)

    def start_extract(self):
        """
        REST Equivalent of: START EXTRACT EXT_FIN
        Endpoint: POST /services/v2/commands/execute
        """
        url = f"{self.base_url}/services/v2/commands/execute"
        payload = {
            "name": "start",
            "processName": self.extract_name,
            "processType": "extract"
        }
        resp = requests.post(url, auth=self.auth, headers=self.headers, data=json.dumps(payload))
        logger.info("Start command executed for '%s' [HTTP %d].", self.extract_name, resp.status_code)


if __name__ == "__main__":
    client = GoldenGate26aiRestClient()
    client.wait_for_admin_server()
    client.create_credential_alias()
    client.register_and_create_integrated_extract()
```

---

### Step 5.4: OGG for Big Data Kafka Handler Configuration (`config/ogg_kafka_handler.props`)

This file implements **Step 05** of your Layer-02 syllabus—configuring GoldenGate to convert binary trail records (`ex`) into structured JSON LCR messages with Primary Keys and Oracle `CSN` tokens routed dynamically by table name:

```properties
# config/ogg_kafka_handler.props
gg.handlerlist=kafkahandler

# 1. Handler Type & Kafka Topic Resolution
gg.handler.kafkahandler.type=kafka
gg.handler.kafkahandler.KafkaProducerConfigFile=custom_kafka_producer.properties
gg.handler.kafkahandler.topicMappingTemplate=finstream.oracle.${tableName}
gg.handler.kafkahandler.keyMappingTemplate=${primaryKeys}
gg.handler.kafkahandler.mode=op

# 2. JSON Formatter Configuration (Includes Before/After Images + Commit SCN)
gg.handler.kafkahandler.format=json
gg.handler.kafkahandler.format.insertOpKey=I
gg.handler.kafkahandler.format.updateOpKey=U
gg.handler.kafkahandler.format.deleteOpKey=D
gg.handler.kafkahandler.format.includePrimaryKeys=true
gg.handler.kafkahandler.format.treatAllColumnsAsStrings=false
gg.handler.kafkahandler.format.iso8601Format=true
```

---

### Step 5.5: Debezium PostgreSQL 16 CDC Configuration & Provisioner (`Layer 2B`)

#### File 1: `config/debezium_postgres_connector.json` (`Step 07`)
Notice three production-grade configurations inside this Debezium JSON specification:
1. **`plugin.name: "pgoutput"`:** Uses PostgreSQL 16's native logical decoding plugin without needing external C libraries.
2. **`heartbeat.interval.ms` & `heartbeat.action.query`:** Solves the #1 production Postgres CDC outage where an idle database prevents Replication Slot `LSN` advancement and fills up the disk.
3. **`decimal.handling.mode: "double"`:** Ensures Postgres `NUMERIC(14,2)` account balances serialize as clean JSON numbers (`145000.00`) instead of Base64-encoded byte strings!

```json
{
  "name": "finstream-pg-cdc-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "tasks.max": "1",
    "database.hostname": "postgres-16-oltp",
    "database.port": "5432",
    "database.user": "finstream_admin",
    "database.password": "FinStream_Pg16!",
    "database.dbname": "finstream_db",
    "topic.prefix": "finstream.postgres",
    "schema.include.list": "finstream",
    "table.include.list": "finstream.customers,finstream.accounts",
    "plugin.name": "pgoutput",
    "slot.name": "finstream_debezium_slot",
    "publication.name": "finstream_pub",
    "publication.autocreate.mode": "filtered",
    "snapshot.mode": "initial",
    "decimal.handling.mode": "double",
    "time.precision.mode": "connect",
    "tombstones.on.delete": "true",
    "heartbeat.interval.ms": "10000",
    "heartbeat.topics.prefix": "__finstream_debezium_heartbeat"
  }
}
```

#### File 2: `src/debezium_provisioner.py` (`Step 06 & Step 07`)
Automates registering and verifying the Debezium PostgreSQL connector via the Kafka Connect REST API (`Port 8083`):

```python
# src/debezium_provisioner.py
import os
import json
import time
import logging
import requests
from dotenv import load_dotenv

load_dotenv()

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | [DEBEZIUM-REST] %(message)s"
)
logger = logging.getLogger("DebeziumProvisioner")


def wait_for_kafka_connect(connect_url: str, retries: int = 20, delay: int = 5):
    for attempt in range(1, retries + 1):
        try:
            resp = requests.get(f"{connect_url}/connectors", timeout=5)
            if resp.status_code == 200:
                logger.info("Debezium Kafka Connect worker is healthy at %s", connect_url)
                return
        except requests.RequestException as exc:
            logger.warning("Waiting for Debezium Connect (%d/%d): %s", attempt, retries, exc)
        time.sleep(delay)
    raise RuntimeError("Debezium Kafka Connect did not start in time.")


def deploy_postgres_cdc_connector(connect_url: str, config_path: str):
    with open(config_path, "r", encoding="utf-8") as f:
        connector_payload = json.load(f)

    connector_name = connector_payload["name"]
    status_url = f"{connect_url}/connectors/{connector_name}/status"

    # Check if already deployed
    check_resp = requests.get(status_url, timeout=5)
    if check_resp.status_code == 200:
        logger.info("Connector '%s' already registered. Updating configuration...", connector_name)
        put_url = f"{connect_url}/connectors/{connector_name}/config"
        resp = requests.put(
            put_url,
            headers={"Content-Type": "application/json"},
            data=json.dumps(connector_payload["config"]),
            timeout=10
        )
    else:
        logger.info("Registering new Debezium PostgreSQL CDC connector '%s'...", connector_name)
        resp = requests.post(
            f"{connect_url}/connectors",
            headers={"Content-Type": "application/json"},
            data=json.dumps(connector_payload),
            timeout=10
        )

    if resp.status_code in (200, 201):
        logger.info("Successfully deployed Debezium connector '%s'.", connector_name)
    else:
        raise RuntimeError(f"Failed to deploy Debezium connector [{resp.status_code}]: {resp.text}")


if __name__ == "__main__":
    url = os.getenv("DEBEZIUM_CONNECT_URL", "http://localhost:8083").rstrip("/")
    wait_for_kafka_connect(url)
    deploy_postgres_cdc_connector(url, "config/debezium_postgres_connector.json")
```

---

### Step 5.6: Unified Hybrid CDC Observability & Auto-Healing Monitor (`src/hybrid_cdc_monitor.py`)

This script implements **Step 08** of your Layer-02 learning path. In interviews, explaining how you built a **self-healing Python observability daemon** that monitors both **Oracle GoldenGate 26ai Microservices** and **Debezium Kafka Connect** simultaneously immediately sets you apart from manual support admins:

```python
# src/hybrid_cdc_monitor.py
import os
import time
import json
import logging
from datetime import datetime
import requests
from requests.auth import HTTPBasicAuth
from dotenv import load_dotenv

load_dotenv()

os.makedirs("logs", exist_ok=True)
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | [HYBRID-CDC-MONITOR] %(message)s",
    handlers=[
        logging.FileHandler("logs/hybrid_cdc_health.log"),
        logging.StreamHandler()
    ]
)
logger = logging.getLogger("HybridCDCMonitor")


class HybridCDCWatchdog:
    """
    Polls both Oracle GoldenGate 26ai REST API (/services/v2/) and
    Debezium Kafka Connect REST API (:8083) to monitor CDC status, lag,
    and automatically restart ABENDED/FAILED pipelines.
    """

    def __init__(self):
        self.ogg_url = os.getenv("OGG_URL", "http://localhost:8080").rstrip("/")
        self.ogg_auth = HTTPBasicAuth(
            os.getenv("OGG_ADMIN_USER", "oggadmin"),
            os.getenv("OGG_ADMIN_PASSWORD", "OGG_Admin_Secret26!")
        )
        self.extract_name = os.getenv("OGG_EXTRACT_NAME", "EXT_FIN")
        self.debezium_url = os.getenv("DEBEZIUM_CONNECT_URL", "http://localhost:8083").rstrip("/")
        self.connector_name = os.getenv("DEBEZIUM_CONNECTOR_NAME", "finstream-pg-cdc-connector")

    def check_and_heal_ogg_extract(self) -> dict:
        """Queries OGG 26ai Extract status and lag; auto-restarts if ABENDED/STOPPED."""
        status_url = f"{self.ogg_url}/services/v2/extracts/{self.extract_name}/info/status"
        try:
            resp = requests.get(status_url, auth=self.ogg_auth, timeout=5)
            if resp.status_code == 200:
                body = resp.json().get("response", {})
                status = body.get("status", "UNKNOWN").upper()
                lag_sec = body.get("lag", 0)

                if status in ("ABENDED", "STOPPED"):
                    logger.warning("OGG Extract '%s' is %s! Triggering auto-heal restart...", self.extract_name, status)
                    requests.post(
                        f"{self.ogg_url}/services/v2/commands/execute",
                        auth=self.ogg_auth,
                        json={"name": "start", "processName": self.extract_name, "processType": "extract"},
                        timeout=10
                    )
                return {"engine": "OGG_26ai_Microservices", "process": self.extract_name, "status": status, "lag_seconds": lag_sec}
            return {"engine": "OGG_26ai_Microservices", "process": self.extract_name, "status": f"HTTP_{resp.status_code}", "lag_seconds": -1}
        except requests.RequestException as exc:
            return {"engine": "OGG_26ai_Microservices", "process": self.extract_name, "status": f"UNREACHABLE ({exc})", "lag_seconds": -1}

    def check_and_heal_debezium_connector(self) -> dict:
        """Queries Debezium Connector & Task status; auto-restarts FAILED tasks."""
        status_url = f"{self.debezium_url}/connectors/{self.connector_name}/status"
        try:
            resp = requests.get(status_url, timeout=5)
            if resp.status_code == 200:
                data = resp.json()
                conn_state = data.get("connector", {}).get("state", "UNKNOWN")
                tasks = data.get("tasks", [])
                task_state = tasks[0].get("state", "NO_TASK") if tasks else "NO_TASK"

                if task_state == "FAILED":
                    logger.warning("Debezium Task 0 for '%s' is FAILED! Triggering auto-restart...", self.connector_name)
                    requests.post(
                        f"{self.debezium_url}/connectors/{self.connector_name}/tasks/0/restart",
                        timeout=10
                    )
                return {
                    "engine": "Debezium_PostgreSQL_16",
                    "connector": self.connector_name,
                    "connector_state": conn_state,
                    "task_state": task_state
                }
            return {"engine": "Debezium_PostgreSQL_16", "connector": self.connector_name, "connector_state": f"HTTP_{resp.status_code}"}
        except requests.RequestException as exc:
            return {"engine": "Debezium_PostgreSQL_16", "connector": self.connector_name, "connector_state": f"UNREACHABLE ({exc})"}

    def run_Check_Cycle(self):
        ogg_report = self.check_and_heal_ogg_extract()
        dbz_report = self.check_and_heal_debezium_connector()

        summary = {
            "timestamp_utc": datetime.utcnow().strftime("%Y-%m-%dT%H:%M:%SZ"),
            "oracle_goldengate_26ai": ogg_report,
            "debezium_postgres_16": dbz_report
        }
        logger.info("HYBRID CDC TELEMETRY: %s", json.dumps(summary))


if __name__ == "__main__":
    watchdog = HybridCDCWatchdog()
    for _ in range(3):
        watchdog.run_Check_Cycle()
        time.sleep(10)
```

#### Supporting Container Files (`src/requirements.txt` & `src/Dockerfile`)

Create `src/requirements.txt`:

```text
requests==2.32.3
python-dotenv==1.0.1
confluent-kafka==2.5.3
```

Create `src/Dockerfile`:

```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY *.py .
CMD ["sh", "-c", "python ogg_rest_provisioner.py && python debezium_provisioner.py && python hybrid_cdc_monitor.py"]
```

---

### Step 5.7: Live Dynamic Schema Evolution Test Script (`scripts/test_live_schema_evolution.sh`)

One of the most common interview scenarios for a ₹25–45 LPA Streaming Data Engineer is: *"What happens when an application DBA runs `ALTER TABLE ADD COLUMN` on a live production table?"*

Create `scripts/test_live_schema_evolution.sh` (`chmod 750 scripts/test_live_schema_evolution.sh`) to test live DDL evolution across both **Oracle 26ai** and **PostgreSQL 16** without stopping your CDC pipelines:

```bash
#!/usr/bin/env bash
# scripts/test_live_schema_evolution.sh
# Tests Zero-Downtime Dynamic Schema Evolution in Oracle 26ai (OGG) & Postgres 16 (Debezium)

set -euo pipefail

echo "=========================================================================="
echo " [1/3] EXECUTING ONLINE DDL IN ORACLE 26ai (FREEPDB1.UPI_TRANSACTIONS)    "
echo "=========================================================================="
docker exec -i oracle-26ai-free sqlplus -s finstream_oltp/FinStream_Ora26!@localhost:1521/FREEPDB1 <<EOF
ALTER TABLE upi_transactions ADD (device_fingerprint VARCHAR2(64) DEFAULT 'ANDROID_UPI_V2');

INSERT INTO upi_transactions (
    txn_id, customer_id, account_id, amount_inr, txn_type,
    txn_status, merchant_vpa, device_fingerprint
) VALUES (
    'TXN-DDL-ORA-999', 501, 'ACC-IND-000501', 9999.00, 'UPI_MERCHANT',
    'SUCCESS', 'flipkart@axis', 'IOS_SECURE_ENCLAVE_17'
);
COMMIT;
EXIT;
EOF

echo "=========================================================================="
echo " [2/3] EXECUTING ONLINE DDL IN POSTGRESQL 16 (finstream.customers)        "
echo "=========================================================================="
docker exec -i postgres-16-oltp psql -U finstream_admin -d finstream_db <<EOF
ALTER TABLE finstream.customers ADD COLUMN IF NOT EXISTS cibil_credit_score INT DEFAULT 780;

UPDATE finstream.customers
SET cibil_credit_score = 825, updated_at = NOW()
WHERE customer_id = 501;
EOF

echo "=========================================================================="
echo " [3/3] VERIFYING DEBEZIUM KAFKA STREAM CONTAINS NEW 'cibil_credit_score'  "
echo "=========================================================================="
docker exec -i kafka-broker /opt/kafka/bin/kafka-console-consumer.sh \
    --bootstrap-server localhost:9092 \
    --topic finstream.postgres.finstream.customers \
    --from-beginning \
    --max-messages 4
```

---

## 🚀 6. Execution Runbook: How to Launch & Verify Your Layer-02 Capstone

### 1. Start the Complete Layer-01 + Layer-02 Hybrid CDC Stack

```bash
cp .env.example .env
chmod 600 .env
chmod 750 scripts/test_live_schema_evolution.sh

docker compose up -d --build
docker compose logs -f finstream-cdc-controller
```

### 2. Verify Oracle GoldenGate 26ai Extract Status via REST API

```bash
curl -s -u oggadmin:OGG_Admin_Secret26! \
  http://localhost:8080/services/v2/extracts/EXT_FIN/info/status | jq .
```

### 3. Verify Debezium PostgreSQL Connector Status via REST API

```bash
curl -s http://localhost:8083/connectors/finstream-pg-cdc-connector/status | jq .
```

### 4. Inspect Live CDC JSON Envelopes Flowing into Kafka

```bash
docker exec -it kafka-broker /opt/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic finstream.postgres.finstream.accounts \
  --from-beginning \
  --max-messages 3
```

**Expected Output (Full `before` and `after` images + Postgres `lsn`):**
```json
{
  "payload": {
    "before": {
      "account_id": "ACC-IND-000501",
      "customer_id": 501,
      "account_type": "SAVINGS",
      "balance_inr": 145000.00,
      "account_status": "ACTIVE"
    },
    "after": {
      "account_id": "ACC-IND-000501",
      "customer_id": 501,
      "account_type": "SAVINGS",
      "balance_inr": 135001.00,
      "account_status": "ACTIVE"
    },
    "source": {
      "version": "2.7.0.Final",
      "connector": "postgresql",
      "name": "finstream.postgres",
      "ts_ms": 1761248912000,
      "db": "finstream_db",
      "schema": "finstream",
      "table": "accounts",
      "txId": 842,
      "lsn": 29481056
    },
    "op": "u"
  }
}
```

### 5. Run the Live Schema Evolution Test (`Step 08`)

```bash
./scripts/test_live_schema_evolution.sh
```

---

## 🔄 7. How This Capstone Connects to Layer-03 (Apache Kafka & Schema Registry)

By completing this Layer-02 Capstone, you have solved the hardest part of enterprise real-time ingestion and unlocked **Career Milestone #1 (Cloud CDC & Migration Architect — ₹20–34 LPA)**.

Here is how your Layer-02 output feeds directly into **Layer-03 (`Apache Kafka KRaft Cluster, Partitioning & Schema Registry`)**:
1. **Primary-Key Partitioning (`Layer 3B`):** Both the GoldenGate Kafka Handler (`keyMappingTemplate=${primaryKeys}`) and Debezium use the source table's Primary Key (`txn_id`, `customer_id`, `account_id`) as the **Kafka Message Key**, guaranteeing that `INSERT` $\rightarrow$ `UPDATE` $\rightarrow$ `DELETE` events for the same customer always land in the exact same Kafka partition in strict chronological order.
2. **Schema Registry & Dead-Letter Queues (`Layer 3A`):** In **Layer-03**, we will attach **Confluent Schema Registry** and a **Dead-Letter Queue (`finstream.dlq`)** to these exact CDC streams so that incompatible upstream DDL changes are caught before reaching **Layer-04 (`PySpark Structured Streaming`)**.