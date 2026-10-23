# ⚡ Layer-02: Real-Time CDC Ingestion Engine Roadmap (Oracle GoldenGate 26ai Microservices + Debezium)

> **Objective:** Master both the #1 Enterprise CDC Platform (**Oracle GoldenGate 23ai/26ai Microservices**)[cite: 1] and the #1 Open-Source CDC Platform (**Debezium on Kafka Connect**)[cite: 1] to capture sub-second `INSERT`, `UPDATE`, and `DELETE` events from Layer-01 (`Oracle 26ai` & `PostgreSQL 16`) and stream them as structured JSON/Avro events into Layer-03 (`Apache Kafka`)[cite: 1].
> **Target Timeline:** Months 4–5 (Weeks 16–20 | 4 Weeks Study + 1 Buffer/Capstone Week | ~9 Hours/Week)
> **100% Free Lab Stack:** `Oracle GoldenGate 23ai/26ai Free` (Official Container)[cite: 1] + `Debezium Kafka Connect` (Open-Source Docker)[cite: 1] + Python REST API Automation[cite: 1].

---

## 🗺️ Layer-02 Sequential Learning Path Flowchart

```text
   (Input from Layer-01: Oracle 26ai Redo Logs [SCNs] + Postgres 16 Logical WAL [LSNs])
                                          │
                                          ▼
  [ Step 01 ]  CDC Architecture & Design Patterns (Log-Based CDC, Outbox Pattern, LCRs)
                                          │
                                          ▼
  [ Step 02 ]  Classic OGG vs. OGG 23ai/26ai Microservices Architecture (Hub-and-Spoke)
                                          │
                                          ▼
  [ Step 03 ]  OGG 23ai/26ai Free Container Setup, WebUI, AdminClient & Integrated Extract
                                          │
                                          ▼
  [ Step 04 ]  Zero-Touch OGG Automation via REST APIs, Python & AI MCP Server (Layer 2A)
                                          │
                                          ▼
  [ Step 05 ]  OGG 26ai Data Streams & Big Data Kafka Handler (Streaming LCRs to JSON/Avro)
                                          │
                                          ▼
  [ Step 06 ]  Open-Source CDC Architecture: Apache Kafka Connect & Debezium Internals
                                          │
                                          ▼
  [ Step 07 ]  Debezium for PostgreSQL 16, JSON Envelopes & Single Message Transforms (Layer 2B)
                                          │
                                          ▼
  [ Step 08 ]  Hybrid CDC Observability, Schema Evolution & Zero-Data-Loss Cutover Engineering
                                          │
                                          ▼
        🚀 READY FOR LAYER-03 (Apache Kafka KRaft Cluster, Partitions & Schema Registry)
```

---

## 📚 Master Curated Learning Directory (Layer-02 Complete)

Every reference below is verified and selected for **plain, crystal-clear English**, **visual whiteboard/architecture diagrams**, and **practical hands-on CDC engineering**:

| Step | Skill / Technology Layer | Top Instructor(s) | Curated Video / Playlist Reference (Verified Links) | Official Docs & Free Lab References | Why This Reference is the #1 Pick |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **CDC Architecture & Distributed Design Patterns** | **Irtiza Hafiz**, **Confluent** & **Robin Moffatt** | • [Change Data Capture (CDC) Explained with Examples (Irtiza Hafiz)](http://www.youtube.com/watch?v=5KN_feUhtTM)<br>• [Data Pipelines: Using CDC to Ingest Data into Kafka (Confluent)](http://www.youtube.com/watch?v=T6PAcWtoHTo)<br>• [Integrating Oracle and Kafka: Architecture Deep Dive (Robin Moffatt)](http://www.youtube.com/watch?v=LAoepZTapMM) | • [Debezium CDC Design & Outbox Pattern Guide](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html) | **Irtiza** and **Robin Moffatt** use clean architectural diagrams to compare Query-based polling vs. Log-based CDC, transaction ordering, and dual-write anti-patterns. |
| **02** | **Oracle GoldenGate 23ai/26ai Microservices Architecture (`Layer 2A`)** | **Ashish Agarwal** & **Oracle GoldenGate Team** | • [Oracle GoldenGate 26ai Training – Day 1 (Aug 2026) Masterclass (Ashish Agarwal)](http://www.youtube.com/watch?v=6duUF-zmJJI)<br>• [Introduction to Oracle GoldenGate 23ai: Architecture & Key Features (Ashish Agarwal)](http://www.youtube.com/watch?v=AGF-yi7sqDU)<br>• [Introduction & Overview of OGG Microservices Architecture (Ashish Agarwal)](http://www.youtube.com/watch?v=fVo1GIKlx0Y)<br>• [Oracle GoldenGate 23ai - New Features Overview (Official Oracle)](http://www.youtube.com/watch?v=O8Kug7dyajc) | • [Oracle GoldenGate 23ai/26ai Microservices Architecture Docs](https://docs.oracle.com/en/middleware/goldengate/core/23/cored/understanding-oracle-goldengate-microservices-architecture.html) | **Ashish Agarwal** breaks down the exact transition from Classic `GGSCI` to the 5 Microservices daemons (`ServiceManager`, `AdminSrvr`, `DistSrvr`, `RcvSrvr`, `PmSrvr`) in plain Indian English. |
| **03** | **OGG 23ai/26ai Free Container Setup & New WebUI (`Layer 2A`)** | **Oracle GoldenGate Team** & **Ashish Agarwal** | • [10 Minutes to Get Started with GoldenGate Free! (Official Oracle)](http://www.youtube.com/watch?v=45aFXF5mNEA)<br>• [Oracle GoldenGate 23ai - New WebUI Experience Walkthrough (Official Oracle)](http://www.youtube.com/watch?v=WXb0SlzLQJI)<br>• [Oracle GoldenGate Complete Hands-On Playlist (Ashish Agarwal)](http://www.youtube.com/playlist?list=PLOEkX9O1JBEKUOoKP8n62yjpvVP-igjag) | • [Oracle GoldenGate Free Container Registry & Setup Guide](https://docs.oracle.com/en/middleware/goldengate/free/23/index.html) | Shows how to launch the official **GoldenGate 23ai/26ai Free Docker Container**[cite: 1] on your laptop and configure Integrated Extract in under 15 minutes. |
| **04** | **Automating OGG 23ai/26ai via REST APIs & AI MCP Server (`Layer 2A`)** | **Oracle Learning**, **HowToVelan** & **Oracle GoldenGate** | • [Using CLI and REST APIs with Oracle GoldenGate (Oracle Learning)](http://www.youtube.com/watch?v=3vqOox2Lu7c)<br>• [Adding Credentials & Configuring GoldenGate Deployment using REST API `curl` (HowToVelan)](http://www.youtube.com/watch?v=oSZabD5OqMs)<br>• [Unlock AI-Powered Automation in Oracle GoldenGate with MCP Server Part 1](http://www.youtube.com/watch?v=of_qbiYH_As) & [Part 2](http://www.youtube.com/watch?v=qChr9RfH_04) | • [Oracle GoldenGate 23ai/26ai REST API Reference Docs](https://docs.oracle.com/en/middleware/goldengate/core/23/oggra/) | Teaches you how to replace manual GUI clicking with `curl` and Python `requests` scripts against `/services/v2/` endpoints[cite: 1]—a top interview differentiator. |
| **05** | **OGG for Big Data, Kafka Handlers & Data Streams** | **Robin Moffatt** & **Oracle GoldenGate Team** | • [Integrating Oracle and Kafka Hands-On (Robin Moffatt)](http://www.youtube.com/watch?v=LAoepZTapMM)<br>• [Oracle GoldenGate and Stream Analytics Enable Real-Time Data Mesh (Oracle)](http://www.youtube.com/watch?v=gIXhZe8WBrI)<br>• [GoldenGate for Big Data Load to Amazon S3 Object Store (Oracle)](http://www.youtube.com/watch?v=NcrBO7MupN8)<br>• [OCI GoldenGate: Elastic Real-Time Data Integration (Oracle)](http://www.youtube.com/watch?v=uSn0O2TwoDE) | • [OGG for Distributed Applications and Analytics (Big Data) Docs](https://docs.oracle.com/en/middleware/goldengate/big-data/23/) | Explains how GoldenGate converts binary Trail LCRs into JSON/Avro messages and publishes them to Apache Kafka topics or S3 buckets[cite: 1]. |
| **06** | **Open-Source CDC: Kafka Connect & Debezium Internals (`Layer 2B`)** | **Jordan has no life** & **LevelUp With Suhail** | • [Debezium - Change Data Capture Made Easy \| Distributed Systems Deep Dive (Jordan has no life)](http://www.youtube.com/watch?v=6VbRlQ0rL3I)<br>• [Kafka Connect Explained \| Real CDC Project with Debezium, JDBC & S3 (LevelUp With Suhail)](http://www.youtube.com/watch?v=mOWfe1K8ck8) | • [Debezium Official Architecture Documentation](https://debezium.io/documentation/reference/stable/architecture.html) | Visually explains on a whiteboard how Kafka Connect workers, Debezium tasks, initial snapshots, and internal offset/status topics guarantee fault tolerance. |
| **07** | **Debezium for PostgreSQL 16 Hands-On Setup (`Layer 2B`)** | **Krish Dinesh**, **Irtiza Hafiz** & **The Data and AI Guy** | • [The Ultimate Guide to CDC Setup: Kafka, Debezium, PostgreSQL (Krish Dinesh)](http://www.youtube.com/watch?v=eQPtuLwJxHA)<br>• [Stream Your PostgreSQL Changes into Kafka with Debezium (Irtiza Hafiz)](http://www.youtube.com/watch?v=YZRHqRznO-o)<br>• [Set up Debezium, Apache Kafka and Postgres for Real-Time Streaming (BI Insights)](http://www.youtube.com/watch?v=9yP_75OBWis)<br>• [Build a PySpark CDC Pipeline with Debezium & Kafka (The Data and AI Guy)](http://www.youtube.com/watch?v=fV8EFR27gE8) | • [Debezium Connector for PostgreSQL Reference](https://debezium.io/documentation/reference/stable/connectors/postgresql.html) | **Krish Dinesh** (plain Indian English, 50-min enterprise tutorial) walks through configuring Debezium with Postgres `pgoutput`, inspecting JSON envelopes, and handling production edge cases. |
| **08** | **Hybrid CDC Comparison (OGG vs. Debezium) & Schema Evolution** | **Ashish Agarwal** & **Confluent Developer** | • [Oracle GoldenGate 26ai Training Masterclass (Ashish Agarwal)](http://www.youtube.com/watch?v=6duUF-zmJJI)<br>• [How to Stream Data from PostgreSQL to Kafka (Confluent Developer)](http://www.youtube.com/watch?v=Uoas9E8Luo8) | • [Debezium Single Message Transformations (`ExtractNewRecordState`)](https://debezium.io/documentation/reference/stable/transformations/event-flattening.html) | Prepares you to answer the #1 architect interview question: *"When do you use Oracle GoldenGate 26ai vs. Debezium, and how do you unify their JSON schemas downstream?"* |

---

## 🔍 Step-by-Step Deep Dive: Exact Syllabus, Mapping & Mini-Projects

### Step 01: CDC Architecture & Distributed Design Patterns (Week 16 — Part A)
* **Why It Matters:** In product company System Design interviews, you must justify *why* your architecture uses Log-Based CDC instead of application dual-writes or SQL timestamp polling.
* **Exact Topics to Master:**
  * `- [ ]` **Query-Based Polling (`WHERE updated_at > last_run`) vs. Log-Based CDC:** Why query polling misses hard `DELETE` operations, hammers source CPU, and fails at sub-second latency.
  * `- [ ]` **The Dual-Write Anti-Pattern & Transactional Outbox Pattern:** Why an application writing to Oracle/Postgres and Kafka simultaneously risks data inconsistency if one write fails—and how CDC solves this atomically.
  * `- [ ]` **Anatomy of a Logical Change Record (LCR):** Operation Type (`INSERT`/`UPDATE`/`DELETE`), `BEFORE` image, `AFTER` image, Source Metadata (`table`, `schema`, `txId`), and Monotonic Ordering Keys (Oracle `SCN`/`CSN` vs. Postgres `LSN`).

### Step 02: Classic OGG vs. Oracle GoldenGate 23ai/26ai Microservices Architecture (Week 16 — Part B)
* **Why It Matters:** Extended support for OGG 19c/21c ends in April 2027. Every enterprise is moving to **OGG 23ai/26ai Microservices Architecture (MA)** deployed as a centralized **Replication Hub**[cite: 1].
* **Exact Mapping from Your Classic OGG Knowledge to OGG 26ai Microservices:**

| Classic OGG Component | OGG 23ai/26ai Microservices Equivalent | Architectural Role in Your Pipeline |
| :--- | :--- | :--- |
| `MGR` (Manager Process) | **Service Manager (`ServiceManager`)** | Watchdog daemon that manages one or more OGG deployments on a host/container. |
| `GGSCI` / `EXTRACT` / `REPLICAT` | **Administration Server (`AdminSrvr`) + `AdminClient`** | Exposes REST APIs and WebUI to create, start, stop, and alter Extracts and Replicats[cite: 1]. |
| Classic Data `PUMP` (TCP/IP) | **Distribution Server (`DistSrvr`)** | Sends high-speed trail streams over `ws://` / `wss://` (WebSockets/HTTPS) or directly to Kafka/Cloud[cite: 1]. |
| Target `COLLECTOR` Process | **Receiver Server (`RcvSrvr`)** | Receives incoming trail streams from remote Distribution Paths without opening arbitrary dynamic ports. |
| `STATS` / `INFO ALL` / `GGSERR.LOG` | **Performance Metrics Server (`PmSrvr`)** | Exposes real-time Prometheus/JSON metrics, lag statistics, and health alerts via REST endpoints. |

### Step 03: OGG 23ai/26ai Free Container Setup, WebUI & Integrated Extract (Week 17 — Part A)
* **Why It Matters:** Hands-on mastery of the containerized OGG 23ai/26ai deployment and its unified WebUI/CLI[cite: 1].
* **Exact Topics to Master:**
  * `- [ ]` Running `container-registry.oracle.com/goldengate/goldengate-oracle-free:latest` in Docker connected to your Layer-01 `oracle-26ai-free` container[cite: 1].
  * `- [ ]` Configuring Database Connections (Credential Store Alias) for `CDB$ROOT` (`C##GGADMIN`) and `FREEPDB1`[cite: 1].
  * `- [ ]` Creating an **Integrated Extract (`EXT_FIN`)** with `LOGALLSUPCOLS` and `UPDATERECORDFORMAT COMPACT` so every trail file record (`ex`) contains both the `BEFORE` and `AFTER` values in a single unified LCR.
  * `- [ ]` Using the modern **`AdminClient`** CLI (`CONNECT https://localhost as oggadmin`) alongside the new **OGG 23ai/26ai Unified WebUI**.

### Step 04: Zero-Touch OGG Automation via REST APIs & Python (`Layer 2A` — Week 17 Part B)
* **Why It Matters:** Senior Data Platform Engineers **never** click around in a GUI to create pipelines in production[cite: 1]. They automate GoldenGate deployments using Python and REST APIs[cite: 1].
* **Exact REST API Endpoints (`/services/v2/`) to Master:**
  * `- [ ]` **Credential Management:** `POST /services/v2/credentials/oracle` (Registering DB connections via code).
  * `- [ ]` **Supplemental Logging (`TRANDATA`):** `POST /services/v2/connections/{conn}/trandata/schema` (Enabling schema/table trandata programmatically).
  * `- [ ]` **Creating & Starting Extracts:** `POST /services/v2/extracts/EXT_FIN` (Passing the parameter file body as a JSON array) and `POST /services/v2/commands/execute` (`{"name": "start", "processName": "EXT_FIN"}`).
  * `- [ ]` **Automated Lag & Status Polling:** `GET /services/v2/extracts/EXT_FIN/info/status` and `/services/mpms/v2/metrics` to monitor replication lag in Python.
* **Hands-On Mini-Project 2A:** Write a Python script (`ogg_rest_provisioner.py`) that uses `requests` to automatically authenticate with your OGG 26ai Admin Server, register your Layer-01 Oracle 26ai database credentials, enable `SCHEMATRANDATA` on `FINSTREAM_OLTP`, create and start `EXT_FIN`, and print live capture lag in JSON format[cite: 1].

### Step 05: OGG 26ai Data Streams & Big Data Kafka Handler (Week 18 — Part A)
* **Why It Matters:** Your downstream consumers in **Layer-03 (Kafka)**, **Layer-04 (PySpark)**, and **Layer-07 (AI Embeddings)** cannot read proprietary binary Oracle GoldenGate 2-character trail files (`ex000000001`)[cite: 1]. You must convert those binary trail files into open **JSON or Avro** events[cite: 1].
* **Exact Topics to Master:**
  * `- [ ]` **OGG 23ai/26ai Data Streams (Distribution Service Streaming):** Creating an OGG Data Stream path that streams captured trail data directly as JSON events over HTTP/WebSockets or into Kafka[cite: 1].
  * `- [ ]` **OGG for Distributed Applications and Analytics (Big Data) — Kafka Handler:** Configuring a Replicat/Distribution Handler (`gg.handler.kafkahandler.KafkaHandler`) with `gg.handler.kafkahandler.format=json` (or `avro_op`), `includePrimaryKeys=true`, and dynamic topic mapping (`finstream.oracle.${schemaName}.${tableName}`)[cite: 1].
  * `- [ ]` **Inspecting the GoldenGate JSON LCR Payload:**
    ```json
    {
      "table": "FINSTREAM_OLTP.UPI_TRANSACTIONS",
      "op_type": "U",
      "op_ts": "2026-10-24 10:15:02.000000",
      "current_ts": "2026-10-24T10:15:02.412000",
      "pos": "00000000010000014892",
      "tokens": {"CSN": "9482910"},
      "before": {"TXN_ID": "TXN-89A1B2C3D4", "TXN_STATUS": "PENDING", "AMOUNT_INR": 4500.00},
      "after":  {"TXN_ID": "TXN-89A1B2C3D4", "TXN_STATUS": "REFUNDED", "AMOUNT_INR": 4500.00}
    }
    ```

### Step 06: Open-Source CDC Architecture — Kafka Connect & Debezium Internals (`Layer 2B` — Week 18 Part B)
* **Why It Matters:** While banks and Fortune 500 enterprises use Oracle GoldenGate, modern tech unicorns (Uber, Swiggy, PhonePe, Razorpay) and AI startups use **Debezium** for PostgreSQL/MySQL/MongoDB CDC[cite: 1]. Because you already understand GoldenGate, you will master Debezium in days by mapping the concepts 1-to-1:
* **Exact Mapping from Oracle GoldenGate to Debezium:**

| Oracle GoldenGate Concept | Debezium / Kafka Connect Equivalent | How It Works Under the Hood |
| :--- | :--- | :--- |
| GoldenGate Service Manager / Deployment | **Kafka Connect Worker Cluster (`debezium/connect`)** | JVM runtime that executes source and sink connectors. |
| Integrated Extract (`EXT_FIN`) | **Debezium Source Connector (`PostgresConnector`)** | Connects to Postgres Replication Slot (`pgoutput`) and reads WAL changes[cite: 1]. |
| Initial Load Extract (`SOURCEISTABLE`) | **Debezium Initial Snapshot (`snapshot.mode=initial`)** | Runs a consistent initial table read before switching seamlessly to live WAL streaming. |
| Checkpoint Table / Dirchk (`.cpe`) | **`connect_offsets` Internal Kafka Topic** | Stores the exact Postgres `LSN` / transaction offset so Debezium resumes with zero data loss after a restart. |
| `GGSCI` / OGG Admin Server REST API | **Kafka Connect REST API (`Port 8083`)** | `POST /connectors` creates connectors; `GET /connectors/{name}/status` monitors health[cite: 1]. |
| GoldenGate `COLMAP` / Filtering | **Single Message Transforms (`SMTs`)** | Lightweight in-flight transformations (`ExtractNewRecordState`, `Filter`, `MaskField`). |

### Step 07: Debezium for PostgreSQL 16 Hands-On & JSON Envelopes (`Layer 2B` — Week 19)
* **Why It Matters:** Hands-on configuration of Debezium capturing live changes from your **Layer-01 PostgreSQL 16** database (`finstream.customers` & `finstream.accounts`)[cite: 1].
* **Exact Topics to Master:**
  * `- [ ]` Registering a Debezium PostgreSQL connector via REST API (`POST http://localhost:8083/connectors`) using `plugin.name: "pgoutput"`, `slot.name: "finstream_debezium_slot"`, and `publication.name: "finstream_pub"`[cite: 1].
  * `- [ ]` **Inspecting the Debezium CDC JSON Envelope:**
    * `"op": "r"` (Read/Initial Snapshot), `"c"` (Create/Insert), `"u"` (Update), `"d"` (Delete).
    * `"before"` & `"after"` dictionaries (populated on `"u"` and `"d"` because we set `REPLICA IDENTITY FULL` in Layer-01!).
    * `"source"` metadata block (`lsn`, `txId`, `ts_ms`, `schema`, `table`).
  * `- [ ]` **Preventing PostgreSQL Disk Full Outages (`Heartbeat` Configuration):** Why an idle table in Postgres can prevent WAL segments from being recycled by a replication slot—and how `heartbeat.interval.ms` and `heartbeat.action.query` keep the slot LSN advancing safely.
  * `- [ ]` **Using Debezium Single Message Transforms (`SMTs`):** Adding metadata headers (`op`, `source.ts_ms`) and routing events cleanly.
* **Hands-On Mini-Project 2B:** Deploy `debezium/connect` connected to your Layer-01 `postgres-16-oltp` container, register `finstream-pg-connector.json` via `curl`, and capture live customer balance updates and tier upgrades into JSON streams[cite: 1].

### Step 08: Hybrid CDC Observability & Schema Evolution Engineering (Week 20 — Capstone & Buffer)
* **Why It Completes Layer-02:** Unifies **Layer-2A (Oracle GoldenGate 26ai)** and **Layer-2B (Debezium)** into a single operational control plane[cite: 1].
* **Exact Topics to Master:**
  * `- [ ]` **Dynamic Schema Evolution Testing:** Execute `ALTER TABLE finstream_oltp.upi_transactions ADD (risk_score NUMBER(3))` in Oracle 26ai and `ALTER TABLE finstream.customers ADD COLUMN credit_score INT` in PostgreSQL 16 while the Layer-01 Python simulator is running—and verify how both OGG 26ai and Debezium propagate the new column into the JSON stream without dropping a single transaction[cite: 1].
  * `- [ ]` **Unified Python CDC Health & Lag Monitor:** Writing a single Python script (`hybrid_cdc_monitor.py`) that polls both the **OGG 26ai REST API (`Port 443/80`)** and the **Debezium Kafka Connect REST API (`Port 8083`)**, auto-restarts failed tasks/extracts, and prints a unified health table[cite: 1].

---

## 🏆 Layer-02 Master Capstone Deliverable (Connecting Layer-01 ➔ Layer-02 ➔ Layer-03)

**Project Name:** `finstream-layer2-hybrid-cdc-hub` — *Zero-Touch Enterprise & Open-Source CDC Ingestion Hub (Oracle GoldenGate 26ai Microservices REST Automation + Debezium PostgreSQL CDC)*[cite: 1]

### How the Dots Connect Across Layers:
1. **Input from Layer-01:** Your `oracle-26ai-free` (`FREEPDB1`) and `postgres-16-oltp` containers continuously generate Redo Logs (with `SCN`s) and Logical WAL segments (with `LSN`s) driven by your `finstream-oltp-generator` Python container[cite: 1].
2. **Execution in Layer-02:**
   * **Path 2A (Enterprise Core):** A Python provisioning script calls the **Oracle GoldenGate 26ai Microservices REST APIs** to configure Integrated Extract (`EXT_FIN`) and stream live Oracle `UPI_TRANSACTIONS` and `SUPPORT_TICKETS` changes as JSON LCRs (with `BEFORE`/`AFTER` images and `CSN` tokens)[cite: 1].
   * **Path 2B (Open-Source Core):** A **Debezium Connector** (`finstream-pg-cdc`) attaches to the PostgreSQL `pgoutput` replication slot and streams live `customers` and `accounts` changes as JSON CDC envelopes[cite: 1].
3. **Output to Layer-03:** Both CDC engines push their real-time JSON change streams directly into **Apache Kafka Topics** (`finstream.oracle.*` and `finstream.postgres.*`), unlocking **Career Milestone #1 (Cloud CDC & Migration Architect — ₹20–34 LPA)** and setting up **Layer-03 (Distributed Event Streaming & Schema Governance)**[cite: 1]!

---

## ✅ Layer-02 Execution Checklist (Weeks 16–20 Tracker)

- [ ] **Week 16 (Part A):** Complete **Step 01 (CDC Architecture & Patterns)** — Master Log-Based CDC vs. Polling, Transactional Outbox Pattern, and LCR anatomy (`op_type`, `before`, `after`, `SCN`/`LSN`).
- [ ] **Week 16 (Part B):** Complete **Step 02 (OGG 23ai/26ai Microservices Architecture)** — Master `ServiceManager`, `AdminSrvr`, `DistSrvr`, `RcvSrvr`, and `PmSrvr` Hub-and-Spoke design[cite: 1].
- [ ] **Week 17 (Part A):** Complete **Step 03 (OGG 23ai/26ai Free Container & Integrated Extract)** — Launch GoldenGate Free in Docker, connect to `oracle-26ai-free`, and configure Integrated Extract[cite: 1].
- [ ] **Week 17 (Part B):** Complete **Step 04 (OGG REST API Automation — `Layer 2A`)** — Write `ogg_rest_provisioner.py` to automate credentials, `TRANDATA`, Extract creation, and lag checks via `/services/v2/` REST APIs[cite: 1].
- [ ] **Week 18 (Part A):** Complete **Step 05 (OGG Data Streams & Big Data Kafka Handler)** — Format binary OGG Trail LCRs into structured JSON/Avro streaming payloads[cite: 1].
- [ ] **Week 18 (Part B):** Complete **Step 06 (Kafka Connect & Debezium Internals — `Layer 2B`)** — Understand Workers, Connectors, Tasks, Snapshot modes, and `connect_offsets`[cite: 1].
- [ ] **Week 19:** Complete **Step 07 (Debezium for PostgreSQL 16 Hands-On)** — Deploy Debezium in Docker, register the Postgres `pgoutput` connector via REST API (`Port 8083`), and configure WAL heartbeats[cite: 1].
- [ ] **Week 20 (Buffer & Milestone #1 Capstone):** Complete **Step 08 & Layer-02 Master Capstone Project** — Test live `ALTER TABLE` schema evolution across both engines and build the unified Python CDC Health & Lag Monitor[cite: 1].
