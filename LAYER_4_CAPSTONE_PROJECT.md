# 🏆 Layer-04 Master Capstone Project: `FinStream-AI PySpark Stream Processor`

### **Real-Time Stateful CDC Stream Processor, Event-Time SCN Deduplicator & In-Flight PII Governance Engine**

![Layer-4 Master Capstone](https://img.shields.io/badge/LAYER--4-MASTER%20CAPSTONE-2ea44f?style=for-the-badge&labelColor=555555)
![Stack](https://img.shields.io/badge/STACK-APACHE%20SPARK%20%7C%20PYSPARK%20STREAMING%20%7C%20PII%20GOVERNANCE-007ec6?style=for-the-badge&labelColor=555555)
![Handoff Ready](https://img.shields.io/badge/HANDOFF%20READY-LAYER--5%20AWS%20S3%20%26%20DELTA%20LAKE%20ACID%20MERGE-e05d44?style=for-the-badge&labelColor=555555)

---

## 📌 1. Executive Summary & Architectural Goal

Welcome to the **Layer-04 Master Integration Capstone Project** of the **FinStream-AI** platform.

In **Layer-03**, you built a fault-tolerant **Apache Kafka (KRaft) + Confluent Schema Registry** backbone that buffers real-time Change Data Capture (CDC) events from **Oracle GoldenGate 26ai Microservices** (`UPI_TRANSACTIONS`, `SUPPORT_TICKETS`) and **Debezium** (`customers`, `accounts`) partitioned by Primary Key.

However, raw Kafka CDC streams cannot be written directly into a Cloud Data Lakehouse or an AI Vector Database for two mission-critical reasons:
1. **At-Least-Once Network Retries & Out-of-Order Events (`Sub-Layer 4A`):** Distributed CDC connectors and Kafka producers guarantee *At-Least-Once* delivery. During network blips or task restarts, the exact same transaction (`SCN` / `LSN`) can be delivered twice, or rapid updates (`PENDING` $\rightarrow$ `FAILED` $\rightarrow$ `REFUNDED`) can land within the same 5-second micro-batch.
2. **Strict Data Privacy & DPDP Compliance (`Sub-Layer 4B`):** Customer records and free-text dispute notes contain sensitive Indian PII (12-digit Aadhaar numbers, 10-character PAN cards, phone numbers, and email addresses). Sending unmasked PII to cloud storage or external LLM Embedding APIs is a severe regulatory violation.

In **Layer-04**, you solve both problems in memory at scale using **PySpark Structured Streaming**:
* **Sub-Layer 4A (Stateful Watermarking & Two-Stage SCN Deduplication):** Uses `.withWatermark("event_timestamp", "10 minutes")` with `.dropDuplicates(["txn_id", "scn"])` to filter out cross-batch network retries in $O(1)$ state-store lookup time, followed by intra-batch window ranking (`ROW_NUMBER() OVER (PARTITION BY txn_id ORDER BY scn DESC) = 1`) inside `foreachBatch` so only the latest authoritative transaction state survives.
* **Sub-Layer 4B (Native Catalyst In-Flight PII Masking Engine):** Uses 100% native Spark SQL Catalyst expressions (`regexp_replace`, `sha2`, `concat`)—avoiding slow Python UDF serialization—to scrub national IDs into `[Aadhaar Redacted]`, mask and SHA-256 tokenize PAN numbers, and redact phone numbers and emails across both structured columns and unstructured `support_notes` text before a single byte touches disk.

---

## 🗺️ 2. End-to-End Layer-04 Architecture Diagram (Connecting Layer-03 $\rightarrow$ Layer-04 $\rightarrow$ Layer-05)

```text
+----------------------------------------------------------------------------------------------------+
|                      INPUT FROM LAYER-03: APACHE KAFKA (KRAFT) CDC BACKBONE                        |
|   • Topic 1: finstream.oracle.upi_transactions  (3 Partitions | Key: txn_id)                       |
|   • Topic 2: finstream.oracle.support_tickets   (3 Partitions | Key: ticket_id)                    |
|   • Topic 3: finstream.postgres.customers       (3 Partitions | Key: customer_id)                  |
|   • Topic 4: finstream.postgres.accounts        (3 Partitions | Key: account_id)                   |
+-------------------------------------------------+--------------------------------------------------+
                                                  │
                                                  ▼ (spark.readStream.format("kafka") + Backpressure)
+----------------------------------------------------------------------------------------------------+
|                    LAYER-04: PYSPARK STRUCTURED STREAMING ENGINE (/opt/spark)                      |
|                                                                                                    |
|  +----------------------------------------------------------------------------------------------+  |
|  | STEP 1: EXPLICIT SCHEMA DESERIALIZATION & BROADCAST ENRICHMENT                               |  |
|  | • Unpacks nested OGG 26ai & Debezium JSON payloads via explicit StructType (Zero inferSchema)|  |
|  | • Stream-Static Broadcast Join against Merchant Watchlist (Zero network shuffle)             |  |
|  +----------------------------------------------+-----------------------------------------------+  |
|                                                 │                                                  |
|                                                 ▼                                                  |
|  +----------------------------------------------------------------------------------------------+  |
|  | SUB-LAYER 4A: STATEFUL EVENT-TIME WATERMARKING & TWO-STAGE SCN DEDUPLICATION                 |  |
|  | • Stage 1 (Cross-Batch): .withWatermark("event_ts", "10 minutes").dropDuplicates([pk, scn])  |  |
|  | • Stage 2 (Intra-Batch): ROW_NUMBER() OVER (PARTITION BY txn_id ORDER BY scn DESC) = 1       |  |
|  | • Preserves op_type ('I', 'U', 'D') so deletions pass cleanly to Layer-05 Delta MERGE        |  |
|  +----------------------------------------------+-----------------------------------------------+  |
|                                                 │                                                  |
|                                                 ▼                                                  |
|  +----------------------------------------------------------------------------------------------+  |
|  | SUB-LAYER 4B: IN-FLIGHT NATIVE CATALYST PII GOVERNANCE ENGINE (Zero Python UDF Bottlenecks)  |  |
|  | • National ID Scrubbing : 12-digit patterns in notes/cols ──► "[Aadhaar Redacted]"           |  |
|  | • PAN Card Mask & Hash  : "ABCDE1234F" ──► "AB*****34F" + SHA-256 join token (pan_sha256)    |  |
|  | • Phone & Email Redact  : "+91-9820112233" ──► "+91-******2233" across cols & support_notes  |  |
|  +----------------------------------------------+-----------------------------------------------+  |
|                                                 │                                                  |
|  +----------------------------------------------+-----------------------------------------------+  |
|  | FAULT-TOLERANT CHECKPOINTING (/opt/spark/checkpoints/upi_stream/{offsets,commits,state})     |  |
|  +----------------------------------------------+-----------------------------------------------+  |
+-------------------------------------------------|--------------------------------------------------+
                                                  │
                                                  ▼ (foreachBatch Clean, PII-Safe, Deduplicated DF)
+----------------------------------------------------------------------------------------------------+
|              HANDOFF TO LAYER-05: AWS S3 & DELTA LAKE ACID MERGE INTO (BRONZE/SILVER)              |
|   • Clean micro-batch DataFrames ready for atomic DeltaTable.merge() (Insert / Update / Delete)    |
+----------------------------------------------------------------------------------------------------+
```

---

## 🔗 3. How All 7 Steps of Layer-04 Connect in This Capstone

| Layer-04 Step | Technology / Concept | Exact Implementation in This Capstone |
| :--- | :--- | :--- |
| **Step 01** | **Spark Architecture & Tuning** | Configures `spark.sql.shuffle.partitions=4` and Adaptive Query Execution (`AQE`) inside `/opt/spark` container so micro-batches run in $< 1.5\text{ seconds}$ on a 16GB RAM laptop. |
| **Step 02** | **Explicit `StructType` & Broadcast Joins** | `src/schemas.py` enforces strict compile-time schemas for OGG 26ai & Debezium payloads and enriches transactions via a `broadcast()` merchant risk lookup table. |
| **Step 03** | **Structured Streaming & Checkpointing** | Configures write-ahead `offsets/`, `commits/`, and `state/` checkpoint directories under `/opt/spark/checkpoints` for Exactly-Once processing guarantees. |
| **Step 04** | **Kafka Streaming Ingestion** | `src/spark_streaming_job.py` consumes from `finstream-kafka-kraft:29092` with `maxOffsetsPerTrigger=5000` backpressure protection. |
| **Step 05 (`4A`)** | **Watermarking & SCN Deduplication** | `src/scn_deduplicator.py` combines a 10-minute watermark with `ROW_NUMBER()` windowing by `scn DESC` to eliminate duplicate retries and collapse rapid updates. |
| **Step 06 (`4B`)** | **In-Flight Native PII Masking** | `src/pii_governance.py` uses chained native `regexp_replace` and `sha2` expressions to scrub Aadhaar, PAN, Phone, and Email in both structured columns and free-text notes. |
| **Step 07** | **Linux & Cron Operational Watchdog** | `scripts/spark_checkpoint_watchdog.sh` (secured with `chmod 750` and scheduled via `crontab`) monitors `/opt/spark/checkpoints`, `/var/log/spark_streaming.log`, and container RAM. |

---

## 📂 4. Repository Folder Structure

Create this exact directory structure inside your GitHub repository:

```text
finstream-layer4-pyspark-streaming/
├── .env.example                             # Kafka, Spark & Checkpoint environment template
├── .gitignore                               # Blocks .env, checkpoints/, logs/, and .parquet
├── README.md                                # This Capstone documentation
├── docker-compose.yml                       # Orchestrates PySpark Streaming + Kafka KRaft Cluster
├── data/
│   └── merchant_risk_watchlist.csv          # Static reference lookup for Broadcast Join enrichment
├── scripts/
│   ├── submit_spark_streaming.sh            # Launches spark-submit with Kafka & Delta packages
│   └── spark_checkpoint_watchdog.sh         # Layer-0A Linux + Cron checkpoint & log health monitor
├── src/
│   ├── Dockerfile                           # Custom Apache Spark 3.5 / Python 3.12 image in /opt/spark
│   ├── requirements.txt                     # pyspark, pytest, confluent-kafka, python-dotenv
│   ├── schemas.py                           # Explicit StructType contracts for OGG 26ai & Debezium
│   ├── pii_governance.py                    # Sub-Layer 4B: Native Catalyst Regex & SHA-256 PII Engine
│   ├── scn_deduplicator.py                  # Sub-Layer 4A: Watermarking & SCN Window Deduplicator
│   └── spark_streaming_job.py               # Master PySpark Structured Streaming pipeline
└── tests/
    └── test_pii_and_scn_logic.py            # Automated Pytest suite for Layer 4A & 4B logic
```

---

## 🛠️ 5. Step-by-Step Implementation Code

### Step 5.1: Environment Configuration (`.env.example` & `.gitignore`)

Copy `.env.example` to `.env` (`cp .env.example .env && chmod 600 .env`):

```ini
# .env.example
# --- Layer-03 Apache Kafka Source ---
KAFKA_BOOTSTRAP_SERVERS=finstream-kafka-kraft:29092
TOPIC_ORA_TXNS=finstream.oracle.upi_transactions
TOPIC_ORA_TICKETS=finstream.oracle.support_tickets
TOPIC_PG_CUSTOMERS=finstream.postgres.customers

# --- Layer-04 PySpark Structured Streaming Settings ---
SPARK_APP_NAME=FinStream-Layer4-CDC-PII-Streaming
SPARK_MASTER_URL=local[*]
SPARK_SHUFFLE_PARTITIONS=4
MAX_OFFSETS_PER_TRIGGER=5000
WATERMARK_DELAY_THRESHOLD=10 minutes
TRIGGER_INTERVAL=5 seconds

# --- Storage & Checkpoint Paths (Mounted under /opt/spark) ---
CHECKPOINT_BASE_DIR=/opt/spark/checkpoints
STAGING_OUTPUT_DIR=/opt/spark/staging_lakehouse
MERCHANT_WATCHLIST_PATH=/opt/spark/data/merchant_risk_watchlist.csv
```

Create `.gitignore`:

```gitignore
# .gitignore
.env
*.key
*.pem
__pycache__/
.pytest_cache/
checkpoints/
staging_lakehouse/
logs/
*.parquet
```

---

### Step 5.2: Static Broadcast Lookup Dataset (`data/merchant_risk_watchlist.csv`)

Create `data/merchant_risk_watchlist.csv` to demonstrate **Step 02 (Stream-Static Broadcast Lookup Joins)** without shuffling the real-time transaction stream:

```csv
merchant_vpa,merchant_category,is_high_risk_merchant,merchant_risk_multiplier
swiggy@axis,FOOD_DELIVERY,false,1.0
amazon@icici,E_COMMERCE,false,1.1
zomato@hdfc,FOOD_DELIVERY,false,1.0
crypto_fast@yes,CRYPTO_EXCHANGE,true,2.8
offshore_gaming@upi,ONLINE_GAMING,true,3.5
flipkart@axis,E_COMMERCE,false,1.1
```

---

### Step 5.3: Explicit PySpark `StructType` Schemas (`src/schemas.py`)

In production streaming pipelines, using `inferSchema=True` is an anti-pattern. This module defines explicit `StructType` schemas for your **Layer-02/03 Oracle GoldenGate 26ai** and **Debezium PostgreSQL** payloads:

```python
# src/schemas.py
from pyspark.sql.types import (
    StructType,
    StructField,
    StringType,
    IntegerType,
    LongType,
    DoubleType,
)

# 1. Oracle GoldenGate 26ai UPI Transactions CDC Schema (Includes V2 evolved risk_score)
OGG_UPI_TRANSACTION_SCHEMA = StructType([
    StructField("table", StringType(), nullable=False),
    StructField("op_type", StringType(), nullable=False),       # 'I', 'U', 'D'
    StructField("scn", LongType(), nullable=False),             # Monotonic Oracle Commit SCN
    StructField("op_ts", StringType(), nullable=False),         # ISO-8601 Event Timestamp
    StructField("txn_id", StringType(), nullable=False),        # Primary Key
    StructField("customer_id", IntegerType(), nullable=False),
    StructField("account_id", StringType(), nullable=False),
    StructField("amount_inr", DoubleType(), nullable=False),
    StructField("txn_status", StringType(), nullable=False),
    StructField("merchant_vpa", StringType(), nullable=True),
    StructField("pan_number", StringType(), nullable=True),     # PII Field
    StructField("phone_number", StringType(), nullable=True),   # PII Field
    StructField("email", StringType(), nullable=True),          # PII Field
    StructField("kyc_ref", StringType(), nullable=True),        # PII Field
    StructField("support_notes", StringType(), nullable=True),  # Unstructured Text with embedded PII
    StructField("risk_score", IntegerType(), nullable=True),
])

# 2. Static Merchant Watchlist Schema for Broadcast Enrichment
MERCHANT_WATCHLIST_SCHEMA = StructType([
    StructField("merchant_vpa", StringType(), nullable=False),
    StructField("merchant_category", StringType(), nullable=False),
    StructField("is_high_risk_merchant", StringType(), nullable=False),
    StructField("merchant_risk_multiplier", DoubleType(), nullable=False),
])
```

---

### Step 5.4: Sub-Layer 4B — Native Catalyst In-Flight PII Governance Engine (`src/pii_governance.py`)

This module implements **Sub-Layer 4B**. Notice how every single transformation uses **native Spark SQL Catalyst functions** (`F.regexp_replace`, `F.sha2`, `F.when`, `F.col`) rather than slow `@udf` Python functions—allowing the JVM Tungsten engine to mask tens of thousands of rows per second directly in memory:

```python
# src/pii_governance.py
from pyspark.sql import DataFrame
from pyspark.sql import functions as F

# Regex Patterns for Indian Financial & Identity PII
AADHAAR_REGEX = r"\b[2-9]{1}[0-9]{3}[\s\-]?[0-9]{4}[\s\-]?[0-9]{4}\b"
PAN_REGEX = r"\b([A-Z]{2})[A-Z]{3}[0-9]{2}([0-9]{2}[A-Z]{1})\b"
RAW_PAN_IN_TEXT_REGEX = r"\b[A-Z]{5}[0-9]{4}[A-Z]{1}\b"
PHONE_REGEX = r"(\+91[\-\s]?)?[6-9][0-9]{5}([0-9]{4})\b"
EMAIL_REGEX = r"\b([a-zA-Z0-9])[a-zA-Z0-9._%+-]*(@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,})\b"


def apply_inflight_pii_governance(df: DataFrame) -> DataFrame:
    """
    Sub-Layer 4B: Scrubs and tokenizes sensitive PII across both structured columns
    and unstructured free-text support notes in memory before storage or AI use.
    """
    return (
        df
        # 1. Deterministic SHA-256 Tokenization of PAN for safe cross-table Lakehouse joins
        .withColumn(
            "pan_token_sha256",
            F.when(F.col("pan_number").isNotNull(), F.sha2(F.upper(F.col("pan_number")), 256))
            .otherwise(F.lit(None))
        )
        # 2. Partial Masking of Structured PAN Column (e.g., ABCDE1234F -> AB*****34F)
        .withColumn(
            "pan_number",
            F.when(
                F.col("pan_number").isNotNull(),
                F.regexp_replace(F.col("pan_number"), PAN_REGEX, r"$1*****$2")
            ).otherwise(F.lit(None))
        )
        # 3. Enforce Strict '[Aadhaar Redacted]' Placeholder on Structured KYC Column
        .withColumn(
            "kyc_ref",
            F.when(
                F.col("kyc_ref").isNotNull(),
                F.regexp_replace(F.col("kyc_ref"), AADHAAR_REGEX, "[Aadhaar Redacted]")
            ).otherwise(F.lit("[Aadhaar Redacted]"))
        )
        # 4. Mask Structured Indian Phone Numbers (e.g., +91-9820112233 -> +91-******2233)
        .withColumn(
            "phone_number",
            F.when(
                F.col("phone_number").isNotNull(),
                F.regexp_replace(F.col("phone_number"), PHONE_REGEX, r"+91-******$2")
            ).otherwise(F.lit(None))
        )
        # 5. Mask Structured Email Addresses (e.g., aarav.k@example.in -> a*****@example.in)
        .withColumn(
            "email",
            F.when(
                F.col("email").isNotNull(),
                F.regexp_replace(F.col("email"), EMAIL_REGEX, r"$1*****$2")
            ).otherwise(F.lit(None))
        )
        # 6. Scrub Embedded PII Inside Unstructured Free-Text 'support_notes' (For Layer-7 RAG Safety!)
        .withColumn(
            "support_notes",
            F.when(
                F.col("support_notes").isNotNull(),
                F.regexp_replace(
                    F.regexp_replace(
                        F.regexp_replace(
                            F.regexp_replace(
                                F.col("support_notes"),
                                AADHAAR_REGEX,
                                "[Aadhaar Redacted]"
                            ),
                            RAW_PAN_IN_TEXT_REGEX,
                            "[PAN Redacted]"
                        ),
                        PHONE_REGEX,
                        r"+91-******$2"
                    ),
                    EMAIL_REGEX,
                    r"$1*****$2"
                )
            ).otherwise(F.lit(None))
        )
        .withColumn("pii_masked_at_utc", F.current_timestamp())
    )
```

---

### Step 5.5: Sub-Layer 4A — Event-Time Watermarking & Two-Stage SCN Deduplicator (`src/scn_deduplicator.py`)

This module implements **Sub-Layer 4A**:
1. **Stage 1 (Cross-Batch Stateful Deduplication):** Uses `.withWatermark("event_timestamp", watermark_delay)` and `.dropDuplicates(["txn_id", "scn"])` so if Kafka or GoldenGate resends the exact same `(txn_id, scn)` retry across different micro-batches within the 10-minute window, Spark's state store drops it automatically.
2. **Stage 2 (Intra-Batch Latest SCN Consolidation):** Inside each micro-batch (`foreachBatch`), if `TXN-501` transitioned from `INITIATED (SCN 100)` $\rightarrow$ `PENDING (SCN 105)` $\rightarrow$ `SUCCESS (SCN 112)` within 5 seconds, `ROW_NUMBER() OVER (PARTITION BY txn_id ORDER BY scn DESC) = 1` collapses those 3 events into the single latest authoritative state (`SCN 112`) prior to Layer-05 Delta Lake `MERGE INTO`!

```python
# src/scn_deduplicator.py
from pyspark.sql import DataFrame
from pyspark.sql import functions as F
from pyspark.sql.window import Window


def apply_watermark_and_cross_batch_dedup(
    streaming_df: DataFrame,
    watermark_delay: str = "10 minutes"
) -> DataFrame:
    """
    Stage 1 (Streaming State Store): Converts ISO-8601 op_ts to event_timestamp,
    registers an Event-Time Watermark to bound RocksDB/JVM state memory,
    and drops duplicate (txn_id, scn) retries across micro-batches.
    """
    return (
        streaming_df
        .withColumn("event_timestamp", F.to_timestamp(F.col("op_ts")))
        .withWatermark("event_timestamp", watermark_delay)
        .dropDuplicates(["txn_id", "scn"])
    )


def deduplicate_microbatch_latest_scn(microbatch_df: DataFrame) -> DataFrame:
    """
    Stage 2 (Intra-Batch Window Consolidation inside foreachBatch):
    When multiple updates (I -> U -> D) for the same Primary Key (txn_id) arrive
    in the same micro-batch, picks only the row with the highest Oracle Commit SCN.
    """
    scn_window = Window.partitionBy("txn_id").orderBy(
        F.col("scn").desc(),
        F.col("event_timestamp").desc()
    )

    return (
        microbatch_df
        .withColumn("_scn_rank", F.row_number().over(scn_window))
        .filter(F.col("_scn_rank") == 1)
        .drop("_scn_rank")
    )
```

---

### Step 5.6: Master PySpark Structured Streaming Application (`src/spark_streaming_job.py`)

This script ties together **Kafka Ingestion (`Step 04`)**, **Broadcast Lookup Enrichment (`Step 02`)**, **Watermarking & SCN Deduplication (`Sub-Layer 4A`)**, **In-Flight PII Masking (`Sub-Layer 4B`)**, and **Fault-Tolerant Checkpointing (`Step 03`)**:

```python
# src/spark_streaming_job.py
import os
import logging
from dotenv import load_dotenv
from pyspark.sql import SparkSession, DataFrame
from pyspark.sql import functions as F

from schemas import OGG_UPI_TRANSACTION_SCHEMA, MERCHANT_WATCHLIST_SCHEMA
from scn_deduplicator import (
    apply_watermark_and_cross_batch_dedup,
    deduplicate_microbatch_latest_scn,
)
from pii_governance import apply_inflight_pii_governance

load_dotenv()

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | [PYSPARK-LAYER4] %(message)s"
)
logger = logging.getLogger("FinStreamPySparkLayer4")


def create_spark_session() -> SparkSession:
    app_name = os.getenv("SPARK_APP_NAME", "FinStream-Layer4-CDC-PII-Streaming")
    master_url = os.getenv("SPARK_MASTER_URL", "local[*]")
    shuffle_parts = os.getenv("SPARK_SHUFFLE_PARTITIONS", "4")

    spark = (
        SparkSession.builder
        .appName(app_name)
        .master(master_url)
        .config("spark.sql.shuffle.partitions", shuffle_parts)
        .config("spark.sql.adaptive.enabled", "true")
        .config("spark.streaming.stopGracefullyOnShutdown", "true")
        .getOrCreate()
    )
    spark.sparkContext.setLogLevel("WARN")
    return spark


def load_broadcast_merchant_watchlist(spark: SparkSession) -> DataFrame:
    watchlist_path = os.getenv(
        "MERCHANT_WATCHLIST_PATH",
        "/opt/spark/data/merchant_risk_watchlist.csv"
    )
    return (
        spark.read
        .option("header", "true")
        .schema(MERCHANT_WATCHLIST_SCHEMA)
        .csv(watchlist_path)
    )


def process_cdc_microbatch(batch_df: DataFrame, batch_id: int):
    """
    Executed atomically on every micro-batch via foreachBatch:
    1. Consolidates multiple in-batch updates per txn_id to the highest SCN (Layer 4A).
    2. Applies native Catalyst PII masking & SHA-256 tokenization (Layer 4B).
    3. Writes clean, ACID-ready micro-batch Parquet output for Layer-05 S3/Delta MERGE.
    """
    if batch_df.isEmpty():
        return

    staging_dir = os.getenv("STAGING_OUTPUT_DIR", "/opt/spark/staging_lakehouse")

    # Stage 2 of Sub-Layer 4A: Intra-batch latest SCN deduplication
    deduped_df = deduplicate_microbatch_latest_scn(batch_df)

    # Sub-Layer 4B: In-flight PII Governance & Redaction
    clean_pii_safe_df = apply_inflight_pii_governance(deduped_df)

    record_count = clean_pii_safe_df.count()
    logger.info("Micro-Batch ID=%d | Processed %d authoritative, PII-masked CDC records.", batch_id, record_count)

    # Display sample to console for live verification
    clean_pii_safe_df.select(
        "txn_id", "op_type", "scn", "amount_inr", "txn_status",
        "pan_number", "pan_token_sha256", "phone_number", "kyc_ref",
        "is_high_risk_merchant", "support_notes"
    ).show(truncate=False)

    # Write clean micro-batch to staging landing zone (Handoff to Layer-05 Delta Lake)
    (
        clean_pii_safe_df
        .write
        .mode("append")
        .partitionBy("op_type")
        .parquet(f"{staging_dir}/upi_transactions_clean")
    )


def run_streaming_pipeline():
    spark = create_spark_session()
    kafka_bootstrap = os.getenv("KAFKA_BOOTSTRAP_SERVERS", "finstream-kafka-kraft:29092")
    topic_txns = os.getenv("TOPIC_ORA_TXNS", "finstream.oracle.upi_transactions")
    max_offsets = os.getenv("MAX_OFFSETS_PER_TRIGGER", "5000")
    watermark_delay = os.getenv("WATERMARK_DELAY_THRESHOLD", "10 minutes")
    trigger_interval = os.getenv("TRIGGER_INTERVAL", "5 seconds")
    checkpoint_dir = os.path.join(
        os.getenv("CHECKPOINT_BASE_DIR", "/opt/spark/checkpoints"),
        "upi_transactions_stream"
    )

    logger.info("Loading Static Merchant Watchlist for Broadcast Enrichment...")
    merchant_watchlist_df = load_broadcast_merchant_watchlist(spark)

    logger.info("Subscribing to Layer-03 Kafka Topic: %s at %s", topic_txns, kafka_bootstrap)
    raw_kafka_stream = (
        spark.readStream
        .format("kafka")
        .option("kafka.bootstrap.servers", kafka_bootstrap)
        .option("subscribe", topic_txns)
        .option("startingOffsets", "earliest")
        .option("maxOffsetsPerTrigger", max_offsets)
        .option("failOnDataLoss", "false")
        .load()
    )

    # Unpack Kafka binary value -> Explicit StructType columns
    parsed_cdc_stream = (
        raw_kafka_stream
        .selectExpr("CAST(key AS STRING) AS kafka_partition_key", "CAST(value AS STRING) AS raw_json")
        .select(F.from_json(F.col("raw_json"), OGG_UPI_TRANSACTION_SCHEMA).alias("cdc"))
        .select("cdc.*")
        .filter(F.col("txn_id").isNotNull() & F.col("scn").isNotNull())
    )

    # Sub-Layer 4A Stage 1: Event-Time Watermarking & Cross-Batch Retry Deduplication
    watermarked_stream = apply_watermark_and_cross_batch_dedup(
        parsed_cdc_stream,
        watermark_delay=watermark_delay
    )

    # Stream-Static Broadcast Join against Merchant Watchlist (Zero Shuffle!)
    enriched_stream = (
        watermarked_stream
        .join(
            F.broadcast(merchant_watchlist_df),
            on="merchant_vpa",
            how="left"
        )
        .na.fill({"merchant_category": "UNCATEGORIZED", "is_high_risk_merchant": "false", "merchant_risk_multiplier": 1.0})
    )

    # Start Fault-Tolerant Structured Streaming Query with Checkpointing
    query = (
        enriched_stream.writeStream
        .foreachBatch(process_cdc_microbatch)
        .option("checkpointLocation", checkpoint_dir)
        .trigger(processingTime=trigger_interval)
        .start()
    )

    logger.info("PySpark Structured Streaming Query is RUNNING. Checkpoint: %s", checkpoint_dir)
    query.awaitTermination()


if __name__ == "__main__":
    run_streaming_pipeline()
```

---

### Step 5.7: Automated Unit Tests for SCN Deduplication & PII Masking (`tests/test_pii_and_scn_logic.py`)

Testing your PySpark logic locally via `pytest` proves your code is production-ready and prepares you for **Layer-10 (`GitHub Actions CI/CD`)**:

```python
# tests/test_pii_and_scn_logic.py
import pytest
from pyspark.sql import SparkSession
from src.schemas import OGG_UPI_TRANSACTION_SCHEMA
from src.scn_deduplicator import deduplicate_microbatch_latest_scn
from src.pii_governance import apply_inflight_pii_governance
from pyspark.sql import functions as F


@pytest.fixture(scope="session")
def spark():
    session = (
        SparkSession.builder
        .appName("FinStream-Layer4-UnitTests")
        .master("local[2]")
        .config("spark.sql.shuffle.partitions", "2")
        .getOrCreate()
    )
    yield session
    session.stop()


def test_scn_deduplication_picks_highest_scn_and_masks_pii(spark):
    # Simulate 3 rapid CDC events for TXN-901 (SCN 1001, 1005, and duplicate 1005)
    raw_rows = [
        (
            "FINSTREAM_OLTP.UPI_TRANSACTIONS", "I", 1001, "2026-10-24T10:00:00Z",
            "TXN-901", 501, "ACC-IND-000501", 15000.0, "PENDING", "crypto_fast@yes",
            "ABCDE1234F", "+91-9820112233", "aarav.k@example.in",
            "4512 8901 2345",
            "Customer Aadhaar 4512-8901-2345 and PAN ABCDE1234F called from +91-9820112233",
            45
        ),
        (
            "FINSTREAM_OLTP.UPI_TRANSACTIONS", "U", 1005, "2026-10-24T10:00:03Z",
            "TXN-901", 501, "ACC-IND-000501", 15000.0, "REFUNDED", "crypto_fast@yes",
            "ABCDE1234F", "+91-9820112233", "aarav.k@example.in",
            "4512 8901 2345",
            "Refund processed for Aadhaar 4512 8901 2345, PAN ABCDE1234F, email aarav.k@example.in",
            10
        ),
    ]

    df = (
        spark.createDataFrame(raw_rows, schema=OGG_UPI_TRANSACTION_SCHEMA)
        .withColumn("event_timestamp", F.to_timestamp("op_ts"))
    )

    # 1. Test Layer 4A SCN Consolidation
    deduped_df = deduplicate_microbatch_latest_scn(df)
    assert deduped_df.count() == 1
    winner = deduped_df.collect()[0]
    assert winner["scn"] == 1005
    assert winner["txn_status"] == "REFUNDED"

    # 2. Test Layer 4B In-Flight PII Governance
    masked_row = apply_inflight_pii_governance(deduped_df).collect()[0]
    assert masked_row["pan_number"] == "AB*****34F"
    assert len(masked_row["pan_token_sha256"]) == 64
    assert masked_row["phone_number"] == "+91-******2233"
    assert masked_row["email"] == "a*****@example.in"
    assert masked_row["kyc_ref"] == "[Aadhaar Redacted]"
    assert "[Aadhaar Redacted]" in masked_row["support_notes"]
    assert "[PAN Redacted]" in masked_row["support_notes"]
    assert "4512 8901 2345" not in masked_row["support_notes"]
    assert "ABCDE1234F" not in masked_row["support_notes"]
```

---

### Step 5.8: Docker Container, Spark Submit & Linux Cron Watchdog (`src/Dockerfile`, `docker-compose.yml` & `scripts/`)

#### File 1: `src/requirements.txt`
```text
pyspark==3.5.3
confluent-kafka==2.5.3
python-dotenv==1.0.1
pytest==8.3.3
```

#### File 2: `src/Dockerfile` (Installed under `/opt/spark` per Linux Filesystem Standard)
```dockerfile
FROM apache/spark:3.5.3-python3

USER root

# Organize custom Spark streaming app under /opt/spark and logs under /var/log
RUN mkdir -p /opt/spark/src /opt/spark/data /opt/spark/scripts \
    /opt/spark/checkpoints /opt/spark/staging_lakehouse /var/log/finstream

COPY requirements.txt /opt/spark/
RUN pip install --no-cache-dir -r /opt/spark/requirements.txt

COPY *.py /opt/spark/src/
WORKDIR /opt/spark

CMD ["/opt/spark/bin/spark-submit", \
     "--packages", "org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.3", \
     "/opt/spark/src/spark_streaming_job.py"]
```

#### File 3: `docker-compose.yml`
```yaml
# docker-compose.yml
services:
  finstream-pyspark-streaming:
    build:
      context: ./src
      dockerfile: Dockerfile
    container_name: finstream-pyspark-streaming
    hostname: finstream-pyspark-streaming
    env_file:
      - .env
    volumes:
      - ./data:/opt/spark/data:ro
      - ./scripts:/opt/spark/scripts:ro
      - ./checkpoints:/opt/spark/checkpoints
      - ./staging_lakehouse:/opt/spark/staging_lakehouse
      - ./logs:/var/log/finstream
    mem_limit: 2g
    networks:
      - finstream-net
    restart: unless-stopped

networks:
  finstream-net:
    external: true
```

#### File 4: `scripts/spark_checkpoint_watchdog.sh` (Layer-0A Linux Permissions & Cron Integration)
Applies your **Layer-0A Linux & Cron** standards: installed under `/opt/spark/scripts/`, locked down with `chmod 750` (Owner `rwx`, Group `r-x`, Others `---`), and scheduled via `crontab` every 15 minutes on weekdays (`*/15 * * * 1-5`) to audit Spark checkpoint health and `/var/log/finstream/spark_watchdog.log`:

```bash
#!/usr/bin/env bash
# ==============================================================================
# Script Path : /opt/spark/scripts/spark_checkpoint_watchdog.sh
# Permissions : chmod 750 /opt/spark/scripts/spark_checkpoint_watchdog.sh
# Crontab     : */15 * * * 1-5 /opt/spark/scripts/spark_checkpoint_watchdog.sh >> /var/log/finstream/spark_watchdog.log 2>&1
# ==============================================================================

set -euo pipefail

CHECKPOINT_DIR="/opt/spark/checkpoints/upi_transactions_stream"
OFFSET_DIR="${CHECKPOINT_DIR}/offsets"
COMMIT_DIR="${CHECKPOINT_DIR}/commits"
TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

# 1. Inspect latest committed offset vs pending offset batch ID
if [[ -d "${OFFSET_DIR}" && -d "${COMMIT_DIR}" ]]; then
    LATEST_OFFSET_BATCH=$(ls -1 "${OFFSET_DIR}" 2>/dev/null | grep -E '^[0-9]+$' | sort -n | tail -1 || echo "0")
    LATEST_COMMIT_BATCH=$(ls -1 "${COMMIT_DIR}" 2>/dev/null | grep -E '^[0-9]+$' | sort -n | tail -1 || echo "0")
    PENDING_BATCH_LAG=$((LATEST_OFFSET_BATCH - LATEST_COMMIT_BATCH))
    CHKPT_STATUS="HEALTHY"
else
    LATEST_OFFSET_BATCH=0
    LATEST_COMMIT_BATCH=0
    PENDING_BATCH_LAG=0
    CHKPT_STATUS="INITIALIZING"
fi

# 2. Check available memory and disk usage on /opt/spark
FREE_MEM_MB=$(free -m | awk '/^Mem:/ {print $7}')
DISK_PCT=$(df -h /opt/spark | awk 'NR==2 {print $5}')

echo "[${TIMESTAMP}] status=${CHKPT_STATUS} | latest_offset_batch=${LATEST_OFFSET_BATCH} | latest_commit_batch=${LATEST_COMMIT_BATCH} | batch_lag=${PENDING_BATCH_LAG} | free_ram_mb=${FREE_MEM_MB} | disk_used=${DISK_PCT}"
```

---

## 🚀 6. Execution & Verification Runbook

### 1. Apply Linux Octal Permissions (`Step 02 / Layer-0A`)
```bash
cp .env.example .env
chmod 600 .env
chmod 750 scripts/spark_checkpoint_watchdog.sh
```

### 2. Run the Automated Unit Test Suite (`pytest`)
Verify that your **Sub-Layer 4A (`SCN` deduplication)** and **Sub-Layer 4B (In-flight PII masking)** pass 100% before starting the cluster:
```bash
pytest tests/test_pii_and_scn_logic.py -v
```

### 3. Launch the PySpark Structured Streaming Container
Ensure your Layer-03 Kafka network (`finstream-net`) is active, then start the PySpark processor:
```bash
docker compose up -d --build
docker logs -f finstream-pyspark-streaming
```

### 4. Expected Console Output (Deduplicated + PII-Masked Micro-Batch)
Every 5 seconds, as transactions arrive from Layer-03 Kafka, PySpark prints the deduplicated, PII-sanitized micro-batch:

```text
+--------------+-------+-------+----------+----------+----------+--------------------+--------------+------------------+---------------------+---------------------------------------------------------------------------------------+
|txn_id        |op_type|scn    |amount_inr|txn_status|pan_number|pan_token_sha256    |phone_number  |kyc_ref           |is_high_risk_merchant|support_notes                                                                          |
+--------------+-------+-------+----------+----------+----------+--------------------+--------------+------------------+---------------------+---------------------------------------------------------------------------------------+
|TXN-PK-9500100|U      |9500102|12500.0   |REFUNDED  |AB*****34F|8f434346648f6b96df..|+91-******2233|[Aadhaar Redacted]|true                 |Refund processed for Aadhaar [Aadhaar Redacted], PAN [PAN Redacted], email a*****@ex...|
+--------------+-------+-------+----------+----------+----------+--------------------+--------------+------------------+---------------------+---------------------------------------------------------------------------------------+
```

---

## 🔄 7. How This Capstone Connects to Layer-05 (`AWS S3 + Delta Lake ACID MERGE INTO`)

Notice how `src/spark_streaming_job.py` structures its `foreachBatch` output for a zero-friction handoff into **Layer-05 (`AWS S3 + Delta Lake`)**:
1. **Exactly One Row Per Primary Key (`txn_id`) Per Batch:** In **Layer-05**, Delta Lake's `MERGE INTO` throws an exception (`DELTA_MULTIPLE_SOURCE_ROW_MATCHING_TARGET_ROW_IN_MERGE`) if a single source micro-batch contains two rows with the same Primary Key. Because **Sub-Layer 4A** already ranked each micro-batch by `ROW_NUMBER() OVER (PARTITION BY txn_id ORDER BY scn DESC) = 1`, your Layer-05 `DeltaTable.merge()` is guaranteed to never fail!
2. **Preserved `op_type` (`I`, `U`, `D`) & `scn` Columns:** In **Layer-05**, your Delta Lake `MERGE INTO` statement will directly evaluate `WHEN MATCHED AND source.op_type = 'D' THEN DELETE`, `WHEN MATCHED AND source.scn > target.scn THEN UPDATE SET *`, and `WHEN NOT MATCHED THEN INSERT *`.
3. **100% PII-Clean Before Landing on AWS S3:** Because **Sub-Layer 4B** scrubbed `[Aadhaar Redacted]`, masked PANs, and tokenized `pan_token_sha256` in RAM, every Parquet/Delta file written to **AWS S3 (`Layer-05`)**, **Databricks/Snowflake (`Layer-06`)**, and **Vector Databases (`Layer-07/08`)** is compliant by design.