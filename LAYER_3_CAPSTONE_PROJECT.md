# 🏆 Layer-03 Master Capstone Project: `FinStream-AI Event Backbone`

### Schema-Governed, Primary-Key Partitioned Apache Kafka (KRaft) CDC Event Backbone with Dead-Letter Queue Routing

![Layer-3 Master Capstone](https://img.shields.io/badge/LAYER--3-MASTER%20CAPSTONE-2ea44f?style=for-the-badge&labelColor=555555)
![Stack](https://img.shields.io/badge/STACK-APACHE%20KAFKA%20(KRAFT)%20%7C%20SCHEMA%20REGISTRY%20%7C%20PYTHON-007ec6?style=for-the-badge&labelColor=555555)
![Handoff Ready](https://img.shields.io/badge/HANDOFF%20READY-LAYER--4%20PYSPARK%20STRUCTURED%20STREAMING-e05d44?style=for-the-badge&labelColor=555555)

---

> **Phase II — Layer-03 Deliverable:** Decouples your real-time Change Data Capture (CDC) producers in **Layer-02 (`Oracle GoldenGate 26ai Microservices` & `Debezium`)** from downstream analytical & AI consumers by introducing a high-throughput **Apache Kafka (KRaft Mode)** streaming backbone and **Confluent Schema Registry**.
> * **Sub-Layer 3A (Schema Registry):** Enforces `BACKWARD` compatibility contracts so source `ALTER TABLE` DDL changes evolve seamlessly while corrupted/breaking payloads are quarantined into a Dead-Letter Queue (`finstream.cdc.dlq`) before they can crash downstream pipelines[cite: 2].
> * **Sub-Layer 3B (Broker & Primary-Key Partitions):** Routes every Oracle and PostgreSQL CDC event by hashing its Primary Key (`txn_id`, `ticket_id`, `customer_id`, `account_id`) across 3 partitions—guaranteeing that `INSERT ➔ UPDATE ➔ DELETE` lifecycle events for the same entity stay in 100% strict chronological (`SCN`/`LSN`) order[cite: 2].

---

## 🏗️ 1. End-to-End Architecture: Connecting Layer-02 ➔ Layer-03 ➔ Layer-04

```text
   [ INPUT FROM LAYER-02: REAL-TIME HYBRID CDC INGESTION HUB ]
   ├── Path 2A: Oracle GoldenGate 26ai Microservices (UPI_TRANSACTIONS, SUPPORT_TICKETS)
   └── Path 2B: Debezium Kafka Connect (finstream.customers, finstream.accounts)
                                         │
                                         ▼ (Pushes Real-Time JSON/Avro LCR Events)
==================================================================================================
                     DOCKER BRIDGE NETWORK: finstream-net (LAYER-03)
==================================================================================================
                                         │
        ┌────────────────────────────────┴────────────────────────────────┐
        ▼ (Step 1: Validate Schema ID)                                    ▼ (Step 2: Route by PK Hash)
+-----------------------------------------------+   +--------------------------------------------+
| SUB-LAYER 3A: CONFLUENT SCHEMA REGISTRY       |   | SUB-LAYER 3B: APACHE KAFKA (KRAFT BROKER)  |
| Container: finstream-schema-registry (:8081)  |   | Container: finstream-kafka-kraft (:9092)   |
|-----------------------------------------------|   |--------------------------------------------|
| • Enforces BACKWARD Compatibility Rules       |   | • Partitioned Topics (3 Partitions Each):  |
| • Versioned Subjects:                         |   |   1. finstream.oracle.upi_transactions     |
|   - finstream.oracle.upi_transactions-value   |   |   2. finstream.oracle.support_tickets      |
|   - finstream.oracle.support_tickets-value    |   |   3. finstream.postgres.customers          |
|   - finstream.postgres.customers-value        |   |   4. finstream.postgres.accounts           |
|   - finstream.postgres.accounts-value         |   | • Key Hashing: hash(PK) % 3 ➔ Strict Order |
| • Auto-blocks breaking DDL changes (HTTP 409) |   | • Dead-Letter Queue: finstream.cdc.dlq     |
+-----------------------+-----------------------+   +---------------------+----------------------+
                        │                                                 │
                        └────────────────────────┬────────────────────────┘
                                                 ▼
        +--------------------------------------------------------------------------------+
        | CONTAINER: finstream-kafka-verifier (Python 3.12 + confluent-kafka)            |
        | • Verifies per-partition SCN/LSN monotonic ordering across I/U/D operations    |
        | • Quarantines malformed poison-pill records into finstream.cdc.dlq             |
        | • Exposes real-time Consumer Group lag & partition offset telemetry            |
        +----------------------------------------+---------------------------------------+
                                                 │
=================================================│================================================
                                                 ▼ (Durable, Ordered, Schema-Validated Streams)
      [ OUTPUT TO LAYER-04: PYSPARK STRUCTURED STREAMING (SCN Deduplication & PII Masking) ]
```

---

## 📂 2. Repository Folder Structure

Create this directory layout inside your GitHub repository[cite: 2]:

```text
finstream-layer3-kafka-backbone/
├── README.md                                   # This master documentation file
├── .env.example                                # Broker, Schema Registry & Topic config
├── .gitignore                                  # Excludes .env, logs, and local volumes
├── docker-compose.yml                          # Kafka (KRaft), Schema Registry, Kafka UI & Verifier
├── schemas/
│   ├── upi_transactions_v1.json                # Initial v1 JSON Schema for Oracle UPI CDC
│   ├── upi_transactions_v2_evolved.json        # Evolved v2 Schema (adds optional risk_score column)
│   └── upi_transactions_breaking.json          # Breaking Schema (used to test 3A protection)
├── scripts/
│   ├── init_kafka_topics.sh                    # Creates 3-partition CDC topics + DLQ topic
│   ├── register_and_evolve_schemas.py          # Automates Layer 3A Schema Registry & DDL tests
│   └── check_kafka_compaction.sh               # Layer 0A Cron-ready broker health & compaction check
└── src/
    ├── Dockerfile                              # Python 3.12 streaming verifier image
    ├── requirements.txt                        # confluent-kafka, jsonschema, requests, pydantic
    └── cdc_stream_router_and_dlq.py            # Simulates/Verifies PK partitioning, SCN order & DLQ
```

---

## ⚙️ 3. Complete Implementation Code

### Step 3.1: `.env.example` & `.gitignore`

Copy `.env.example` to `.env` before starting the cluster (`cp .env.example .env`):

```ini
# .env.example
# --- Apache Kafka KRaft Broker (ZooKeeper-Less) ---
KAFKA_CLUSTER_ID=FinStreamAIKafkaKRaft01
KAFKA_INTERNAL_BOOTSTRAP=finstream-kafka-kraft:29092
KAFKA_EXTERNAL_BOOTSTRAP=localhost:9092

# --- Confluent Schema Registry (Layer 3A) ---
SCHEMA_REGISTRY_URL=http://finstream-schema-registry:8081
SCHEMA_REGISTRY_EXTERNAL_URL=http://localhost:8081

# --- Partitioned CDC Topics (Layer 3B) ---
TOPIC_ORA_TXNS=finstream.oracle.upi_transactions
TOPIC_ORA_TICKETS=finstream.oracle.support_tickets
TOPIC_PG_CUSTOMERS=finstream.postgres.customers
TOPIC_PG_ACCOUNTS=finstream.postgres.accounts
TOPIC_CDC_DLQ=finstream.cdc.dlq

# --- Consumer Group for Layer-3 Verification ---
KAFKA_VERIFY_GROUP=cg-finstream-layer3-verifier
```

Create `.gitignore`:

```gitignore
# .gitignore
.env
__pycache__/
*.pyc
kafka_kraft_data/
logs/
```

---

### Step 3.2: `docker-compose.yml` (Kafka KRaft + Schema Registry + Kafka UI)

> **100% Free Local Lab Stack:** Runs modern **Apache Kafka in KRaft mode** (eliminating heavy ZooKeeper containers), **Confluent Schema Registry** (`Layer 3A`), and **Kafka UI** (`Port 8085`) on the shared `finstream-net` bridge network[cite: 2].

```yaml
# docker-compose.yml
version: "3.9"

services:
  # ---------------------------------------------------------------------------
  # 1. SUB-LAYER 3B: APACHE KAFKA IN KRAFT MODE (ZooKeeper-Less Broker/Controller)
  # ---------------------------------------------------------------------------
  finstream-kafka-kraft:
    image: confluentinc/cp-kafka:7.7.1
    container_name: finstream-kafka-kraft
    hostname: finstream-kafka-kraft
    ports:
      - "9092:9092"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: "CONTROLLER:PLAINTEXT,INTERNAL:PLAINTEXT,EXTERNAL:PLAINTEXT"
      KAFKA_ADVERTISED_LISTENERS: "INTERNAL://finstream-kafka-kraft:29092,EXTERNAL://localhost:9092"
      KAFKA_PROCESS_ROLES: "broker,controller"
      KAFKA_CONTROLLER_QUORUM_VOTERS: "1@finstream-kafka-kraft:29093"
      KAFKA_LISTENERS: "INTERNAL://0.0.0.0:29092,CONTROLLER://0.0.0.0:29093,EXTERNAL://0.0.0.0:9092"
      KAFKA_INTER_BROKER_LISTENER_NAME: "INTERNAL"
      KAFKA_CONTROLLER_LISTENER_NAMES: "CONTROLLER"
      CLUSTER_ID: "${KAFKA_CLUSTER_ID}"
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      KAFKA_LOG_RETENTION_HOURS: 168
      KAFKA_LOG_CLEANUP_POLICY: "delete"
    volumes:
      - kafka_kraft_data:/var/lib/kafka/data
      - ./scripts:/opt/kafka/scripts:ro
    mem_limit: 1536m
    networks:
      - finstream-net
    healthcheck:
      test: ["CMD-SHELL", "kafka-topics --bootstrap-server localhost:9092 --list || exit 1"]
      interval: 15s
      timeout: 10s
      retries: 10

  # ---------------------------------------------------------------------------
  # 2. SUB-LAYER 3A: CONFLUENT SCHEMA REGISTRY (DDL & Schema Governance)
  # ---------------------------------------------------------------------------
  finstream-schema-registry:
    image: confluentinc/cp-schema-registry:7.7.1
    container_name: finstream-schema-registry
    hostname: finstream-schema-registry
    ports:
      - "8081:8081"
    environment:
      SCHEMA_REGISTRY_HOST_NAME: finstream-schema-registry
      SCHEMA_REGISTRY_KAFKASTORE_BOOTSTRAP_SERVERS: "finstream-kafka-kraft:29092"
      SCHEMA_REGISTRY_LISTENERS: "[http://0.0.0.0:8081](http://0.0.0.0:8081)"
      SCHEMA_REGISTRY_SCHEMA_COMPATIBILITY_LEVEL: "BACKWARD"
    depends_on:
      finstream-kafka-kraft:
        condition: service_healthy
    mem_limit: 768m
    networks:
      - finstream-net
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://localhost:8081/subjects || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 10

  # ---------------------------------------------------------------------------
  # 3. KAFKA UI DASHBOARD (Visual Inspection of Partitions, Offsets & Schemas)
  # ---------------------------------------------------------------------------
  finstream-kafka-ui:
    image: provectuslabs/kafka-ui:latest
    container_name: finstream-kafka-ui
    ports:
      - "8085:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: "FinStream-AI-KRaft-Cluster"
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: "finstream-kafka-kraft:29092"
      KAFKA_CLUSTERS_0_SCHEMAREGISTRY: "http://finstream-schema-registry:8081"
    depends_on:
      finstream-schema-registry:
        condition: service_healthy
    mem_limit: 512m
    networks:
      - finstream-net

  # ---------------------------------------------------------------------------
  # 4. LAYER-03 PYTHON STREAM ROUTER, PK ORDERING VERIFIER & DLQ ENGINE
  # ---------------------------------------------------------------------------
  finstream-kafka-verifier:
    build:
      context: ./src
      dockerfile: Dockerfile
    container_name: finstream-kafka-verifier
    env_file:
      - .env
    volumes:
      - ./schemas:/app/schemas:ro
    depends_on:
      finstream-schema-registry:
        condition: service_healthy
    networks:
      - finstream-net
    restart: unless-stopped

volumes:
  kafka_kraft_data:

networks:
  finstream-net:
    driver: bridge
```

---

### Step 3.3: Topic Provisioning Script (`scripts/init_kafka_topics.sh`)

Creates the 4 primary-key-partitioned CDC topics (`3 Partitions` each so parallel PySpark executors in Layer-04 can read concurrently while preserving per-key ordering) plus the Dead-Letter Queue topic[cite: 2]:

```bash
#!/bin/bash
# scripts/init_kafka_topics.sh
# Secure permissions per Layer-0A standard: chmod 750 scripts/init_kafka_topics.sh
set -e

BOOTSTRAP="finstream-kafka-kraft:29092"

echo "=================================================================="
echo " PROVISIONING LAYER-3B PARTITIONED CDC TOPICS & DEAD-LETTER QUEUE "
echo "=================================================================="

CDC_TOPICS=(
  "finstream.oracle.upi_transactions"
  "finstream.oracle.support_tickets"
  "finstream.postgres.customers"
  "finstream.postgres.accounts"
)

for TOPIC in "${CDC_TOPICS[@]}"; do
  docker exec finstream-kafka-kraft kafka-topics \
    --bootstrap-server "${BOOTSTRAP}" \
    --create --if-not-exists \
    --topic "${TOPIC}" \
    --partitions 3 \
    --replication-factor 1 \
    --config cleanup.policy=delete,compact \
    --config retention.ms=604800000
  echo "[OK] Created 3-Partition CDC Topic: ${TOPIC}"
done

# Create Dead-Letter Queue (DLQ) Topic for Schema-Violating / Poison-Pill Records
docker exec finstream-kafka-kraft kafka-topics \
  --bootstrap-server "${BOOTSTRAP}" \
  --create --if-not-exists \
  --topic "finstream.cdc.dlq" \
  --partitions 1 \
  --replication-factor 1 \
  --config retention.ms=1209600000

echo "[OK] Created Dead-Letter Queue Topic: finstream.cdc.dlq"
echo "=================================================================="
docker exec finstream-kafka-kraft kafka-topics --bootstrap-server "${BOOTSTRAP}" --list
```

---

### Step 3.4: Sub-Layer 3A — Schema Contracts & Evolution (`schemas/` & `scripts/`)

#### File 1: `schemas/upi_transactions_v1.json` (Initial GoldenGate CDC Contract)
```json
{
  "$schema": "[http://json-schema.org/draft-07/schema#](http://json-schema.org/draft-07/schema#)",
  "title": "OracleGoldenGateUpiTransactionCDC",
  "type": "object",
  "required": ["table", "op_type", "scn", "txn_id", "customer_id", "amount_inr", "txn_status"],
  "properties": {
    "table":       {"type": "string"},
    "op_type":     {"type": "string", "enum": ["I", "U", "D"]},
    "scn":         {"type": "integer"},
    "op_ts":       {"type": "string"},
    "txn_id":      {"type": "string"},
    "customer_id": {"type": "integer"},
    "account_id":  {"type": "string"},
    "amount_inr":  {"type": "number"},
    "txn_status":  {"type": "string"},
    "kyc_ref":     {"type": "string", "default": "[Aadhaar Redacted]"}
  },
  "additionalProperties": false
}
```

#### File 2: `schemas/upi_transactions_v2_evolved.json` (Safe `ALTER TABLE ADD risk_score` Evolution)
```json
{
  "$schema": "[http://json-schema.org/draft-07/schema#](http://json-schema.org/draft-07/schema#)",
  "title": "OracleGoldenGateUpiTransactionCDC",
  "type": "object",
  "required": ["table", "op_type", "scn", "txn_id", "customer_id", "amount_inr", "txn_status"],
  "properties": {
    "table":       {"type": "string"},
    "op_type":     {"type": "string", "enum": ["I", "U", "D"]},
    "scn":         {"type": "integer"},
    "op_ts":       {"type": "string"},
    "txn_id":      {"type": "string"},
    "customer_id": {"type": "integer"},
    "account_id":  {"type": "string"},
    "amount_inr":  {"type": "number"},
    "txn_status":  {"type": "string"},
    "kyc_ref":     {"type": "string", "default": "[Aadhaar Redacted]"},
    "risk_score":  {"type": ["integer", "null"], "default": null}
  },
  "additionalProperties": false
}
```

#### File 3: `scripts/register_and_evolve_schemas.py`
Automates registering `v1` in Confluent Schema Registry (`Port 8081`), verifies `BACKWARD` compatibility for `v2` (`risk_score` column added in Oracle 26ai), and demonstrates how Schema Registry protects downstream pipelines[cite: 2]:

```python
# scripts/register_and_evolve_schemas.py
import json
import requests

REGISTRY_URL = "http://localhost:8081"
SUBJECT = "finstream.oracle.upi_transactions-value"

def register_schema(schema_path: str, label: str):
    with open(schema_path, "r", encoding="utf-8") as f:
        raw_schema = json.load(f)

    payload = {
        "schemaType": "JSON",
        "schema": json.dumps(raw_schema)
    }
    headers = {"Content-Type": "application/vnd.schemaregistry.v1+json"}

    # 1. Check compatibility if subject already exists
    comp_url = f"{REGISTRY_URL}/compatibility/subjects/{SUBJECT}/versions/latest"
    comp_resp = requests.post(comp_url, headers=headers, json=payload, timeout=10)
    if comp_resp.status_code == 200:
        is_compat = comp_resp.json().get("is_compatible", False)
        print(f"[{label}] Compatibility Check against latest version: is_compatible={is_compat}")
        if not is_compat:
            print(f"[{label}] BLOCKED BY SCHEMA REGISTRY! Downstream PySpark pipeline protected.")
            return

    # 2. Register new version
    reg_url = f"{REGISTRY_URL}/subjects/{SUBJECT}/versions"
    reg_resp = requests.post(reg_url, headers=headers, json=payload, timeout=10)
    reg_resp.raise_for_status()
    schema_id = reg_resp.json()["id"]
    print(f"[{label}] Successfully registered under '{SUBJECT}' -> Global Schema ID: {schema_id}")

if __name__ == "__main__":
    print("=== LAYER-3A: CONFLUENT SCHEMA REGISTRY GOVERNANCE TEST ===")
    register_schema("schemas/upi_transactions_v1.json", "V1-INITIAL")
    register_schema("schemas/upi_transactions_v2_evolved.json", "V2-DDL-EVOLVED (Added risk_score)")
```

---

### Step 3.5: Sub-Layer 3B — Primary-Key Partitioning, Ordering Verifier & DLQ Router (`src/`)

#### File 1: `src/requirements.txt`
```text
confluent-kafka==2.5.3
jsonschema==4.23.0
requests==2.32.3
pydantic==2.9.2
```

#### File 2: `src/Dockerfile`
```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY cdc_stream_router_and_dlq.py .
CMD ["python", "-u", "cdc_stream_router_and_dlq.py"]
```

#### File 3: `src/cdc_stream_router_and_dlq.py`
This production script demonstrates and validates the core guarantees of **Layer-03**[cite: 2]:
1. **Primary-Key Partition Routing (`Layer 3B`):** Produces rapid `INSERT ('I') ➔ UPDATE ('U') ➔ DELETE ('D')` GoldenGate/Debezium lifecycle events keyed by `txn_id` and proves that every event for the same `txn_id` lands in the **exact same partition** in monotonic `SCN` order[cite: 2].
2. **Schema Validation & Dead-Letter Queue (`Layer 3A`):** Validates incoming CDC messages against the active JSON Schema contract and routes any corrupted/schema-violating message directly into `finstream.cdc.dlq` with diagnostic headers (`__dlq_reason`, `__source_topic`, `__source_partition`, `__source_offset`) so the stream never halts[cite: 2].

```python
# src/cdc_stream_router_and_dlq.py
import os
import json
import time
import logging
from datetime import datetime, timezone
from jsonschema import validate, ValidationError
from confluent_kafka import Producer, Consumer, KafkaError

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s"
)

BOOTSTRAP = os.getenv("KAFKA_INTERNAL_BOOTSTRAP", "finstream-kafka-kraft:29092")
TOPIC_TXNS = os.getenv("TOPIC_ORA_TXNS", "finstream.oracle.upi_transactions")
TOPIC_DLQ = os.getenv("TOPIC_CDC_DLQ", "finstream.cdc.dlq")
GROUP_ID = os.getenv("KAFKA_VERIFY_GROUP", "cg-finstream-layer3-verifier")

with open("/app/schemas/upi_transactions_v2_evolved.json", "r", encoding="utf-8") as f:
    ACTIVE_SCHEMA = json.load(f)


def delivery_callback(err, msg):
    if err is not None:
        logging.error(f"Delivery failed for key {msg.key()}: {err}")
    else:
        logging.info(
            f"[PRODUCED] Topic={msg.topic()} | Key={msg.key().decode('utf-8')} "
            f"-> Partition={msg.partition()} | Offset={msg.offset()}"
        )


def produce_cdc_lifecycle_and_poison_pill(producer: Producer, base_scn: int):
    """
    Produces a realistic 3-step GoldenGate CDC lifecycle (I -> U -> D) for the same
    Primary Key (txn_id) plus 1 intentional schema-breaking poison pill to test DLQ.
    """
    txn_id = f"TXN-PK-{base_scn}"
    lifecycle_events = [
        {
            "table": "FINSTREAM_OLTP.UPI_TRANSACTIONS",
            "op_type": "I",
            "scn": base_scn + 1,
            "op_ts": datetime.now(timezone.utc).isoformat(),
            "txn_id": txn_id,
            "customer_id": 501,
            "account_id": "ACC-IND-000501",
            "amount_inr": 12500.00,
            "txn_status": "PENDING",
            "kyc_ref": "[Aadhaar Redacted]",
            "risk_score": 12
        },
        {
            "table": "FINSTREAM_OLTP.UPI_TRANSACTIONS",
            "op_type": "U",
            "scn": base_scn + 2,
            "op_ts": datetime.now(timezone.utc).isoformat(),
            "txn_id": txn_id,
            "customer_id": 501,
            "account_id": "ACC-IND-000501",
            "amount_inr": 12500.00,
            "txn_status": "REFUNDED",
            "kyc_ref": "[Aadhaar Redacted]",
            "risk_score": 5
        },
        {
            "table": "FINSTREAM_OLTP.UPI_TRANSACTIONS",
            "op_type": "D",
            "scn": base_scn + 3,
            "op_ts": datetime.now(timezone.utc).isoformat(),
            "txn_id": txn_id,
            "customer_id": 501,
            "account_id": "ACC-IND-000501",
            "amount_inr": 12500.00,
            "txn_status": "PURGED",
            "kyc_ref": "[Aadhaar Redacted]",
            "risk_score": None
        }
    ]

    # Produce ordered lifecycle using txn_id as the Kafka Partition Key (Layer 3B)
    for event in lifecycle_events:
        producer.produce(
            topic=TOPIC_TXNS,
            key=txn_id.encode("utf-8"),
            value=json.dumps(event).encode("utf-8"),
            callback=delivery_callback
        )

    # Inject 1 malformed CDC event (amount_inr is a string instead of number)
    corrupted_event = {
        "table": "FINSTREAM_OLTP.UPI_TRANSACTIONS",
        "op_type": "I",
        "scn": base_scn + 4,
        "txn_id": f"TXN-BAD-{base_scn}",
        "customer_id": 502,
        "amount_inr": "INVALID_AMOUNT_STRING",
        "txn_status": "FAILED"
    }
    producer.produce(
        topic=TOPIC_TXNS,
        key=f"TXN-BAD-{base_scn}".encode("utf-8"),
        value=json.dumps(corrupted_event).encode("utf-8"),
        callback=delivery_callback
    )
    producer.flush()


def verify_and_route_stream(consumer: Consumer, producer: Producer):
    """
    Consumes CDC events, verifies strict SCN ordering per Primary Key,
    and routes schema-violating messages to finstream.cdc.dlq.
    """
    last_scn_by_key = {}

    while True:
        msg = consumer.poll(timeout=2.0)
        if msg is None:
            break
        if msg.error():
            if msg.error().code() != KafkaError._PARTITION_EOF:
                logging.error(f"Consumer error: {msg.error()}")
            continue

        key_str = msg.key().decode("utf-8") if msg.key() else "NULL_KEY"
        raw_val = msg.value().decode("utf-8")

        try:
            payload = json.loads(raw_val)
            # Layer 3A Validation: Enforce JSON Schema contract
            validate(instance=payload, schema=ACTIVE_SCHEMA)

            # Layer 3B Verification: Prove monotonic SCN ordering per Primary Key
            curr_scn = payload["scn"]
            prev_scn = last_scn_by_key.get(key_str, -1)
            assert curr_scn > prev_scn, f"Out-of-order SCN detected for {key_str}!"
            last_scn_by_key[key_str] = curr_scn

            logging.info(
                f"[VERIFIED VALID CDC] Key={key_str} | Op={payload['op_type']} | "
                f"SCN={curr_scn} | Status={payload['txn_status']} | "
                f"Partition={msg.partition()} | Offset={msg.offset()}"
            )
            # Manual commit only after validation succeeds
            consumer.commit(message=msg, asynchronous=False)

        except (ValidationError, json.JSONDecodeError, AssertionError) as err:
            error_reason = str(err).splitlines()[0]
            logging.warning(
                f"[SCHEMA VIOLATION -> ROUTING TO DLQ] Key={key_str} | "
                f"Partition={msg.partition()} | Offset={msg.offset()} | Reason={error_reason}"
            )
            producer.produce(
                topic=TOPIC_DLQ,
                key=key_str.encode("utf-8"),
                value=raw_val.encode("utf-8"),
                headers=[
                    ("__dlq_reason", error_reason.encode("utf-8")),
                    ("__source_topic", msg.topic().encode("utf-8")),
                    ("__source_partition", str(msg.partition()).encode("utf-8")),
                    ("__source_offset", str(msg.offset()).encode("utf-8")),
                ]
            )
            producer.flush()
            consumer.commit(message=msg, asynchronous=False)


def main():
    logging.info("Starting Layer-03 Schema-Governed Kafka Router & PK Ordering Verifier...")
    producer = Producer({"bootstrap.servers": BOOTSTRAP, "enable.idempotence": True, "acks": "all"})
    consumer = Consumer({
        "bootstrap.servers": BOOTSTRAP,
        "group.id": GROUP_ID,
        "auto.offset.reset": "earliest",
        "enable.auto.commit": False
    })
    consumer.subscribe([TOPIC_TXNS])

    base_scn = 9500100
    while True:
        produce_cdc_lifecycle_and_poison_pill(producer, base_scn)
        verify_and_route_stream(consumer, producer)
        base_scn += 10
        time.sleep(6)


if __name__ == "__main__":
    main()
```

---

### Step 3.6: Automated Broker & Compaction Health Script (`scripts/check_kafka_compaction.sh`)

Applies your **Layer-0A Linux & Cron** operational skills[cite: 4]—securing the script with octal permissions (`chmod 750`) and scheduling it via `crontab` (`*/30 * * * 1-5`) to log broker partition health and consumer lag to `/var/log/kafka_compaction.log`[cite: 4]:

```bash
#!/bin/bash
# scripts/check_kafka_compaction.sh
# Layer-0A Permission Standard: chmod 750 scripts/check_kafka_compaction.sh
# Crontab Schedule (Every 30 mins Mon-Fri):
# */30 * * * 1-5 /opt/kafka/scripts/check_kafka_compaction.sh >> /var/log/kafka_compaction.log 2>&1

set -e
BOOTSTRAP="finstream-kafka-kraft:29092"
TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

echo "[${TIMESTAMP}] === STARTING KAFKA BROKER, COMPACTION & CONSUMER LAG AUDIT ==="

echo "[1/2] Inspecting Topic Partition Policies & Under-Replicated Partitions:"
docker exec finstream-kafka-kraft kafka-topics \
  --bootstrap-server "${BOOTSTRAP}" \
  --describe \
  --topic "finstream.oracle.upi_transactions"

echo "[2/2] Auditing Consumer Group Offset Lag (cg-finstream-layer3-verifier):"
docker exec finstream-kafka-kraft kafka-consumer-groups \
  --bootstrap-server "${BOOTSTRAP}" \
  --describe \
  --group "cg-finstream-layer3-verifier"

echo "[${TIMESTAMP}] === KAFKA AUDIT COMPLETE ==="
```

---

## 🚀 4. Step-by-Step Execution & Verification Runbook

1. **Initialize Environment & Apply Linux Permissions[cite: 4]:**
   ```bash
   cp .env.example .env
   chmod 750 scripts/init_kafka_topics.sh scripts/check_kafka_compaction.sh
   ```

2. **Launch the Kafka KRaft + Schema Registry + Verifier Cluster[cite: 2]:**
   ```bash
   docker compose up -d --build
   ```

3. **Provision the 3-Partition CDC Topics & Dead-Letter Queue[cite: 2]:**
   ```bash
   ./scripts/init_kafka_topics.sh
   ```

4. **Test Sub-Layer 3A Schema Registration & `BACKWARD` DDL Evolution[cite: 2]:**
   ```bash
   python3 scripts/register_and_evolve_schemas.py
   ```
   * **Expected Output:** Registers `V1-INITIAL` (Schema ID `1`) and confirms `is_compatible=True` for `V2-DDL-EVOLVED` (Schema ID `2` with `risk_score`).

5. **Inspect Sub-Layer 3B Primary-Key Partitioning & DLQ Quarantine Live[cite: 2]:**
   ```bash
   docker logs -f finstream-kafka-verifier
   ```
   * **Expected Output:**
     * Every `I ➔ U ➔ D` event for the same `TXN-PK-*` key lands in the **exact same partition** with strictly increasing `SCN`s[cite: 2].
     * Every corrupted `TXN-BAD-*` event is automatically caught by JSON Schema validation and routed to `finstream.cdc.dlq` with diagnostic error headers.
   * Open **Kafka UI** at `http://localhost:8085` to visually inspect the 3 partitions, Schema Registry subjects, and Dead-Letter Queue messages!
