# 📡 Layer-03: Distributed Event Streaming & Schema Governance Roadmap

### High-Throughput CDC Event Buffering, Primary-Key Partitioning & Schema Registry Evolution

![Layer-03](https://img.shields.io/badge/LAYER--03-EVENT_STREAMING_BACKBONE-2ea44f?style=for-the-badge)
![Stack](https://img.shields.io/badge/STACK-APACHE_KAFKA_(KRAFT)_|_SCHEMA_REGISTRY_|_PYTHON-007ec6?style=for-the-badge)
![Handoff Ready](https://img.shields.io/badge/HANDOFF_READY-LAYER--4_PYSPARK_STRUCTURED_STREAMING-e05d44?style=for-the-badge)

---

> **Objective:** Master the #1 Distributed Event Streaming Platform in the industry (**Apache Kafka in ZooKeeper-less KRaft Mode**) and **Confluent Schema Registry** to buffer, validate, and partition real-time CDC streams arriving from **Layer-02 (`Oracle GoldenGate 26ai` & `Debezium`)**[cite: 2] before feeding **Layer-04 (`PySpark Structured Streaming`)**[cite: 2].
> **Target Timeline:** Month 6 (Weeks 21–24 | 4 Weeks | ~9 Hours/Week)
> **100% Free Lab Stack:** `Apache Kafka (KRaft Mode)` + `Confluent Schema Registry` + `Kafka UI` (100% Free Docker Compose setup) + `confluent-kafka` Python SDK[cite: 2].

---

## 🗺️ Layer-03 Sequential Learning Path Flowchart

```text
    (Input from Layer-02: OGG 26ai JSON/Avro LCRs + Debezium PostgreSQL CDC Envelopes)
                                          │
                                          ▼
  [ Step 01 ]  Why Event Streaming? Message Queues vs. Distributed Commit Logs (Kafka)
                                          │
                                          ▼
  [ Step 02 ]  Apache Kafka Core Architecture (Brokers, Topics, Partitions, Segments, Offsets)
                                          │
                                          ▼
  [ Step 03 ]  Modern ZooKeeper-Less Kafka (KRaft Mode) & Multi-Container Docker Lab Setup
                                          │
                                          ▼
  [ Step 04 ]  Layer 3B Deep Dive: Primary-Key Partitioning, Strict CDC Ordering & Consumer Groups
                                          │
                                          ▼
  [ Step 05 ]  Layer 3A Deep Dive: Schema Registry, Avro/JSON Schema & DDL Evolution Rules
                                          │
                                          ▼
  [ Step 06 ]  Production Reliability: ACKs, Idempotent Producers, Log Compaction & DLQs
                                          │
                                          ▼
  [ Step 07 ]  Python Kafka Engineering (`confluent-kafka`) & Live CDC Stream Verification
                                          │
                                          ▼
        🚀 READY FOR LAYER-04 (PySpark Structured Streaming, SCN Deduplication & PII Masking)
```

---

## 📚 Master Curated Learning Directory (Layer-03 Complete)

Every reference below is verified and selected for **plain, crystal-clear English**, **visual whiteboard/animated diagrams**, and **practical hands-on data engineering**:

| Step | Skill / Technology Layer | Top Instructor(s) | Curated Video / Playlist Reference (Verified Links) | Official Docs & Free Lab References | Why This Reference is the #1 Pick |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Distributed Event Streaming Fundamentals & Why Kafka?** | **Gaurav Sen**, **Piyush Garg** & **ByteByteGo** | • [Why Do We Need Kafka? (Piyush Garg)](http://www.youtube.com/watch?v=pl3sJ-RoD3Q)<br>• [What is a Message Queue and Where is it Used? (Gaurav Sen)](http://www.youtube.com/watch?v=oUJbuFMyBDk)<br>• [Apache Kafka: A Distributed Messaging System for Log Processing (Gaurav Sen)](http://www.youtube.com/watch?v=hNDjd9I_VGA)<br>• [Apache Kafka Fundamentals You Should Know (ByteByteGo)](http://www.youtube.com/watch?v=-RDyEFvnTXI) | • [Apache Kafka Official Introduction](https://kafka.apache.org/intro) | **Piyush Garg** and **Gaurav Sen** explain in crisp Indian English why traditional databases crash under high-velocity event ingestion and how an append-only commit log solves it. |
| **02** | **Apache Kafka Core Architecture (`Layer 3B` Foundation)** | **Piyush Garg**, **Nana Janashia** & **Darshil Parmar** | • [Apache Kafka Crash Course \| What is Kafka? (Piyush Garg)](http://www.youtube.com/watch?v=ZJJHm_bd9Zo)<br>• [Kafka Tutorial for Beginners \| Everything You Need to Get Started (TechWorld with Nana)](http://www.youtube.com/watch?v=QkdkLdMBuL0)<br>• [Learn Kafka in 10 Minutes \| Most Important Skill for Data Engineering (Darshil Parmar)](http://www.youtube.com/watch?v=Ydts27Qa8H0) | • [Kafka Design & Architecture Docs](https://kafka.apache.org/documentation/#design) | Uses interactive whiteboard diagrams and animations to demystify Brokers, Topics, Partitions, Offset pointers, and Consumer Groups in under 90 minutes. |
| **03** | **Modern Kafka (`KRaft` Mode) & Docker Compose Setup** | **Nana Janashia**, **Nanthakumaran** & **Java Techie** | • [Kafka Crash Course - Hands-On Project in Docker & Python (TechWorld with Nana)](http://www.youtube.com/watch?v=B7CwU_tNYIE)<br>• [Kafka with KRaft Setup Using Docker Compose (Nanthakumaran)](http://www.youtube.com/watch?v=aTl2iSCynVc)<br>• [How to Install Kafka Using Docker & Docker Compose (Java Techie)](http://www.youtube.com/watch?v=EiMi11slVnY) | • [Kafka KRaft (Kafka Raft Metadata) Official Docs](https://kafka.apache.org/documentation/#kraft) | Shows how to deploy modern **ZooKeeper-less Kafka (KRaft)** in Docker Compose[cite: 2] alongside a visual web dashboard (`Kafka UI`). |
| **04** | **Primary-Key Partitioning, Ordering Guarantees & Consumer Rebalancing (`Layer 3B`)** | **Hello Interview** & **Gaurav Sen** | • [Kafka System Design Deep Dive w/ Ex-Meta Staff Engineer (Hello Interview)](http://www.youtube.com/watch?v=DU8o-OTeoCc)<br>• [Kafka: Internal Algorithms (Gaurav Sen)](http://www.youtube.com/watch?v=mVu2iCt-eGc) | • [Confluent Consumer Group Protocol & Partition Assignment](https://docs.confluent.io/platform/current/clients/consumer.html) | Essential for cracking ₹25–45 LPA System Design interviews: explains how hashing the Primary Key guarantees strict row-level CDC ordering (`I -> U -> D`)[cite: 2]. |
| **05** | **Schema Registry, Avro / JSON Schema & Evolution (`Layer 3A`)** | **Confluent Developer**, **Java Techie** & **Shrayansh** | • [Confluent Schema Registry \| Apache Kafka 101 (2025 Edition)](http://www.youtube.com/watch?v=RgEoYw6u0sg)<br>• [Apache Kafka 101: Schema Registry Overview (Confluent)](http://www.youtube.com/watch?v=_x9RacHDQY0)<br>• [Kafka Schema Registry Explained Visually (Concept && Coding - Shrayansh)](http://www.youtube.com/watch?v=49vcF4YtyYk)<br>• [Kafka Schema Registry & Avro with Practical Implementation (Java Techie)](http://www.youtube.com/watch?v=u0kRK-qbopk) | • [Confluent Schema Registry & Compatibility Docs](https://docs.confluent.io/platform/current/schema-registry/index.html) | Directly covers **Layer 3A**: how Schema Registry intercepts schema-breaking changes (`BACKWARD`, `FORWARD`, `FULL` compatibility) before they corrupt your Lakehouse[cite: 2]. |
| **06** | **Dead-Letter Queues (`DLQ`), Retries & Log Compaction** | **Confluent**, **Daniel Tammadge** & **Krish Dinesh** | • [Errors and Dead Letter Queues \| Kafka Connect 101 (Confluent)](http://www.youtube.com/watch?v=GWBk9LIzy-A)<br>• [How to Handle Message Retries & Failures in Event-Driven Systems with Kafka (Daniel Tammadge)](http://www.youtube.com/watch?v=GTHaVuThj_0)<br>• [The Ultimate Guide to Enterprise CDC Setup: Kafka, Debezium & Postgres (Krish Dinesh)](http://www.youtube.com/watch?v=eQPtuLwJxHA) | • [Kafka Log Compaction Documentation](https://kafka.apache.org/documentation/#compaction) | Teaches production resilience: routing corrupted "poison-pill" messages into a Dead-Letter Queue (`finstream.dlq`) so your 24/7 CDC stream never halts. |
| **07** | **Python Kafka Engineering (`confluent-kafka`) & End-to-End Streaming** | **Darshil Parmar** & **Nana Janashia** | • [Stock Market Real-Time Data Analysis Using Kafka \| End-To-End Project (Darshil Parmar)](http://www.youtube.com/watch?v=KerNf0NANMo)<br>• [Kafka Crash Course - Hands-On Python Producer & Consumer Project (TechWorld with Nana)](http://www.youtube.com/watch?v=B7CwU_tNYIE) | • [`confluent-kafka-python` Official API Reference](https://docs.confluent.io/platform/current/clients/confluent-kafka-python/html/index.html) | **Darshil** and **Nana** walk line-by-line through writing production Python Producers and Consumers with manual offset commits (`enable.auto.commit=False`). |

---

## 🔍 Step-by-Step Deep Dive: Exact Syllabus, OGG Mapping & Mini-Projects

### Step 01: Distributed Event Streaming & How Your OGG Skills Map to Kafka (Week 21 — Part A)
* **Why You Have an Unfair Advantage:** Most software engineers struggle with Kafka because they think in terms of relational tables. You have spent **4 years working with Oracle GoldenGate Trail Files**—and an Apache Kafka Partition is literally just a **distributed, replicated GoldenGate Trail File**!
* **Exact 1-to-1 Architectural Mapping (GoldenGate ➔ Apache Kafka):**

| Your Oracle GoldenGate Concept | Apache Kafka Equivalent | How It Works Under the Hood |
| :--- | :--- | :--- |
| GoldenGate Trail File (`dirdat/ex000001`) | **Kafka Topic Partition (`00000000000000000000.log`)** | Append-only, immutable sequence of ordered records stored on disk. |
| Trail Relative Byte Address (`RBA`) + `Seq#` | **Kafka Partition `Offset` (`0, 1, 2, 3...`)** | Unique sequential integer ID assigned to each message in a partition. |
| GoldenGate `ADD REPLICAT ... THREADS(4)` | **Kafka Consumer Group (4 Consumers)** | Parallelizes consumption across partitions while preventing duplicate reads. |
| GoldenGate Checkpoint Table (`.cpe`) | **`__consumer_offsets` Internal Topic** | Tracks the exact offset last processed by each Consumer Group. |
| `PURGEOLDEXTRACTS USECHECKPOINTS` | **Kafka Retention Policy (`retention.ms` / `compact`)** | Automatically purges old log segments based on time (e.g., 7 days) or key compaction. |

### Step 02: Apache Kafka Core Architecture (Week 21 — Part B)
* **Exact Topics to Master:**
  * `- [ ]` **Brokers & Cluster Topology:** How multiple Kafka Brokers distribute partitions across nodes using **Leader** and **Follower (ISR — In-Sync Replicas)** replication (`replication.factor=3`, `min.insync.replicas=2`).
  * `- [ ]` **Why Kafka is Blazingly Fast (OS Internals Connection):** Sequential Disk I/O (appending to the end of segment files) + Linux Page Cache + **Zero-Copy (`sendfile` syscall)** transferring bytes directly from OS page cache to the NIC buffer without copying through JVM memory.
  * `- [ ]` **Topics, Partitions & Segments:** How a Topic (e.g., `finstream.oracle.upi_transactions`) is split into physical Partitions (`P0`, `P1`, `P2`) and 1GB `.log` + `.index` segment files under `/var/lib/kafka/data`.

### Step 03: Modern ZooKeeper-Less Kafka (`KRaft` Mode) & Docker Setup (Week 22 — Part A)
* **Why It Matters:** Legacy Kafka required a separate Apache ZooKeeper cluster to manage metadata. Modern Kafka (3.3+ / 4.0+ in 2026) uses **KRaft (Kafka Raft Metadata mode)** built directly into the Kafka broker—simplifying deployment and cutting RAM usage in half.
* **Exact Topics to Master:**
  * `- [ ]` Configuring a combined `broker,controller` KRaft node in `docker-compose.yml`[cite: 2] with dual listeners:
    * `INTERNAL://kafka-broker:29092` (for containers on `finstream-net` like GoldenGate, Debezium, Schema Registry, and PySpark).
    * `EXTERNAL://localhost:9092` (for scripts running on your WSL2 host).
  * `- [ ]` Mastering the Kafka CLI tools inside the container: `kafka-topics.sh`, `kafka-console-producer.sh`, `kafka-console-consumer.sh`, and `kafka-consumer-groups.sh`.
* **Hands-On Lab:** Spin up `apache/kafka` (KRaft) + `provectuslabs/kafka-ui` in Docker[cite: 2], create a 3-partition topic via CLI, and inspect partition leaders and offsets visually in Kafka UI (`http://localhost:8085`).

### Step 04: Layer 3B Deep Dive — Primary-Key Partitioning & Consumer Groups (Week 22 — Part B)
* **Why It Matters:** This is the **#1 Streaming Data Engineering interview question**: *"If GoldenGate captures an `INSERT`, then an `UPDATE`, then a `DELETE` for Transaction `TXN-501`, and our Kafka topic has 3 partitions, how do you guarantee the `DELETE` isn't processed before the `INSERT`?"*
* **Exact Concepts to Master (`Layer 3B`):**
  * `- [ ]` **Murmur2 Key Hashing (`hash(Primary_Key) % num_partitions`):** When GoldenGate or Debezium sets the Kafka **Message Key** to the source table's Primary Key (`txn_id` or `customer_id`), Kafka hashes that key so **every single event for `TXN-501` lands in the exact same partition** in strict chronological order[cite: 2]!
  * `- [ ]` **Consumer Groups & Partition Assignment:** Why 1 partition can only be read by 1 consumer within the same Consumer Group at a time (preserving strict per-key ordering), and what happens when a consumer crashes (**Consumer Group Rebalancing**).
  * `- [ ]` **Offset Management (`auto.offset.reset` & Manual Commits):** `earliest` vs. `latest`, and why production pipelines disable `enable.auto.commit` and only commit offsets *after* downstream processing succeeds (At-Least-Once / Effectively-Once delivery).
* **Hands-On Mini-Project 3A:** Write a Python test script that publishes 10 rapid state transitions (`INITIATED -> PENDING -> SUCCESS -> REFUNDED`) for 5 different `txn_id` keys across a 3-partition topic and prove that every individual `txn_id`'s lifecycle stays 100% ordered within its assigned partition[cite: 2].

### Step 05: Layer 3A Deep Dive — Confluent Schema Registry & Schema Evolution (Week 23)
* **Why It Matters:** Without Schema Registry (`Layer 3A`), if an Oracle DBA renames a column or changes `AMOUNT_INR` from `NUMBER` to `VARCHAR2`, your downstream PySpark and Snowflake pipelines break at 2 AM[cite: 2].
* **Exact Topics to Master (`Layer 3A`):**
  * `- [ ]` **How Schema Registry Works:** Producers (GoldenGate / Debezium / Python) do not send the massive schema definition inside every message; they register the schema in **Schema Registry (`Port 8081`)**, receive a tiny 4-byte **Schema ID**, and prepend that ID to the binary Avro / JSON Schema payload[cite: 2].
  * `- [ ]` **Avro vs. JSON Schema vs. Plain JSON:** Why **Apache Avro** (or JSON Schema with Registry) reduces Kafka disk/network footprint by 60%+ and enforces strict data types.
  * `- [ ]` **Schema Compatibility Modes (Crucial for Interviews):**
    * **`BACKWARD` (Default):** New schema can read old data (safe to **add a column with a default value** or delete an optional column; consumers upgrade first).
    * **`FORWARD`:** Old schema can read new data (producers upgrade first).
    * **`FULL`:** Both backward and forward compatible.
* **Hands-On Mini-Project 3B:** Deploy `confluentinc/cp-schema-registry` in Docker[cite: 2], register `upi_transactions-value` schema v1, evolve it to v2 by adding an optional `risk_score` field with `"default": null` under `BACKWARD` compatibility, and watch Schema Registry **reject** an illegal breaking schema change (`HTTP 409 Conflict`) automatically[cite: 2]!

### Step 06: Production Reliability — ACKs, Idempotence, Log Compaction & DLQs (Week 24 — Part A)
* **Why It Matters:** Separates junior developers from ₹30+ LPA Senior Data Platform Engineers.
* **Exact Topics to Master:**
  * `- [ ]` **Zero-Data-Loss Producer Settings:** `acks=all` (waits for Leader + all ISR followers to write to disk) + `enable.idempotence=true` (prevents duplicate messages on network retry using Producer ID + Sequence Number).
  * `- [ ]` **Delete Policy vs. Log Compaction (`cleanup.policy=compact`):** How **Log Compaction** retains the latest message value for every unique Primary Key indefinitely (and uses a `null` payload **Tombstone record** from GoldenGate/Debezium to purge deleted keys).
  * `- [ ]` **Dead-Letter Queues (`DLQ`):** Designing a resilient consumer/connector pattern where any corrupted or schema-violating message is routed to `finstream.cdc.dlq` with error headers (`__dlq.error.message`, `__dlq.source.topic`, `__dlq.offset`) instead of crashing the streaming pipeline.

### Step 07: Connecting Layer-02 CDC to Layer-03 Kafka & Python Verification (Week 24 — Part B)
* **Why It Completes Layer-03:** Bridges **Layer-02 (OGG 26ai & Debezium)** into **Layer-03 (Kafka + Schema Registry)** and prepares the clean topics for **Layer-04 (PySpark Structured Streaming)**[cite: 2].
* **Exact Topics to Master:**
  * `- [ ]` Routing **Layer-02 Oracle GoldenGate 26ai** (`UPI_TRANSACTIONS` & `SUPPORT_TICKETS`) and **Debezium** (`customers` & `accounts`) into 4 dedicated, primary-key-partitioned Kafka topics[cite: 2]:
    * `finstream.oracle.upi_transactions` (Key: `txn_id`)
    * `finstream.oracle.support_tickets` (Key: `ticket_id`)
    * `finstream.postgres.customers` (Key: `customer_id`)
    * `finstream.postgres.accounts` (Key: `account_id`)
  * `- [ ]` Writing a Python **Schema-Aware CDC Stream Validator & Lag Monitor** using `confluent-kafka` and `SchemaRegistryClient` that consumes live CDC events, validates them against Schema Registry, routes malformed payloads to `finstream.cdc.dlq`, and exposes real-time consumer group lag metrics.

---

## 🏆 Layer-03 Master Capstone Deliverable (Connecting Layer-02 ➔ Layer-03 ➔ Layer-04)

**Project Name:** `finstream-layer3-kafka-backbone` — *Schema-Governed, Primary-Key Partitioned Apache Kafka (KRaft) CDC Event Backbone with Dead-Letter Queue Routing*[cite: 2]

### How the Dots Connect Across Layers:
1. **Input from Layer-02:** Receives real-time `INSERT`, `UPDATE`, and `DELETE` CDC streams from **Oracle GoldenGate 26ai Microservices** (capturing Oracle 26ai) and **Debezium** (capturing PostgreSQL 16)[cite: 2].
2. **Execution in Layer-03:**
   * **Sub-Layer 3A (Schema Registry):** Validates every incoming Oracle and Postgres CDC event against versioned schemas in **Confluent Schema Registry (`Port 8081`)** so source `ALTER TABLE` DDL changes evolve safely without breaking downstream consumers[cite: 2].
   * **Sub-Layer 3B (Kafka KRaft Broker & Partitions):** Hashes each record's Primary Key (`txn_id`, `ticket_id`, `customer_id`, `account_id`) across 3-partition topics to guarantee strict chronological transaction ordering (`SCN`/`LSN`) while routing any poison-pill events to `finstream.cdc.dlq`[cite: 2].
3. **Output to Layer-04:** Exposes durable, high-throughput, schema-validated Kafka streams ready for **Layer-04 (`PySpark Structured Streaming`)** to consume for stateful SCN deduplication and live PII masking (`[Aadhaar Redacted]`, PAN, Phone)[cite: 2]!

---

## ✅ Layer-03 Execution Checklist (Weeks 21–24 Tracker)

- [ ] **Week 21 (Part A):** Complete **Step 01 (Event Streaming Fundamentals)** — Map your 4 years of GoldenGate Trail File / RBA / Checkpoint knowledge directly to Kafka Partitions, Offsets, and Consumer Groups.
- [ ] **Week 21 (Part B):** Complete **Step 02 (Kafka Core Architecture)** — Master Brokers, Topics, Partitions, Segments, Leader/ISR replication, and OS Zero-Copy I/O.
- [ ] **Week 22 (Part A):** Complete **Step 03 (Kafka KRaft Mode & Docker Setup)** — Deploy ZooKeeper-less Apache Kafka + Kafka UI in Docker Compose[cite: 2] and practice CLI administration (`kafka-topics`, `kafka-consumer-groups`).
- [ ] **Week 22 (Part B):** Complete **Step 04 (`Layer 3B`: Primary-Key Partitioning & Ordering)** — Prove how Murmur2 key hashing keeps `INSERT -> UPDATE -> DELETE` events for the same Primary Key strictly ordered in a single partition[cite: 2].
- [ ] **Week 23:** Complete **Step 05 (`Layer 3A`: Confluent Schema Registry & Evolution)** — Deploy Schema Registry (`Port 8081`)[cite: 2], register Avro/JSON schemas, and test `BACKWARD` compatibility with a live `ALTER TABLE` column addition[cite: 2].
- [ ] **Week 24 (Part A):** Complete **Step 06 (Production Reliability & DLQs)** — Configure `acks=all`, `enable.idempotence=true`, Log Compaction (`cleanup.policy=compact`), and Dead-Letter Queue (`finstream.cdc.dlq`) routing.
- [ ] **Week 24 (Part B):** Complete **Step 07 & Layer-03 Master Capstone Project** — Connect Layer-02 OGG 26ai & Debezium streams into your Schema-Governed Kafka cluster and verify end-to-end throughput using Python (`confluent-kafka`)[cite: 2].
