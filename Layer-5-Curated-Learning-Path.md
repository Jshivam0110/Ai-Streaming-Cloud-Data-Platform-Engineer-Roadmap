# 🏞️ Layer-05: Cloud Data Lake Storage & Open Table Formats Roadmap

### Columnar Parquet Internals, AWS S3 Object Storage, Delta Lake ACID Transaction Logs (`_delta_log`) & Real-Time CDC `MERGE INTO` Upserts

![Layer-5 Curated Roadmap](https://img.shields.io/badge/LAYER--5-DATA%20LAKE%20%26%20OPEN%20TABLE%20FORMAT-2ea44f?style=for-the-badge&labelColor=555555)
![Stack](https://img.shields.io/badge/STACK-AWS%20S3%20%7C%20MINIO%20%7C%20PARQUET%20%7C%20DELTA%20LAKE-007ec6?style=for-the-badge&labelColor=555555)
![Handoff Ready](https://img.shields.io/badge/HANDOFF%20READY-LAYER--6%20MEDALLION%20LAKEHOUSE%20%26%20DBT%20CORE-e05d44?style=for-the-badge&labelColor=555555)

---

> **Objective:** Master Cloud Object Storage (**AWS S3** / local **MinIO**) and the #1 Open Table Format (**Delta Lake** on **Apache Parquet**) to land raw and PII-masked streaming micro-batches from **Layer-04 (`PySpark Structured Streaming`)** and apply real-time Oracle GoldenGate & Debezium `INSERT`, `UPDATE`, and `DELETE` CDC operations using ACID `MERGE INTO` upserts.
> **Target Timeline:** Month 8 (Weeks 30–33 | 4 Weeks | ~9 Hours/Week)
> **100% Free Lab Stack:** `AWS S3 Free Tier` + `MinIO` (100% Free Local S3-Compatible Docker Container) + Open-Source `delta-spark` (`io.delta:delta-spark_2.12`) + `Databricks Free Edition`.

---

## 🗺️ Layer-05 Sequential Learning Path Flowchart

```text
    (Input from Layer-04: Deduplicated, PII-Masked PySpark Streaming Micro-Batches)
                                          │
                                          ▼
  [ Step 01 ]  Evolution of Storage: Data Warehouse vs. Data Lake vs. Data Lakehouse
                                          │
                                          ▼
  [ Step 02 ]  Sub-Layer 5A (Part 1): Apache Parquet Columnar Internals (Row Groups, Min/Max Stats)
                                          │
                                          ▼
  [ Step 03 ]  Sub-Layer 5A (Part 2): AWS S3 & Local MinIO Object Storage (`s3a://`, IAM & Partitioning)
                                          │
                                          ▼
  [ Step 04 ]  Why Plain Parquet Fails for CDC & The Rise of Open Table Formats (Delta vs. Iceberg)
                                          │
                                          ▼
  [ Step 05 ]  Sub-Layer 5B (Part 1): Delta Lake Architecture & `_delta_log` ACID Internals
                                          │
                                          ▼
  [ Step 06 ]  Sub-Layer 5B (Part 2): Real-Time CDC Upserts (`foreachBatch` + `MERGE INTO` I/U/D)
                                          │
                                          ▼
  [ Step 07 ]  Delta Lake Time Travel, Schema Evolution (`mergeSchema`) & Change Data Feed (`CDF`)
                                          │
                                          ▼
  [ Step 08 ]  Lakehouse Performance Engineering: Small-File Problem, `OPTIMIZE`, `ZORDER` & `VACUUM`
                                          │
                                          ▼
        🚀 READY FOR LAYER-06 (Snowflake / Databricks Medallion Architecture & dbt Core)
```

---

## 📚 Master Curated Learning Directory (Layer-05 Complete)

Every reference below is verified and selected for **plain, crystal-clear English**, **interactive iPad/whiteboard visual diagrams**, and **hands-on Lakehouse engineering**:

| Step | Skill / Technology Layer | Top Instructor(s) | Curated Video / Playlist Reference (Verified Links) | Official Docs & Free Lab References | Why This Reference is the #1 Pick |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Data Warehouse vs. Data Lake vs. Data Lakehouse Architecture** | **Dhaval Patel (`codebasics`)** & **Darshil Parmar** | • [Data Warehouse vs Data Lake vs Data Lakehouse \| OLAP vs OLTP Explained (Codebasics)](http://www.youtube.com/watch?v=yRerKDM1h74)<br>• [Learn Databricks & Lakehouse in 10 Minutes (Darshil Parmar)](http://www.youtube.com/watch?v=76nW5QeXFeU) | • [What is a Data Lakehouse? (Databricks Guide)](https://www.databricks.com/glossary/data-lakehouse) | **Dhaval Patel** uses simple, real-world visual storytelling in plain Indian English to explain why enterprises are replacing legacy warehouses with Open Lakehouses. |
| **02** | **Sub-Layer 5A: Columnar Parquet Internals & Storage Formats** | **Ansh Lamba** & **Mohan Sharma** | • [PySpark Tutorial Full Course — Parquet Internals & File Formats Module (Ansh Lamba)](http://www.youtube.com/watch?v=94w6hPk7nkM)<br>• [Let's Talk About Parquet vs Delta Lake Practically (Mohan Sharma)](http://www.youtube.com/watch?v=J0D8kZyK21M) | • [Apache Parquet Official File Format Specification](https://parquet.apache.org/docs/file-format/) | Visually breaks down Row-oriented (OLTP) vs. Column-oriented (Parquet) storage, Row Groups, Column Chunks, Footer metadata, and Predicate Pushdown. |
| **03** | **Sub-Layer 5A: AWS S3 Data Lake & Local MinIO Object Storage (`s3a://`)** | **Ansh Lamba** & **The Data and AI Guy** | • [AWS Tutorial For Beginners (2026 Guide) \| AWS Data Engineer S3 Lakehouse (Ansh Lamba)](http://www.youtube.com/watch?v=Ae3xyW2Ef0c)<br>• [Airflow + Spark + MinIO: Triggering End-to-End Local S3 Data Pipelines (The Data and AI Guy)](http://www.youtube.com/watch?v=g7g-3Cf1_lg) | • [MinIO S3-Compatible Object Storage Docker Docs](https://min.io/docs/minio/container/index.html)<br>• [Hadoop-AWS `s3a://` Connector Docs](https://hadoop.apache.org/docs/stable/hadoop-aws/tools/hadoop-aws/index.html) | Shows both cloud **AWS S3** and how to run **MinIO** in Docker locally so your PySpark jobs write to `s3a://finstream-lakehouse/` with zero AWS bill! |
| **04** | **Open Table Formats Overview (Delta Lake vs. Apache Iceberg)** | **Darshil Parmar** | • [Next Big Thing for Data Engineers - Open Table Formats 🚀 (Delta, Iceberg, Hudi)](http://www.youtube.com/watch?v=LRqmFX6mOM0)<br>• [Learn Apache Iceberg in 10 Minutes (Darshil Parmar)](http://www.youtube.com/watch?v=jwpnkbx30iY) | • [Delta Lake vs. Parquet Architectural Comparison](https://docs.delta.io/latest/delta-intro.html) | **Darshil** explains on an interactive whiteboard how Open Table Formats sit as a metadata layer on top of Parquet files in S3. |
| **05** | **Sub-Layer 5B: Delta Lake Architecture & `_delta_log` ACID Internals** | **Ansh Lamba** & **The Data Master** | • [Delta Lake - The Ultimate Guide [WITH 2025 UPDATES] (Ansh Lamba)](http://www.youtube.com/watch?v=HQvAl0Bwpu8)<br>• [Delta Lake Databricks (From Zero to Pro in 4 Hours) \| Delta Lake PySpark (Ansh Lamba)](http://www.youtube.com/watch?v=O18afGTGoIU)<br>• [All About Delta Lake \| Deep Dive into `_delta_log` (The Data Master)](http://www.youtube.com/watch?v=agtUI25LxuA) | • [Delta Lake Transaction Log Protocol Docs](https://docs.delta.io/latest/concurrency-control.html) | **Ansh Lamba** actually opens the `_delta_log/000000.json` and `.checkpoint.parquet` files on screen so you see how `add` and `remove` actions guarantee ACID. |
| **06** | **Sub-Layer 5B: Real-Time CDC Upserts (`MERGE INTO` + `foreachBatch`)** | **Ansh Lamba**, **Subham Khandelwal (`Ease With Data`)** & **Sumit Mittal** | • [END to END Data Lakehouse Project \| Data Warehousing with PySpark Playlist (Ease With Data)](http://www.youtube.com/playlist?list=PL2IsFZBGM_IExqZ5nHg0wbTeiWVd8F06b)<br>• [Data Modeling Masterclass For Data Engineers — SCD & Upserts (Ansh Lamba)](http://www.youtube.com/watch?v=K7C1sWKQU-o)<br>• [Understanding Change Data Capture (CDC) in Databricks (Sumit Mittal)](http://www.youtube.com/watch?v=Zk7-vnFnsec) | • [Delta Lake Table `MERGE` (Upsert) Python API Docs](https://docs.delta.io/latest/delta-update.html#upsert-into-a-table-using-merge) | Teaches the exact `DeltaTable.forPath().merge()` pattern to apply GoldenGate/Debezium `I`, `U`, and `D` operations idempotently using source `SCN`s. |
| **07** | **Time Travel, Schema Evolution & Change Data Feed (`CDF`)** | **Ansh Lamba** & **Dhaval Patel (`codebasics`)** | • [Delta Lake - The Ultimate Guide: Time Travel, Schema Evolution & CDF (Ansh Lamba)](http://www.youtube.com/watch?v=HQvAl0Bwpu8)<br>• [Databricks Free Edition Tutorial with End-to-End Data + AI Project (Codebasics)](http://www.youtube.com/watch?v=761SQ9Hxbic) | • [Delta Lake Change Data Feed (`enableChangeDataFeed`) Docs](https://docs.delta.io/latest/delta-change-data-feed.html) | Shows how enabling `delta.enableChangeDataFeed = true` turns your Delta table into an event source for downstream Gold tables (Layer 6) and AI Vector sync (Layer 7). |
| **08** | **Table Optimization: Deletion Vectors, Liquid Clustering, `OPTIMIZE`, `ZORDER` & `VACUUM`** | **Subham Khandelwal (`Ease With Data`)** & **Ansh Lamba** | • [31 Delta Tables - Deletion Vectors and Liquid Clustering \| Optimize Delta Tables (Ease With Data)](http://www.youtube.com/watch?v=qovye-vdn8I)<br>• [Databricks - Zero to Hero Full Playlist (Ease With Data)](http://www.youtube.com/playlist?list=PL2IsFZBGM_IGiAvVZWAEKX8gg1ItnxEEb) | • [Delta Lake Compaction (`OPTIMIZE`) & `ZORDER BY` Docs](https://docs.delta.io/latest/optimizations-oss.html) | Directly prepares you for senior production questions: solving the Streaming Small-File Problem, Copy-on-Write vs. Merge-on-Read (Deletion Vectors), and `VACUUM` retention. |

---

## 🔍 Step-by-Step Deep Dive: Exact Syllabus, OGG Mapping & Mini-Projects

### Step 01: Evolution of Enterprise Storage — Warehouse vs. Data Lake vs. Lakehouse (Week 30 — Part A)
* **Why It Matters:** Every Senior Data Engineer interview starts by asking why companies moved from on-prem Oracle Data Warehouses to S3 Data Lakes, and why they now use **Data Lakehouses (Delta Lake / Iceberg)**.
* **Exact Topics to Master:**
  * `- [ ]` **Generation 1 (Traditional Data Warehouse):** High-cost coupled compute + storage, strict schema-on-write, zero support for unstructured text/AI embeddings.
  * `- [ ]` **Generation 2 (Cloud Data Lake — Raw S3 + Parquet):** Cheap decoupled object storage (`$23/TB/month`), supports structured + unstructured data, **but** suffers from "Data Swamp" syndrome—no ACID transactions, failed jobs leave corrupted partial files, and zero support for GoldenGate `UPDATE`/`DELETE` CDC operations.
  * `- [ ]` **Generation 3 (The Cloud Data Lakehouse — AWS S3 + Delta Lake):** Combines the low cost and open Parquet format of an S3 Data Lake with the ACID transactions, `MERGE INTO` upserts, indexing, and governance of an enterprise RDBMS[cite: 2]!

### Step 02: Sub-Layer 5A (Part 1) — Apache Parquet Columnar Internals (Week 30 — Part B)
* **Why It Matters:** Delta Lake stores all actual data as **Apache Parquet** files[cite: 2]. Understanding how Parquet is structured inside gives you mastery over query performance.
* **Exact Topics to Master:**
  * `- [ ]` **Row-Oriented (Oracle/Postgres OLTP) vs. Columnar Storage (Parquet OLAP):** Why reading 3 columns out of a 100-column table scans 100% of disk blocks in a row database, but scans only 3% of bytes in Parquet.
  * `- [ ]` **Internal Anatomy of a `.parquet` File:**
    * **Header (`PAR1` magic bytes)**
    * **Row Groups** (Horizontal slices of rows, typically 128MB–1GB)
    * **Column Chunks & Pages** (Vertical slices compressed with **Snappy / Zstd**, Run-Length Encoding `RLE`, and Dictionary Encoding)
    * **File Footer Metadata:** Stores exact **Min/Max statistics** (`min_amount`, `max_amount`, `null_count`) for every Column Chunk—enabling **Data Skipping / Predicate Pushdown** so Spark skips reading entire files that don't match your `WHERE` clause!

### Step 03: Sub-Layer 5A (Part 2) — AWS S3 & Local MinIO Object Storage (`s3a://`) (Week 31 — Part A)
* **Why It Matters:** In your local Docker lab, **MinIO** provides a 100% AWS S3-compatible server (`http://finstream-minio:9000`), and switching from local MinIO to production **AWS S3** requires changing only 1 environment variable (`S3_ENDPOINT`)[cite: 2]!
* **Exact Topics to Master:**
  * `- [ ]` Configuring PySpark's `hadoop-aws` (`org.apache.hadoop:hadoop-aws`) and `S3AFileSystem` connector (`spark.hadoop.fs.s3a.*`).
  * `- [ ]` **Designing Lakehouse S3 Bucket Prefixes:**
    * `s3a://finstream-lakehouse/bronze/` (Raw append-only CDC audit history)
    * `s3a://finstream-lakehouse/silver/` (ACID `MERGE INTO` deduplicated, PII-masked current state tables)[cite: 2]
    * `s3a://finstream-lakehouse/checkpoints/` (PySpark Structured Streaming fault-tolerant checkpoints)
  * `- [ ]` **Securing Credentials on Linux (`/etc` & Octal Permissions):** Storing S3/MinIO access keys securely in `/etc/pipeline/` with `chmod 600` (`rw-------`) so only the pipeline owner account can read them[cite: 5].
* **Hands-On Mini-Project 5A:** Deploy `minio/minio` in Docker, automatically create the `finstream-lakehouse` bucket, and configure your Layer-04 PySpark container to write partitioned Parquet files to `s3a://finstream-lakehouse/`[cite: 2].

### Step 04 & Step 05: Sub-Layer 5B (Part 1) — Delta Lake Architecture & `_delta_log` Internals (Week 31 — Part B)
* **Why You Will Master This Instantly:** As an Oracle GoldenGate Administrator, you already understand how **Oracle Redo Logs** and **Checkpoints** work. **Delta Lake's `_delta_log` directory is literally a Redo Log + Checkpoint system for S3 Parquet files!**
* **Exact 1-to-1 Architectural Mapping (Oracle RDBMS / GoldenGate ➔ Delta Lake on S3):**

| Your Oracle / GoldenGate Concept | Delta Lake Equivalent (`_delta_log/`) | How It Works on AWS S3 / MinIO |
| :--- | :--- | :--- |
| Oracle Datafiles (`*.dbf` blocks) | **Data Parquet Files (`part-00001-*.snappy.parquet`)** | Immutable columnar files holding the actual table rows on S3[cite: 2]. |
| Online Redo Log / Trail Commit Record | **Delta Commit JSON (`_delta_log/00000000000000000001.json`)** | Atomic JSON file recording which Parquet files were `add`ed or logically `remove`d in that transaction. |
| Oracle Database Checkpoint (`CKPT`) | **Delta Checkpoint Parquet (`0000000000.checkpoint.parquet`)** | Aggregates all previous JSON commit logs into a fast Parquet snapshot so readers don't parse thousands of JSONs. |
| Oracle Undo Tablespace (`AS OF SCN`) | **Delta Time Travel (`VERSION AS OF 5` / `TIMESTAMP AS OF`)** | Reads older `_delta_log` versions and their preserved Parquet files to query historical table state! |
| Oracle `DBMS_REDEFINITION` / Online Shrink | **Delta `OPTIMIZE` + `VACUUM`** | `OPTIMIZE` compacts small files into larger ones; `VACUUM` physically deletes orphaned files older than 7 days. |

### Step 06: Sub-Layer 5B (Part 2) — Real-Time CDC Upserts (`foreachBatch` + `MERGE INTO`) (Week 32)
* **Why It Matters:** This is the centerpiece of **Layer-05**[cite: 2] and one of the most heavily tested hands-on coding tasks in ₹25–45 LPA Data Engineering interviews: *"Write a PySpark Structured Streaming job that applies GoldenGate `I`, `U`, and `D` CDC events to a Delta table on S3."*
* **Exact Concepts & Code Pattern to Master (`Sub-Layer 5B`[cite: 2]):**
  * `- [ ]` **Why Append Mode Isn't Enough for Silver Tables:** Writing CDC streams in `append` mode works for a **Bronze** audit log, but your **Silver** operational table must reflect the *current* row state (updating existing rows on `'U'` and deleting rows on `'D'`)[cite: 2].
  * `- [ ]` **The Idempotent `foreachBatch` + `DeltaTable.merge()` Pattern[cite: 2]:**
    ```python
    delta_target = DeltaTable.forPath(spark, "s3a://finstream-lakehouse/silver/upi_transactions")

    (
        delta_target.alias("target")
        .merge(
            source=deduped_microbatch_df.alias("source"),
            condition="target.txn_id = source.txn_id"
        )
        # 1. Handle GoldenGate / Debezium DELETE ('D') -> Remove row from active Silver table
        .whenMatchedDelete(condition="source.op_type = 'D'")
        # 2. Handle UPDATE ('U') or Late Retry -> Only update if incoming SCN is newer!
        .whenMatchedUpdateAll(
            condition="source.op_type != 'D' AND source.scn > target.scn"
        )
        # 3. Handle INSERT ('I') -> Insert only if it is not a Delete tombstone
        .whenNotMatchedInsertAll(condition="source.op_type != 'D'")
        .execute()
    )
    ```
  * `- [ ]` **Notice the `source.scn > target.scn` Guard:** Even if a delayed network partition replays an older GoldenGate message from 10 minutes ago, your Delta table compares the Oracle `SCN` (or Postgres `LSN`) and refuses to overwrite newer data with stale data[cite: 2]!
* **Hands-On Mini-Project 5B:** Connect your Layer-04 PII-masked PySpark stream to a Delta table on S3/MinIO (`s3a://finstream-lakehouse/silver/upi_transactions`), fire live `INSERT`, `UPDATE`, and `DELETE` events from Layer-01/02/03, and inspect `_delta_log/*.json` to watch Delta Lake atomically add new Parquet files and mark old versions as `remove`[cite: 2].

### Step 07: Time Travel, Schema Evolution (`mergeSchema`) & Change Data Feed (`CDF`) (Week 33 — Part A)
* **Why It Matters:** Connects **Layer-05 (Storage)** directly to **Layer-06 (Medallion Gold Modeling)** and **Layer-07 (Real-Time AI Vector Embedding Pipeline)**[cite: 2].
* **Exact Topics to Master:**
  * `- [ ]` **Enabling Change Data Feed (`delta.enableChangeDataFeed = true`):** When you enable CDF on a Delta Lake table, Delta automatically records row-level `_change_type` metadata (`insert`, `update_preimage`, `update_postimage`, `delete`) alongside `_commit_version` and `_commit_timestamp`. Downstream layers (Layer-06 & Layer-07) can read *only* the newly changed rows since the last commit version instead of rescanning the entire table!
  * `- [ ]` **Automatic Schema Evolution (`spark.databricks.delta.schema.autoMerge.enabled = true`):** Allowing newly added source columns (like `risk_score` from your Layer-03 Schema Registry evolution test) to automatically evolve the target Delta table schema without pipeline downtime[cite: 2].
  * `- [ ]` **Time Travel Queries & Instant Rollbacks (`RESTORE TABLE`):**
    ```sql
    -- Query table state as of Version 2 (before an accidental batch update)
    SELECT * FROM delta.`s3a://finstream-lakehouse/silver/upi_transactions` VERSION AS OF 2;
    -- Instantly roll back a production table to a clean historical version
    RESTORE TABLE delta.`s3a://finstream-lakehouse/silver/upi_transactions` TO VERSION AS OF 2;
    ```

### Step 08: Lakehouse Performance Engineering — `OPTIMIZE`, `ZORDER`, Deletion Vectors & `VACUUM` (Week 33 — Part B)
* **Why It Completes Layer-05:** A streaming job running every 5 seconds creates **17,280 tiny Parquet files per day** (the notorious **Small-File Problem**), which degrades analytical query speeds.
* **Exact Topics to Master:**
  * `- [ ]` **Bin-Packing Compaction (`OPTIMIZE`):** Coalescing hundreds of small streaming Parquet files into optimal 128MB–1GB files without blocking concurrent streaming writes!
  * `- [ ]` **Multi-Dimensional Clustering (`ZORDER BY (customer_id, txn_status)` & Liquid Clustering):** Co-locating related customer transactions inside the same Parquet files so Layer-06/09 queries skip 95%+ of files.
  * `- [ ]` **Copy-on-Write (CoW) vs. Merge-on-Read (Deletion Vectors):** How modern Delta Lake uses **Deletion Vectors** (soft-delete bitmaps) so a single GoldenGate `DELETE` doesn't have to rewrite a 1GB Parquet file immediately.
  * `- [ ]` **Storage Cleanup (`VACUUM RETAIN 168 HOURS`) & Cron Automation:** Scheduling automated table maintenance (`OPTIMIZE` + `VACUUM`) via a secured Linux script (`/opt/spark/scripts/delta_maintenance.sh` with `chmod 750`) and `crontab` (`*/30 * * * 1-5`) logging to `/var/log/delta_maintenance.log`[cite: 5].

---

## 🏆 Layer-05 Master Capstone Deliverable (Connecting Layer-04 ➔ Layer-05 ➔ Layer-06)

**Project Name:** `finstream-layer5-delta-lakehouse` — *Zero-Data-Loss ACID Cloud Data Lakehouse on AWS S3 / MinIO with Real-Time CDC `MERGE INTO`, Time Travel & Change Data Feed*[cite: 2]

### How the Dots Connect Across Layers:
1. **Input from Layer-04:** Receives deduplicated (by Oracle `SCN` / Postgres `LSN`), PII-governed (`[Aadhaar Redacted]`, masked PAN `AB***1234F`, masked Phone) streaming micro-batches from **PySpark Structured Streaming**[cite: 2].
2. **Execution in Layer-05:**
   * **Sub-Layer 5A (Cloud Object Storage & Bronze Landing):** Lands raw immutable CDC history as partitioned columnar Parquet/Delta files in `s3a://finstream-lakehouse/bronze/` (backed by **AWS S3 Free Tier** or local **MinIO** container)[cite: 2].
   * **Sub-Layer 5B (ACID Silver Upserts & Change Data Feed):** Executes idempotent `DeltaTable.merge()` (`MERGE INTO`) operations across `silver/upi_transactions`, `silver/support_tickets`, `silver/customers`, and `silver/accounts`—applying live `INSERT`, `UPDATE` (guarded by `source.scn > target.scn`), and `DELETE` tombstones with full ACID guarantees and `enableChangeDataFeed = true`[cite: 2].
3. **Output to Layer-06:** Exposes clean, ACID-compliant, time-travel-ready **Bronze and Silver Delta Lake Tables** with an active **Change Data Feed (`CDF`)**, 100% ready for **Layer-06 (`Databricks / Snowflake + dbt Core`)** to model into **Gold Star-Schema Business & AI Tables**[cite: 2]!

---

## ✅ Layer-05 Execution Checklist (Weeks 30–33 Tracker)

- [ ] **Week 30 (Part A):** Complete **Step 01 (Warehouse vs. Data Lake vs. Lakehouse)** — Understand why enterprises pair cheap S3 object storage with Open Table Formats[cite: 2].
- [ ] **Week 30 (Part B):** Complete **Step 02 (`Layer 5A`: Parquet Columnar Internals)** — Master Row Groups, Column Chunks, Snappy/Zstd compression, and Footer Min/Max Data Skipping.
- [ ] **Week 31 (Part A):** Complete **Step 03 (`Layer 5A`: AWS S3 & Local MinIO Setup)** — Configure PySpark `hadoop-aws` (`s3a://`), secure `/etc/pipeline/` credentials with `chmod 600`[cite: 5], and land partitioned Parquet files on S3/MinIO[cite: 2].
- [ ] **Week 31 (Part B):** Complete **Steps 04 & 05 (`Layer 5B`: Delta Lake & `_delta_log` Internals)** — Map your Oracle Redo/Checkpoint knowledge to Delta Lake's `_delta_log/*.json` and `.checkpoint.parquet` files.
- [ ] **Week 32:** Complete **Step 06 (`Layer 5B`: Real-Time CDC `MERGE INTO` Upserts)** — Implement `foreachBatch` + `DeltaTable.merge()` to apply GoldenGate/Debezium `I`, `U`, and `D` events with `SCN` ordering guards[cite: 2].
- [ ] **Week 33 (Part A):** Complete **Step 07 (Time Travel, Schema Evolution & Change Data Feed)** — Enable `delta.enableChangeDataFeed = true`, test `VERSION AS OF` queries, and verify `autoMerge` schema evolution[cite: 2].
- [ ] **Week 33 (Part B):** Complete **Step 08 & Layer-05 Master Capstone Project** — Run `OPTIMIZE`, `ZORDER BY`, and `VACUUM` via an automated cron maintenance job (`*/30 * * * 1-5`)[cite: 5] and verify end-to-end Kafka ➔ PySpark ➔ S3 Delta Lake ACID replication[cite: 2].
