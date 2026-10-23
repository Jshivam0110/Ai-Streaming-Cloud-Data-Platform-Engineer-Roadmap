# 🏗️ Layer-0: Zero-to-One Data & AI Engineering Prerequisite Roadmap

> **Objective:** Build an unbreakable software, database, networking, cloud, and container engineering foundation before building real-time CDC streaming and AI RAG pipelines (Layers 1–10).
> **Target Timeline:** Months 1–3 (12 Weeks | ~9 Hours/Week)
> **Learning Rule:** 20% Concept Video (Mon–Thu) ➔ 80% Hands-On Terminal/Code Practice (Sat–Sun). Every step's code is committed to GitHub!

---

## 🗺️ Layer-0 Sequential Architecture Flowchart

```text
  [ Step 01 ]  Git & GitHub Tool (Version Control & Portfolio Setup from Day 1)
                     │
                     ▼
  [ Step 02 ]  Linux / Shell Terminal / Bash Scripting (Ubuntu WSL2 CLI & Automation)
                     │
                     ▼
  [ Step 03 ]  Fundamentals of Operating Systems (Processes, Threads, RAM, Disk I/O)
                     │
                     ▼
  [ Step 04 ]  DBMS / RDBMS / DB Design / Data Modeling (OLTP 3NF vs OLAP Star Schema)
                     │
                     ▼
  [ Step 05 ]  SQL / Advanced SQL / SQL for Analytics & Data Engineers (CTEs & Windows)
                     │
                     ▼
  [ Step 06 ]  Python / Python for Data Engineers & Analytics (JSON, APIs, Pandas, Parquet)
                     │
                     ▼
  [ Step 07 ]  Fundamentals of Networking (OSI, TCP/IP, DNS, Ports, SSH, REST, TLS)
                     │
                     ▼
  [ Step 08 ]  Fundamentals of Cloud Computing (Virtualization, IaaS/PaaS, HA, Regions)
                     │
                     ▼
  [ Step 09 ]  AWS Cloud — Complete (IAM, VPC, EC2, S3, Lambda, Glue, Boto3, CLI)
                     │
                     ▼
  [ Step 10 ]  Docker & Containers (Dockerfile, Volumes, Bridge Networks, Docker Compose)
                     │
                     ▼
        🚀 READY FOR LAYER-1 (Oracle 26ai + Postgres 16 + GoldenGate 26ai + Kafka)
```

---

## 📚 Master Curated Learning Directory (Best-in-Class Visual & Hands-On Instructors)

Every reference below is handpicked for **plain, crystal-clear English**, **visual whiteboard/diagram explanations**, and **practical hands-on labs**:

| Step | Skill / Technology Layer | Top Instructor(s) | Curated Video / Playlist Reference (Verified Links) | Official Docs & Interactive Practice | Why This Reference is the #1 Pick |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Git & GitHub Tool** | **Kunal Kushwaha** & **freeCodeCamp** | • [Complete Git and GitHub Tutorial (Kunal Kushwaha)](http://www.youtube.com/watch?v=apGV9Kg7ics)<br>• [Git & GitHub Crash Course 2026 (freeCodeCamp)](http://www.youtube.com/watch?v=mAFoROnOfHs)<br>• [Intro to GitHub Actions CI/CD (Kunal Kushwaha)](http://www.youtube.com/watch?v=62N8UiWUdQo) | • [Learn Git Branching (Interactive Visual Game)](https://learngitbranching.js.org/)<br>• [GitHub Official Docs](https://docs.github.com/) | Kunal visually draws how staging, commits, branches, and merge conflicts work under the hood before running every CLI command live. |
| **02** | **Linux / Shell Terminal / Bash Scripting** | **Abhishek Veeramalla** | • [Linux Zero to Hero Full Playlist](http://www.youtube.com/playlist?list=PLdpzxOOAlwvIBIRWcReRV-m2kgIW6V6gr)<br>• [Shell Scripting for DevOps & Data Engineers Playlist](http://www.youtube.com/playlist?list=PLdpzxOOAlwvIZ7u-gtpX_bozrspUbTQ1S) | • [OverTheWire: Bandit (Linux WarGame)](https://overthewire.org/wargames/bandit/)<br>• [Crontab.guru (Cron Tester)](https://crontab.guru/) | Plain Indian English; skips academic fluff and teaches exact production Linux commands (`grep`, `awk`, `sed`, `chmod`, `cron`) on Ubuntu. |
| **03** | **Fundamentals of Operating Systems** | **Neso Academy** | • [Operating System Complete Master Playlist](http://www.youtube.com/playlist?list=PLBlnK6fEyqRiVhbXDGLXDk_OQAeuVcp2O)<br>• [OS Structures (Ch 2)](http://www.youtube.com/playlist?list=PLBlnK6fEyqRgRF-FUWec-0w4yWCurLy1t) & [Processes & Threads (Ch 3)](http://www.youtube.com/playlist?list=PLBlnK6fEyqRgKl0MbI6kbI5ffNt7BF8Fn)<br>• [CPU Scheduling (Ch 5)](http://www.youtube.com/playlist?list=PLBlnK6fEyqRitWSE_AyyySWfhRgyA-rHk) & [Process Sync (Ch 6)](http://www.youtube.com/playlist?list=PLBlnK6fEyqRjDf_dmCEXgl6XjVKDDj0M2) | • [OS Three Easy Pieces (Free Book)](https://pages.cs.wisc.edu/~remzi/OSTEP/) | Bite-sized, visually animated slides explaining how CPU threads, RAM paging, deadlocks, and disk I/O work—critical for tuning OGG, Kafka, and Spark. |
| **04** | **DBMS / RDBMS / DB Design / Data Modeling** | **Ansh Lamba** | • [Database Design & Data Modeling Full Course [2026]](http://www.youtube.com/watch?v=_jf7KZqne-8)<br>• [Data Modeling Masterclass For Data Engineers](http://www.youtube.com/watch?v=K7C1sWKQU-o)<br>• [Data Warehouse - The Ultimate Guide \| Master Data Modeling](http://www.youtube.com/watch?v=HKcEyHF1U00)<br>• [Data Architecture Masterclass For Beginners](http://www.youtube.com/watch?v=izHzOStlnd8) | • [DrawDB (Free Visual ER Diagram Builder)](https://www.drawdb.app/)<br>• [PostgreSQL Official Docs](https://www.postgresql.org/docs/) | Uses interactive iPad whiteboard diagrams to bridge OLTP database design (ACID, 1NF/2NF/3NF) directly to OLAP Data Warehousing (Star/Snowflake Schema & SCDs). |
| **05** | **SQL / Advanced SQL / Analytics & Data Engineer SQL** | **Data with Baraa**, **Thoufiq Mohammed (`techTFQ`)** & **Ankit Bansal** | • [SQL Full Course for Beginners - 30 Hours Visual Masterclass (Data with Baraa)](http://www.youtube.com/watch?v=SSKVgrwhzus)<br>• [Learn Complete SQL Beginner to Advance Playlist (techTFQ)](http://www.youtube.com/playlist?list=PLavw5C92dz9Ef4E-1Zi9KfCTXS_IN8gXZ)<br>• [SQL Window Functions: RANK, DENSE_RANK, LEAD/LAG (techTFQ)](http://www.youtube.com/watch?v=Ww71knvhQ-s) & [Frame Clause Deep Dive](http://www.youtube.com/watch?v=zAmJPdZu8Rg)<br>• [5 SQL Tricks That Make You Look Like a Senior Data Engineer (techTFQ)](http://www.youtube.com/watch?v=wpmPcugbCgw)<br>• [Complex SQL Questions for Product Interviews (Ankit Bansal)](http://www.youtube.com/playlist?list=PLBTZqjSKn0IeKBQDjLmzisazhqQy4iGkb) & [LeetCode SQL Hard](http://www.youtube.com/playlist?list=PLBTZqjSKn0IfULLRo9Tm4lESxYMAG7fUQ) | • [SQLBolt (Interactive Intro)](https://sqlbolt.com/)<br>• [PGExercises (Postgres Practice)](https://pgexercises.com/)<br>• [LeetCode SQL 50 Study Plan](https://leetcode.com/studyplan/top-sql-50/) | **Baraa** & **Thoufiq** use motion animations to show how every SQL join, CTE, and Window Function processes rows in memory; **Ankit Bansal** is India's gold standard for cracking ₹25–45 LPA SQL interviews. |
| **06** | **Python / Python for Data Engineers & Analytics** | **Dhaval Patel (`codebasics`)** & **Ansh Lamba** | • [Python 3 Programming Tutorials for Beginners Playlist (Codebasics)](http://www.youtube.com/playlist?list=PLeo1K3hjS3uv5U-Lmlnucd7gqF-3ehIh0)<br>• [Python Full Course For Data Engineers - 6+ Hours (Ansh Lamba)](http://www.youtube.com/watch?v=ZvU7lupoXQE)<br>• [Pandas Tutorial - Data Analysis in Python Playlist (Codebasics)](http://www.youtube.com/playlist?list=PLeo1K3hjS3uuASpe-1LjfG5f14Bnozjwy) | • [Official Python Tutorial](https://docs.python.org/3/tutorial/)<br>• [Real Python Tutorials](https://realpython.com/) | **Dhaval** makes core Python effortless for non-coders; **Ansh Lamba** focuses 100% on Data Engineering Python (OOP, nested JSON parsing, REST APIs, Parquet, and Pandas). |
| **07** | **Fundamentals of Networking** | **Kunal Kushwaha** & **Abhishek Veeramalla** | • [Computer Networking Full Course - OSI Model Deep Dive (Kunal Kushwaha)](http://www.youtube.com/watch?v=IPvYjXCsTg8)<br>• [Best VPC & Cloud Networking Explanation for Beginners (Abhishek Veeramalla)](http://www.youtube.com/watch?v=ngDkstGcAbI)<br>• [Computer Networking Fundamentals Course (freeCodeCamp)](http://www.youtube.com/watch?v=fQbBPa0ADvs) | • [Cloudflare Learning Center (Networking/DNS/TLS)](https://www.cloudflare.com/learning/) | Explains TCP/IP, DNS, Subnets, CIDR blocks, Firewalls, Ports, SSH tunneling, and HTTP/TLS using real-world analogies instead of textbook theory. |
| **08** | **Fundamentals of Cloud Computing** | **Simplilearn** & **Abhishek Veeramalla** | • [Cloud Computing For Beginners - Core Concepts in 25 Mins (Simplilearn)](http://www.youtube.com/watch?v=RWgW-CgdIk0)<br>• [Ultimate Strategy to Become Cloud Engineer in 2026 (Abhishek Veeramalla)](http://www.youtube.com/watch?v=Dt0DowTEyTw)<br>• [Cloud Computing Full Course 2026 (Simplilearn)](http://www.youtube.com/watch?v=Vrkqucq19IY)<br>• [Fundamentals of Data Engineering Masterclass (Ansh Lamba)](http://www.youtube.com/watch?v=ZRz-7E-7X7c) | • [AWS What is Cloud Computing Guide](https://aws.amazon.com/what-is-cloud-computing/) | Clearly explains Virtualization, Hypervisors, IaaS vs. PaaS vs. SaaS, High Availability, Fault Tolerance, Regions vs. Availability Zones, and Cloud Storage tiers. |
| **09** | **AWS Cloud — Complete** | **Abhishek Veeramalla**, **Ansh Lamba** & **Rahul Wagh** | • [AWS Zero to Hero - AWS Simplified Full Playlist (Abhishek Veeramalla)](http://www.youtube.com/playlist?list=PLdpzxOOAlwvLNOxX0RfndiYSt1Le9azze)<br>• [AWS Tutorial For Beginners 2026 \| AWS Data Engineer (Ansh Lamba)](http://www.youtube.com/watch?v=Ae3xyW2Ef0c)<br>• [AWS VPC, Public/Private Subnet, NAT & Route Table Hands-On (Rahul Wagh)](http://www.youtube.com/watch?v=43tIX7901Gs)<br>• [AWS Glue Full Course For Beginners 2026 (Ansh Lamba)](http://www.youtube.com/watch?v=Pigx0gReuT4) | • [AWS Free Tier](https://aws.amazon.com/free/)<br>• [Boto3 (AWS SDK for Python) Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) | **Abhishek's** playlist builds core AWS (IAM, VPC, EC2, S3, CLI) from scratch; **Ansh's** 2026 course zeroes in on AWS for Data Engineering (S3 Lakehouse, IAM Roles, Glue, Athena, Redshift). |
| **10** | **Docker & Containers** | **Nana Janashia (`TechWorld with Nana`)** | • [Docker Tutorial for Beginners - Full Course in 3 Hours](http://www.youtube.com/watch?v=3c-iBn73dDE)<br>• [Docker Crash Course for Absolute Beginners](http://www.youtube.com/watch?v=pg19Z8LL06w)<br>• [Learn Docker in 2026 - Complete Roadmap Beginner to Pro](http://www.youtube.com/watch?v=zFa9_K8BS8I) | • [Play with Docker (Free Browser Lab)](https://labs.play-with-docker.com/)<br>• [Docker Compose Docs](https://docs.docker.com/compose/) | Nana's visual animations of Docker Images vs. Containers, Volume mounts, Bridge Networking, and `docker-compose.yml` are unmatched worldwide. |

---

## 🔍 Step-by-Step Deep Dive: Exact Syllabus, Focus Areas & Mini-Projects

### Step 01: Git & GitHub Tool (Week 1 — Part A)
* **Why It Comes First:** Every line of Bash, SQL, Python, and Docker config you write in Steps 02–10 must live in your GitHub portfolio.
* **Exact Topics to Master:**
  * `- [ ]` Git architecture: Working Directory ➔ Staging Area (`git add`) ➔ Local Repo (`git commit`) ➔ Remote Repo (`git push`).
  * `- [ ]` Branching & Merging (`git checkout -b feature/cdc-script`), Pull Requests (PRs), and resolving merge conflicts in VS Code.
  * `- [ ]` **Critical Security Habit:** Using `.gitignore` and `.env` files so you *never* push database passwords or AWS secret keys to GitHub.
* **Hands-On Deliverable:** Create your master repository `finstream-ai-data-platform`, configure SSH key authentication with GitHub, and commit your `README.md`.

### Step 02: Linux / Shell Terminal / Bash Scripting (Week 1 Part B – Week 2 Part A)
* **Why It Matters:** Oracle GoldenGate Microservices, Kafka brokers, Spark clusters, and Docker containers all run on Linux.
* **Exact Topics to Master:**
  * `- [ ]` Linux Directory Tree (`/etc` configs, `/var/log` logs, `/opt` binaries, `/home`, `/tmp`).
  * `- [ ]` File Permissions (`chmod 750`, `chmod 600` for SSH/API keys, `chown`) and Users/Groups.
  * `- [ ]` Text & Log Processing: `grep`, `awk`, `sed`, `cut`, `sort`, `uniq`, `tail -f`, and `jq` (for parsing JSON in terminal).
  * `- [ ]` Writing Bash scripts (`#!/bin/bash`, variables, `if/else`, `for` loops, exit codes `$?`) and scheduling automated jobs via `crontab -e`.
* **Hands-On Mini-Project:** Write `ogg_log_watchdog.sh`—a Bash script scheduled via `cron` every 15 minutes that scans simulated GoldenGate/DB log files for `ERROR` or `ABEND`, archives logs older than 7 days, and outputs a JSON status summary. Push to GitHub!

### Step 03: Fundamentals of Operating Systems (Week 2 — Part B)
* **Why It Matters:** As a former OGG Admin transitioning to Data/AI Architect, you don't need to build an OS kernel—you need to understand **how the OS manages CPU, RAM, and Disk I/O** when streaming millions of database rows.
* **Exact Topics to Master (Focus ONLY on these Data Engineering chapters):**
  * `- [ ]` **Processes vs. Threads:** How multi-threaded applications (like OGG Integrated Extract or Apache Spark Executors) run in parallel across CPU cores.
  * `- [ ]` **Memory Management:** Virtual Memory, Paging, Swapping (`swap` space), and Out-Of-Memory (`OOM Killer`) crashes in Linux containers.
  * `- [ ]` **Process Synchronization & Concurrency:** Locks, Mutexes, Semaphores, and Deadlocks (directly maps to database row locking and stateful stream processing).
  * `- [ ]` **File Systems & Disk I/O:** Sequential Disk I/O vs. Random Disk I/O (why Oracle Redo Logs, GoldenGate Trail Files, and Kafka Partitions are *append-only sequential logs* for blazing speed!).
* **Hands-On Lab:** Run `htop`, `vmstat`, `iostat`, `df -h`, `free -m`, and `lsof` inside Ubuntu WSL2 to inspect live process threads, memory consumption, and open file descriptors.

### Step 04: DBMS / RDBMS / DB Design / Data Modeling (Week 3)
* **Why It Matters:** Before writing complex SQL or building Lakehouses, you must understand how transactional tables (OLTP) differ from analytical warehouses (OLAP).
* **Exact Topics to Master:**
  * `- [ ]` **RDBMS & ACID Internals:** Atomicity, Consistency, Isolation Levels (Read Committed vs. Serializable), and Durability (Write-Ahead Logging / Redo Logs).
  * `- [ ]` **OLTP Database Design (Entity-Relationship Modeling):** Primary Keys, Foreign Keys, Surrogate Keys, and Normalization (`1NF`, `2NF`, `3NF`) to eliminate update anomalies.
  * `- [ ]` **OLAP Dimensional Modeling (Kimball Methodology):** Fact Tables (transactions/metrics) vs. Dimension Tables (who, what, where, when), **Star Schema** vs. **Snowflake Schema**.
  * `- [ ]` **Slowly Changing Dimensions (SCD Types 1, 2, 3):** How **SCD Type 2** (`effective_start_date`, `effective_end_date`, `is_current`) preserves full historical audit trails when GoldenGate sends an `UPDATE` event!
* **Hands-On Mini-Project:** Use [DrawDB](https://www.drawdb.app/) to design both the **OLTP 3NF Source Schema** (`customers`, `accounts`, `upi_transactions`, `support_tickets`) and the **Target Gold Star Schema** (`fact_transactions`, `dim_customers_scd2`, `dim_date`), and export the diagram + DDL SQL to your GitHub repo.

### Step 05: SQL / Advanced SQL / SQL for Analytics & Data Engineers (Weeks 4–5)
* **Why It Matters:** SQL is tested in **100% of Data Engineer and AI Data Engineer interviews** (usually the very first elimination round).
* **Exact Topics to Master:**
  * `- [ ]` **Execution Order & Joins:** Logical query execution (`FROM/JOIN` ➔ `WHERE` ➔ `GROUP BY` ➔ `HAVING` ➔ `SELECT` ➔ `WINDOW` ➔ `ORDER BY` ➔ `LIMIT`), `INNER`, `LEFT`, `FULL OUTER`, `CROSS`, and `SELF` Joins.
  * `- [ ]` **Modular Queries:** Common Table Expressions (`WITH` clauses / CTEs), Recursive CTEs, Subqueries vs. CTEs, and `CASE WHEN` pivoting.
  * `- [ ]` **Analytical Window Functions (Crucial for CDC & Lakehouse):**
    * Ranking: `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()` (used every day to deduplicate CDC streams by picking the latest `commit_scn`!).
    * Time-Series Offset: `LAG()` and `LEAD()` (comparing a customer's current transaction with their previous transaction).
    * Running Aggregations & Frames: `SUM() OVER (PARTITION BY customer_id ORDER BY txn_date ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)`.
  * `- [ ]` **Performance Tuning & CDC SQL:** B-Tree Indexes, Partitioned Tables, Execution Plans (`EXPLAIN ANALYZE`), and `MERGE INTO` (Upsert) syntax.
* **Hands-On Mini-Project:** Spin up **PostgreSQL 16 + DBeaver**, load 50,000 simulated banking CDC events containing duplicate retries, and commit a `cdc_analytics_queries.sql` script demonstrating SCN deduplication, fraud velocity detection (3 swipes in < 2 minutes using `LAG()`), and SCD Type 2 merges.

### Step 06: Python / Python for Data Engineers & Analytics (Weeks 6–8)
* **Why It Matters:** Python is the glue language for GoldenGate REST APIs, PySpark Streaming (Layer 4), Embedding Pipelines (Layer 7), and LangChain AI Agents (Layer 9).
* **Exact Topics to Master:**
  * `- [ ]` **Core Data Structures:** Lists, Dictionaries (exact 1:1 match with JSON CDC payloads!), Sets, Tuples, String manipulation, and List/Dict Comprehensions.
  * `- [ ]` **Modular Code & OOP:** Functions (`*args`, `**kwargs`), Classes/Objects, Type Hinting, `Pydantic` data validation, Exception Handling (`try/except/finally`), and Python `logging`.
  * `- [ ]` **Data Engineering File Formats & APIs:** Reading/writing nested `JSON`, `CSV`, and columnar `Parquet` (`pyarrow`); calling REST APIs with `requests` (pagination, Bearer tokens, retry backoff).
  * `- [ ]` **Data Manipulation with Pandas:** DataFrames, filtering, vectorization, handling missing values, merges/joins, and exporting clean datasets.
* **Hands-On Mini-Project:** Build a Python **Banking CDC Transaction Generator & API Ingestor** (`transaction_simulator.py`) that generates realistic JSON events (with mock PII fields like `[Aadhaar Redacted]`, PAN, and Phone for downstream masking tests), validates schemas via `Pydantic`, transforms batches with `Pandas`, and writes compressed `.parquet` files.

### Step 07: Fundamentals of Networking (Week 9 — Part A)
* **Why It Matters:** When GoldenGate cannot connect to Kafka, or PySpark cannot reach AWS S3 or Oracle 26ai, 90% of the time it is a networking, DNS, firewall, or SSL/TLS issue.
* **Exact Topics to Master:**
  * `- [ ]` **OSI & TCP/IP Model:** IP Addresses (IPv4), CIDR Notation (`/16`, `/24`), Public vs. Private IP ranges (`10.x.x.x`, `192.168.x.x`), and Subnets.
  * `- [ ]` **Ports, Protocols & DNS:** How DNS resolves hostnames; critical ports (`22` SSH, `443` HTTPS, `1521` Oracle, `5432` Postgres, `9092` Kafka, `8080` Spark/Airflow).
  * `- [ ]` **Security in Transit:** Firewalls, Inbound/Outbound rules, SSH Tunnels (Port Forwarding), TLS/SSL Certificates (mTLS in GoldenGate Microservices), and HTTP REST APIs (`GET`, `POST`, `PUT`, `DELETE`, status codes `200`, `401`, `403`, `429`, `500`).
* **Hands-On Lab:** Use `curl -v`, `nc -zv`, `dig`/`nslookup`, `ip addr`, and `ssh -L` in Ubuntu WSL2 to test port connectivity and inspect TLS handshakes and REST headers.

### Step 08: Fundamentals of Cloud Computing (Week 9 — Part B)
* **Why It Matters:** Understand the architectural building blocks shared by AWS, OCI, and Azure before touching cloud consoles.
* **Exact Topics to Master:**
  * `- [ ]` **Compute & Virtualization:** Hypervisors, Virtual Machines (VMs) vs. Containers vs. Serverless Compute.
  * `- [ ]` **Cloud Service Models:** IaaS (EC2/VMs) vs. PaaS (RDS/Managed Kafka/Snowflake) vs. SaaS.
  * `- [ ]` **Global Infrastructure & Reliability:** Regions, Availability Zones (AZs), High Availability (Multi-AZ), Fault Tolerance, Vertical vs. Horizontal Auto-Scaling.
  * `- [ ]` **Cloud Storage Types:** Block Storage (EBS—for database disks) vs. File Storage (EFS) vs. Object Storage (S3—for Data Lakes & Delta Lake).

### Step 09: AWS Cloud — Complete (Weeks 10–11 Part A)
* **Why It Matters:** AWS holds the #1 cloud market share for Data & AI Engineering roles in India.
* **Exact Topics to Master:**
  * `- [ ]` **AWS IAM (Identity & Access Management):** Users, Groups, IAM Roles, Least-Privilege JSON Policies, and Access Keys.
  * `- [ ]` **AWS VPC (Virtual Private Cloud):** Creating a custom VPC, Public vs. Private Subnets, Internet Gateway (IGW), NAT Gateway, Route Tables, and Security Groups.
  * `- [ ]` **AWS S3 (Simple Storage Service — Your Data Lakehouse Core):** Buckets, Hive-style Partition prefixes (`year=YYYY/month=MM/`), Lifecycle policies, Event Notifications, and S3 bucket policies.
  * `- [ ]` **AWS Compute & Data Services Overview:** EC2 (running Linux VMs), AWS Lambda (event-driven serverless Python), AWS Glue (Serverless Spark & Data Catalog), and Amazon Athena (Serverless SQL on S3).
  * `- [ ]` **Programmatic AWS (`AWS CLI` & Python `boto3`):** Automating S3 uploads/downloads and IAM role authentication directly from Python scripts.
* **Hands-On Mini-Project:** Set up your **AWS Free Tier Account** (with a $1 billing alarm), configure AWS CLI, and write a Python `boto3` pipeline (`s3_lake_loader.py`) that automatically uploads your local `.parquet` banking files from Step 06 into partitioned AWS S3 buckets.

### Step 10: Docker & Containers (Week 11 Part B – Week 12 Capstone)
* **Why It Comes Last in Layer-0:** Docker packages everything you learned in Steps 01–09 into reproducible containers and prepares your laptop to run **Oracle 26ai Free, PostgreSQL 16, GoldenGate 26ai Free, Kafka, and PySpark** in Layer-1 to Layer-10 without messy local installations!
* **Exact Topics to Master:**
  * `- [ ]` **Docker Architecture:** Docker Daemon, Images (read-only layers) vs. Containers (running instances), and Docker Hub / Oracle Container Registry.
  * `- [ ]` **Building Custom Images:** Writing a clean `Dockerfile` (`FROM python:3.12-slim`, `WORKDIR`, `COPY requirements.txt`, `RUN pip install`, `CMD`).
  * `- [ ]` **Persistent Data & Networking:** Docker **Volumes** (so your database tables and GoldenGate trail files survive container restarts!) and custom **Docker Bridge Networks** (so containers talk to each other by service name).
  * `- [ ]` **Multi-Container Orchestration (`docker-compose.yml`):** Defining multi-service stacks, environment variables (`.env`), memory limits (`mem_limit`), and health checks.

---

## 🏆 Layer-0 Master Integration Capstone Project (Week 12)

**Project Name:** `finstream-layer0-foundation` — *Containerized Banking Workload Simulator, Analytical SQL Engine & AWS S3 Cloud Ingestor*

### How All 10 Steps Connect in This Capstone:
1. **Git & GitHub (Step 01):** All project code, SQL scripts, Bash utilities, and Docker configs are version-controlled with clean commits and a professional `README.md`.
2. **Linux, Bash & OS Internals (Steps 02 & 03):** An automated Bash health-check & log-rotation script monitors container CPU/RAM (`vmstat`/`docker stats`) and application logs inside Ubuntu WSL2.
3. **DB Design & Advanced SQL (Steps 04 & 05):** A PostgreSQL 16 container initializes the 3NF OLTP schema (`customers`, `accounts`, `transactions`, `support_tickets`) alongside analytical views using `ROW_NUMBER()` and `LAG()` window functions.
4. **Python & Networking (Steps 06 & 07):** A custom Python container communicates over a private Docker bridge network (`finstream-net` on port `5432`) to insert live banking CRUD transactions and extract micro-batches into `.parquet` files.
5. **Cloud, AWS S3 & Docker Compose (Steps 08, 09 & 10):** A single `docker compose up -d` command launches the entire stack and uses Python `boto3` to sync partitioned Parquet snapshots directly to your **AWS S3 Data Lake Landing Zone**—100% ready for **Layer-1 & Layer-2 (Oracle GoldenGate 26ai & Debezium CDC)**!
