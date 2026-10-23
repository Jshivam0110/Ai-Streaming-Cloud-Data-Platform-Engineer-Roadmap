# ⚡ Layer-04: Stream Processing, Stateful Deduplication & PII Governance Roadmap

### Distributed Micro-Batch Processing, Event-Time Watermarking, SCN Deduplication & In-Flight PII Masking with PySpark

![Layer-4 Curated Roadmap](https://img.shields.io/badge/LAYER--4-STREAM%20PROCESSING%20%26%20PII%20GOVERNANCE-2ea44f?style=for-the-badge&labelColor=555555)
![Stack](https://img.shields.io/badge/STACK-APACHE%20SPARK%20%7C%20PYSPARK%20STRUCTURED%20STREAMING%20%7C%20PYTHON-007ec6?style=for-the-badge&labelColor=555555)
![Handoff Ready](https://img.shields.io/badge/HANDOFF%20READY-LAYER--5%20AWS%20S3%20%26%20DELTA%20LAKE%20ACID%20MERGE-e05d44?style=for-the-badge&labelColor=555555)

---

> **Objective:** Master the #1 Distributed Data Processing Engine in the world (**Apache Spark / PySpark**) and its real-time engine (**PySpark Structured Streaming**) to consume live CDC streams from **Layer-03 (`Apache Kafka`)**, perform stateful deduplication using Oracle `SCN` / Postgres `LSN` (`Layer 4A`)[cite: 2], mask sensitive customer PII in memory (`Layer 4B`)[cite: 2], and emit clean streams to **Layer-05 (`AWS S3 + Delta Lake`)**[cite: 2].
> **Target Timeline:** Month 7 (Weeks 25–29 | 4 Weeks Study + 1 Buffer/Capstone Week | ~9 Hours/Week)
> **100% Free Lab Stack:** Open-Source `Apache Spark / PySpark` (Local Docker Container in `/opt`[cite: 2, 5]) + `Databricks Community / Free Edition`[cite: 2].

---

## 🗺️ Layer-04 Sequential Learning Path Flowchart

```text
    (Input from Layer-03: Partitioned, Schema-Validated Kafka CDC Streams [JSON/Avro])
                                          │
                                          ▼
  [ Step 01 ]  Apache Spark Internal Architecture (Driver, Executors, DAG, Catalyst, Lazy Eval)
                                          │
                                          ▼
  [ Step 02 ]  PySpark Core & DataFrame API Mastery (Schemas, Nested JSON Flattening, Joins)
                                          │
                                          ▼
  [ Step 03 ]  PySpark Structured Streaming Internals (Unbounded Tables, Triggers, Checkpoints)
                                          │
                                          ▼
  [ Step 04 ]  Consuming Kafka CDC Streams in PySpark (from_json, Deserialization, Offsets)
                                          │
                                          ▼
  [ Step 05 ]  Layer 4A Deep Dive: Event-Time vs. Processing-Time, Watermarking & SCN Deduplication
                                          │
                                          ▼
  [ Step 06 ]  Layer 4B Deep Dive: In-Flight PII Governance & Regex/SHA-256 Masking (Native & UDFs)
                                          │
                                          ▼
  [ Step 07 ]  Spark Performance Tuning, Skew Join Handling & Databricks Auto Loader
                                          │
                                          ▼
        🚀 READY FOR LAYER-05 (AWS S3 Cloud Storage + Delta Lake ACID MERGE INTO Upserts)
```

---

## 📚 Master Curated Learning Directory (Layer-04 Complete)

Every reference below is verified and selected for **plain, crystal-clear English**, **interactive iPad/whiteboard visual diagrams**, and **production hands-on PySpark engineering**:

| Step | Skill / Technology Layer | Top Instructor(s) | Curated Video / Playlist Reference (Verified Links) | Official Docs & Free Lab References | Why This Reference is the #1 Pick |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Apache Spark Architecture & Internals** | **Darshil Parmar** & **Ansh Lamba** | • [Learn Apache Spark in 10 Minutes \| Visual Step-by-Step Guide (Darshil Parmar)](http://www.youtube.com/watch?v=v_uodKAywXA)<br>• [Apache Spark - The Ultimate Guide [From ZERO To PRO - 6 Hours] (Ansh Lamba)](http://www.youtube.com/watch?v=FNJze2Ea780) | • [Apache Spark Cluster Mode Overview Docs](https://spark.apache.org/docs/latest/cluster-overview.html) | **Darshil** and **Ansh** visually draw how the Spark Driver, Cluster Manager, Worker Executors, Partitions, and Narrow vs. Wide Shuffles work in memory. |
| **02** | **PySpark DataFrame API (Zero to Hero)** | **Ansh Lamba**, **Subham Khandelwal (`Ease With Data`)** & **freeCodeCamp** | • [PySpark Tutorial \| Full Course (From Zero to Pro - 6 Hours) (Ansh Lamba)](http://www.youtube.com/watch?v=94w6hPk7nkM)<br>• [PySpark - Zero to Hero Full Playlist (Ease With Data)](http://www.youtube.com/playlist?list=PL2IsFZBGM_IHCl9zhRVC1EXTomkEp_1zm)<br>• [PySpark Tutorial for Beginners (freeCodeCamp)](http://www.youtube.com/watch?v=_C8kWso4ne4) | • [PySpark SQL & DataFrame Official API Reference](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/index.html) | **Ansh Lamba's** 6-hour masterclass and **Subham's (`Ease With Data`)** playlist are India's highest-rated resources for learning PySpark transformations with zero fluff. |
| **03** | **PySpark Structured Streaming Architecture & Triggers** | **Ansh Lamba** & **Subham Khandelwal (`Ease With Data`)** | • [PySpark Streaming Full Course \| Big Data With Apache Spark (Ansh Lamba)](http://www.youtube.com/watch?v=r7FTCuTl84g)<br>• [Spark Streaming with PySpark \| Structured Streaming Full Playlist (Ease With Data)](http://www.youtube.com/playlist?list=PL2IsFZBGM_IEtp2fF5xxZCS9CYBSHV2WW)<br>• [02 How Spark Streaming Works Under the Hood (Ease With Data)](http://www.youtube.com/watch?v=FxyRQSeWga8)<br>• [11 Spark Streaming Triggers - Once, Processing Time & Continuous (Ease With Data)](http://www.youtube.com/watch?v=otioHw49Iic) | • [Structured Streaming Programming Guide](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html) | Explains the **Unbounded Input Table** mental model, micro-batch execution, and fault-tolerant **Checkpointing (`offsets/` & `commits/`)**[cite: 2] with live animations. |
| **04** | **Consuming Kafka CDC Streams in PySpark** | **Subham Khandelwal (`Ease With Data`)** & **The Data and AI Guy** | • [10 Spark Streaming Read from Kafka \| Real-Time Streaming Hands-On (Ease With Data)](http://www.youtube.com/watch?v=-vPJ6VT9SGs)<br>• [Build a PySpark CDC Pipeline with Debezium & Kafka Step-by-Step (The Data and AI Guy)](http://www.youtube.com/watch?v=fV8EFR27gE8) | • [Structured Streaming + Kafka Integration Guide](https://spark.apache.org/docs/latest/structured-streaming-kafka-integration.html) | Shows exact production code for `spark.readStream.format("kafka")`, casting binary `key`/`value` bytes to strings, and unpacking nested GoldenGate/Debezium JSON envelopes. |
| **05** | **Layer 4A: Watermarking, Late Data & Stateful SCN Deduplication** | **Subham Khandelwal (`Ease With Data`)**, **Timeplus** & **GraphL** | • [14 Spark Streaming Event vs Processing Time \| Late Arrival of Data \| Watermarks (Ease With Data)](http://www.youtube.com/watch?v=a9jNGTe4cyg)<br>• [Understanding Watermark in Stream Processing in an Interactive Way (Timeplus)](http://www.youtube.com/watch?v=BTAGOHeZcDo)<br>• [Spark Structured Streaming Explained: Watermarks, State, CDC & Replay (GraphL)](http://www.youtube.com/watch?v=8xd6A__TyhE) | • [Handling Late Data and Watermarking in PySpark Docs](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html#handling-late-data-and-watermarking) | Directly teaches **Layer 4A**[cite: 2]: how `.withWatermark("op_ts", "10 minutes")` bounds state memory in RocksDB and how `dropDuplicatesWithinWatermark` eliminates CDC retries[cite: 2]. |
| **06** | **Layer 4B: In-Flight PII Masking, Regex & Native Spark Functions vs. UDFs** | **Ansh Lamba** & **Subham Khandelwal (`Ease With Data`)** | • [PySpark Tutorial Full Course — Functions, Regex & UDFs Module (Ansh Lamba)](http://www.youtube.com/watch?v=94w6hPk7nkM)<br>• [Spark Declarative Pipelines Full Course (Ansh Lamba)](http://www.youtube.com/watch?v=EJJNoUKSc9w) | • [`pyspark.sql.functions.regexp_replace` & `sha2` Docs](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/functions.html) | Directly covers **Layer 4B**[cite: 2]: why native Catalyst expressions (`regexp_replace`, `sha2`) are 10x faster than Python UDFs for masking `[Aadhaar Redacted]`, PAN, and Phone numbers in flight[cite: 2]. |
| **07** | **PySpark Performance Optimization, Auto Loader & Interview Scenarios** | **Ansh Lamba** & **Subham Khandelwal (`Ease With Data`)** | • [PySpark Optimization Full Course 2025 [Step-By-Step Guide] (Ansh Lamba)](http://www.youtube.com/watch?v=CY_WaxCxJco)<br>• [Databricks X PySpark INTERVIEW QUESTIONS (2026 Guide) \| Real-Time Scenarios (Ansh Lamba)](http://www.youtube.com/watch?v=__9tqYjEJhE)<br>• [24 Auto Loader in Databricks \| Schema Evolution Modes (Ease With Data)](http://www.youtube.com/watch?v=g7d1U2_dWS8) | • [Spark SQL Performance Tuning Guide (AQE & Broadcast Joins)](https://spark.apache.org/docs/latest/sql-performance-tuning.html) | Prepares you for the toughest ₹25–45 LPA interview questions: Out-Of-Memory (OOM) debugging, Data Skew, Broadcast Joins, Adaptive Query Execution (AQE), and Checkpointing recovery. |

---

## 🔍 Step-by-Step Deep Dive: Exact Syllabus, OGG Mapping & Mini-Projects

### Step 01: Apache Spark Internal Architecture & Why Classic OGG Replicat Hits a Wall (Week 25 — Part A)
* **Why You Need Spark After GoldenGate & Kafka:**
  In traditional Oracle-to-Oracle replication, a single **GoldenGate Replicat** (or Coordinated/Parallel Replicat) applies SQL row-by-row to a target RDBMS. When you stream **millions of events per minute** from 50+ microservices into a Cloud Data Lakehouse while joining lookup tables and masking PII in flight, a single node cannot keep up. **Apache Spark** distributes that stream processing across a cluster of parallel **Executors** in RAM!
* **Exact Topics to Master:**
  * `- [ ]` **Spark Cluster Topology:** `Driver Program` (`SparkSession`), `Cluster Manager` (Standalone / YARN / Kubernetes), and `Worker Executors` (Task slots & JVM memory).
  * `- [ ]` **Lazy Evaluation & DAG (Directed Acyclic Graph):** Why transformations (`select`, `filter`, `withColumn`, `join`) do nothing until an Action (`writeStream`, `count`, `collect`) triggers the **Catalyst Optimizer** and **Tungsten Execution Engine**.
  * `- [ ]` **Narrow vs. Wide Transformations (The #1 Interview Topic):**
    * **Narrow (`select`, `filter`, `withColumn`, `regexp_replace`):** 1 input partition maps to 1 output partition in memory—zero network shuffle!
    * **Wide (`groupBy`, `join`, `distinct`, `repartition`):** Requires shuffling data across the network (`spark.sql.shuffle.partitions`).

### Step 02: PySpark Core & Nested CDC JSON Flattening (Week 25 — Part B)
* **Why It Matters:** GoldenGate 26ai and Debezium emit deeply nested JSON messages containing `"before"`, `"after"`, `"op_type"`, and `"tokens": {"CSN": "..."}`. You must master explicit `StructType` schema definitions to unpack them cleanly.
* **Exact Topics to Master:**
  * `- [ ]` **Explicit Schema Enforcement (`StructType` & `StructField`):** Why production streaming pipelines **never** use `inferSchema=True` (it forces an extra pass over data and breaks on null batches).
  * `- [ ]` **Unpacking Nested CDC Envelopes (`from_json` & `col("data.after.*")`):** Extracting `op_type` (`I`, `U`, `D`), Commit `SCN`/`LSN`, and dynamically selecting `BEFORE` image keys on `DELETE` (`WHEN op_type == 'D' THEN before.txn_id ELSE after.txn_id`).
  * `- [ ]` **Stream-Static Joins (Broadcast Lookup Joins):** Joining a live Kafka stream of `UPI_TRANSACTIONS` against a static/reference dimension table (e.g., `MERCHANT_RISK_WATCHLIST`) using `broadcast()` to enrich transactions in real time without shuffling the stream.

### Step 03: PySpark Structured Streaming Internals & Checkpointing (Week 26 — Part A)
* **Why It Matters:** Just like **Oracle GoldenGate uses Checkpoint files (`dirchk/*.cpe`)** to remember the last Trail RBA it read, **PySpark Structured Streaming uses a Checkpoint Directory** to guarantee **Exactly-Once** fault tolerance[cite: 2]!
* **Exact 1-to-1 Mapping (GoldenGate Replicat ➔ PySpark Structured Streaming):**

| Your Oracle GoldenGate Concept | PySpark Structured Streaming Equivalent | How It Guarantees Zero Data Loss |
| :--- | :--- | :--- |
| GoldenGate Trail File (`ex000001`) | **Unbounded Input DataFrame (`readStream`)** | Treats the incoming Kafka stream as an infinitely appending table. |
| `GROUPTRANSOPS` / BatchSQL | **Trigger Interval (`processingTime='5 seconds'` or `availableNow=True`)** | Groups incoming Kafka events into deterministic micro-batches. |
| Read Checkpoint (`dirchk/rep.cpe`) | **Checkpoint `offsets/` Directory (WAL)** | Records exact starting and ending Kafka partition offsets *before* executing the micro-batch. |
| Replicat Checkpoint Table (`GG_CHKPT`) | **Checkpoint `commits/` Directory** | Records micro-batch completion *after* output is safely written to Layer-05 S3/Delta. |
| Bounded Recovery (`BR`) Memory | **Checkpoint `state/` Directory (RocksDB State Store)** | Persists watermarked keys and aggregations across micro-batches for deduplication[cite: 2]. |

### Step 04: Consuming Layer-03 Kafka CDC Streams in PySpark (Week 26 — Part B)
* **Exact Topics to Master:**
  * `- [ ]` Configuring the Spark-Kafka connector package (`org.apache.spark:spark-sql-kafka-0-10_2.12`) inside your Docker Spark container (installed under `/opt/spark`[cite: 5]).
  * `- [ ]` Reading multiple topics simultaneously (`finstream.oracle.upi_transactions`, `finstream.oracle.support_tickets`, `finstream.postgres.customers`, `finstream.postgres.accounts`) with `startingOffsets="earliest"` and `maxOffsetsPerTrigger=10000` (backpressure protection so a huge backlog doesn't crash executor RAM).
* **Hands-On Mini-Project 4A:** Write a PySpark Structured Streaming job that connects to `finstream-kafka-kraft:29092`, deserializes the binary Kafka `key` and `value` columns, parses the JSON payload using an explicit `StructType`, and prints live formatted CDC micro-batches to the console.

### Step 05: Sub-Layer 4A Deep Dive — Event-Time Watermarking & Stateful Deduplication (Week 27)
* **Why It Matters:** In distributed systems, there are two clocks:
  1. **Event Time (`op_ts`):** When the customer actually swiped their card in Oracle 26ai (`10:00:01 AM`).
  2. **Processing Time (`current_timestamp()`):** When PySpark actually processes that message (`10:03:15 AM`—delayed by a 3-minute network blip).
* **Exact Concepts to Master (`Layer 4A`[cite: 2]):**
  * `- [ ]` **How Watermarking Works (`.withWatermark("event_timestamp", "10 minutes")`):** Tells Spark: *"Maintain state in memory for events up to 10 minutes late; automatically purge state older than `max(event_timestamp) - 10 minutes` so Executor RAM never runs out (OOM)!"*
  * `- [ ]` **Two-Level CDC Deduplication Strategy:**
    1. **Cross-Batch Retry Deduplication:** Using `.withWatermark("event_timestamp", "10 minutes").dropDuplicates(["txn_id", "scn"])` so if GoldenGate or Kafka resends the exact same `(txn_id, scn)` event 2 minutes later, Spark silently drops the duplicate[cite: 2]!
    2. **Intra-Batch Latest-State Consolidation (Window `ROW_NUMBER` inside `foreachBatch`):** If a single 5-second micro-batch contains 3 updates to `TXN-501` (`SCN 101`, `SCN 102`, `SCN 103`), using `ROW_NUMBER() OVER (PARTITION BY txn_id ORDER BY scn DESC) = 1` picks the latest authoritative transaction state before merging into Layer-05[cite: 2].
* **Hands-On Mini-Project 4B:** Inject 5 duplicate GoldenGate retry events with identical `(txn_id, scn)` and 2 out-of-order `SCN` updates into your Layer-03 Kafka topic, and verify that your PySpark stateful deduplication pipeline outputs exactly 1 authoritative record per transaction[cite: 2].

### Step 06: Sub-Layer 4B Deep Dive — In-Flight PII Masking & Data Privacy Engine (Week 28)
* **Why It Matters:** When customer support tickets or KYC records flow from Oracle/Postgres towards your Cloud Lakehouse (Layer 5–6) and AI Embedding APIs (Layer 7), leaking unmasked government IDs or phone numbers violates data privacy laws[cite: 2]. You must sanitize PII **in flight** inside PySpark (`Layer 4B`)[cite: 2].
* **Exact Concepts to Master (`Layer 4B`[cite: 2]):**
  * `- [ ]` **Why Native Spark SQL Functions Beat Python UDFs:** Standard `@udf` functions serialize rows from the JVM into a separate Python process via Py4J (causing massive CPU/serialization bottlenecks). Always prefer **Native Spark Catalyst Functions** (`regexp_replace`, `sha2`, `concat`, `mask`) or **Vectorized Pandas UDFs (`@pandas_udf`)**!
  * `- [ ]` **3-Tier In-Flight PII Governance Rules for `FinStream-AI`[cite: 2]:**
    1. **Strict Government ID Redaction:** Enforce that any KYC reference column or free-text string matching a national ID pattern is immediately replaced with the strict placeholder `[Aadhaar Redacted]`[cite: 2].
    2. **PAN Number Partial Masking / Tokenization:** Mask 10-character Indian PAN numbers (`[A-Z]{5}[0-9]{4}[A-Z]{1}`) in `pan_number` and `support_notes` into `AB***1234F` or deterministic `sha2(col("pan_number"), 256)` hashes (so you can still join records across tables without exposing raw PANs!)[cite: 2].
    3. **Phone & Email Redaction:** Mask phone numbers (`+91-9820112233` ➔ `+91-******2233`) and emails (`aarav.k@example.in` ➔ `a*****@example.in`) inside both structured columns and unstructured `support_notes` text before Layer-07 AI vectorization[cite: 2].
* **Hands-On Mini-Project 4C:** Build a reusable PySpark transformation module (`pii_governance.py`) using chained `regexp_replace` and `sha2` expressions that scrubs PANs, phone numbers, emails, and ensures `[Aadhaar Redacted]` compliance across streaming DataFrames at 50,000+ rows/sec[cite: 2].

### Step 07: Performance Tuning, Skew Handling & Databricks Auto Loader (Week 29 — Buffer & Capstone)
* **Why It Completes Layer-04:** Ensures your streaming job runs 24/7 in production without memory leaks or lag spikes.
* **Exact Topics to Master:**
  * `- [ ]` **Tuning `spark.sql.shuffle.partitions`:** Why the default `200` shuffle partitions is too slow for small streaming micro-batches (set to `4` or `8` on local Docker; use **Adaptive Query Execution `spark.sql.adaptive.enabled=true`** in cloud).
  * `- [ ]` **RocksDB State Store Provider:** Configuring `spark.sql.streaming.stateStore.providerClass` to use RocksDB instead of JVM heap memory so stateful watermarking never triggers JVM Garbage Collection pauses.
  * `- [ ]` **Structured Streaming `foreachBatch` Sink Pattern:** How `writeStream.foreachBatch(process_microbatch)` lets you apply complex deduplication, PII masking, and multi-target writes within each micro-batch before handing off to **Layer-05 (`AWS S3 + Delta Lake`)**[cite: 2].

---

## 🏆 Layer-04 Master Capstone Deliverable (Connecting Layer-03 ➔ Layer-04 ➔ Layer-05)

**Project Name:** `finstream-layer4-pyspark-streaming` — *Real-Time Stateful CDC Stream Processor, SCN Deduplicator & In-Flight PII Governance Engine*[cite: 2]

### How the Dots Connect Across Layers:
1. **Input from Layer-03:** Consumes live, primary-key-partitioned, schema-validated CDC event streams from your **Apache Kafka (KRaft)** topics (`finstream.oracle.upi_transactions`, `finstream.oracle.support_tickets`, `finstream.postgres.customers`, `finstream.postgres.accounts`)[cite: 2].
2. **Execution in Layer-04:**
   * **Sub-Layer 4A (Stateful Deduplication):** Applies a 10-minute Event-Time Watermark (`withWatermark`) to handle late-arriving messages, drops network-retry duplicates by `(primary_key, scn/lsn)`, and consolidates multiple rapid updates within the same micro-batch using `ROW_NUMBER() OVER (PARTITION BY pk ORDER BY scn DESC) = 1`[cite: 2].
   * **Sub-Layer 4B (In-Flight PII Masking):** Scrubs both structured columns (`pan_number`, `phone_number`, `email`, `kyc_ref`) and free-text `support_notes` in memory using native Spark Catalyst regex & SHA-256 functions—replacing any sensitive national ID patterns with `[Aadhaar Redacted]` and masking PAN/Phone numbers before a single byte is written to disk[cite: 2].
3. **Output to Layer-05:** Emits clean, deduplicated, PII-compliant micro-batches with fault-tolerant checkpointing (`/opt/spark/checkpoints`[cite: 5]), 100% ready for **Layer-05 (`AWS S3 + Delta Lake ACID MERGE INTO`)**[cite: 2]!

---

## ✅ Layer-04 Execution Checklist (Weeks 25–29 Tracker)

- [ ] **Week 25 (Part A):** Complete **Step 01 (Spark Architecture & Internals)** — Master Driver, Executors, Catalyst Optimizer, Lazy Evaluation, and Narrow vs. Wide Transformations.
- [ ] **Week 25 (Part B):** Complete **Step 02 (PySpark DataFrame API)** — Master explicit `StructType` schemas, unpacking nested GoldenGate/Debezium JSON payloads (`from_json`), and Broadcast Lookup Joins.
- [ ] **Week 26 (Part A):** Complete **Step 03 (Structured Streaming & Checkpointing)** — Map your GoldenGate Checkpoint (`.cpe`) knowledge to Spark's `offsets/`, `commits/`, and `state/` checkpoint directories[cite: 2].
- [ ] **Week 26 (Part B):** Complete **Step 04 (Consuming Kafka CDC in PySpark)** — Connect PySpark to `finstream-kafka-kraft:29092` with `maxOffsetsPerTrigger` backpressure control[cite: 2].
- [ ] **Week 27:** Complete **Step 05 (`Layer 4A`: Watermarking & SCN Deduplication)** — Implement `.withWatermark()` + `.dropDuplicates()` and intra-batch `SCN` window ranking to guarantee zero duplicate CDC events[cite: 2].
- [ ] **Week 28:** Complete **Step 06 (`Layer 4B`: In-Flight PII Masking Engine)** — Build native `regexp_replace` & `sha2` transformations to mask PANs, phone numbers, and enforce `[Aadhaar Redacted]` compliance in structured columns and free-text support notes[cite: 2].
- [ ] **Week 29 (Buffer & Capstone Week):** Complete **Step 07 & Layer-04 Master Capstone Project** — Tune `spark.sql.shuffle.partitions`, enable RocksDB state management, and verify end-to-end Kafka-to-PySpark streaming in Docker[cite: 2].
