# 🗄️ Layer-01: Enterprise OLTP Source Databases & CDC Log Internals Roadmap

> **Objective:** Master the internal transaction log architectures of the two most important enterprise OLTP databases in the world—**Oracle AI Database 26ai** (Enterprise Standard) and **PostgreSQL 16** (Modern Cloud/Startup Standard)—and configure them for sub-second, zero-data-loss Change Data Capture (CDC)[cite: 1].
> **Target Timeline:** Month 4 (Weeks 13–15 | 3 Weeks + Buffer | ~9 Hours/Week)
> **100% Free Lab Stack:** `Oracle AI Database 26ai Free` (Official Docker Container) + `postgres:16` (Official Docker Container) + Python (`python-oracledb` & `psycopg2`)[cite: 1].

---

## 🗺️ Layer-01 Sequential Learning Path Flowchart

```text
         (Input from Layer-0: Docker Compose, Python 3.12 Simulator & 3NF Schemas)
                                          │
                                          ▼
  [ Step 01 ]  Oracle Database Architecture & Memory/Log Internals (SGA, LGWR, Redo, SCN)
                                          │
                                          ▼
  [ Step 02 ]  Oracle Multitenant Architecture (CDB$ROOT vs. PDB) & 23ai/26ai Docker Setup
                                          │
                                          ▼
  [ Step 03 ]  Oracle CDC Log Preparation (ARCHIVELOG, Force Logging, Supplemental Logging)
                                          │
                                          ▼
  [ Step 04 ]  PostgreSQL 16 Internal Architecture & MVCC (Shared Buffers, Tuples, ctid/xmin)
                                          │
                                          ▼
  [ Step 05 ]  PostgreSQL 16 WAL & Logical Replication Prep (wal_level=logical, Replica Identity)
                                          │
                                          ▼
  [ Step 06 ]  Dual-Engine OLTP Schema Deployment & Indexing (Oracle 26ai + Postgres 16)
                                          │
                                          ▼
  [ Step 07 ]  Live OLTP Transaction Execution & Redo/WAL Log Mining Verification
                                          │
                                          ▼
        🚀 READY FOR LAYER-02 (Oracle GoldenGate 26ai Microservices & Debezium CDC)
```

---

## 📚 Master Curated Learning Directory (Layer-01 Complete)

Every reference below is verified and selected for **plain, crystal-clear English**, **visual whiteboard/diagram explanations**, and **practical hands-on database engineering**:

| Step | Skill / Technology Layer | Top Instructor(s) | Curated Video / Playlist Reference (Verified Links) | Official Docs & Free Lab References | Why This Reference is the #1 Pick |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Oracle Database Architecture & Redo Internals** | **Vismo Technologies** & **Manish Sharma (`RebellionRider`)** | • [Oracle Database Server Architecture Overview (17 Mins Visual Intro)](http://www.youtube.com/watch?v=f3RJd7nBlts)<br>• [Oracle Database Architecture: Memory, Background Processes & Storage Deep Dive](http://www.youtube.com/watch?v=kV6z8gOKJ94)<br>• [Indexes in Oracle Database (Manish Sharma)](http://www.youtube.com/watch?v=F5NrQYD4a9g) & [Tablespaces Intro](http://www.youtube.com/watch?v=5i5RtUdxaHY) | • [Oracle 23ai/26ai Concepts Guide: Process & Memory Architecture](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/) | Visually traces what happens inside SGA, Buffer Cache, Redo Log Buffer, and `LGWR` the exact millisecond an `INSERT/UPDATE/DELETE` commits[cite: 1]. |
| **02** | **Oracle Multitenant (`CDB`/`PDB`) & 23ai/26ai Docker Setup** | **Database Star (Ben Brumm)** & **DBA Genesis** | • [Oracle CDBs and PDBs Explained With Connections (Database Star)](http://www.youtube.com/watch?v=Nxlumq-VTRE)<br>• [Oracle Container Database (CDB) vs Pluggable Database (PDB) (DBA Genesis)](http://www.youtube.com/watch?v=msifGpn2QXo)<br>• [How to Set Up Oracle Database with Docker Official Container (Database Star)](http://www.youtube.com/watch?v=56dSXI2PbCQ)<br>• [Run Oracle DB on Windows with Docker 2026 (Database Star)](http://www.youtube.com/watch?v=9bMvJdBJLrE) | • [Oracle AI Database 26ai Free Container Image Docs](https://container-registry.oracle.com/)<br>• [`gvenzl/oracle-free` Lightweight Docker Hub](https://hub.docker.com/r/gvenzl/oracle-free) | **Ben Brumm (Database Star)** uses crisp animations to explain why modern Oracle 23ai/26ai requires CDB/PDB connections and how to run it in Docker in 10 minutes[cite: 1]. |
| **03** | **Oracle Transaction Logs & GoldenGate CDC Prerequisites (`Layer 1B`)** | **Ashish Agarwal** & **Oracle Learning** | • [Oracle GoldenGate Complete Training Playlist (Ashish Agarwal)](http://www.youtube.com/playlist?list=PLOEkX9O1JBEKUOoKP8n62yjpvVP-igjag)<br>• [Introduction to Oracle GoldenGate 23ai: Architecture & Key Features (Ashish Agarwal)](http://www.youtube.com/watch?v=AGF-yi7sqDU)<br>• [Oracle Database 23ai: AI Made Simple for Enterprise (Oracle)](http://www.youtube.com/watch?v=TRDDsStoMxc) | • [Preparing Oracle Database for GoldenGate 23ai/26ai Docs](https://docs.oracle.com/en/middleware/goldengate/core/23/cored/) | **Ashish Agarwal** is India's most trusted GoldenGate instructor—explains `ARCHIVELOG`, `FORCE LOGGING`, and `ADD TRANDATA` / `SCHEMATRANDATA` with real terminal labs[cite: 1]. |
| **04** | **PostgreSQL 16 Internal Architecture, MVCC & Locking** | **Hussein Nasser** | • [You Won't Forget How Postgres Works After This (2026 Deep Dive)](http://www.youtube.com/watch?v=q9jixKv4h2I)<br>• [PostgreSQL Internal Architecture Explained](http://www.youtube.com/watch?v=Q56kljmIN14)<br>• [Postgres System Columns Explained (`ctid`, `xmin`, `xmax` - MVCC)](http://www.youtube.com/watch?v=AveRgUrC7FM)<br>• [All Postgres Locks Explained \| A Deep Dive](http://www.youtube.com/watch?v=URwmzTeuHdk) | • [PostgreSQL 16 Official Internals Documentation](https://www.postgresql.org/docs/16/internals.html) | **Hussein Nasser** draws live diagrams showing how Postgres handles `UPDATE` and `DELETE` using MVCC tuple versioning (`xmin`/`xmax`) and Write-Ahead Logs (`WAL`)[cite: 1]. |
| **05** | **PostgreSQL 16 Write-Ahead Log (`WAL`) & Logical Replication (`Layer 1B`)** | **Code with Lucian**, **Irtiza Hafiz** & **Hussein Nasser** | • [PostgreSQL Logical Replication Step-by-Step Guide (Code with Lucian)](http://www.youtube.com/watch?v=OvSzLjkMmQo)<br>• [All Types of Database Replication Discussed (Hussein Nasser)](http://www.youtube.com/watch?v=aE2UPg3Ckck)<br>• [Stream Your PostgreSQL Changes into Kafka with Debezium (Irtiza Hafiz)](http://www.youtube.com/watch?v=YZRHqRznO-o)<br>• [How to Stream Data from PostgreSQL to Kafka (Confluent)](http://www.youtube.com/watch?v=Uoas9E8Luo8) | • [PostgreSQL 16 Logical Replication Official Docs](https://www.postgresql.org/docs/16/logical-replication.html)<br>• [Debezium Connector for PostgreSQL Prerequisites](https://debezium.io/documentation/reference/stable/connectors/postgresql.html) | Clearly explains `wal_level = logical`, Replication Slots, Publications, and why `REPLICA IDENTITY FULL` is mandatory to capture `BEFORE` row images on updates/deletes[cite: 1]. |
| **06** | **Dual-Engine OLTP Schema Design & Performance Tuning** | **Ansh Lamba** & **Hussein Nasser** | • [Database Design & Data Modeling Full Course [2026] (Ansh Lamba)](http://www.youtube.com/watch?v=_jf7KZqne-8)<br>• [Relational Database ACID Transactions Explained by Example (Hussein Nasser)](http://www.youtube.com/watch?v=pomxJOFVcQs)<br>• [What is a Database Index? (Hussein Nasser)](http://www.youtube.com/watch?v=Jemuod4wKWo) | • [Oracle vs PostgreSQL Data Types Mapping Guide](https://wiki.postgresql.org/wiki/Oracle_to_Postgres_Conversion) | Teaches you how to design identical 3NF Banking OLTP tables across both Oracle (`NUMBER`, `VARCHAR2`, `TIMESTAMP`) and Postgres (`NUMERIC`, `VARCHAR`, `TIMESTAMPTZ`). |
| **07** | **High-Concurrency Transaction Execution (`Layer 1A`: Python ➔ Oracle & Postgres)** | **Thoufiq Mohammed (`techTFQ`)**, **Chris Hoina** & **Hussein Nasser** | • [Connect to PostgreSQL from Python Using `psycopg2` (techTFQ)](http://www.youtube.com/watch?v=M2NzvnfS-hI)<br>• [Step-by-Step Python and Postgres Tutorial with `psycopg2` (Hussein Nasser)](http://www.youtube.com/watch?v=2PDkXviEMD0)<br>• [Connecting to Oracle Database in Python using `python-oracledb` (Chris Hoina)](http://www.youtube.com/watch?v=d2bMeR8N0Ek)<br>• [Introduction to `python-oracledb` Thin Mode (Oracle Developers)](http://www.youtube.com/watch?v=4CZkIjZgvfQ) | • [`python-oracledb` Official ReadTheDocs](https://python-oracledb.readthedocs.io/)<br>• [`psycopg2` Official Documentation](https://www.psycopg.org/docs/) | Shows how to use modern **`python-oracledb` Thin Mode** (zero Oracle Instant Client required!) and `psycopg2` to simulate continuous CRUD banking workloads[cite: 1]. |

---

## 🔍 Step-by-Step Deep Dive: Exact Syllabus, Commands & Mini-Projects

### Step 01: Oracle Database Architecture & Redo Log Internals (Week 13 — Part A)
* **Why You Need This Revision:** Even with 4 years of GoldenGate experience, Senior Data Platform Architect interviews test **why** log-based CDC has near-zero impact on source OLTP databases compared to JDBC query polling.
* **Exact Topics to Master:**
  * `- [ ]` **Memory Structures (SGA):** Database Buffer Cache (dirty blocks), Redo Log Buffer (circular memory buffer for change vectors), and Shared Pool.
  * `- [ ]` **Background Processes for CDC:** How **LGWR (Log Writer)** flushes redo records to Online Redo Logs on every `COMMIT` (Fast Commit mechanism) vs. **DBWn (Database Writer)** writing data blocks asynchronously on checkpoints, plus **ARCn (Archiver)** creating Archive Logs.
  * `- [ ]` **SCN vs. CSN Internals:** How Oracle assigns a monotonically increasing **System Change Number (SCN)** to every change vector and a **Commit SCN (CSN)** when a transaction commits—the exact key you will use in **Layer-04 (PySpark)** and **Layer-05 (Delta Lake)** to deduplicate out-of-order streaming events[cite: 1]!

### Step 02: Oracle Multitenant (`CDB`/`PDB`) & 26ai Free Docker Setup (Week 13 — Part B)
* **Why It Matters:** Oracle 23ai/26ai is strictly **Multitenant Architecture** (`CDB$ROOT` + Pluggable Databases like `FREEPDB1`). In GoldenGate 26ai Microservices, Integrated Extract connects at the CDB or PDB level depending on your replication topology.
* **Exact Topics to Master:**
  * `- [ ]` **CDB vs. PDB Architecture:** Shared SGA and Redo Logs at `CDB$ROOT` vs. isolated application schemas and tablespaces inside `FREEPDB1`.
  * `- [ ]` **Common Users (`C##GGADMIN`) vs. Local Users (`FINSTREAM_APP`):** Why CDB-level capture requires a `C##` common user across containers while per-PDB capture uses a local PDB admin user.
* **Hands-On Lab:** Spin up `Oracle AI Database 26ai Free` in Docker (`container-registry.oracle.com/database/free:latest` or `gvenzl/oracle-free:23-slim`), connect via DBeaver / SQL*Plus to both `FREE` (CDB) and `FREEPDB1` (PDB), and inspect `V$CONTAINERS` and `V$PDBS`[cite: 1].

### Step 03: Oracle CDC Log Preparation (`Layer 1B` — Week 14 Part A)
* **Why It Matters:** By default, an Oracle `UPDATE` or `DELETE` redo record only logs the physical `ROWID` and the changed column bytes. Without **Supplemental Logging**, GoldenGate cannot reconstruct the Primary Key or `BEFORE` image for downstream Kafka and AI Vector sync[cite: 1].
* **Exact SQL Commands & Concepts to Master:**
  * `- [ ]` **Enabling `ARCHIVELOG` & `FORCE LOGGING`:** Ensuring zero transactions bypass the redo logs (even `NOLOGGING` direct-path loads).
  * `- [ ]` **Enabling GoldenGate Replication Parameter:**
    ```sql
    ALTER SYSTEM SET ENABLE_GOLDENGATE_REPLICATION=TRUE SCOPE=BOTH;
    ```
  * `- [ ]` **Minimal & Schema-Level Supplemental Logging:**
    ```sql
    ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;
    ALTER DATABASE ADD SUPPLEMENTAL LOG DATA (PRIMARY KEY, UNIQUE, FOREIGN KEY) COLUMNS;
    ```
  * `- [ ]` **Configuring the GoldenGate Admin Privileges (`DBMS_GOLDENGATE_AUTH`):** Granting logmining and streams capture privileges in `CDB$ROOT` and `FREEPDB1`.
* **Hands-On Mini-Project 1A:** Write an automated idempotent SQL initialization script (`01_init_oracle_cdc_prep.sql`) that mounts the database, enables `ARCHIVELOG`, configures supplemental logging, and creates the `C##GGADMIN` and `FINSTREAM_OLTP` users automatically when the Oracle container starts[cite: 1].

### Step 04: PostgreSQL 16 Internal Architecture & MVCC (Week 14 — Part B)
* **Why It Matters:** 80% of modern cloud-native microservices and AI startups run on **PostgreSQL**[cite: 1]. Understanding how Postgres differs from Oracle internally makes you a bilingual Database & CDC Architect.
* **Exact Topics to Master:**
  * `- [ ]` **Oracle Undo vs. Postgres MVCC (Multi-Version Concurrency Control):** Unlike Oracle (which overwrites data blocks in place and stores old versions in `UNDO` tablespaces), Postgres **never overwrites a row on `UPDATE`**—it marks the old tuple as expired (`xmax`) and inserts a brand-new tuple version (`xmin`, new `ctid`) right in the heap table!
  * `- [ ]` **Write-Ahead Log (`WAL`) Architecture:** How Postgres writes every change to 16MB WAL segment files inside `pg_wal/` before flushing shared buffers to disk[cite: 1].
  * `- [ ]` **Dead Tuples & `AUTOVACUUM`:** How dead row versions accumulate during heavy CDC workloads and how `VACUUM` reclaims space.

### Step 05: PostgreSQL 16 WAL & Logical Replication Prep (`Layer 1B` — Week 15 Part A)
* **Why It Matters:** This is the exact PostgreSQL equivalent of Oracle Supplemental Logging[cite: 1]. Without configuring Logical Decoding and `REPLICA IDENTITY`, Debezium (Layer-02) cannot stream Postgres changes into Kafka[cite: 1].
* **Exact Configurations & SQL Commands to Master:**
  * `- [ ]` **Switching `wal_level` from `replica` to `logical`:** Configuring `postgresql.conf` (or Docker command flags `-c wal_level=logical -c max_wal_senders=10 -c max_replication_slots=10`) so WAL segments include logical tuple data[cite: 1].
  * `- [ ]` **Understanding `REPLICA IDENTITY` (The Postgres `ADD TRANDATA` Equivalent):**
    * `DEFAULT`: Logs only Primary Key on `DELETE`; no `BEFORE` image on `UPDATE`.
    * `FULL`: Logs the **entire `BEFORE` and `AFTER` row image** on every `UPDATE` and `DELETE` (mandatory for accurate financial audit trails and AI Vector updates!).
    ```sql
    ALTER TABLE finstream.customers REPLICA IDENTITY FULL;
    ALTER TABLE finstream.transactions REPLICA IDENTITY FULL;
    ```
  * `- [ ]` **Publications & Logical Replication Slots (`pgoutput`):**
    ```sql
    CREATE PUBLICATION finstream_pub FOR ALL TABLES;
    SELECT pg_create_logical_replication_slot('finstream_debezium_slot', 'pgoutput');
    ```
* **Hands-On Mini-Project 1B:** Configure your `postgres:16` Docker container with `wal_level=logical`, run a series of `INSERT`, `UPDATE`, and `DELETE` statements, and query `pg_logical_slot_peek_changes()` directly in SQL to inspect the live WAL decoding stream before even installing Debezium[cite: 1]!

### Step 06: Dual-Engine OLTP Schema Deployment & Indexing (Week 15 — Part B)
* **Why It Matters:** Your `FinStream-AI` platform simulates a hybrid enterprise where **Core Banking Transactions & Support Tickets** live in **Oracle 26ai** while **Digital Customer Profiles & Merchant Catalogs** live in **PostgreSQL 16**[cite: 1].
* **Exact Topics to Master:**
  * `- [ ]` Deploying normalized 3NF OLTP tables across both engines with strict Primary Keys, Foreign Keys, `LAST_UPDATED_TS` audit timestamps, and B-Tree indexes on lookup columns.
  * `- [ ]` Including realistic, privacy-sensitive columns (`customer_pan`, `masked_id_ref` using safe placeholders like `[Aadhaar Redacted]`, `phone_number`, and free-text `support_notes`) so **Layer-04 (PySpark PII Masking)** and **Layer-07 (AI Embeddings)** have rich real-world data to process[cite: 1].

### Step 07: High-Concurrency OLTP Transaction Execution (`Layer 1A` — End of Week 15)
* **Why It Completes Layer-01:** Connects your **Layer-0 Python Workload Simulator** to both **Oracle 26ai (`FREEPDB1`)** and **PostgreSQL 16** simultaneously[cite: 1].
* **Exact Topics to Master:**
  * `- [ ]` Using **`python-oracledb` in Thin Mode** (connects directly to `localhost:1521/FREEPDB1` from Python without needing heavy Oracle Instant Client drivers).
  * `- [ ]` Using **`psycopg2` Connection Pools** to execute concurrent `INSERT` (new UPI payments), `UPDATE` (status changes from `PENDING` ➔ `FAILED` ➔ `REFUNDED`), and `DELETE` (expired session tokens) every 2 seconds[cite: 1].
  * `- [ ]` **Live Log Verification:** Querying Oracle `V$TRANSACTION`, `V$LOG`, and `DBMS_LOGMNR` alongside Postgres `pg_stat_replication` and `pg_current_wal_lsn()` to prove both databases are generating clean, CDC-ready transaction logs in real time[cite: 1].

---

## 🏆 Layer-01 Master Capstone Deliverable (Connecting Layer-0 ➔ Layer-01)

**Project Name:** `finstream-layer1-oltp-cluster` — *Dual-Engine CDC-Ready Enterprise OLTP Cluster (`Oracle 26ai Free` + `PostgreSQL 16`) with Live Python Workload Generator*[cite: 1]

### How the Dots Connect:
1. **Input from Layer-0:** Takes your containerized Python Transaction Simulator (`transaction_simulator.py`) and 3NF relational schema designs from Layer-0[cite: 1].
2. **Execution in Layer-01:**
   * Launches `oracle-26ai-free` (configured with `ARCHIVELOG`, `ENABLE_GOLDENGATE_REPLICATION=TRUE`, and `ADD TRANDATA` supplemental logging) and `postgres-16` (configured with `wal_level=logical`, `REPLICA IDENTITY FULL`, and `finstream_pub` publication) on a shared Docker bridge network[cite: 1].
   * The Python Workload Generator continuously executes realistic banking `INSERT`, `UPDATE`, and `DELETE` transactions against both databases[cite: 1].
3. **Output to Layer-02:** Produces continuous, sub-second **Oracle Redo Logs (with Commit SCNs)** and **PostgreSQL Logical WAL Segments (with LSNs)**—100% ready for **Oracle GoldenGate 26ai Microservices** and **Debezium** to capture in **Layer-02**[cite: 1]!

---

## ✅ Layer-01 Execution Checklist (Weeks 13–15 Tracker)

- [ ] **Week 13 (Part A):** Complete **Step 01 (Oracle Architecture & Redo Internals)** — Understand SGA, Redo Log Buffer, `LGWR` fast commit, and SCN/CSN ordering.
- [ ] **Week 13 (Part B):** Complete **Step 02 (Oracle Multitenant & 26ai Docker Setup)** — Spin up `Oracle AI Database 26ai Free` in Docker and verify `CDB$ROOT` and `FREEPDB1` connections[cite: 1].
- [ ] **Week 14 (Part A):** Complete **Step 03 (Oracle CDC Log Prep)** — Enable `ARCHIVELOG`, `FORCE LOGGING`, `ENABLE_GOLDENGATE_REPLICATION=TRUE`, Supplemental Logging, and `C##GGADMIN` privileges[cite: 1].
- [ ] **Week 14 (Part B):** Complete **Step 04 (PostgreSQL 16 Internals & MVCC)** — Understand Heap Tuples (`ctid`, `xmin`, `xmax`), MVCC updates, WAL buffers, and `VACUUM`.
- [ ] **Week 15 (Part A):** Complete **Step 05 (Postgres WAL & Logical Replication Prep)** — Configure `wal_level=logical`, `REPLICA IDENTITY FULL`, and `CREATE PUBLICATION` in `postgres:16`[cite: 1].
- [ ] **Week 15 (Part B):** Complete **Steps 06 & 07 (Dual-Engine OLTP Schema + Live Python Workload Simulator)** — Connect Python (`python-oracledb` + `psycopg2`) to fire continuous `INSERT/UPDATE/DELETE` transactions into Oracle 26ai and Postgres 16 and verify live Redo/WAL generation[cite: 1].
