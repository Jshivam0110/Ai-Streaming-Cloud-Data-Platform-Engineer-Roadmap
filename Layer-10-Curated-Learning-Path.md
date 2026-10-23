# ⚙️ Layer-10: Production Orchestration & CI/CD Automation Roadmap

### End-to-End Medallion & AI Vector DAG Orchestration (`Apache Airflow`) + Automated Testing, Governance Gates & Container Deployment (`GitHub Actions CI/CD`)

![Layer-10 Curated Roadmap](https://img.shields.io/badge/LAYER--10-ORCHESTRATION%20%26%20CI%2FCD%20AUTOMATION-2ea44f?style=for-the-badge&labelColor=555555)
![Stack](https://img.shields.io/badge/STACK-APACHE%20AIRFLOW%20%7C%20GITHUB%20ACTIONS%20%7C%20PYTEST%20%7C%20DOCKER-007ec6?style=for-the-badge&labelColor=555555)
![Handoff Ready](https://img.shields.io/badge/PORTFOLIO%20COMPLETE-10--LAYER%20FINSTREAM--AI%20PLATFORM%20READY-e05d44?style=for-the-badge&labelColor=555555)

---

> **Objective:** Master the #1 Enterprise Workflow Orchestrator (**Apache Airflow**)[cite: 2] and the #1 Cloud-Native CI/CD Automation Engine (**GitHub Actions**)[cite: 2] to schedule, monitor, and self-heal your end-to-end **Layers 1–9 Data & AI Vector Pipelines** (`Sub-Layer 10A`)[cite: 2] while automating code linting, unit/PII security testing, `dbt` validation, and Docker deployment on every `git push` (`Sub-Layer 10B`)[cite: 2].
> **Target Timeline:** Month 12 (Weeks 47–52 | 4 Weeks Study + 2 Weeks Master Portfolio Polish & Interview Ramp | ~9 Hours/Week)
> **100% Free Lab Stack:** `Apache Airflow` (100% Free Docker Compose setup in `/opt/airflow`) + `GitHub Actions` (Free Tier — 2,000 CI/CD minutes/month)[cite: 2].

---

## 🗺️ Layer-10 Sequential Learning Path Flowchart

```text
    (Input from Layers 1–9: Streaming CDC, S3/Delta Lakehouse, dbt Gold, Vector Sync & RAG Agent)
                                          │
                                          ▼
  [ Step 01 ]  Linux Cron vs. Distributed Workflow Orchestration (Why Airflow?)
                                          │
                                          ▼
  [ Step 02 ]  Sub-Layer 10A (Part 1): Apache Airflow Architecture (Scheduler, Executor, Webserver)
                                          │
                                          ▼
  [ Step 03 ]  Sub-Layer 10A (Part 2): Modern Airflow Docker Setup, Operators & TaskFlow API (`@dag`, `@task`)
                                          │
                                          ▼
  [ Step 04 ]  Sub-Layer 10A (Part 3): Orchestrating the End-to-End `FinStream-AI` Pipeline DAG
               (CDC Health Sensor ➔ Delta Optimize ➔ dbt Build/Test ➔ Layer-7/8 Vector Sync ➔ Layer-9 Smoke Test)
                                          │
                                          ▼
  [ Step 05 ]  Airflow Production Engineering: Idempotency, Backfills, XComs, Connections & SLA Alerts
                                          │
                                          ▼
  [ Step 06 ]  Sub-Layer 10B (Part 1): CI/CD Fundamentals & GitHub Actions Workflow Architecture
                                          │
                                          ▼
  [ Step 07 ]  Sub-Layer 10B (Part 2): Automated Data & AI Quality Gates (`ruff`, `pytest`, PII & DAG Tests)
                                          │
                                          ▼
  [ Step 08 ]  Sub-Layer 10B (Part 3): Automated `dbt` Compilation, Docker Image Build & CD Deployment
                                          │
                                          ▼
        🏆 10-LAYER FINSTREAM-AI MASTER PLATFORM COMPLETE (READY FOR ₹28–48 LPA INTERVIEWS!)
```

---

## 📚 Master Curated Learning Directory (Layer-10 Complete)

Every reference below is verified and selected for **plain, crystal-clear English**, **interactive iPad/whiteboard visual diagrams**, and **production DataOps / MLOps engineering**:

| Step | Skill / Technology Layer | Top Instructor(s) | Curated Video / Playlist Reference (Verified Links) | Official Docs & Free Lab References | Why This Reference is the #1 Pick |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Sub-Layer 10A: Apache Airflow Architecture & Core Concepts** | **Darshil Parmar** & **Ansh Lamba** | • [Learn Apache Airflow in 10 Minutes \| High-Paying Skills for Data Engineers (Darshil Parmar)](http://www.youtube.com/watch?v=5peQThvQmQk)<br>• [Airflow Tutorial For Beginners (2026) \| Apache Airflow Full Course - 6 Hours (Ansh Lamba)](http://www.youtube.com/watch?v=IiczxlbQb8s) | • [Apache Airflow Official Architecture Concepts Docs](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html) | **Darshil** and **Ansh** visually draw how the Airflow Scheduler, Metadata DB, Worker Executors, and Directed Acyclic Graphs (DAGs) coordinate complex pipelines[cite: 2]. |
| **02** | **Sub-Layer 10A: Running Airflow in Docker & Coding Your First DAG** | **Marc Lamberti (`Data with Marc`)** & **Krish Naik** | • [Getting Started with Airflow for Beginners (Data with Marc)](http://www.youtube.com/watch?v=xUKIL7zsjos)<br>• [Airflow DAG: Coding Your First DAG for Beginners (Data with Marc)](http://www.youtube.com/watch?v=IH1-0hwFZRQ)<br>• [Apache Airflow One Shot - Building End-To-End ETL Pipeline (Krish Naik)](http://www.youtube.com/watch?v=Y_vQyMljDsE)<br>• [Airflow 2.0 Series - TaskFlow API Deep Dive (Astronomer)](http://www.youtube.com/watch?v=A4kxouVhZWA) | • [Running Airflow in Docker Official Quickstart](https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html)<br>• [Airflow TaskFlow API Tutorial](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/taskflow.html) | **Marc Lamberti** is the world's #1 Airflow educator—explains Operators, Sensors, XComs, and the modern Pythonic `@task` TaskFlow API with zero confusion. |
| **03** | **Sub-Layer 10A: Orchestrating End-to-End Spark + S3/MinIO + dbt + AI Pipelines** | **Ansh Lamba**, **The Data and AI Guy** & **Darshil Parmar** | • [WALMART Data Engineering End-To-End Project [Airflow + DBT + Databricks] (Ansh Lamba)](http://www.youtube.com/watch?v=ZEE-jNAthB0)<br>• [Airflow + Spark + MinIO: Triggering End-to-End Data Pipelines (The Data and AI Guy)](http://www.youtube.com/watch?v=g7g-3Cf1_lg)<br>• [Twitter Data Pipeline Using Airflow for Beginners \| Data Engineering Project (Darshil Parmar)](http://www.youtube.com/watch?v=q8q3OFFfY6c) | • [Astronomer Cosmos (Running `dbt Core` Inside Airflow) Docs](https://astronomer.github.io/astronomer-cosmos/) | Shows how to chain **PySpark + S3/MinIO + `dbt Core` + Python AI tasks** inside a single unified production Airflow DAG[cite: 2]. |
| **04** | **Sub-Layer 10B: CI/CD Fundamentals & GitHub Actions Architecture** | **Nana Janashia (`TechWorld with Nana`)** & **Kunal Kushwaha** | • [CI/CD Explained: The DevOps Skill That Makes You 10x More Valuable (TechWorld with Nana)](http://www.youtube.com/watch?v=AknbizcLq4w)<br>• [GitHub Actions Tutorial - Basic Concepts and CI/CD Pipeline with Docker (TechWorld with Nana)](http://www.youtube.com/watch?v=R8_veQiYBjI)<br>• [Introduction to GitHub Actions CI/CD (Kunal Kushwaha)](http://www.youtube.com/watch?v=62N8UiWUdQo) | • [GitHub Actions Official Documentation](https://docs.github.com/en/actions) | **Nana** and **Kunal** visually explain Workflows (`.github/workflows/*.yml`), Events (`push`, `pull_request`), Runners, Jobs, Steps, and GitHub Encrypted Secrets[cite: 2]. |
| **05** | **Sub-Layer 10B: CI/CD for Data Engineering, Databases & `dbt Core`** | **Ansh Lamba** & **Abhishek Veeramalla** | • [[Data Build Tool] DBT - The Ultimate Guide \| With CI/CD (Ansh Lamba)](http://www.youtube.com/watch?v=B8uwFmVt4sU)<br>• [CI/CD for Databases with Demo \| GitHub Actions + Postgres DB (Abhishek Veeramalla)](http://www.youtube.com/watch?v=aAOV8WpBnes)<br>• [DevSecOps CI/CD Pipeline Implementation \| Beginner to Advanced (Abhishek Veeramalla)](http://www.youtube.com/watch?v=Ke_Wr5zPE0A) | • [dbt Continuous Integration (CI) Best Practices Guide](https://docs.getdbt.com/docs/deploy/continuous-integration) | Directly covers **Sub-Layer 10B**[cite: 2]: automating `pytest`, SQL linting, `dbt build --select state:modified+`, and Docker container builds inside GitHub Actions[cite: 2]. |

---

## 🔍 Step-by-Step Deep Dive: Exact Syllabus, Cron vs. Airflow Mapping & Mini-Projects

### Step 01: Linux `cron` vs. Apache Airflow — When to Use Each in Production (Week 47 — Part A)
* **Why Interviewers Love Asking *"Why Not Just Use Cron?"*:**
  Throughout Layers 0–9, you used **Linux `cron` jobs** (`crontab -e`) for single-container operational housekeeping—such as rotating logs, checking Kafka compaction (`*/30 * * * 1-5`), or running local health checks[cite: 5].
  However, when a multi-stage pipeline spans **5 different systems** (Delta Lake ➔ `dbt Core` ➔ Embedding Model ➔ Oracle 26ai/Chroma Vector DB ➔ FastAPI RAG Agent)[cite: 2], plain `cron` has fatal blind spots:
  * If Task 1 (`dbt build`) takes 18 minutes instead of 15 minutes, a time-based `cron` job for Task 2 (`run_embedding_sync.sh` at `*/15`) starts running on **incomplete/stale data**!
  * If an external API returns `HTTP 503`, `cron` has no built-in exponential retry, no visual dependency graph, no backfill history, and no cross-task state passing.
* **The Golden Production Rule for Your Architecture:**
  * **Keep `cron` (`Layer-0A`)[cite: 2, 5]:** For host-level Linux OS housekeeping (log rotation in `/var/log`, disk usage monitoring, container daemon watchdogs)[cite: 5].
  * **Use `Apache Airflow` (`Sub-Layer 10A`)[cite: 2]:** For cross-layer **DAG (Directed Acyclic Graph) workflow orchestration** where Task B *must never start* until Task A (`dbt test` + PII audit) succeeds 100%[cite: 2]!

### Step 02: Sub-Layer 10A (Part 1) — Apache Airflow Internal Architecture (Week 47 — Part B)
* **Exact Components to Master:**
  * `- [ ]` **Airflow Scheduler:** Continuously parses the `/opt/airflow/dags/` directory[cite: 5], checks task dependencies and cron schedule intervals (`*/15 * * * 1-5`)[cite: 5], and queues ready tasks into the Executor.
  * `- [ ]` **Airflow Executor (`LocalExecutor` vs. `CeleryExecutor` vs. `KubernetesExecutor`):** How `LocalExecutor` runs parallel worker processes inside a single Docker container (ideal for your 16GB RAM laptop lab!) while `CeleryExecutor`/`KubernetesExecutor` scales across worker nodes in AWS MWAA / Cloud Composer.
  * `- [ ]` **Metadata Database (`PostgreSQL`):** Stores DAG run history, task states (`running`, `success`, `up_for_retry`, `failed`), Encrypted Connections, Variables, and `XCom` payloads.
  * `- [ ]` **Webserver / UI (`Port 8080`):** Interactive Grid View, Graph View (visualizing your entire Layers 1–9 dependency chain), Gantt Chart (identifying bottleneck tasks), and live Task Logs (`/var/log/airflow`)[cite: 5].

### Step 03: Sub-Layer 10A (Part 2) — Modern Airflow Coding: Operators, Sensors & TaskFlow API (Week 48 — Part A)
* **Why It Matters:** Modern Airflow (`Airflow 2.8+ / 3.x`) replaces verbose legacy boilerplate with the clean **TaskFlow API (`@dag`, `@task`)** alongside specialized **Sensors** and **Operators**[cite: 2].
* **Exact Topics to Master (`Sub-Layer 10A`[cite: 2]):**
  * `- [ ]` **Sensors (`HttpSensor`, `SqlSensor`, `S3KeySensor`):** Waiting intelligently (in `mode="reschedule"` so worker slots aren't blocked!) until upstream CDC data is healthy before starting downstream tasks.
  * `- [ ]` **Core Operators:** `BashOperator` (triggering secured `/opt/...` scripts and `dbt build`)[cite: 2, 5], `PythonOperator` / `@task` (running Python embedding and vector sync functions)[cite: 2], and `DockerOperator` / `SparkSubmitOperator`.
  * `- [ ]` **Passing Lightweight Metadata with `XComs` (Cross-Communications):** Passing small audit metrics (e.g., `{"max_synced_oracle_scn": 9500120, "new_vectors_upserted": 14}`) from the Layer-07 task to the Layer-08 and Layer-09 verification tasks—while **never** passing large DataFrames through XComs!

### Step 04: Sub-Layer 10A (Part 3) — Designing the Master `finstream_ai_master_dag.py` (Week 48 — Part B)
* **Why This Single DAG Ties Your Entire 10-Layer Resume Together:**
  While **Layers 1–4** (`Oracle 26ai/Postgres 16` ➔ `GoldenGate 26ai/Debezium` ➔ `Kafka` ➔ `PySpark Structured Streaming`) run 24/7 as continuous low-latency streams[cite: 2], **Apache Airflow (`Sub-Layer 10A`)** acts as the **Master Control Plane** that orchestrates the micro-batch Medallion transformations, AI Vector synchronization, and end-to-end SLA verification across **Layers 1 through 9**[cite: 2]!
* **Exact 6-Stage Master DAG Topology (`finstream_ai_master_pipeline`):**

```text
  [ Task 1: sensor_verify_cdc_and_kafka_health ]
  (Polls Layer-02 OGG 26ai / Debezium & Layer-03 Kafka lag; fails fast if CDC is down)
                        │
                        ▼
  [ Task 2: spark_delta_silver_compaction ]
  (Triggers Layer-05 Delta Lake OPTIMIZE & ZORDER maintenance on S3/MinIO Silver tables)
                        │
                        ▼
  [ Task 3: dbt_build_and_pii_quality_gate ]
  (Runs Layer-06 `dbt build`: SCD2 Snapshots + Gold Customer 360 + `[Aadhaar Redacted]` PII Test)
                        │
           ┌────────────┴────────────┐ (Hard Quality Gate: Halts AI sync if dbt test fails!)
           ▼                         ▼
  [ Task 4A: layer7_generate_embeddings ]     [ Task 4B: audit_gold_scn_freshness ]
  (Runs incremental MD5-gated Gemini /        (Logs latest Oracle Commit SCN & Postgres
   HuggingFace embedding generation)           LSN watermark to metadata audit table)
           │                         │
           └────────────┬────────────┘
                        ▼
  [ Task 5: layer8_sync_hybrid_vector_dbs ]
  (Executes SCN-guarded MERGE/Upsert & Delete purge in Oracle 26ai Vector Search & ChromaDB)
                        │
                        ▼
  [ Task 6: layer9_rag_agent_groundedness_smoke_test ]
  (Calls Layer-09 FastAPI `/api/v1/rag/query`, verifies HTTP 200, SCN citation & zero PII leak)
```

### Step 05: Airflow Production Engineering — Idempotency, Backfills & Linux Security (Week 49)
* **Why It Matters:** In senior interviews, anyone can write a `hello_world` DAG. Senior Platform Engineers design **idempotent, self-healing DAGs** deployed with strict **Linux security**[cite: 5]:
  * `- [ ]` **Idempotency & Catchup/Backfills:** Why re-running a failed DAG run for `2026-10-24T10:15:00Z` must produce the exact same state in Delta Lake (`MERGE INTO`), `dbt` (`is_incremental()`), and Oracle 26ai Vector Search (`SCN` guard) with **zero duplicate rows or duplicate vectors**[cite: 2]!
  * `- [ ]` **Retries, Exponential Backoff & SLA Failure Callbacks:** Configuring `retries=3`, `retry_delay=timedelta(minutes=2)`, `retry_exponential_backoff=True`, and `on_failure_callback` alerts.
  * `- [ ]` **Linux File System & Octal Permission Hardening (`/opt`, `/etc`, `/var/log`)[cite: 5]:**
    * Installing Airflow scripts and custom plugins inside `/opt/airflow`[cite: 5].
    * Storing Airflow Fernet encryption keys and database/API connection secrets inside `/etc/pipeline/airflow_secrets.env` locked down with `chmod 600` (`rw-------` owner-only read/write)[cite: 5].
    * Securing operational wrapper scripts (`/opt/airflow/scripts/trigger_and_audit_dag.sh`) with `chmod 750` (`rwxr-x---` owner `rwx`, `analytics` group `r-x`, others zero access)[cite: 5].
    * Writing runtime task and scheduler logs to `/var/log/airflow/` and scheduling a weekday host watchdog cron job (`*/30 * * * 1-5`) that verifies the Airflow Scheduler heartbeat[cite: 5].

### Step 06: Sub-Layer 10B (Part 1) — CI/CD Fundamentals & GitHub Actions Architecture (Week 50 — Part A)
* **Why `GitHub Actions` is Mandatory for Modern Data & AI Engineers (`Sub-Layer 10B`[cite: 2]):**
  In legacy companies, engineers manually copied `.sql` or `.py` files to a Linux server via WinSCP/SSH—causing production outages whenever a typo or untested schema change slipped through. With **GitHub Actions CI/CD**, every code change is automatically tested in an isolated Linux container before it is allowed to merge into `main`[cite: 2]!
* **Exact Concepts to Master (`Sub-Layer 10B`[cite: 2]):**
  * `- [ ]` **Anatomy of `.github/workflows/finstream_ci_cd.yml`:**
    * **Triggers (`on:`):** `push` (to `main` / `feature/*`), `pull_request` (blocking merges until all checks turn green ✅), and `workflow_dispatch` (manual one-click trigger).
    * **Runners (`runs-on: ubuntu-latest`):** Free cloud Ubuntu Linux virtual machines spun up by GitHub for every commit[cite: 2].
    * **Jobs & Matrix Strategies:** Running parallel jobs (`lint-and-security`, `unit-test-layers`, `dbt-compile-and-test`, `airflow-dag-integrity`, `docker-build-smoke-test`).
    * **GitHub Encrypted Secrets (`${{ secrets.AWS_ACCESS_KEY_ID }}`, `${{ secrets.GEMINI_API_KEY }}`):** Injecting secrets into CI runners safely without ever hardcoding credentials in Git.

### Step 07: Sub-Layer 10B (Part 2) — The 4 Automated Data & AI Quality Gates in CI (Week 50 — Part B)
* **Why This Impresses Hiring Managers Reviewing Your GitHub Repo:**
  When a recruiter or Staff Engineer opens your GitHub repository and sees a green **`Passing` GitHub Actions badge** at the top of your `README.md`, they can click the **Actions** tab and see 4 automated engineering gates executing on every commit[cite: 2]:
  * `- [ ]` **Gate 1 — Code Quality, Type Checking & Secret Scanning (`ruff` + `bandit`):** Fails the build immediately if Python code has syntax errors, unused imports, or hardcoded passwords/API keys.
  * `- [ ]` **Gate 2 — Privacy & PII Redaction Compliance Gate (`pytest tests/test_pii_governance.py`):** Automatically tests your Layer-04 (`PySpark`), Layer-07 (`Embedding Chunker`), and Layer-09 (`RAG Guardrail`) regex engines—guaranteeing that national ID patterns are 100% replaced with `[Aadhaar Redacted]` and PAN/Phone numbers are masked before any code can be merged[cite: 2]!
  * `- [ ]` **Gate 3 — `dbt Core` Compilation & DuckDB Local CI Test (`dbt build --target ci`):** Spins up an ephemeral in-memory/local DuckDB warehouse inside the GitHub Actions Ubuntu runner, seeds sample CDC records, compiles all Layer-06 `dbt` SQL models, and executes `dbt test` (including `assert_no_unmasked_pii_in_gold.sql`) in under 25 seconds with zero cloud cost[cite: 2]!
  * `- [ ]` **Gate 4 — Apache Airflow DAG Integrity & Cycle Test (`pytest tests/test_dag_integrity.py`):** Loads `DagBag()` inside `pytest` and asserts:
    1. `len(dag_bag.import_errors) == 0` (Zero broken Python imports or syntax errors across all DAGs).
    2. Every DAG has `retries >= 2` and a valid owner (`data_eng`).
    3. Zero circular task dependencies exist.

### Step 08: Sub-Layer 10B (Part 3) — Automated Docker Build, Smoke Testing & Continuous Deployment (Week 51–52)
* **Why It Completes Layer-10:**
  Once Gates 1–4 pass on a Pull Request and get merged into `main`, the **CD (Continuous Deployment)** stage of your GitHub Actions workflow runs automatically[cite: 2]:
  * `- [ ]` Builds your multi-container Docker images (`docker compose build`) using GitHub Actions layer caching (`docker/build-push-action`).
  * `- [ ]` Runs an end-to-end container smoke test (`docker compose up -d` ➔ curls Layer-09 FastAPI `/health` endpoint ➔ verifies HTTP 200 OK).
  * `- [ ]` Publishes versioned release artifacts / syncs verified DAGs and `dbt` models to your target environment.

---

## 🏆 Layer-10 Master Capstone Deliverable (Unifying All 10 Layers: 00 ➔ 10)

**Project Name:** `finstream-layer10-orchestration-cicd` — *Production Apache Airflow Master Control Plane & Automated GitHub Actions CI/CD Pipeline for the 10-Layer `FinStream-AI` Platform*[cite: 2]

### How All 10 Layers Connect in Your Final Architecture:
1. **Layers 01–02 (Source & Real-Time CDC):** `Oracle 26ai Free` + `PostgreSQL 16` stream live banking transactions and support tickets via **Oracle GoldenGate 26ai Microservices REST APIs** and **Debezium**[cite: 2].
2. **Layers 03–06 (Streaming & Cloud Lakehouse Backbone — Track 1):** **Apache Kafka (KRaft) + Schema Registry** buffers primary-key-partitioned events ➔ **PySpark Structured Streaming** deduplicates by `SCN` and masks PII (`[Aadhaar Redacted]`, PAN, Phone) in flight ➔ **AWS S3 / MinIO + Delta Lake** applies ACID `MERGE INTO` upserts ➔ **Databricks / Snowflake + `dbt Core`** builds SCD Type 2 dimensions and the `gold_customer_360_ai_context` table[cite: 2].
3. **Layers 07–09 (Real-Time AI Vector & RAG Engine — Track 2):** **Python + Gemini / HuggingFace** chunks and embeds modified Gold rows (gated by `context_md5_hash`) ➔ **Oracle 26ai AI Vector Search + ChromaDB** indexes vectors with HNSW Cosine Similarity and SQL metadata filters ➔ **LangChain + FastAPI + Streamlit** serves a live Banking AI Copilot with mandatory `Oracle SCN` citations[cite: 2].
4. **Layer-10 (Production Orchestration & CI/CD Control Plane):**
   * **Sub-Layer 10A (`Apache Airflow`):** Schedules, monitors, and self-heals the end-to-end cross-layer DAG (`finstream_ai_master_pipeline`) every 15 minutes on weekdays (`*/15 * * * 1-5`)[cite: 2, 5].
   * **Sub-Layer 10B (`GitHub Actions CI/CD`):** Automatically lints code, verifies `[Aadhaar Redacted]` PII compliance, tests `dbt` SQL models, validates Airflow DAGs (`DagBag`), and builds/tests Docker containers on every `git push`[cite: 2].

---

## ✅ Layer-10 Execution Checklist (Weeks 47–52 Tracker)

- [ ] **Week 47 (Part A):** Complete **Step 01 (Cron vs. Airflow Orchestration)** — Articulate when to use host-level Linux `cron` jobs[cite: 5] vs. cross-system Airflow DAGs[cite: 2].
- [ ] **Week 47 (Part B):** Complete **Step 02 (`Sub-Layer 10A`: Airflow Architecture)** — Master Scheduler, Executor (`LocalExecutor` / `CeleryExecutor`), Metadata DB, and Web UI (`Port 8080`).
- [ ] **Week 48 (Part A):** Complete **Step 03 (`Sub-Layer 10A`: Operators, Sensors & TaskFlow API)** — Write `@dag` and `@task` pipelines using `HttpSensor`, `BashOperator`, and `XComs`.
- [ ] **Week 48 (Part B):** Complete **Step 04 (`Sub-Layer 10A`: Master `FinStream-AI` DAG)** — Chain Layer-02/03 CDC Health Check ➔ Layer-05 Delta Optimize ➔ Layer-06 `dbt build` ➔ Layer-07 Embeddings ➔ Layer-08 Vector Sync ➔ Layer-09 FastAPI RAG Smoke Test[cite: 2].
- [ ] **Week 49:** Complete **Step 05 (Airflow Production Hardening & Linux Security)** — Enforce task idempotency, configure `/etc/pipeline/airflow_secrets.env` (`chmod 600`) and `/opt/airflow/scripts/` (`chmod 750`), and log to `/var/log/airflow/`[cite: 5].
- [ ] **Week 50 (Part A):** Complete **Step 06 (`Sub-Layer 10B`: GitHub Actions Fundamentals)** — Master `.github/workflows/*.yml`, triggers (`push`, `pull_request`), Ubuntu runners, and GitHub Encrypted Secrets[cite: 2].
- [ ] **Week 50 (Part B):** Complete **Step 07 (`Sub-Layer 10B`: Automated Data & AI Quality Gates)** — Configure `ruff`, `[Aadhaar Redacted]` PII `pytest` suite, ephemeral `dbt build` CI test, and Airflow `DagBag` integrity tests[cite: 2].
- [ ] **Weeks 51–52 (Final Capstone & Portfolio Launch):** Complete **Step 08 & Layer-10 Master Capstone Project** — Add Automated Docker Compose smoke testing in GitHub Actions, verify the green CI/CD badge on your master GitHub repository, and record your 3-minute end-to-end architecture demo video!
