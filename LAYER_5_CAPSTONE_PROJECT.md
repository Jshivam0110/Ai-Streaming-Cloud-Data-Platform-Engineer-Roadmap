# 🏆 Layer-05 Master Capstone Project: `FinStream-AI Delta Lakehouse`

### **Zero-Data-Loss ACID Cloud Data Lakehouse on AWS S3 & MinIO with Real-Time CDC `MERGE INTO`, Time Travel & Change Data Feed**

![Layer-5 Master Capstone](https://img.shields.io/badge/LAYER--5-MASTER%20CAPSTONE-2ea44f?style=for-the-badge&labelColor=555555)
![Stack](https://img.shields.io/badge/STACK-AWS%20S3%20%7C%20MINIO%20%7C%20PARQUET%20%7C%20DELTA%20LAKE%20%7C%20PYSPARK-007ec6?style=for-the-badge&labelColor=555555)
![Handoff Ready](https://img.shields.io/badge/HANDOFF%20READY-LAYER--6%20DATABRICKS%20%2F%20SNOWFLAKE%20%26%20DBT%20CORE-e05d44?style=for-the-badge&labelColor=555555)

---

## 📌 1. Executive Summary & Architectural Goal

Welcome to the **Layer-05 Master Integration Capstone Project** of the **FinStream-AI** platform.

In **Layer-04**, your **PySpark Structured Streaming** engine consumed raw Change Data Capture (CDC) events from **Apache Kafka**, deduplicated retries using Event-Time Watermarking and Oracle Commit `SCN` window ranking (`Sub-Layer 4A`), and scrubbed all sensitive customer PII (`[Aadhaar Redacted]`, masked PAN `AB*****34F`, SHA-256 token `pan_token_sha256`, and masked phone/email) in memory (`Sub-Layer 4B`).

In **Layer-05**, you build the **ACID Cloud Data Lakehouse Storage Engine** that persists those continuous streams on **AWS S3** (or a 100% free local **MinIO** S3-compatible object store):

1. **Sub-Layer 5A — Cloud Object Storage & Immutable Bronze Audit Landing (`s3a://`):** Configures PySpark's `S3AFileSystem` connector to land every incoming PII-safe CDC event into an append-only, date-partitioned **Bronze Delta Table** (`s3a://finstream-lakehouse/bronze/upi_transactions_cdc_audit`) backed by Snappy-compressed columnar **Apache Parquet** files.
2. **Sub-Layer 5B — ACID `MERGE INTO` Silver Upsert Engine (`_delta_log`):** Standard Parquet files on S3 are immutable and cannot process Oracle GoldenGate or Debezium `UPDATE` and `DELETE` events. Using **Delta Lake (`DeltaTable.merge()`)** inside `foreachBatch`, this capstone applies atomic `INSERT ('I')`, `UPDATE ('U')`, and `DELETE ('D')` operations onto the **Silver Operational Table** (`s3a://finstream-lakehouse/silver/upi_transactions`)—protected by a monotonic **`source.scn > target.scn` guard** so delayed network retries never overwrite newer data!
3. **Change Data Feed (`CDF`), Time Travel & Automated Compaction (`OPTIMIZE` / `ZORDER` / `VACUUM`):** Enables `delta.enableChangeDataFeed = true` on all Silver tables to emit row-level `_change_type` events (`insert`, `update_postimage`, `delete`) directly into **Layer-06 (`dbt Core` Gold Models)** and **Layer-07 (`AI Vector Embedding Pipeline`)**, while a scheduled Linux cron job compacts small streaming files every 30 minutes.

---

## 🗺️ 2. End-to-End Layer-05 Architecture Diagram (Connecting Layer-04 $\rightarrow$ Layer-05 $\rightarrow$ Layer-06)

```text
+----------------------------------------------------------------------------------------------------+
|            INPUT FROM LAYER-04: PYSPARK STRUCTURED STREAMING (FOREACHBATCH MICRO-BATCH)            |
|   • 1 Authoritative Row per Primary Key (txn_id) ranked by highest Commit SCN                      |
|   • 100% PII-Sanitized in RAM ([Aadhaar Redacted], AB*****34F, pan_token_sha256, +91-******2233)   |
+-------------------------------------------------+--------------------------------------------------+
                                                  │
                                                  ▼ (Hadoop-AWS S3A Connector: s3a://finstream-lakehouse)
+----------------------------------------------------------------------------------------------------+
|              LAYER-05: CLOUD DATA LAKEHOUSE STORAGE (AWS S3 OR LOCAL MINIO CONTAINER)              |
|                                                                                                    |
|  +----------------------------------------------+   +-------------------------------------------+  |
|  | SUB-LAYER 5A: BRONZE IMMUTABLE CDC AUDIT     |   | SUB-LAYER 5B: SILVER ACID CURRENT STATE   |  |
|  | Path: s3a://.../bronze/upi_transactions_cdc  |   | Path: s3a://.../silver/upi_transactions   |  |
|  |----------------------------------------------|   |-------------------------------------------|  |
|  | • Mode: Append-Only History                  |   | • Engine: DeltaTable.merge() (MERGE INTO) |  |
|  | • Format: Delta Lake (Snappy Parquet)        |   | • Rule 1: op_type = 'D' ==> DELETE        |  |
|  | • Partitioned By: event_date (YYYY-MM-DD)    |   | • Rule 2: op_type = 'U' AND               |  |
|  | • Retains every I / U / D transition         |   |           source.scn > target.scn         |  |
|  |   for regulatory audit & replay              |   |           ==> UPDATE SET *                |  |
|  +----------------------------------------------+   | • Rule 3: NOT MATCHED AND op_type != 'D'  |  |
|                                                     |           ==> INSERT *                    |  |
|                                                     | • Properties:                             |  |
|                                                     |   - delta.enableChangeDataFeed = true     |  |
|                                                     |   - autoMerge Schema Evolution = true     |  |
|                                                     +---------------------+---------------------+  |
|                                                                           │                        |
|  +------------------------------------------------------------------------+---------------------+  |
|  | AUTOMATED LAKEHOUSE MAINTENANCE & COMPACTION (/opt/spark/scripts/delta_maintenance.sh)       |  |
|  | • Cron (*/30 * * * 1-5): Runs OPTIMIZE ... ZORDER BY (customer_id, txn_status) & VACUUM      |  |
|  +----------------------------------------------------------------------------------------------+  |
+---------------------------------------------------------------------------|------------------------+
                                                                            │
                                                                            ▼ (Delta Change Data Feed)
+----------------------------------------------------------------------------------------------------+
|          HANDOFF TO LAYER-06 & LAYER-07: MEDALLION GOLD LAKEHOUSE & AI VECTOR PIPELINE             |
|   • Layer-06 (Databricks / Snowflake + dbt Core): Builds Gold Star Schema from Silver Tables       |
|   • Layer-07 (Python Embedding Engine): Reads table_changes() CDF to vectorize updated rows live   |
+----------------------------------------------------------------------------------------------------+
```

---

## 🔗 3. How All 8 Steps of Layer-05 Connect in This Capstone

| Layer-05 Step | Technology / Concept | Exact Implementation in This Capstone |
| :--- | :--- | :--- |
| **Step 01** | **Lakehouse Architecture** | Unifies low-cost object storage (`AWS S3` / `MinIO`) with RDBMS-grade ACID transactions (`Delta Lake`). |
| **Step 02 (`5A`)** | **Columnar Parquet Internals** | Writes Snappy-compressed Parquet files with min/max column statistics for predicate pushdown data skipping. |
| **Step 03 (`5A`)** | **S3 / MinIO & Linux Security** | Configures `s3a://finstream-lakehouse/` and locks down `/etc/pipeline/s3_credentials.env` with `chmod 600` (`rw-------`). |
| **Step 04 & 05 (`5B`)** | **Delta Lake & `_delta_log`** | Automatically maintains atomic `_delta_log/*.json` commit files and `.checkpoint.parquet` snapshots on S3. |
| **Step 06 (`5B`)** | **Real-Time CDC `MERGE INTO`** | `src/delta_cdc_merger.py` executes idempotent `I`/`U`/`D` upserts guarded by `source.scn > target.scn`. |
| **Step 07** | **Time Travel & Change Data Feed** | `src/delta_time_travel_and_cdf.py` queries historical table versions (`versionAsOf`) and incremental `readChangeFeed` diffs. |
| **Step 08** | **`OPTIMIZE`, `ZORDER` & `VACUUM`** | `src/delta_maintenance_job.py` + `scripts/run_delta_compaction.sh` (`chmod 750`, scheduled via `crontab`) solve the streaming small-file problem. |

---

## 📂 4. Repository Folder Structure

Create this exact directory structure inside your GitHub repository:

```text
finstream-layer5-delta-lakehouse/
├── .env.example                             # S3/MinIO endpoints, bucket paths & Delta configs
├── .gitignore                               # Protects .env, s3_credentials.env, and local volumes
├── README.md                                # This master Capstone documentation
├── docker-compose.yml                       # Orchestrates MinIO S3 + Bucket Init + PySpark Delta
├── scripts/
│   ├── init_minio_buckets.sh                # Creates s3a://finstream-lakehouse/{bronze,silver,gold}
│   └── run_delta_compaction.sh              # Layer-0A Cron job (*/30 * * * 1-5) for OPTIMIZE & VACUUM
├── src/
│   ├── Dockerfile                           # Apache Spark 3.5.3 + delta-spark + hadoop-aws in /opt/spark
│   ├── requirements.txt                     # pyspark, delta-spark, boto3, pytest, python-dotenv
│   ├── spark_delta_session.py               # Configures SparkSession with S3A & DeltaCatalog extensions
│   ├── delta_cdc_merger.py                  # Sub-Layer 5A & 5B: Bronze append + Silver ACID MERGE INTO
│   ├── stream_to_delta_lakehouse.py         # Connects Layer-04 Kafka/PySpark stream to Layer-05 S3 Delta
│   ├── delta_time_travel_and_cdf.py         # Inspects _delta_log history, Time Travel & Change Data Feed
│   └── delta_maintenance_job.py             # Executes bin-packing OPTIMIZE, ZORDER BY & VACUUM
└── tests/
    └── test_delta_acid_merge_and_cdf.py     # Pytest suite verifying I/U/D MERGE, SCN guard & CDF output
```

---

## 🛠️ 5. Step-by-Step Implementation Code

### Step 5.1: Environment & Linux Credential Security (`.env.example` & `/etc/pipeline/s3_credentials.env`)

Copy `.env.example` to `.env` and lock down permissions using your **Layer-0A Linux security model** (`chmod 600` so only the owner `data_eng` can read/write secret S3 keys):

```ini
# .env.example
# --- Layer-03/04 Kafka & PySpark Streaming Source ---
KAFKA_BOOTSTRAP_SERVERS=finstream-kafka-kraft:29092
TOPIC_ORA_TXNS=finstream.oracle.upi_transactions

# --- Sub-Layer 5A: AWS S3 / Local MinIO Object Storage Config ---
# Set S3_ENDPOINT=https://s3.ap-south-1.amazonaws.com when switching from local MinIO to AWS Cloud!
S3_ENDPOINT=http://finstream-minio:9000
S3_ACCESS_KEY=finstream_s3_admin
S3_SECRET_KEY=FinStream_S3_SecretKey2026!
S3_BUCKET_NAME=finstream-lakehouse
S3_PATH_STYLE_ACCESS=true

# --- Sub-Layer 5B: Delta Lake Table Paths on S3 ---
BRONZE_UPI_DELTA_PATH=s3a://finstream-lakehouse/bronze/upi_transactions_cdc_audit
SILVER_UPI_DELTA_PATH=s3a://finstream-lakehouse/silver/upi_transactions
DELTA_CHECKPOINT_PATH=s3a://finstream-lakehouse/checkpoints/layer5_upi_delta_stream

# --- Streaming & Maintenance Parameters ---
TRIGGER_INTERVAL=5 seconds
WATERMARK_DELAY=10 minutes
VACUUM_RETENTION_HOURS=168
```

Create `.gitignore`:

```gitignore
# .gitignore
.env
s3_credentials.env
*.key
*.pem
__pycache__/
.pytest_cache/
minio_data/
spark-warehouse/
derby.log
metastore_db/
logs/
```

---

### Step 5.2: `docker-compose.yml` (Local MinIO S3 Object Store + PySpark Delta Lake Engine)

```yaml
# docker-compose.yml
services:
  # ---------------------------------------------------------------------------
  # 1. SUB-LAYER 5A: MINIO S3-COMPATIBLE OBJECT STORAGE (Local AWS S3 Clone)
  # ---------------------------------------------------------------------------
  finstream-minio:
    image: minio/minio:latest
    container_name: finstream-minio
    hostname: finstream-minio
    ports:
      - "9000:9000"   # S3 API Port (Used by PySpark s3a://)
      - "9001:9001"   # MinIO Web Console UI (http://localhost:9001)
    environment:
      MINIO_ROOT_USER: ${S3_ACCESS_KEY}
      MINIO_ROOT_PASSWORD: ${S3_SECRET_KEY}
    command: server /data --console-address ":9001"
    volumes:
      - minio_s3_data:/data
    mem_limit: 1g
    networks:
      - finstream-net
    healthcheck:
      test: ["CMD", "mc", "ready", "local"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ---------------------------------------------------------------------------
  # 2. S3 BUCKET & PREFIX PROVISIONER (Creates s3://finstream-lakehouse)
  # ---------------------------------------------------------------------------
  finstream-minio-init:
    image: minio/mc:latest
    container_name: finstream-minio-init
    depends_on:
      finstream-minio:
        condition: service_healthy
    env_file:
      - .env
    entrypoint: >
      /bin/sh -c "
      mc alias set local_s3 http://finstream-minio:9000 $${S3_ACCESS_KEY} $${S3_SECRET_KEY};
      mc mb --ignore-existing local_s3/$${S3_BUCKET_NAME};
      echo '[OK] Provisioned S3 Lakehouse Bucket: s3://'$$S3_BUCKET_NAME;
      exit 0;
      "
    networks:
      - finstream-net

  # ---------------------------------------------------------------------------
  # 3. SUB-LAYER 5B: PYSPARK + DELTA LAKE ACID STREAMING ENGINE (/opt/spark)
  # ---------------------------------------------------------------------------
  finstream-delta-lakehouse:
    build:
      context: ./src
      dockerfile: Dockerfile
    container_name: finstream-delta-lakehouse
    hostname: finstream-delta-lakehouse
    depends_on:
      finstream-minio:
        condition: service_healthy
    env_file:
      - .env
    volumes:
      - ./scripts:/opt/spark/scripts:ro
      - ./logs:/var/log/finstream
    mem_limit: 2560m
    networks:
      - finstream-net
    restart: unless-stopped

volumes:
  minio_s3_data:

networks:
  finstream-net:
    external: true
```

---

### Step 5.3: SparkSession Factory with `S3AFileSystem` & `DeltaCatalog` (`src/spark_delta_session.py`)

Configures **Apache Spark** with the **Delta Lake SQL Extensions (`DeltaSparkSessionExtension`)**, **S3A Object Storage Connector (`S3AFileSystem`)**, **Auto Schema Evolution (`autoMerge.enabled = true`)**, and **Default Change Data Feed (`enableChangeDataFeed = true`)**:

```python
# src/spark_delta_session.py
import os
from pyspark.sql import SparkSession


def build_lakehouse_spark_session(app_name: str = "FinStream-Layer5-Delta-Lakehouse") -> SparkSession:
    """
    Creates a SparkSession pre-configured with:
      1. Delta Lake ACID Extensions & DeltaCatalog (Sub-Layer 5B)
      2. Hadoop-AWS S3AFileSystem for AWS S3 / MinIO Object Storage (Sub-Layer 5A)
      3. Automatic Schema Evolution (mergeSchema) & Change Data Feed (CDF)
    """
    s3_endpoint = os.getenv("S3_ENDPOINT", "http://finstream-minio:9000")
    s3_access_key = os.getenv("S3_ACCESS_KEY", "finstream_s3_admin")
    s3_secret_key = os.getenv("S3_SECRET_KEY", "FinStream_S3_SecretKey2026!")
    path_style = os.getenv("S3_PATH_STYLE_ACCESS", "true")

    spark = (
        SparkSession.builder
        .appName(app_name)
        .master(os.getenv("SPARK_MASTER_URL", "local[*]"))
        .config("spark.sql.shuffle.partitions", "4")
        .config("spark.sql.adaptive.enabled", "true")
        # --- Delta Lake ACID & Catalog Extensions (Sub-Layer 5B) ---
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .config("spark.databricks.delta.schema.autoMerge.enabled", "true")
        .config("spark.databricks.delta.properties.defaults.enableChangeDataFeed", "true")
        # --- AWS S3 / MinIO S3A Object Storage Configuration (Sub-Layer 5A) ---
        .config("spark.hadoop.fs.s3a.endpoint", s3_endpoint)
        .config("spark.hadoop.fs.s3a.access.key", s3_access_key)
        .config("spark.hadoop.fs.s3a.secret.key", s3_secret_key)
        .config("spark.hadoop.fs.s3a.path.style.access", path_style)
        .config("spark.hadoop.fs.s3a.impl", "org.apache.hadoop.fs.s3a.S3AFileSystem")
        .config("spark.hadoop.fs.s3a.connection.ssl.enabled", str(s3_endpoint.startswith("https")).lower())
        .getOrCreate()
    )
    spark.sparkContext.setLogLevel("WARN")
    return spark
```

---

### Step 5.4: Sub-Layer 5A & 5B — Bronze Audit Append + Silver ACID `MERGE INTO` Engine (`src/delta_cdc_merger.py`)

This module is the core engineering deliverable of **Layer-05**. Notice how `upsert_silver_delta_table()` handles every possible GoldenGate / Debezium CDC scenario with 100% mathematical accuracy:
* **If `op_type == 'D'`:** Executes `whenMatchedDelete()` so deleted source rows are immediately removed from the active Silver table (while remaining preserved in the Bronze audit log and Delta Time Travel!).
* **If `op_type in ('I', 'U')` and `target.txn_id == source.txn_id`:** Executes `whenMatchedUpdateAll(condition="source.scn > target.scn")`—meaning if a network glitch replays an older GoldenGate message (`SCN 1001`) after `SCN 1005` has already landed, Delta Lake ignores the stale update!
* **If `NOT MATCHED` and `op_type != 'D'`:** Inserts the new transaction row cleanly.

```python
# src/delta_cdc_merger.py
import logging
from delta.tables import DeltaTable
from pyspark.sql import SparkSession, DataFrame
from pyspark.sql import functions as F

logger = logging.getLogger("FinStreamDeltaMerger")


def append_bronze_cdc_audit_table(microbatch_df: DataFrame, bronze_path: str):
    """
    Sub-Layer 5A: Appends every incoming PII-masked CDC event into an immutable,
    date-partitioned Bronze Delta table on S3 for regulatory audit & replay.
    """
    bronze_df = (
        microbatch_df
        .withColumn("event_date", F.to_date(F.col("event_timestamp")))
        .withColumn("bronze_ingested_at_utc", F.current_timestamp())
    )

    (
        bronze_df.write
        .format("delta")
        .mode("append")
        .option("mergeSchema", "true")
        .partitionBy("event_date")
        .save(bronze_path)
    )
    logger.info("[SUB-LAYER 5A] Appended CDC micro-batch to Bronze Delta path: %s", bronze_path)


def upsert_silver_delta_table(
    spark: SparkSession,
    deduped_microbatch_df: DataFrame,
    silver_path: str
):
    """
    Sub-Layer 5B: Applies GoldenGate / Debezium INSERT ('I'), UPDATE ('U'), and
    DELETE ('D') operations atomically into the Silver Delta Lake table on S3
    using MERGE INTO guarded by monotonic Oracle Commit SCN (source.scn > target.scn).
    """
    prepared_df = (
        deduped_microbatch_df
        .withColumn("event_date", F.to_date(F.col("event_timestamp")))
        .withColumn("silver_updated_at_utc", F.current_timestamp())
    )

    # Bootstrap Silver Delta Table on first micro-batch if it does not exist yet
    if not DeltaTable.isDeltaTable(spark, silver_path):
        logger.info("[SUB-LAYER 5B] Initializing new Silver Delta Table (CDF Enabled) at %s", silver_path)
        initial_active_df = prepared_df.filter(F.col("op_type") != "D")
        (
            initial_active_df.write
            .format("delta")
            .mode("overwrite")
            .option("delta.enableChangeDataFeed", "true")
            .option("mergeSchema", "true")
            .partitionBy("event_date")
            .save(silver_path)
        )
        return

    # Execute Atomic ACID MERGE INTO against existing Silver Delta Table
    silver_delta_table = DeltaTable.forPath(spark, silver_path)

    (
        silver_delta_table.alias("target")
        .merge(
            source=prepared_df.alias("source"),
            condition="target.txn_id = source.txn_id"
        )
        # 1. GoldenGate / Debezium DELETE ('D') -> Delete from active Silver table
        .whenMatchedDelete(condition="source.op_type = 'D'")
        # 2. UPDATE ('U') or Out-of-Order Retry -> Update ONLY if incoming SCN is strictly newer!
        .whenMatchedUpdateAll(
            condition="source.op_type != 'D' AND source.scn > target.scn"
        )
        # 3. INSERT ('I') -> Insert new row if it is not a Delete tombstone
        .whenNotMatchedInsertAll(
            condition="source.op_type != 'D'"
        )
        .execute()
    )
    logger.info("[SUB-LAYER 5B] Completed ACID MERGE INTO Silver Delta Table: %s", silver_path)
```

---

### Step 5.5: End-to-End Streaming-to-Delta Lakehouse Job (`src/stream_to_delta_lakehouse.py`)

Connects your **Layer-04 PySpark SCN Deduplication & PII Masking pipeline** directly to the **Layer-05 Bronze & Silver S3 Delta Lake tables**:

```python
# src/stream_to_delta_lakehouse.py
import os
import logging
from dotenv import load_dotenv
from pyspark.sql import DataFrame, functions as F
from pyspark.sql.window import Window
from pyspark.sql.types import (
    StructType, StructField, StringType, IntegerType, LongType, DoubleType
)

from spark_delta_session import build_lakehouse_spark_session
from delta_cdc_merger import append_bronze_cdc_audit_table, upsert_silver_delta_table

load_dotenv()

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | [DELTA-LAKEHOUSE-L5] %(message)s"
)
logger = logging.getLogger("FinStreamLayer5Streaming")

OGG_UPI_CDC_SCHEMA = StructType([
    StructField("table", StringType(), False),
    StructField("op_type", StringType(), False),
    StructField("scn", LongType(), False),
    StructField("op_ts", StringType(), False),
    StructField("txn_id", StringType(), False),
    StructField("customer_id", IntegerType(), False),
    StructField("account_id", StringType(), False),
    StructField("amount_inr", DoubleType(), False),
    StructField("txn_status", StringType(), False),
    StructField("merchant_vpa", StringType(), True),
    StructField("pan_number", StringType(), True),
    StructField("phone_number", StringType(), True),
    StructField("email", StringType(), True),
    StructField("kyc_ref", StringType(), True),
    StructField("support_notes", StringType(), True),
    StructField("risk_score", IntegerType(), True),
])

# Layer-04B Regex Patterns for In-Flight PII Governance
AADHAAR_REGEX = r"\b[2-9]{1}[0-9]{3}[\s\-]?[0-9]{4}[\s\-]?[0-9]{4}\b"
PAN_REGEX = r"\b([A-Z]{2})[A-Z]{3}[0-9]{2}([0-9]{2}[A-Z]{1})\b"
RAW_PAN_TEXT_REGEX = r"\b[A-Z]{5}[0-9]{4}[A-Z]{1}\b"
PHONE_REGEX = r"(\+91[\-\s]?)?[6-9][0-9]{5}([0-9]{4})\b"


def sanitize_and_deduplicate_batch(batch_df: DataFrame) -> DataFrame:
    """Applies Layer-04A SCN Window Ranking + Layer-04B Native Catalyst PII Masking."""
    scn_win = Window.partitionBy("txn_id").orderBy(F.col("scn").desc())

    return (
        batch_df
        .withColumn("_rn", F.row_number().over(scn_win))
        .filter(F.col("_rn") == 1)
        .drop("_rn")
        .withColumn("pan_token_sha256", F.sha2(F.upper(F.col("pan_number")), 256))
        .withColumn("pan_number", F.regexp_replace(F.col("pan_number"), PAN_REGEX, r"$1*****$2"))
        .withColumn("phone_number", F.regexp_replace(F.col("phone_number"), PHONE_REGEX, r"+91-******$2"))
        .withColumn("kyc_ref", F.lit("[Aadhaar Redacted]"))
        .withColumn(
            "support_notes",
            F.regexp_replace(
                F.regexp_replace(F.col("support_notes"), AADHAAR_REGEX, "[Aadhaar Redacted]"),
                RAW_PAN_TEXT_REGEX,
                "[PAN Redacted]"
            )
        )
    )


def main():
    spark = build_lakehouse_spark_session()
    kafka_bootstrap = os.getenv("KAFKA_BOOTSTRAP_SERVERS", "finstream-kafka-kraft:29092")
    topic = os.getenv("TOPIC_ORA_TXNS", "finstream.oracle.upi_transactions")
    bronze_path = os.getenv("BRONZE_UPI_DELTA_PATH", "s3a://finstream-lakehouse/bronze/upi_transactions_cdc_audit")
    silver_path = os.getenv("SILVER_UPI_DELTA_PATH", "s3a://finstream-lakehouse/silver/upi_transactions")
    checkpoint_path = os.getenv("DELTA_CHECKPOINT_PATH", "s3a://finstream-lakehouse/checkpoints/layer5_upi_delta_stream")

    raw_stream = (
        spark.readStream
        .format("kafka")
        .option("kafka.bootstrap.servers", kafka_bootstrap)
        .option("subscribe", topic)
        .option("startingOffsets", "earliest")
        .option("maxOffsetsPerTrigger", 5000)
        .load()
    )

    parsed_stream = (
        raw_stream
        .selectExpr("CAST(value AS STRING) AS json_payload")
        .select(F.from_json(F.col("json_payload"), OGG_UPI_CDC_SCHEMA).alias("d"))
        .select("d.*")
        .withColumn("event_timestamp", F.to_timestamp(F.col("op_ts")))
        .withWatermark("event_timestamp", os.getenv("WATERMARK_DELAY", "10 minutes"))
        .dropDuplicates(["txn_id", "scn"])
    )

    def process_lakehouse_microbatch(microbatch_df: DataFrame, batch_id: int):
        if microbatch_df.isEmpty():
            return
        clean_df = sanitize_and_deduplicate_batch(microbatch_df)
        clean_df.cache()

        # 1. Sub-Layer 5A: Append immutable audit trail to Bronze Delta Table
        append_bronze_cdc_audit_table(clean_df, bronze_path)

        # 2. Sub-Layer 5B: Execute ACID MERGE INTO on Silver Delta Table
        upsert_silver_delta_table(spark, clean_df, silver_path)

        clean_df.unpersist()
        logger.info("Committed Micro-Batch %d to Bronze & Silver S3 Delta Lakehouse.", batch_id)

    query = (
        parsed_stream.writeStream
        .foreachBatch(process_lakehouse_microbatch)
        .option("checkpointLocation", checkpoint_path)
        .trigger(processingTime=os.getenv("TRIGGER_INTERVAL", "5 seconds"))
        .start()
    )

    logger.info("Streaming to S3 Delta Lakehouse active. Silver Path: %s", silver_path)
    query.awaitTermination()


if __name__ == "__main__":
    main()
```

---

### Step 5.6: Delta Time Travel, `_delta_log` Audit & Change Data Feed Inspector (`src/delta_time_travel_and_cdf.py`)

Demonstrates **Step 07** of your Layer-05 syllabus—inspecting the `_delta_log` transaction history, querying a historical snapshot via **Time Travel (`versionAsOf`)**, and reading the **Change Data Feed (`readChangeFeed`)** that powers **Layer-06 (`dbt Core`)** and **Layer-07 (`AI Embeddings`)**:

```python
# src/delta_time_travel_and_cdf.py
import os
from delta.tables import DeltaTable
from dotenv import load_dotenv
from spark_delta_session import build_lakehouse_spark_session

load_dotenv()


def inspect_delta_lakehouse():
    spark = build_lakehouse_spark_session("FinStream-Delta-TimeTravel-CDF-Inspector")
    silver_path = os.getenv("SILVER_UPI_DELTA_PATH", "s3a://finstream-lakehouse/silver/upi_transactions")

    silver_table = DeltaTable.forPath(spark, silver_path)

    print("\n=== 1. DELTA LAKE TRANSACTION LOG (_delta_log) COMMIT HISTORY ===")
    silver_table.history(10).select(
        "version", "timestamp", "operation", "operationParameters", "operationMetrics"
    ).show(truncate=False)

    print("\n=== 2. TIME TRAVEL QUERY: STATE AT VERSION 0 (INITIAL SNAPSHOT) ===")
    (
        spark.read
        .format("delta")
        .option("versionAsOf", 0)
        .load(silver_path)
        .select("txn_id", "customer_id", "amount_inr", "txn_status", "scn", "kyc_ref")
        .show(10, truncate=False)
    )

    print("\n=== 3. CHANGE DATA FEED (CDF): INCREMENTAL DIFFS FOR LAYER-6 & LAYER-7 AI ===")
    (
        spark.read
        .format("delta")
        .option("readChangeFeed", "true")
        .option("startingVersion", 0)
        .load(silver_path)
        .select(
            "txn_id", "amount_inr", "txn_status", "scn",
            "_change_type", "_commit_version", "_commit_timestamp"
        )
        .orderBy("_commit_version", "scn")
        .show(20, truncate=False)
    )


if __name__ == "__main__":
    inspect_delta_lakehouse()
```

---

### Step 5.7: Lakehouse Maintenance — `OPTIMIZE`, `ZORDER BY` & `VACUUM` (`src/delta_maintenance_job.py` & `scripts/run_delta_compaction.sh`)

#### File 1: `src/delta_maintenance_job.py` (`Step 08`)
Solves the **Streaming Small-File Problem** by coalescing small Parquet files via `OPTIMIZE`, co-locating rows by `(customer_id, txn_status)` via `ZORDER BY` for fast data skipping, and purging obsolete files older than the retention threshold via `VACUUM`:

```python
# src/delta_maintenance_job.py
import os
import logging
from delta.tables import DeltaTable
from dotenv import load_dotenv
from spark_delta_session import build_lakehouse_spark_session

load_dotenv()

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | [DELTA-MAINTENANCE] %(message)s"
)
logger = logging.getLogger("DeltaMaintenance")


def run_optimize_and_vacuum():
    spark = build_lakehouse_spark_session("FinStream-Delta-Compaction-Maintenance")
    silver_path = os.getenv("SILVER_UPI_DELTA_PATH", "s3a://finstream-lakehouse/silver/upi_transactions")
    retention_hours = int(os.getenv("VACUUM_RETENTION_HOURS", "168"))

    if not DeltaTable.isDeltaTable(spark, silver_path):
        logger.warning("Silver Delta table does not exist yet at %s. Skipping maintenance.", silver_path)
        return

    dt = DeltaTable.forPath(spark, silver_path)

    # 1. Execute Bin-Packing Compaction + Multi-Dimensional Z-Ordering
    logger.info("Running OPTIMIZE and ZORDER BY (customer_id, txn_status) on %s ...", silver_path)
    dt.optimize().executeZOrderBy("customer_id", "txn_status")

    # 2. Execute VACUUM to remove unreferenced Parquet files older than 168 hours (7 days)
    logger.info("Running VACUUM (Retention=%d hours) on %s ...", retention_hours, silver_path)
    dt.vacuum(retentionHours=retention_hours)
    logger.info("Delta Lakehouse OPTIMIZE + ZORDER + VACUUM completed successfully.")


if __name__ == "__main__":
    run_optimize_and_vacuum()
```

#### File 2: `scripts/run_delta_compaction.sh` (Layer-0A Linux Permissions & Cron Integration)
Applies your **Layer-0A Linux & Cron operational standards**: installed under `/opt/spark/scripts/run_delta_compaction.sh`, secured with `chmod 750` (`rwxr-x---`), reading `/etc/pipeline/s3_credentials.env` secured with `chmod 600` (`rw-------`), and scheduled via `crontab` every 30 minutes on weekdays (`*/30 * * * 1-5`) with output logged to `/var/log/finstream/delta_compaction.log`:

```bash
#!/usr/bin/env bash
# ==============================================================================
# Script Path : /opt/spark/scripts/run_delta_compaction.sh
# Permissions : chmod 750 /opt/spark/scripts/run_delta_compaction.sh
# Credentials : chmod 600 /etc/pipeline/s3_credentials.env
# Crontab     : */30 * * * 1-5 /opt/spark/scripts/run_delta_compaction.sh >> /var/log/finstream/delta_compaction.log 2>&1
# ==============================================================================

set -euo pipefail

TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
echo "[${TIMESTAMP}] Starting scheduled Delta Lakehouse OPTIMIZE, ZORDER & VACUUM job..."

if [[ -f "/etc/pipeline/s3_credentials.env" ]]; then
    # shellcheck disable=SC1091
    source /etc/pipeline/s3_credentials.env
fi

/opt/spark/bin/spark-submit \
  --packages io.delta:delta-spark_2.12:3.2.0,org.apache.hadoop:hadoop-aws:3.3.4 \
  /opt/spark/src/delta_maintenance_job.py

echo "[$(date -u +"%Y-%m-%dT%H:%M:%SZ")] Completed Delta Lakehouse maintenance successfully."
```

---

### Step 5.8: Container Build Files (`src/requirements.txt` & `src/Dockerfile`)

Create `src/requirements.txt`:

```text
pyspark==3.5.3
delta-spark==3.2.0
boto3==1.35.36
python-dotenv==1.0.1
pytest==8.3.3
```

Create `src/Dockerfile`:

```dockerfile
FROM apache/spark:3.5.3-python3

USER root

RUN mkdir -p /opt/spark/src /opt/spark/scripts /etc/pipeline /var/log/finstream

COPY requirements.txt /opt/spark/
RUN pip install --no-cache-dir -r /opt/spark/requirements.txt

COPY *.py /opt/spark/src/
WORKDIR /opt/spark

CMD ["/opt/spark/bin/spark-submit", \
     "--packages", "org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.3,io.delta:delta-spark_2.12:3.2.0,org.apache.hadoop:hadoop-aws:3.3.4", \
     "/opt/spark/src/stream_to_delta_lakehouse.py"]
```

---

### Step 5.9: Automated Pytest Suite for ACID `MERGE INTO`, SCN Guard & Change Data Feed (`tests/test_delta_acid_merge_and_cdf.py`)

This automated test suite proves that your **Sub-Layer 5B Delta Lake `MERGE INTO` engine** handles `INSERT`, `UPDATE`, stale out-of-order `SCN` rejection, `DELETE` tombstones, and **Change Data Feed (`CDF`)** emissions with 100% accuracy:

```python
# tests/test_delta_acid_merge_and_cdf.py
import pytest
from pyspark.sql import SparkSession, functions as F
from delta import configure_spark_with_delta_pip
from src.delta_cdc_merger import upsert_silver_delta_table


@pytest.fixture(scope="session")
def spark():
    builder = (
        SparkSession.builder
        .appName("FinStream-Layer5-Delta-UnitTests")
        .master("local[2]")
        .config("spark.sql.shuffle.partitions", "2")
        .config("spark.sql.extensions", "io.delta.sql.DeltaSparkSessionExtension")
        .config("spark.sql.catalog.spark_catalog", "org.apache.spark.sql.delta.catalog.DeltaCatalog")
        .config("spark.databricks.delta.properties.defaults.enableChangeDataFeed", "true")
    )
    session = configure_spark_with_delta_pip(builder).getOrCreate()
    yield session
    session.stop()


def test_delta_cdc_merge_scn_guard_and_cdf(spark, tmp_path):
    silver_path = str(tmp_path / "silver_upi_transactions")

    # 1. Micro-Batch 1: Initial INSERT ('I') for TXN-101 (SCN 1000) and TXN-102 (SCN 1001)
    batch_1 = spark.createDataFrame(
        [
            ("TXN-101", 501, 5000.0, "PENDING", "I", 1000, "2026-10-24T10:00:00Z", "[Aadhaar Redacted]"),
            ("TXN-102", 502, 8500.0, "SUCCESS", "I", 1001, "2026-10-24T10:00:05Z", "[Aadhaar Redacted]"),
        ],
        ["txn_id", "customer_id", "amount_inr", "txn_status", "op_type", "scn", "op_ts", "kyc_ref"]
    ).withColumn("event_timestamp", F.to_timestamp("op_ts"))

    upsert_silver_delta_table(spark, batch_1, silver_path)

    # 2. Micro-Batch 2: Valid UPDATE ('U') on TXN-101 with newer SCN (1010 -> REFUNDED)
    batch_2 = spark.createDataFrame(
        [
            ("TXN-101", 501, 5000.0, "REFUNDED", "U", 1010, "2026-10-24T10:01:00Z", "[Aadhaar Redacted]"),
        ],
        ["txn_id", "customer_id", "amount_inr", "txn_status", "op_type", "scn", "op_ts", "kyc_ref"]
    ).withColumn("event_timestamp", F.to_timestamp("op_ts"))

    upsert_silver_delta_table(spark, batch_2, silver_path)

    # 3. Micro-Batch 3: Stale Out-of-Order Retry ('U' with older SCN 1005) on TXN-101 -> MUST BE IGNORED!
    #    Plus a DELETE ('D' with SCN 1020) on TXN-102 -> MUST DELETE TXN-102!
    batch_3 = spark.createDataFrame(
        [
            ("TXN-101", 501, 5000.0, "FAILED_STALE", "U", 1005, "2026-10-24T10:00:30Z", "[Aadhaar Redacted]"),
            ("TXN-102", 502, 8500.0, "PURGED", "D", 1020, "2026-10-24T10:02:00Z", "[Aadhaar Redacted]"),
        ],
        ["txn_id", "customer_id", "amount_inr", "txn_status", "op_type", "scn", "op_ts", "kyc_ref"]
    ).withColumn("event_timestamp", F.to_timestamp("op_ts"))

    upsert_silver_delta_table(spark, batch_3, silver_path)

    # Verify Final Current State in Silver Delta Table
    current_df = spark.read.format("delta").load(silver_path)
    rows = current_df.collect()
    assert len(rows) == 1, "TXN-102 should be deleted and only TXN-101 should remain!"
    assert rows[0]["txn_id"] == "TXN-101"
    assert rows[0]["txn_status"] == "REFUNDED", "Stale SCN 1005 update must not overwrite SCN 1010!"
    assert rows[0]["scn"] == 1010

    # Verify Change Data Feed (CDF) captured insert, update_postimage, and delete events
    cdf_df = (
        spark.read.format("delta")
        .option("readChangeFeed", "true")
        .option("startingVersion", 0)
        .load(silver_path)
    )
    change_types = [r["_change_type"] for r in cdf_df.select("_change_type").collect()]
    assert "insert" in change_types
    assert "update_postimage" in change_types
    assert "delete" in change_types
```

---

## 🚀 6. Execution & Verification Runbook

### 1. Apply Linux Octal Permissions (`Step 02 / Layer-0A`)

```bash
cp .env.example .env
chmod 600 .env
chmod 750 scripts/run_delta_compaction.sh
```

### 2. Run the Automated Delta Lake ACID `MERGE INTO` & CDF Test Suite

```bash
pytest tests/test_delta_acid_merge_and_cdf.py -v
```

### 3. Launch the MinIO S3 Object Store & PySpark Delta Lakehouse Engine

```bash
docker compose up -d --build
docker logs -f finstream-delta-lakehouse
```

* Open **MinIO S3 Web Console** at `http://localhost:9001` (Login: `finstream_s3_admin` / `FinStream_S3_SecretKey2026!`) to visually browse `finstream-lakehouse/bronze/` and `finstream-lakehouse/silver/upi_transactions/_delta_log/`!

### 4. Inspect `_delta_log` History, Time Travel & Change Data Feed Live

```bash
docker exec -it finstream-delta-lakehouse /opt/spark/bin/spark-submit \
  --packages io.delta:delta-spark_2.12:3.2.0,org.apache.hadoop:hadoop-aws:3.3.4 \
  /opt/spark/src/delta_time_travel_and_cdf.py
```

---

## 🔄 7. How This Capstone Connects to Layer-06 (`Databricks / Snowflake + dbt Core`) & Layer-07 (`AI Embeddings`)

By completing **Layer-05**, your real-time GoldenGate and Debezium CDC events are now stored as governed, ACID-compliant **Bronze and Silver Delta Lake Tables** on S3/MinIO:

1. **Handoff to Layer-06 (`Medallion Gold Transformation with dbt Core`):** In **Layer-06**, **dbt Core** reads directly from your `silver/upi_transactions`, `silver/support_tickets`, `silver/customers`, and `silver/accounts` tables to build the business-ready **Gold Star Schema (`fact_upi_transactions`, `dim_customers_scd2`, `gold_customer_360_ai_context`)** with automated data quality tests.
2. **Handoff to Layer-07 (`Real-Time AI Vector Embedding Pipeline`):** Because you enabled `delta.enableChangeDataFeed = true` on your Silver/Gold tables, your **Layer-07 Python Embedding Pipeline** can query `.option("readChangeFeed", "true")` to vectorize **only newly inserted or updated customer rows** in sub-seconds!