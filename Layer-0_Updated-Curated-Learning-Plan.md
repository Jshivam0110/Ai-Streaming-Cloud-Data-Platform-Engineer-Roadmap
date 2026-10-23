# 🏗️ Layer-0: Zero-to-One Data & AI Engineering Prerequisite Roadmap

> **Objective:** Build an unbreakable software, OS, DBMS, SQL, Python, networking, cloud, and container engineering foundation before building real-time CDC streaming and AI RAG pipelines (Layers 1–10)[cite: 1].
> **Target Timeline:** Months 1–3 (12 Weeks | ~9 Hours/Week)
> **Learning Rule:** 20% Concept Video (Mon–Thu) ➔ 80% Hands-On Terminal/Code Practice (Sat–Sun). Every step's code is committed to GitHub[cite: 1]!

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
  [ Step 04 ]  Fundamentals of DBMS / RDBMS / DB Design / Data Modeling
               ├── 4A: Core DBMS Theory, ER Model, Keys, 1NF–BCNF, ACID & B-Tree Indexes
               └── 4B: OLTP DB Design vs. OLAP Dimensional Modeling (Star Schema & SCDs)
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

## 📚 Master Curated Learning Directory (Layer-0 Complete)

Every reference below is verified and selected for **plain, crystal-clear English**, **interactive whiteboard/animated teaching**, and **hands-on engineering clarity**:

| Step | Skill / Technology Layer | Top Instructor(s) | Curated Video / Playlist Reference (Verified Links) | Official Docs & Interactive Practice | Why This Reference is the #1 Pick |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Git & GitHub Tool** | **Kunal Kushwaha** & **freeCodeCamp** | • [Complete Git and GitHub Tutorial (Kunal Kushwaha)](http://www.youtube.com/watch?v=apGV9Kg7ics)<br>• [Git & GitHub Crash Course 2026 (freeCodeCamp)](http://www.youtube.com/watch?v=mAFoROnOfHs)<br>• [Intro to GitHub Actions CI/CD (Kunal Kushwaha)](http://www.youtube.com/watch?v=62N8UiWUdQo) | • [Learn Git Branching (Visual Interactive Game)](https://learngitbranching.js.org/)<br>• [GitHub Official Docs](https://docs.github.com/) | Kunal visually draws how staging, commits, branches, and Pull Requests work[cite: 1] before running every CLI command live. |
| **02** | **Linux / Shell Terminal / Bash Scripting** | **Abhishek Veeramalla** | • [Linux Zero to Hero Full Playlist](http://www.youtube.com/playlist?list=PLdpzxOOAlwvIBIRWcReRV-m2kgIW6V6gr)<br>• [Shell Scripting for DevOps & Data Engineers Playlist](http://www.youtube.com/playlist?list=PLdpzxOOAlwvIZ7u-gtpX_bozrspUbTQ1S) | • [OverTheWire: Bandit (Linux WarGame)](https://overthewire.org/wargames/bandit/)<br>• [Crontab.guru (Cron Tester)](https://crontab.guru/) | Plain Indian English; covers Linux file systems (`/etc`, `/var/log`, `/opt`), octal permissions (`rwx`), log parsing (`grep`, `awk`, `sed`), and `cron` jobs on Ubuntu WSL2[cite: 1, 2]. |
| **03** | **Fundamentals of Operating Systems** | **Neso Academy** | • [Operating System Complete Master Playlist](http://www.youtube.com/playlist?list=PLBlnK6fEyqRiVhbXDGLXDk_OQAeuVcp2O)<br>• [OS Structures (Ch 2)](http://www.youtube.com/playlist?list=PLBlnK6fEyqRgRF-FUWec-0w4yWCurLy1t) & [Processes & Threads (Ch 3)](http://www.youtube.com/playlist?list=PLBlnK6fEyqRgKl0MbI6kbI5ffNt7BF8Fn)<br>• [CPU Scheduling (Ch 5)](http://www.youtube.com/playlist?list=PLBlnK6fEyqRitWSE_AyyySWfhRgyA-rHk) & [Process Sync (Ch 6)](http://www.youtube.com/playlist?list=PLBlnK6fEyqRjDf_dmCEXgl6XjVKDDj0M2) | • [OS Three Easy Pieces (Free Book)](https://pages.cs.wisc.edu/~remzi/OSTEP/) | Bite-sized, visually animated lectures explaining how CPU threads, RAM paging, deadlocks, and sequential vs. random disk I/O work. |
| **04-A** | **Fundamentals of DBMS & RDBMS Internals** | **Neso Academy** & **Hussein Nasser** | • [Database Management Systems (DBMS) Full Master Playlist (Neso Academy)](http://www.youtube.com/playlist?list=PLBlnK6fEyqRiyryTrbKHX1Sh9luYI0dhX)<br>• [Introduction to DBMS (Neso Academy)](http://www.youtube.com/watch?v=6Iu45VZGQDk)<br>• [Relational Databases & Keys \| Ch 2 (Neso Academy)](http://www.youtube.com/playlist?list=PLBlnK6fEyqRjEKl1Yg00jHTbfOPqIfJrs)<br>• [Entity-Relationship (ER) Model \| Ch 3 (Neso Academy)](http://www.youtube.com/playlist?list=PLBlnK6fEyqRjbGLICGNDfggpjgvL7OG2F)<br>• [Relational Database ACID Transactions Explained by Example (Hussein Nasser)](http://www.youtube.com/watch?v=pomxJOFVcQs)<br>• [What is a Database Index? (Hussein Nasser)](http://www.youtube.com/watch?v=Jemuod4wKWo) & [How Postgres Works Under the Hood (2026)](http://www.youtube.com/watch?v=q9jixKv4h2I) | • [PostgreSQL Official Internals Docs](https://www.postgresql.org/docs/current/internals.html)<br>• [Use The Index, Luke! (Free SQL Indexing Guide)](https://use-the-index-luke.com/) | **Neso Academy** visually breaks down core DBMS theory (3-Schema Architecture, ER Diagrams, Keys, Functional Dependencies, 1NF–BCNF Normalization); **Hussein Nasser** explains real-world ACID, WAL/Redo logs, and B-Tree indexing[cite: 1]. |
| **04-B** | **DB Design & Dimensional Data Modeling (OLTP vs. OLAP)** | **Ansh Lamba** | • [Database Design & Data Modeling Full Course For Beginners [2026]](http://www.youtube.com/watch?v=_jf7KZqne-8)<br>• [Data Modeling Masterclass For Data Engineers](http://www.youtube.com/watch?v=K7C1sWKQU-o)<br>• [Data Warehouse - The Ultimate Guide \| Master Data Modeling](http://www.youtube.com/watch?v=HKcEyHF1U00)<br>• [Data Architecture Masterclass For Beginners](http://www.youtube.com/watch?v=izHzOStlnd8) | • [DrawDB (Free Visual ER & Schema Builder)](https://www.drawdb.app/) | Uses interactive iPad whiteboard diagrams to bridge normalized OLTP database design directly to OLAP Data Warehousing (Star Schema, Fact/Dimension tables, and SCD Type 1/2/3)[cite: 1]. |
| **05** | **SQL / Advanced SQL / Analytics & Data Engineer SQL** | **Data with Baraa**, **Thoufiq Mohammed (`techTFQ`)** & **Ankit Bansal** | • [SQL Full Course for Beginners - 30 Hours Visual Masterclass (Data with Baraa)](http://www.youtube.com/watch?v=SSKVgrwhzus)<br>• [Learn Complete SQL Beginner to Advance Playlist (techTFQ)](http://www.youtube.com/playlist?list=PLavw5C92dz9Ef4E-1Zi9KfCTXS_IN8gXZ)<br>• [SQL Window Functions: RANK, DENSE_RANK, LEAD/LAG (techTFQ)](http://www.youtube.com/watch?v=Ww71knvhQ-s) & [Frame Clause Deep Dive](http://www.youtube.com/watch?v=zAmJPdZu8Rg)<br>• [5 SQL Tricks That Make You Look Like a Senior Data Engineer (techTFQ)](http://www.youtube.com/watch?v=wpmPcugbCgw)<br>• [Complex SQL Questions for Product Interviews (Ankit Bansal)](http://www.youtube.com/playlist?list=PLBTZqjSKn0IeKBQDjLmzisazhqQy4iGkb) & [LeetCode SQL Hard](http://www.youtube.com/playlist?list=PLBTZqjSKn0IfULLRo9Tm4lESxYMAG7fUQ) | • [SQLBolt (Interactive Intro)](https://sqlbolt.com/)<br>• [PGExercises (Postgres Practice)](https://pgexercises.com/)<br>• [LeetCode SQL 50 Study Plan](https://leetcode.com/studyplan/top-sql-50/) | **Baraa** & **Thoufiq** animate how every SQL join, CTE, and Window Function (`ROW_NUMBER`, `LAG`) executes[cite: 1]; **Ankit Bansal** prepares you for top product-company SQL interviews. |
| **06** | **Python / Python for Data Engineers & Analytics** | **Dhaval Patel (`codebasics`)** & **Ansh Lamba** | • [Python 3 Programming Tutorials for Beginners Playlist (Codebasics)](http://www.youtube.com/playlist?list=PLeo1K3hjS3uv5U-Lmlnucd7gqF-3ehIh0)<br>• [Python Full Course For Data Engineers - 6+ Hours (Ansh Lamba)](http://www.youtube.com/watch?v=ZvU7lupoXQE)<br>• [Pandas Tutorial - Data Analysis in Python Playlist (Codebasics)](http://www.youtube.com/playlist?list=PLeo1K3hjS3uuASpe-1LjfG5f14Bnozjwy) | • [Official Python Tutorial](https://docs.python.org/3/tutorial/)<br>• [Real Python Tutorials](https://realpython.com/) | **Dhaval** teaches Python Lists, Dicts, and Functions effortlessly[cite: 1]; **Ansh Lamba** focuses on Data Engineering Python (OOP, nested JSON/Parquet file handling, REST APIs via `requests`, and Pandas)[cite: 1]. |
| **07** | **Fundamentals of Networking** | **Kunal Kushwaha** & **Abhishek Veeramalla** | • [Computer Networking Full Course - OSI Model Deep Dive (Kunal Kushwaha)](http://www.youtube.com/watch?v=IPvYjXCsTg8)<br>• [Best VPC & Cloud Networking Explanation for Beginners (Abhishek Veeramalla)](http://www.youtube.com/watch?v=ngDkstGcAbI)<br>• [Computer Networking Fundamentals Course (freeCodeCamp)](http://www.youtube.com/watch?v=fQbBPa0ADvs) | • [Cloudflare Learning Center (Networking/DNS/TLS)](https://www.cloudflare.com/learning/) | Explains TCP/IP, DNS, Ports, HTTP/REST APIs (`GET`/`POST`), SSL/TLS, and VPC Subnets & Firewalls using practical examples[cite: 1]. |
| **08** | **Fundamentals of Cloud Computing** | **Simplilearn** & **Abhishek Veeramalla** | • [Cloud Computing For Beginners - Core Concepts in 25 Mins (Simplilearn)](http://www.youtube.com/watch?v=RWgW-CgdIk0)<br>• [Ultimate Strategy to Become Cloud Engineer in 2026 (Abhishek Veeramalla)](http://www.youtube.com/watch?v=Dt0DowTEyTw)<br>• [Cloud Computing Full Course 2026 (Simplilearn)](http://www.youtube.com/watch?v=Vrkqucq19IY)<br>• [Fundamentals of Data Engineering Masterclass (Ansh Lamba)](http://www.youtube.com/watch?v=ZRz-7E-7X7c) | • [AWS What is Cloud Computing Guide](https://aws.amazon.com/what-is-cloud-computing/) | Clearly explains Virtualization, Hypervisors, IaaS vs. PaaS vs. SaaS, High Availability, Fault Tolerance, Regions vs. Availability Zones, and Cloud Storage tiers. |
| **09** | **AWS Cloud — Complete** | **Abhishek Veeramalla**, **Ansh Lamba** & **Rahul Wagh** | • [AWS Zero to Hero - AWS Simplified Full Playlist (Abhishek Veeramalla)](http://www.youtube.com/playlist?list=PLdpzxOOAlwvLNOxX0RfndiYSt1Le9azze)<br>• [AWS Tutorial For Beginners 2026 \| AWS Data Engineer (Ansh Lamba)](http://www.youtube.com/watch?v=Ae3xyW2Ef0c)<br>• [AWS VPC, Public/Private Subnet, NAT & Route Table Hands-On (Rahul Wagh)](http://www.youtube.com/watch?v=43tIX7901Gs)<br>• [AWS Glue Full Course For Beginners 2026 (Ansh Lamba)](http://www.youtube.com/watch?v=Pigx0gReuT4) | • [AWS Free Tier](https://aws.amazon.com/free/)<br>• [Boto3 (AWS SDK for Python) Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) | **Abhishek's** playlist builds core AWS (IAM, VPC, EC2, S3, CLI) from scratch[cite: 1]; **Ansh's** 2026 course covers AWS Data Engineering (S3 Lakehouse, Glue, Athena, and Python `boto3`)[cite: 1]. |
| **10** | **Docker & Containers** | **Nana Janashia (`TechWorld with Nana`)** | • [Docker Tutorial for Beginners - Full Course in 3 Hours](http://www.youtube.com/watch?v=3c-iBn73dDE)<br>• [Docker Crash Course for Absolute Beginners](http://www.youtube.com/watch?v=pg19Z8LL06w)<br>• [Learn Docker in 2026 - Complete Roadmap Beginner to Pro](http://www.youtube.com/watch?v=zFa9_K8BS8I) | • [Play with Docker (Free Browser Lab)](https://labs.play-with-docker.com/)<br>• [Docker Compose Docs](https://docs.docker.com/compose/) | Nana's visual animations of Docker Images vs. Containers, Volume mounts, Bridge Networking, and running multi-container apps via `docker-compose`[cite: 1] are unmatched worldwide. |

---

## 🔍 Detailed Step 04 Breakdown: How to Study `4A (DBMS Fundamentals)` + `4B (DB Design & Modeling)`

To make sure you don't spend months on purely academic gate-exam theory, follow this targeted checklist for **Step 04**:

### Part 4A: Fundamentals of Database Management Systems (DBMS & RDBMS Internals)
* **1. DBMS Architecture & Data Independence (Neso Academy Ch 1):**
  * `- [ ]` File System vs. DBMS (why flat files fail for concurrency, security, and redundancy).
  * `- [ ]` 3-Schema Architecture (Physical/Internal Level ➔ Conceptual/Logical Level ➔ External/View Level).
* **2. Entity-Relationship (ER) Model & Relational Model (Neso Academy Ch 2 & Ch 3):**
  * `- [ ]` Entities (Strong vs. Weak), Attributes (Simple, Composite, Derived, Multi-valued), and Relationships (`1:1`, `1:N`, `M:N` cardinality).
  * `- [ ]` **Database Keys Mastery:** Super Key, Candidate Key, Primary Key, Alternate Key, Foreign Key, Composite Key, and Surrogate Key (crucial for GoldenGate `KEYCOLS` and target warehouse joins!).
  * `- [ ]` Referential Integrity Constraints (`ON DELETE CASCADE`, `ON DELETE SET NULL`).
* **3. Functional Dependencies & Normalization (Neso Academy Normalization Module):**
  * `- [ ]` Data Anomalies: Insertion, Updation, and Deletion anomalies in unnormalized tables.
  * `- [ ]` **Normal Forms:** `1NF` (Atomic values) ➔ `2NF` (No partial dependency) ➔ `3NF` (No transitive dependency) ➔ `BCNF` (Boyce-Codd Normal Form)[cite: 1].
* **4. RDBMS Storage, Transactions, ACID & Indexing (Hussein Nasser):**
  * `- [ ]` **ACID Properties:** Atomicity (Undo Logs), Consistency, Isolation Levels (`Read Uncommitted`, `Read Committed`, `Repeatable Read`, `Serializable`), and Durability (Redo Logs / Write-Ahead Log `WAL`)[cite: 1].
  * `- [ ]` **How Databases Store Data on Disk:** Pages/Blocks (8KB pages in Postgres/Oracle), Heap files vs. Clustered tables, and Row-oriented (OLTP) vs. Columnar storage (Parquet/OLAP)[cite: 1].
  * `- [ ]` **Indexing Internals:** How **B-Tree Indexes** speed up point lookups (`WHERE customer_id = 501`) and why too many indexes slow down `INSERT/UPDATE/DELETE` CDC replication[cite: 1].

### Part 4B: Database Design & Dimensional Data Modeling (Ansh Lamba)
* **1. OLTP vs. OLAP Workload Design:**
  * `- [ ]` Why operational apps (Banking/E-Commerce) use normalized **3NF schemas** (optimized for fast writes/transactions) while Cloud Lakehouses (Snowflake/Databricks) use denormalized **Star Schemas** (optimized for fast analytical aggregations)[cite: 1].
* **2. Kimball Dimensional Modeling:**
  * `- [ ]` **Fact Tables:** Transactional, Periodic Snapshot, and Accumulating Snapshot Facts.
  * `- [ ]` **Dimension Tables:** Conformed, Junk, Role-Playing, and Degenerate Dimensions.
  * `- [ ]` **Slowly Changing Dimensions (SCD Type 1, Type 2, Type 3):** Designing **SCD Type 2** tables (`effective_start_date`, `effective_end_date`, `is_current_flag`) to preserve complete historical changes captured by GoldenGate/Debezium CDC.

---

## ✅ Layer-0 Execution Checklist (12-Week Tracker)

- [ ] **Week 01 (Part A):** Complete **Step 01 (Git & GitHub)** — Set up SSH keys, create `finstream-ai-data-platform` repo, and push initial `README.md`[cite: 1].
- [ ] **Week 01 (Part B) – Week 02 (Part A):** Complete **Step 02 (Linux & Bash Scripting)** — Master `/etc`, `/var/log`, `/opt`, octal permissions (`chmod`), `grep/awk/sed`, and `cron` jobs on Ubuntu WSL2; push `ogg_log_watchdog.sh`[cite: 1, 2].
- [ ] **Week 02 (Part B):** Complete **Step 03 (OS Fundamentals)** — Master Processes vs. Threads, Virtual Memory/OOM, Locks/Deadlocks, and Sequential Log I/O.
- [ ] **Week 03:** Complete **Step 04 (DBMS Fundamentals + DB Design & Data Modeling)** — Master ER Diagrams, Keys, `1NF–BCNF`, ACID/WAL, B-Tree Indexes, Star Schema, and SCD Type 2; design schemas in DrawDB[cite: 1].
- [ ] **Weeks 04–05:** Complete **Step 05 (SQL & Advanced Analytical SQL)** — Master Joins, CTEs, Window Functions (`ROW_NUMBER`, `RANK`, `LAG`, `LEAD`), Frame Clauses, and `MERGE INTO` in PostgreSQL 16 + DBeaver[cite: 1].
- [ ] **Weeks 06–08:** Complete **Step 06 (Python for Data Engineers)** — Master Lists/Dicts, OOP, `requests` REST APIs, `Pydantic`, `Pandas`, and JSON/Parquet file handling in Python 3.12 + VS Code[cite: 1].
- [ ] **Week 09 (Part A):** Complete **Step 07 (Networking Fundamentals)** — Master OSI/TCP-IP, DNS, Ports, SSH tunneling, SSL/TLS, and Postman REST testing[cite: 1].
- [ ] **Week 09 (Part B):** Complete **Step 08 (Cloud Computing Fundamentals)** — Master Virtualization, IaaS/PaaS/SaaS, Regions/AZs, High Availability, and Block vs. Object Storage.
- [ ] **Weeks 10–11 (Part A):** Complete **Step 09 (AWS Cloud — Complete)** — Master AWS IAM, VPC, EC2, S3 Lakehouse partitioning, AWS Glue, AWS CLI, and Python `boto3` SDK[cite: 1].
- [ ] **Week 11 (Part B) – Week 12:** Complete **Step 10 (Docker & Containers)** + **Layer-0 Master Capstone Project** (`docker-compose` stack connecting Python Simulator ➔ Postgres 16 ➔ Parquet ➔ AWS S3)[cite: 1].
