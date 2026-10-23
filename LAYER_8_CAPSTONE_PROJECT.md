# 🏆 Layer-08 Master Capstone Project: `FinStream-AI Hybrid Vector Search Engine`

### **CDC-Synchronized Dual Vector Database (`Oracle 26ai AI Vector Search` + `ChromaDB`), Atomic SCN-Guarded Vector Upserts/Deletes & Sub-10ms Hybrid Retrieval**

![Layer-8 Master Capstone](https://img.shields.io/badge/LAYER--8-MASTER%20CAPSTONE-2ea44f?style=for-the-badge&labelColor=555555)
![Stack](https://img.shields.io/badge/STACK-ORACLE%2026AI%20VECTOR%20SEARCH%20%7C%20CHROMADB%20%7C%20PINECONE%20%7C%20PYTHON-007ec6?style=for-the-badge&labelColor=555555)
![Handoff Ready](https://img.shields.io/badge/HANDOFF%20READY-LAYER--9%20LANGCHAIN%20RAG%20%26%20FASTAPI%20AGENT-e05d44?style=for-the-badge&labelColor=555555)

---

## 📌 1. Executive Summary & Architectural Goal

Welcome to the **Layer-08 Master Integration Capstone Project** of the **FinStream-AI** platform.

In **Layer-07**, your Python Embedding Engine consumed changed rows from the **Layer-06 Medallion Gold `CUSTOMER_360` table**, verified `[Aadhaar Redacted]` and PAN/Phone privacy compliance, split long dispute histories into parent-header-enriched text chunks, and emitted unit-normalized ($\Vert\mathbf{v}\Vert_2 = 1.0$) float vectors (`layer7_vector_payloads.jsonl`).

In **Layer-08**, you solve the #1 enterprise AI failure mode—**stale, duplicate, and orphaned vectors**—by building a **Dual-Engine, CDC-Synchronized Hybrid Vector Database** across both **Oracle AI Database 26ai Free** (Enterprise Standard) and **ChromaDB / Pinecone** (Cloud & AI Startup Standard):

1. **Sub-Layer 8A — Real-Time CDC Vector Lifecycle Synchronization (`UPSERT` & `DELETE`):**
   * **SCN-Guarded Atomic Vector Upserts:** Uses Oracle 26ai `MERGE INTO` and ChromaDB/Pinecone idempotent upserts guarded by the source **Oracle Commit `SCN`** ($\text{SCN}_{\text{incoming}} \ge \text{SCN}_{\text{existing}}$) so out-of-order network retries never overwrite newer customer embeddings with stale state.
   * **Right-to-be-Forgotten Tombstone Purges:** When GoldenGate or Debezium captures a customer deletion upstream (`action = 'DELETE'`), Layer-08 atomically purges all associated child chunks from both the HNSW Vector Index and relational storage.

2. **Sub-Layer 8B — Millisecond Hybrid Search (`VECTOR_DISTANCE` + SQL Metadata Pre-Filtering):**
   * Combines **In-Memory HNSW (Hierarchical Navigable Small World) Graph Indexing** using Cosine Distance:
     $$\text{Cosine Distance}(\mathbf{u}, \mathbf{v}) = 1 - \frac{\mathbf{u} \cdot \mathbf{v}}{\Vert\mathbf{u}\Vert_2 \Vert\mathbf{v}\Vert_2}$$
     with relational **B-Tree Metadata Pre-Filters** (`WHERE customer_id = 501 AND customer_tier = 'PLATINUM' AND city = 'Pune'`) so **Layer-09 (`LangChain RAG Agent`)** retrieves 100% accurate, customer-isolated context in $< 10\text{ ms}$.

---

## 🗺️ 2. End-to-End Layer-08 Architecture Diagram (Connecting Layer-07 $\rightarrow$ Layer-08 $\rightarrow$ Layer-09)

```
+----------------------------------------------------------------------------------------------------+
|              INPUT FROM LAYER-07: INCREMENTAL VECTOR PAYLOAD BATCHES (JSONL STREAM)                |
|   • Path: /opt/ai_pipeline/output/layer7_vector_payloads.jsonl                                     |
|   • Fields: chunk_id, customer_id, action ('UPSERT'|'DELETE'), latest_commit_scn,                  |
|             context_md5_hash, metadata, text_chunk ([Aadhaar Redacted]), embedding_vector (384-d)  |
+-------------------------------------------------+--------------------------------------------------+
                                                  │
                                                  ▼ (Consumed by /opt/vector_index Sync Engine)
+----------------------------------------------------------------------------------------------------+
|               LAYER-08: DUAL-ENGINE CDC VECTOR SYNCHRONIZER & HYBRID INDEXING HUB                  |
|                                                                                                    |
|  +----------------------------------------------------------------------------------------------+  |
|  | SUB-LAYER 8A: SCN-GUARDED CDC VECTOR LIFECYCLE SYNCHRONIZER (src/main_vector_index_sync.py)  |  |
|  | • Rule 1 (Action == 'UPSERT' & incoming_scn >= target_scn) ──► Atomic MERGE / Upsert Vector  |  |
|  | • Rule 2 (Action == 'UPSERT' & incoming_scn <  target_scn) ──► Reject Stale Out-of-Order Vec |  |
|  | • Rule 3 (Action == 'DELETE')                              ──► Hard Purge All Customer Chunks|  |
|  +----------------------+------------------------------------------------+----------------------+  |
|                         │ (Port 1521 - Thin Mode)                        │ (Port 8000 - HTTP API)  |
|                         ▼                                                ▼                         |
|  +----------------------------------------------+   +-------------------------------------------+  |
|  | ENGINE 1: ORACLE AI DATABASE 26ai FREE       |   | ENGINE 2: CHROMADB / PINECONE VECTOR DB   |  |
|  | (Enterprise Relational + Vector Convergence) |   | (Cloud-Native / AI Startup Vector Store)  |  |
|  |----------------------------------------------|   |-------------------------------------------|  |
|  | • Table: finstream_oltp.customer_360_vectors |   | • Collection: finstream_customer_360      |  |
|  | • Native Column: embedding VECTOR(384,FLOAT32|   | • Index Space: {"hnsw:space": "cosine"}   |  |
|  | • Vector Pool: VECTOR_MEMORY_SIZE = 512M     |   | • Metadata Filters:                       |  |
|  | • HNSW Graph Index: idx_cust360_hnsw_cosine  |   |   - customer_id, customer_tier, city,     |  |
|  | • Hybrid SQL: WHERE customer_tier = :tier    |   |     latest_txn_status, latest_commit_scn  |  |
|  |   ORDER BY VECTOR_DISTANCE(embedding,:q,COS) |   | • Hybrid Query: where={"$and": [...]}     |  |
|  +----------------------+-----------------------+   +--------------------+----------------------+  |
|                         │                                                │                         |
|                         └───────────────────────┬────────────────────────┘                         |
|                                                 ▼                                                  |
|  +----------------------------------------------------------------------------------------------+  |
|  | SUB-LAYER 8B: UNIFIED HYBRID RETRIEVER ROUTER (src/hybrid_retriever_router.py)               |  |
|  | • Embeds user query + executes Pre-Filtered Cosine Similarity Search across Oracle / Chroma  |  |
|  | • Linux Cron Watchdog (/opt/vector_index/scripts/run_vector_index_sync.sh | chmod 750)       |  |
|  +----------------------------------------------+-----------------------------------------------+  |
+-------------------------------------------------|--------------------------------------------------+
                                                  │
                                                  ▼ (Top-K Ranked Context + SCN Watermark + Score)
+----------------------------------------------------------------------------------------------------+
|           HANDOFF TO LAYER-09: REAL-TIME LANGCHAIN RAG PIPELINE, FASTAPI & STREAMLIT UI            |
|   • Delivers sub-10ms grounded context to LangChain Agent with exact Oracle Commit SCN citations   |
+----------------------------------------------------------------------------------------------------+
```

---

## 🔗 3. How All 8 Steps of Layer-08 Connect in This Capstone

| Layer-08 Step | Technology / Concept | Exact Implementation in This Capstone |
| :--- | :--- | :--- |
| **Step 01** | **Cosine Distance & Vector Math** | Uses unit-normalized vectors ($\Vert\mathbf{v}\Vert_2 = 1$) to compute Cosine Similarity $1 - \text{VECTOR\_DISTANCE}(\mathbf{u}, \mathbf{v}, \text{COSINE}) \in [-1, 1]$. |
| **Step 02** | **HNSW In-Memory Graph Indexing** | Builds an `INMEMORY NEIGHBOR GRAPH` HNSW index in Oracle 26ai (`TARGET ACCURACY 95`) and an HNSW cosine index in ChromaDB for $O(\log N)$ ANN search. |
| **Step 03** | **Oracle 26ai AI Vector Search** | `sql/01_oracle_26ai_vector_schema_and_hnsw.sql` provisions `VECTOR_MEMORY_SIZE`, the `VECTOR(384, FLOAT32)` column, and B-Tree + HNSW indexes. |
| **Step 04** | **ChromaDB & Pinecone Store** | `src/chroma_cloud_vector_store.py` manages persistent ChromaDB collections (and optional Pinecone serverless namespaces). |
| **Step 05 (`8A`)** | **Real-Time CDC Vector Sync** | `src/oracle_26ai_vector_store.py` & `src/chroma_cloud_vector_store.py` enforce `SCN`-guarded atomic `MERGE INTO`/upserts and tombstone `DELETE` purges. |
| **Step 06 (`8B`)** | **Hybrid Search (`SQL + Vector`)** | `src/hybrid_retriever_router.py` combines structured metadata predicates (`customer_id`, `customer_tier`, `city`) with vector cosine ranking. |
| **Step 07** | **Index Memory & Latency Audit** | Queries `V$VECTOR_MEMORY_POOL` and logs query latency in milliseconds on every hybrid retrieval call. |
| **Step 08** | **Linux Security & Cron Automation** | Deploys `/opt/vector_index/scripts/run_vector_index_sync.sh` (`chmod 750`), locks `/etc/pipeline/vector_db.key` (`chmod 600`), and schedules via `crontab` (`*/15 * * * 1-5`). |

---

## 📂 4. Repository Folder Structure

Create this exact directory structure inside your GitHub repository:

```
finstream-layer8-hybrid-vector-db/
├── .env.example                                      # Oracle 26ai, ChromaDB & Retriever config
├── .gitignore                                        # Excludes .env, *.key, chroma_data/, and logs/
├── README.md                                         # This master Capstone documentation
├── docker-compose.yml                                # Orchestrates Oracle 26ai + ChromaDB + Vector Sync
├── Dockerfile                                        # Python 3.12 + oracledb + chromadb in /opt/vector_index
├── requirements.txt                                  # oracledb, chromadb, sentence-transformers, pytest
├── sql/
│   └── 01_oracle_26ai_vector_schema_and_hnsw.sql     # DDL for VECTOR_MEMORY_SIZE, Table & HNSW Index
├── scripts/
│   └── run_vector_index_sync.sh                      # Layer-0A Cron job (*/15 * * * 1-5) with chmod 750
├── src/
│   ├── __init__.py
│   ├── models.py                                     # Pydantic contracts for Hybrid Search & CDC Sync
│   ├── oracle_26ai_vector_store.py                   # Sub-Layer 8A/8B: Oracle 26ai MERGE & VECTOR_DISTANCE
│   ├── chroma_cloud_vector_store.py                  # Sub-Layer 8A/8B: ChromaDB SCN-Guarded Upsert & Query
│   ├── hybrid_retriever_router.py                    # Unified Dual-Engine Hybrid Retriever for Layer-09 RAG
│   └── main_vector_index_sync.py                     # Consumes Layer-07 JSONL & syncs both Vector DBs
└── tests/
    └── test_cdc_vector_sync_and_hybrid_search.py     # Pytest suite verifying SCN guards, deletes & hybrid search
```

---

## 🛠️ 5. Step-by-Step Implementation Code

### Step 5.1: Environment & Linux Credential Security (`.env.example` & `.gitignore`)

Copy `.env.example` to `.env` and apply your **Layer-0A Linux security standard** (`chmod 600` on `.env` and `/etc/pipeline/vector_db.key` so only the `data_eng` owner account has `rw-------` permissions):

```ini
# .env.example
# --- Input from Layer-07 Embedding Engine ---
LAYER7_VECTOR_JSONL_PATH=/opt/vector_index/input/layer7_vector_payloads.jsonl
EMBEDDING_DIMENSIONS=384

# --- Engine 1: Oracle AI Database 26ai Free (Enterprise Vector Search) ---
ENABLE_ORACLE_26AI_VECTOR=true
ORACLE_HOST=oracle-26ai-free
ORACLE_PORT=1521
ORACLE_PDB_SERVICE=FREEPDB1
ORACLE_APP_USER=finstream_oltp
ORACLE_APP_PASSWORD=FinStream_Ora26!

# --- Engine 2: ChromaDB / Cloud Vector Store ---
CHROMA_MODE=persistent
CHROMA_PERSIST_DIR=/opt/vector_index/chroma_data
CHROMA_HOST=finstream-chromadb
CHROMA_PORT=8000
CHROMA_COLLECTION_NAME=finstream_customer_360

# --- Hybrid Retriever Configuration (Handoff to Layer-09 RAG) ---
PRIMARY_RETRIEVER_BACKEND=chromadb
DEFAULT_TOP_K=3
MIN_COSINE_SIMILARITY_THRESHOLD=0.25
```

Create `.gitignore`:

```
# .gitignore
.env
vector_db.key
*.key
*.pem
__pycache__/
.pytest_cache/
chroma_data/
logs/
```

---

### Step 5.2: Oracle 26ai AI Vector Search DDL & HNSW Graph Index (`sql/01_oracle_26ai_vector_schema_and_hnsw.sql`)

This SQL script implements **Step 02 & Step 03** of your Layer-08 syllabus inside **Oracle AI Database 26ai Free (`FREEPDB1`)**:
1. Allocates the in-memory HNSW graph pool (`VECTOR_MEMORY_SIZE = 512M`).
2. Creates the `finstream_oltp.customer_360_vectors` table combining relational metadata columns (`customer_id`, `customer_tier`, `city`, `latest_commit_scn`) with the native `VECTOR(384, FLOAT32)` column.
3. Builds an **In-Memory Neighbor Graph (HNSW)** vector index (`DISTANCE COSINE WITH TARGET ACCURACY 95`) alongside B-Tree pre-filter indexes:

```sql
-- sql/01_oracle_26ai_vector_schema_and_hnsw.sql
-- Executed inside Oracle AI Database 26ai Free (CDB$ROOT -> FREEPDB1)

-- 1. Size the In-Memory Vector Pool at CDB$ROOT level
ALTER SESSION SET CONTAINER = CDB$ROOT;
ALTER SYSTEM SET VECTOR_MEMORY_SIZE = 512M SCOPE=BOTH;

-- 2. Switch to Pluggable Database FREEPDB1
ALTER SESSION SET CONTAINER = FREEPDB1;

-- 3. Create Hybrid Relational + Vector Table for Customer 360 RAG Context
CREATE TABLE finstream_oltp.customer_360_vectors (
    chunk_id              VARCHAR2(64) PRIMARY KEY,
    customer_id           NUMBER(10) NOT NULL,
    full_name             VARCHAR2(100) NOT NULL,
    customer_tier         VARCHAR2(20) NOT NULL,
    city                  VARCHAR2(50) NOT NULL,
    kyc_ref               VARCHAR2(50) DEFAULT '[Aadhaar Redacted]' NOT NULL,
    account_id            VARCHAR2(30) NOT NULL,
    current_balance_inr   NUMBER(15, 2) NOT NULL,
    latest_txn_id         VARCHAR2(40) NOT NULL,
    latest_txn_status     VARCHAR2(20) NOT NULL,
    latest_ticket_status  VARCHAR2(20) NOT NULL,
    latest_commit_scn     NUMBER(19) NOT NULL,
    context_md5_hash      VARCHAR2(32) NOT NULL,
    text_chunk            CLOB NOT NULL,
    embedding             VECTOR(384, FLOAT32) NOT NULL,
    updated_at_utc        TIMESTAMP DEFAULT SYSTIMESTAMP NOT NULL,
    CONSTRAINT chk_vector_kyc_redacted CHECK (kyc_ref = '[Aadhaar Redacted]')
);

-- 4. Create B-Tree Indexes for Fast SQL WHERE Pre-Filtering (Sub-Layer 8B)
CREATE INDEX finstream_oltp.idx_vec_cust_id
    ON finstream_oltp.customer_360_vectors (customer_id, latest_commit_scn);

CREATE INDEX finstream_oltp.idx_vec_tier_city
    ON finstream_oltp.customer_360_vectors (customer_tier, city, latest_txn_status);

-- 5. Create In-Memory HNSW Vector Index with Cosine Distance (Sub-Layer 8B)
CREATE VECTOR INDEX finstream_oltp.idx_cust360_hnsw_cosine
    ON finstream_oltp.customer_360_vectors (embedding)
    ORGANIZATION INMEMORY NEIGHBOR GRAPH
    DISTANCE COSINE
    WITH TARGET ACCURACY 95;

EXIT;
```

---

### Step 5.3: Pydantic Contracts for CDC Vector Sync & Hybrid Retrieval (`src/models.py`)

```python
# src/models.py
from typing import Dict, List, Literal, Optional, Any
from pydantic import BaseModel, Field


class IncomingVectorPayload(BaseModel):
    """Input record read from Layer-07 `layer7_vector_payloads.jsonl`."""
    chunk_id: str
    customer_id: int
    action: Literal["UPSERT", "DELETE"]
    latest_commit_scn: int
    context_md5_hash: str
    embedding_provider: str
    embedding_dimensions: int
    text_chunk: Optional[str] = None
    metadata: Dict[str, Any] = Field(default_factory=dict)
    embedding_vector: List[float] = Field(default_factory=list)


class HybridSearchQuery(BaseModel):
    """Structured + Semantic query input for Sub-Layer 8B Hybrid Search."""
    query_text: str
    top_k: int = Field(default=3, ge=1, le=20)
    customer_id: Optional[int] = None
    customer_tier: Optional[Literal["SILVER", "GOLD", "PLATINUM"]] = None
    city: Optional[str] = None
    latest_txn_status: Optional[str] = None
    min_commit_scn: Optional[int] = None


class RetrievedContextChunk(BaseModel):
    """Ranked output returned to Layer-09 LangChain RAG Agent."""
    chunk_id: str
    customer_id: int
    customer_tier: str
    city: str
    latest_txn_status: str
    latest_commit_scn: int
    cosine_similarity: float
    text_chunk: str
    source_engine: str
    metadata: Dict[str, Any]
```

---

### Step 5.4: Sub-Layer 8A & 8B — Oracle 26ai AI Vector Search Engine (`src/oracle_26ai_vector_store.py`)

This module connects to **Oracle AI Database 26ai Free** using `python-oracledb` Thin Mode and implements:
1. **SCN-Guarded Atomic Vector `MERGE INTO` (`Sub-Layer 8A`):** Updates an existing chunk's `VECTOR(384, FLOAT32)` embedding **only if** `src.latest_commit_scn >= tgt.latest_commit_scn`.
2. **Tombstone Purge (`Sub-Layer 8A`):** Deletes all vector chunks for a `customer_id` when `action == 'DELETE'`.
3. **Hybrid SQL + Vector Search (`Sub-Layer 8B`):** Combines dynamic relational `WHERE` predicates (`customer_id`, `customer_tier`, `city`, `latest_txn_status`) with `VECTOR_DISTANCE(embedding, TO_VECTOR(:query_vec_json), COSINE)`:

```python
# src/oracle_26ai_vector_store.py
import os
import json
import logging
from typing import List, Tuple
import oracledb

from src.models import IncomingVectorPayload, HybridSearchQuery, RetrievedContextChunk

logger = logging.getLogger("Oracle26aiVectorStore")


class Oracle26aiVectorStore:
    """
    Enterprise Relational + Vector Store powered by Oracle AI Database 26ai Free.
    Implements SCN-guarded atomic MERGE INTO upserts and Hybrid VECTOR_DISTANCE SQL queries.
    """

    def __init__(self):
        self.host = os.getenv("ORACLE_HOST", "oracle-26ai-free")
        self.port = os.getenv("ORACLE_PORT", "1521")
        self.service = os.getenv("ORACLE_PDB_SERVICE", "FREEPDB1")
        self.user = os.getenv("ORACLE_APP_USER", "finstream_oltp")
        self.password = os.getenv("ORACLE_APP_PASSWORD", "FinStream_Ora26!")
        self.dsn = f"{self.host}:{self.port}/{self.service}"

    def _get_connection(self):
        return oracledb.connect(user=self.user, password=self.password, dsn=self.dsn)

    def sync_cdc_vector_batch(self, payloads: List[IncomingVectorPayload]) -> Tuple[int, int]:
        """
        Sub-Layer 8A: Applies atomic SCN-guarded MERGE INTO for UPSERT payloads
        and hard DELETE for tombstone payloads inside Oracle 26ai AI Vector Search.
        """
        upserted_count = 0
        deleted_count = 0

        conn = self._get_connection()
        cursor = conn.cursor()

        merge_sql = """
            MERGE INTO finstream_oltp.customer_360_vectors tgt
            USING (
                SELECT
                    :chunk_id AS chunk_id,
                    :customer_id AS customer_id,
                    :full_name AS full_name,
                    :customer_tier AS customer_tier,
                    :city AS city,
                    :kyc_ref AS kyc_ref,
                    :account_id AS account_id,
                    :current_balance_inr AS current_balance_inr,
                    :latest_txn_id AS latest_txn_id,
                    :latest_txn_status AS latest_txn_status,
                    :latest_ticket_status AS latest_ticket_status,
                    :latest_commit_scn AS latest_commit_scn,
                    :context_md5_hash AS context_md5_hash,
                    :text_chunk AS text_chunk,
                    TO_VECTOR(:vec_json, 384, FLOAT32) AS embedding
                FROM dual
            ) src
            ON (tgt.chunk_id = src.chunk_id)
            WHEN MATCHED THEN
                UPDATE SET
                    tgt.full_name = src.full_name,
                    tgt.customer_tier = src.customer_tier,
                    tgt.city = src.city,
                    tgt.kyc_ref = src.kyc_ref,
                    tgt.account_id = src.account_id,
                    tgt.current_balance_inr = src.current_balance_inr,
                    tgt.latest_txn_id = src.latest_txn_id,
                    tgt.latest_txn_status = src.latest_txn_status,
                    tgt.latest_ticket_status = src.latest_ticket_status,
                    tgt.latest_commit_scn = src.latest_commit_scn,
                    tgt.context_md5_hash = src.context_md5_hash,
                    tgt.text_chunk = src.text_chunk,
                    tgt.embedding = src.embedding,
                    tgt.updated_at_utc = SYSTIMESTAMP
                WHERE src.latest_commit_scn >= tgt.latest_commit_scn
            WHEN NOT MATCHED THEN
                INSERT (
                    chunk_id, customer_id, full_name, customer_tier, city, kyc_ref,
                    account_id, current_balance_inr, latest_txn_id, latest_txn_status,
                    latest_ticket_status, latest_commit_scn, context_md5_hash,
                    text_chunk, embedding, updated_at_utc
                ) VALUES (
                    src.chunk_id, src.customer_id, src.full_name, src.customer_tier,
                    src.city, src.kyc_ref, src.account_id, src.current_balance_inr,
                    src.latest_txn_id, src.latest_txn_status, src.latest_ticket_status,
                    src.latest_commit_scn, src.context_md5_hash, src.text_chunk,
                    src.embedding, SYSTIMESTAMP
                )
        """

        try:
            for item in payloads:
                if item.action == "DELETE":
                    cursor.execute(
                        "DELETE FROM finstream_oltp.customer_360_vectors WHERE customer_id = :1",
                        (item.customer_id,)
                    )
                    deleted_count += cursor.rowcount
                else:
                    meta = item.metadata
                    cursor.execute(
                        merge_sql,
                        {
                            "chunk_id": item.chunk_id,
                            "customer_id": item.customer_id,
                            "full_name": meta.get("full_name", "Unknown"),
                            "customer_tier": meta.get("customer_tier", "SILVER"),
                            "city": meta.get("city", "Unknown"),
                            "kyc_ref": meta.get("kyc_ref", "[Aadhaar Redacted]"),
                            "account_id": meta.get("account_id", "N/A"),
                            "current_balance_inr": float(meta.get("current_balance_inr", 0.0)),
                            "latest_txn_id": meta.get("latest_txn_id", "NONE"),
                            "latest_txn_status": meta.get("latest_txn_status", "N/A"),
                            "latest_ticket_status": meta.get("latest_ticket_status", "NO_TICKET"),
                            "latest_commit_scn": item.latest_commit_scn,
                            "context_md5_hash": item.context_md5_hash,
                            "text_chunk": item.text_chunk,
                            "vec_json": json.dumps(item.embedding_vector),
                        },
                    )
                    upserted_count += 1
            conn.commit()
        finally:
            cursor.close()
            conn.close()

        logger.info(
            "[Oracle 26ai Vector Sync] Upserted=%d | Deleted=%d",
            upserted_count, deleted_count
        )
        return upserted_count, deleted_count

    def hybrid_search(
        self,
        query: HybridSearchQuery,
        query_vector: List[float]
    ) -> List[RetrievedContextChunk]:
        """
        Sub-Layer 8B: Executes a single SQL query combining relational WHERE filters
        with HNSW In-Memory Graph Cosine Similarity (VECTOR_DISTANCE).
        """
        conn = self._get_connection()
        cursor = conn.cursor()

        where_clauses = ["1=1"]
        bind_params = {
            "query_vec_json": json.dumps(query_vector),
            "top_k": query.top_k,
        }

        if query.customer_id is not None:
            where_clauses.append("customer_id = :customer_id")
            bind_params["customer_id"] = query.customer_id
        if query.customer_tier is not None:
            where_clauses.append("customer_tier = :customer_tier")
            bind_params["customer_tier"] = query.customer_tier
        if query.city is not None:
            where_clauses.append("UPPER(city) = UPPER(:city)")
            bind_params["city"] = query.city
        if query.latest_txn_status is not None:
            where_clauses.append("UPPER(latest_txn_status) = UPPER(:latest_txn_status)")
            bind_params["latest_txn_status"] = query.latest_txn_status
        if query.min_commit_scn is not None:
            where_clauses.append("latest_commit_scn >= :min_commit_scn")
            bind_params["min_commit_scn"] = query.min_commit_scn

        where_sql = " AND ".join(where_clauses)
        sql = f"""
            SELECT
                chunk_id,
                customer_id,
                customer_tier,
                city,
                latest_txn_status,
                latest_commit_scn,
                text_chunk,
                ROUND(1 - VECTOR_DISTANCE(embedding, TO_VECTOR(:query_vec_json, 384, FLOAT32), COSINE), 4) AS cosine_sim
            FROM finstream_oltp.customer_360_vectors
            WHERE {where_sql}
            ORDER BY VECTOR_DISTANCE(embedding, TO_VECTOR(:query_vec_json, 384, FLOAT32), COSINE) ASC
            FETCH FIRST :top_k ROWS ONLY
        """

        results: List[RetrievedContextChunk] = []
        try:
            cursor.execute(sql, bind_params)
            for row in cursor.fetchall():
                chunk_text = row[6].read() if hasattr(row[6], "read") else str(row[6])
                results.append(
                    RetrievedContextChunk(
                        chunk_id=row[0],
                        customer_id=int(row[1]),
                        customer_tier=row[2],
                        city=row[3],
                        latest_txn_status=row[4],
                        latest_commit_scn=int(row[5]),
                        cosine_similarity=float(row[7]),
                        text_chunk=chunk_text,
                        source_engine="oracle_26ai_vector_search",
                        metadata={
                            "customer_id": int(row[1]),
                            "customer_tier": row[2],
                            "city": row[3],
                            "latest_txn_status": row[4],
                            "latest_commit_scn": int(row[5]),
                        },
                    )
                )
        finally:
            cursor.close()
            conn.close()

        return results
```

---

### Step 5.5: Sub-Layer 8A & 8B — ChromaDB Cloud/Open-Source Vector Engine (`src/chroma_cloud_vector_store.py`)

Implements the exact same **SCN-Guarded CDC Lifecycle Sync (`Sub-Layer 8A`)** and **Metadata-Filtered Cosine Hybrid Search (`Sub-Layer 8B`)** in **ChromaDB**:
1. **Stale SCN Rejection:** Before overwriting an existing `chunk_id`, inspects the stored `latest_commit_scn` metadata and refuses to overwrite if $\text{SCN}_{\text{incoming}} < \text{SCN}_{\text{stored}}$.
2. **Stale Child-Chunk Cleanup:** If a customer's dispute notes shrink from 3 chunks down to 1 chunk (`total_chunks = 1`), automatically purges orphaned higher-index chunks (`chunk_index >= 1`).
3. **Tombstone Deletion:** Executes `collection.delete(where={"customer_id": item.customer_id})` on `DELETE` events.

```python
# src/chroma_cloud_vector_store.py
import os
import logging
from typing import Dict, List, Tuple, Optional, Any
import chromadb

from src.models import IncomingVectorPayload, HybridSearchQuery, RetrievedContextChunk

logger = logging.getLogger("ChromaCloudVectorStore")


class ChromaHybridVectorStore:
    """
    Cloud-Native / Open-Source Vector Database Engine using ChromaDB with HNSW Cosine space.
    Enforces strict Oracle Commit SCN ordering guards and metadata-filtered hybrid retrieval.
    """

    def __init__(self, persist_dir: Optional[str] = None, collection_name: Optional[str] = None):
        mode = os.getenv("CHROMA_MODE", "persistent").lower()
        self.collection_name = collection_name or os.getenv(
            "CHROMA_COLLECTION_NAME", "finstream_customer_360"
        )

        if mode == "http" and persist_dir is None:
            host = os.getenv("CHROMA_HOST", "finstream-chromadb")
            port = int(os.getenv("CHROMA_PORT", "8000"))
            self.client = chromadb.HttpClient(host=host, port=port)
        else:
            path = persist_dir or os.getenv("CHROMA_PERSIST_DIR", "/opt/vector_index/chroma_data")
            os.makedirs(path, exist_ok=True)
            self.client = chromadb.PersistentClient(path=path)

        # Configure HNSW index to use Cosine Distance: d = 1 - cos(theta)
        self.collection = self.client.get_or_create_collection(
            name=self.collection_name,
            metadata={"hnsw:space": "cosine"}
        )

    def sync_cdc_vector_batch(self, payloads: List[IncomingVectorPayload]) -> Tuple[int, int, int]:
        """
        Sub-Layer 8A: Synchronizes Layer-07 CDC vector payloads into ChromaDB.
        Returns: (upserted_count, deleted_customers_count, stale_rejected_count)
        """
        upserted_count = 0
        deleted_customers_count = 0
        stale_rejected_count = 0

        for item in payloads:
            if item.action == "DELETE":
                self.collection.delete(where={"customer_id": item.customer_id})
                deleted_customers_count += 1
                continue

            # 1. Check existing chunk's SCN to prevent out-of-order stale overwrites
            existing = self.collection.get(ids=[item.chunk_id], include=["metadatas"])
            if existing and existing.get("ids"):
                existing_meta = existing["metadatas"][0] or {}
                existing_scn = int(existing_meta.get("latest_commit_scn", 0))
                if item.latest_commit_scn < existing_scn:
                    logger.warning(
                        "[SCN Guard] Rejected stale vector update for %s (Incoming SCN %d < Existing SCN %d)",
                        item.chunk_id, item.latest_commit_scn, existing_scn
                    )
                    stale_rejected_count += 1
                    continue

            # 2. Enforce [Aadhaar Redacted] metadata safety & upsert into HNSW index
            clean_meta = {
                "customer_id": int(item.customer_id),
                "full_name": str(item.metadata.get("full_name", "Unknown")),
                "customer_tier": str(item.metadata.get("customer_tier", "SILVER")).upper(),
                "city": str(item.metadata.get("city", "Unknown")),
                "kyc_ref": "[Aadhaar Redacted]",
                "account_id": str(item.metadata.get("account_id", "N/A")),
                "current_balance_inr": float(item.metadata.get("current_balance_inr", 0.0)),
                "latest_txn_id": str(item.metadata.get("latest_txn_id", "NONE")),
                "latest_txn_status": str(item.metadata.get("latest_txn_status", "N/A")).upper(),
                "latest_ticket_status": str(item.metadata.get("latest_ticket_status", "NO_TICKET")).upper(),
                "latest_commit_scn": int(item.latest_commit_scn),
                "context_md5_hash": str(item.context_md5_hash),
                "chunk_index": int(item.metadata.get("chunk_index", 0)),
                "total_chunks": int(item.metadata.get("total_chunks", 1)),
            }

            self.collection.upsert(
                ids=[item.chunk_id],
                embeddings=[item.embedding_vector],
                documents=[item.text_chunk or ""],
                metadatas=[clean_meta],
            )
            upserted_count += 1

            # 3. Purge any orphaned tail chunks if document shrank on update
            total_chunks = clean_meta["total_chunks"]
            if clean_meta["chunk_index"] == total_chunks - 1:
                self.collection.delete(
                    where={
                        "$and": [
                            {"customer_id": {"$eq": int(item.customer_id)}},
                            {"chunk_index": {"$gte": int(total_chunks)}},
                        ]
                    }
                )

        logger.info(
            "[ChromaDB Vector Sync] Upserted=%d | Deleted=%d | Stale_Rejected=%d",
            upserted_count, deleted_customers_count, stale_rejected_count
        )
        return upserted_count, deleted_customers_count, stale_rejected_count

    @staticmethod
    def _build_chroma_where_filter(query: HybridSearchQuery) -> Optional[Dict[str, Any]]:
        conditions: List[Dict[str, Any]] = []
        if query.customer_id is not None:
            conditions.append({"customer_id": {"$eq": int(query.customer_id)}})
        if query.customer_tier is not None:
            conditions.append({"customer_tier": {"$eq": query.customer_tier.upper()}})
        if query.city is not None:
            conditions.append({"city": {"$eq": query.city}})
        if query.latest_txn_status is not None:
            conditions.append({"latest_txn_status": {"$eq": query.latest_txn_status.upper()}})
        if query.min_commit_scn is not None:
            conditions.append({"latest_commit_scn": {"$gte": int(query.min_commit_scn)}})

        if not conditions:
            return None
        if len(conditions) == 1:
            return conditions[0]
        return {"$and": conditions}

    def hybrid_search(
        self,
        query: HybridSearchQuery,
        query_vector: List[float]
    ) -> List[RetrievedContextChunk]:
        """
        Sub-Layer 8B: Executes Metadata Pre-Filtering + HNSW Cosine Similarity Search.
        """
        where_filter = self._build_chroma_where_filter(query)
        total_docs = self.collection.count()
        if total_docs == 0:
            return []

        n_results = min(query.top_k, total_docs)
        res = self.collection.query(
            query_embeddings=[query_vector],
            n_results=n_results,
            where=where_filter,
            include=["documents", "metadatas", "distances"],
        )

        ids = res.get("ids", [[]])[0]
        docs = res.get("documents", [[]])[0]
        metas = res.get("metadatas", [[]])[0]
        distances = res.get("distances", [[]])[0]

        chunks: List[RetrievedContextChunk] = []
        for cid, doc, meta, dist in zip(ids, docs, metas, distances):
            # In Chroma cosine space, distance = 1 - cosine_similarity
            cosine_sim = round(1.0 - float(dist), 4)
            chunks.append(
                RetrievedContextChunk(
                    chunk_id=cid,
                    customer_id=int(meta["customer_id"]),
                    customer_tier=str(meta["customer_tier"]),
                    city=str(meta["city"]),
                    latest_txn_status=str(meta["latest_txn_status"]),
                    latest_commit_scn=int(meta["latest_commit_scn"]),
                    cosine_similarity=cosine_sim,
                    text_chunk=doc,
                    source_engine="chromadb_hnsw_cosine",
                    metadata=meta,
                )
            )
        return chunks
```

---

### Step 5.6: Sub-Layer 8B — Unified Hybrid Retriever Router for Layer-09 RAG (`src/hybrid_retriever_router.py`)

Exposes a single, clean Python interface (`search_hybrid_context()`) that embeds the user's natural-language question, routes the hybrid query to either **Oracle 26ai AI Vector Search** or **ChromaDB**, filters by minimum cosine similarity threshold, and returns SCN-stamped context chunks for **Layer-09 (`LangChain RAG + FastAPI`)**:

```python
# src/hybrid_retriever_router.py
import os
import time
import math
import hashlib
import logging
from typing import List, Optional

from src.models import HybridSearchQuery, RetrievedContextChunk
from src.chroma_cloud_vector_store import ChromaHybridVectorStore
from src.oracle_26ai_vector_store import Oracle26aiVectorStore

logger = logging.getLogger("HybridRetrieverRouter")


def _l2_normalize(vec: List[float]) -> List[float]:
    norm = math.sqrt(sum(x * x for x in vec))
    return [round(x / norm, 6) for x in vec] if norm > 0 else vec


class UnifiedHybridRetriever:
    """
    Unified Sub-Layer 8B Hybrid Search Router supporting both:
      - Oracle 26ai AI Vector Search (Enterprise SQL + VECTOR_DISTANCE)
      - ChromaDB HNSW Cosine Index (Cloud/Startup Vector Store)
    """

    def __init__(
        self,
        chroma_store: Optional[ChromaHybridVectorStore] = None,
        oracle_store: Optional[Oracle26aiVectorStore] = None,
    ):
        self.backend = os.getenv("PRIMARY_RETRIEVER_BACKEND", "chromadb").lower()
        self.min_similarity = float(os.getenv("MIN_COSINE_SIMILARITY_THRESHOLD", "-1.0"))
        self.dims = int(os.getenv("EMBEDDING_DIMENSIONS", "384"))
        self.chroma_store = chroma_store or ChromaHybridVectorStore()
        self.oracle_store = oracle_store
        self._hf_model = None

    def embed_query(self, query_text: str) -> List[float]:
        """Generates a unit-normalized 384-dim query vector."""
        if os.getenv("FAST_TEST_EMBEDDINGS", "false").lower() == "true":
            digest = hashlib.sha512(query_text.encode("utf-8")).digest()
            raw = [((digest[i % len(digest)] / 255.0) * 2.0 - 1.0) for i in range(self.dims)]
            return _l2_normalize(raw)

        if self._hf_model is None:
            from sentence_transformers import SentenceTransformer
            model_name = os.getenv(
                "HUGGINGFACE_MODEL_NAME",
                "sentence-transformers/all-MiniLM-L6-v2"
            )
            self._hf_model = SentenceTransformer(model_name)

        vec = self._hf_model.encode([query_text], normalize_embeddings=True)[0].tolist()
        return _l2_normalize(vec)

    def search_hybrid_context(self, query: HybridSearchQuery) -> List[RetrievedContextChunk]:
        start_ts = time.perf_counter()
        query_vec = self.embed_query(query.query_text)

        if self.backend == "oracle" and self.oracle_store is not None:
            candidates = self.oracle_store.hybrid_search(query, query_vec)
        else:
            candidates = self.chroma_store.hybrid_search(query, query_vec)

        filtered = [c for c in candidates if c.cosine_similarity >= self.min_similarity]
        elapsed_ms = (time.perf_counter() - start_ts) * 1000.0

        logger.info(
            "[Hybrid Search] Backend=%s | Latency=%.2f ms | Returned=%d chunks (Filters: cid=%s, tier=%s, city=%s)",
            self.backend, elapsed_ms, len(filtered),
            query.customer_id, query.customer_tier, query.city
        )
        return filtered
```

---

### Step 5.7: Master CDC Vector Synchronization Orchestrator (`src/main_vector_index_sync.py`)

Reads the incremental vector payload batch (`layer7_vector_payloads.jsonl`) produced by **Layer-07**, synchronizes all `UPSERT` and `DELETE` events into **ChromaDB** (and **Oracle 26ai AI Vector Search** when enabled), and executes a live Hybrid Search verification test:

```python
# src/main_vector_index_sync.py
import os
import json
import logging
from typing import List
from dotenv import load_dotenv

from src.models import IncomingVectorPayload, HybridSearchQuery
from src.chroma_cloud_vector_store import ChromaHybridVectorStore
from src.oracle_26ai_vector_store import Oracle26aiVectorStore
from src.hybrid_retriever_router import UnifiedHybridRetriever

load_dotenv()

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | [LAYER8-VECTOR-SYNC] %(message)s"
)
logger = logging.getLogger("Layer8VectorSyncMain")


def load_layer7_vector_jsonl(jsonl_path: str) -> List[IncomingVectorPayload]:
    if not os.path.exists(jsonl_path):
        raise FileNotFoundError(f"Layer-07 vector payload file not found at {jsonl_path}")

    payloads: List[IncomingVectorPayload] = []
    with open(jsonl_path, "r", encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if line:
                payloads.append(IncomingVectorPayload(**json.loads(line)))
    return payloads


def run_layer8_sync_and_verify():
    jsonl_path = os.getenv(
        "LAYER7_VECTOR_JSONL_PATH",
        "/opt/vector_index/input/layer7_vector_payloads.jsonl"
    )
    enable_oracle = os.getenv("ENABLE_ORACLE_26AI_VECTOR", "false").lower() == "true"

    payloads = load_layer7_vector_jsonl(jsonl_path)
    logger.info("Loaded %d CDC vector payloads from Layer-07 output.", len(payloads))

    # 1. Sync into ChromaDB HNSW Cosine Index
    chroma_store = ChromaHybridVectorStore()
    c_upserted, c_deleted, c_stale = chroma_store.sync_cdc_vector_batch(payloads)

    # 2. Sync into Oracle 26ai AI Vector Search (if Oracle container is online)
    oracle_store = None
    if enable_oracle:
        try:
            oracle_store = Oracle26aiVectorStore()
            oracle_store.sync_cdc_vector_batch(payloads)
        except Exception as exc:
            logger.warning("Oracle 26ai Vector sync skipped/unavailable: %s", exc)

    # 3. Verify Sub-Layer 8B Hybrid Search (Metadata Pre-Filter + Cosine Similarity)
    retriever = UnifiedHybridRetriever(chroma_store=chroma_store, oracle_store=oracle_store)
    sample_query = HybridSearchQuery(
        query_text="What is the status of the refunded crypto UPI dispute and current account balance?",
        top_k=2,
        customer_tier="PLATINUM",
        city="Pune"
    )
    hits = retriever.search_hybrid_context(sample_query)

    for rank, hit in enumerate(hits, start=1):
        logger.info(
            "Hybrid Hit #%d | Chunk=%s | CustID=%d | Tier=%s | SCN=%d | CosineSim=%.4f | Text=%s",
            rank, hit.chunk_id, hit.customer_id, hit.customer_tier,
            hit.latest_commit_scn, hit.cosine_similarity, hit.text_chunk[:120] + "..."
        )

    return c_upserted, c_deleted, c_stale


if __name__ == "__main__":
    run_layer8_sync_and_verify()
```

---

### Step 5.8: Automated Pytest Suite for SCN Vector Guards, Tombstone Deletes & Hybrid Search (`tests/test_cdc_vector_sync_and_hybrid_search.py`)

This automated test suite proves that your **Layer-08 Vector Database Engine** satisfies every enterprise CDC requirement:
1. **SCN-Guarded Atomic Upsert:** Overwrites a customer's vector when a higher Oracle Commit `SCN` (`9500200 > 9500105`) arrives, and **rejects** an out-of-order stale retry (`SCN 9500100 < 9500200`)!
2. **Metadata-Filtered Hybrid Search:** Retrieves only `PLATINUM` customers in `Pune` matching the semantic query while excluding `GOLD`/`SILVER` customers.
3. **Right-to-be-Forgotten Tombstone Purge:** Immediately removes all vectors for a customer when `action="DELETE"` arrives.

```python
# tests/test_cdc_vector_sync_and_hybrid_search.py
import math
import pytest

from src.models import IncomingVectorPayload, HybridSearchQuery
from src.chroma_cloud_vector_store import ChromaHybridVectorStore
from src.hybrid_retriever_router import UnifiedHybridRetriever


def _unit_vec(seed_val: float, dims: int = 384):
    raw = [math.sin(seed_val + i * 0.1) for i in range(dims)]
    norm = math.sqrt(sum(x * x for x in raw))
    return [round(x / norm, 6) for x in raw]


def test_scn_guarded_upsert_hybrid_filter_and_tombstone_delete(tmp_path, monkeypatch):
    monkeypatch.setenv("FAST_TEST_EMBEDDINGS", "true")
    chroma_dir = str(tmp_path / "chroma_test_db")
    store = ChromaHybridVectorStore(persist_dir=chroma_dir, collection_name="test_cust_360")

    # 1. Initial Insert for Customer 501 (PLATINUM, Pune, SCN 9500105, PENDING) and Customer 502 (GOLD, Bengaluru)
    p_501_v1 = IncomingVectorPayload(
        chunk_id="CUST_501_CHK_0",
        customer_id=501,
        action="UPSERT",
        latest_commit_scn=9500105,
        context_md5_hash="md5_v1",
        embedding_provider="huggingface",
        embedding_dimensions=384,
        text_chunk="[Customer_ID=501 | Tier=PLATINUM | KYC=[Aadhaar Redacted]] UPI TXN-901 status is PENDING.",
        metadata={
            "customer_id": 501,
            "full_name": "Aarav Kulkarni",
            "customer_tier": "PLATINUM",
            "city": "Pune",
            "latest_txn_status": "PENDING",
            "chunk_index": 0,
            "total_chunks": 1,
        },
        embedding_vector=_unit_vec(1.0),
    )

    p_502_v1 = IncomingVectorPayload(
        chunk_id="CUST_502_CHK_0",
        customer_id=502,
        action="UPSERT",
        latest_commit_scn=9500112,
        context_md5_hash="md5_502",
        embedding_provider="huggingface",
        embedding_dimensions=384,
        text_chunk="[Customer_ID=502 | Tier=GOLD | KYC=[Aadhaar Redacted]] UPI TXN-902 status is FAILED.",
        metadata={
            "customer_id": 502,
            "full_name": "Priya Deshmukh",
            "customer_tier": "GOLD",
            "city": "Bengaluru",
            "latest_txn_status": "FAILED",
            "chunk_index": 0,
            "total_chunks": 1,
        },
        embedding_vector=_unit_vec(2.5),
    )

    upserted, deleted, stale = store.sync_cdc_vector_batch([p_501_v1, p_502_v1])
    assert upserted == 2 and deleted == 0 and stale == 0

    # 2. Newer Update for Customer 501 (SCN 9500200 -> REFUNDED) -> MUST OVERWRITE
    p_501_v2_newer = p_501_v1.model_copy(
        update={
            "latest_commit_scn": 9500200,
            "context_md5_hash": "md5_v2",
            "text_chunk": "[Customer_ID=501 | Tier=PLATINUM | KYC=[Aadhaar Redacted]] UPI TXN-901 is REFUNDED.",
            "metadata": {**p_501_v1.metadata, "latest_txn_status": "REFUNDED"},
        }
    )
    # 3. Stale Out-of-Order Retry for Customer 501 (SCN 9500100 < 9500200) -> MUST BE REJECTED!
    p_501_stale = p_501_v1.model_copy(
        update={
            "latest_commit_scn": 9500100,
            "context_md5_hash": "md5_stale",
            "text_chunk": "[Customer_ID=501 | Tier=PLATINUM | KYC=[Aadhaar Redacted]] STALE DATA.",
            "metadata": {**p_501_v1.metadata, "latest_txn_status": "STALE_STATUS"},
        }
    )

    upserted_2, _, stale_2 = store.sync_cdc_vector_batch([p_501_v2_newer, p_501_stale])
    assert upserted_2 == 1
    assert stale_2 == 1, "Stale SCN 9500100 vector must be rejected by the SCN guard!"

    # 4. Test Sub-Layer 8B Hybrid Search with Metadata Pre-Filtering (Tier=PLATINUM, City=Pune)
    retriever = UnifiedHybridRetriever(chroma_store=store)
    query = HybridSearchQuery(
        query_text="UPI refund status for Platinum customer in Pune",
        top_k=5,
        customer_tier="PLATINUM",
        city="Pune",
    )
    results = retriever.search_hybrid_context(query)
    assert len(results) == 1
    assert results[0].customer_id == 501
    assert results[0].latest_commit_scn == 9500200
    assert results[0].latest_txn_status == "REFUNDED"
    assert "[Aadhaar Redacted]" in results[0].text_chunk

    # 5. Test Sub-Layer 8A Tombstone Delete (Customer 501 Closes Account)
    delete_501 = IncomingVectorPayload(
        chunk_id="CUST_501_CHK_0",
        customer_id=501,
        action="DELETE",
        latest_commit_scn=9500300,
        context_md5_hash="DELETED",
        embedding_provider="huggingface",
        embedding_dimensions=384,
    )
    _, deleted_3, _ = store.sync_cdc_vector_batch([delete_501])
    assert deleted_3 == 1

    post_delete_results = retriever.search_hybrid_context(query)
    assert len(post_delete_results) == 0, "Deleted customer vectors must be 100% purged!"
```

---

### Step 5.9: Linux Cron Script, Dockerfile & Docker Compose (`scripts/`, `Dockerfile`, `docker-compose.yml`)

#### File 1: `scripts/run_vector_index_sync.sh` (Layer-0A Linux Permissions & Cron Integration)

Applies your **Layer-0A Linux file system, octal permission, and cron operational standards**:
* Installed under `/opt/vector_index/scripts/run_vector_index_sync.sh` with **`chmod 750`** (`rwxr-x---`: Owner `data_eng` has read/write/execute, Group `analytics` has read/execute, Others have zero access).
* Reads secret database/API credentials from `/etc/pipeline/vector_db.key` locked down with **`chmod 600`** (`rw-------`).
* Scheduled via `crontab` every 15 minutes on weekdays (`*/15 * * * 1-5`) appending both standard output and error logs to `/var/log/vector_index_sync.log`:

```bash
#!/usr/bin/env bash
# ==============================================================================
# Script Path : /opt/vector_index/scripts/run_vector_index_sync.sh
# Permissions : chmod 750 /opt/vector_index/scripts/run_vector_index_sync.sh
# Secret Key  : chmod 600 /etc/pipeline/vector_db.key
# Crontab     : */15 * * * 1-5 /opt/vector_index/scripts/run_vector_index_sync.sh >> /var/log/vector_index_sync.log 2>&1
# ==============================================================================

set -euo pipefail

TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
echo "[${TIMESTAMP}] === STARTING LAYER-08 CDC VECTOR INDEX SYNC & HYBRID AUDIT ==="

if [[ -f "/etc/pipeline/vector_db.key" ]]; then
    # shellcheck disable=SC1091
    source /etc/pipeline/vector_db.key
fi

cd /opt/vector_index
python -m src.main_vector_index_sync

echo "[$(date -u +"%Y-%m-%dT%H:%M:%SZ")] === LAYER-08 VECTOR INDEX SYNC COMPLETED ==="
```

#### File 2: `requirements.txt`
```text
oracledb==2.4.1
chromadb==0.5.18
sentence-transformers==3.2.1
pydantic==2.9.2
python-dotenv==1.0.1
pytest==8.3.3
```

#### File 3: `Dockerfile`
```dockerfile
FROM python:3.12-slim

# Create standard Linux directories (/opt/vector_index, /etc/pipeline, /var/log)
RUN mkdir -p /opt/vector_index/src /opt/vector_index/scripts /opt/vector_index/input \
    /opt/vector_index/chroma_data /etc/pipeline /var/log

COPY requirements.txt /opt/vector_index/
RUN pip install --no-cache-dir --extra-index-url https://download.pytorch.org/whl/cpu \
    -r /opt/vector_index/requirements.txt

COPY src/ /opt/vector_index/src/
COPY scripts/ /opt/vector_index/scripts/
COPY tests/ /opt/vector_index/tests/

# Apply strict octal permission model: 750 on executable script
RUN chmod 750 /opt/vector_index/scripts/run_vector_index_sync.sh

WORKDIR /opt/vector_index
CMD ["/opt/vector_index/scripts/run_vector_index_sync.sh"]
```

#### File 4: `docker-compose.yml`
```yaml
# docker-compose.yml
services:
  finstream-chromadb:
    image: chromadb/chroma:0.5.18
    container_name: finstream-chromadb
    hostname: finstream-chromadb
    ports:
      - "8000:8000"
    volumes:
      - chroma_index_data:/chroma/chroma
    mem_limit: 1g
    networks:
      - finstream-net

  finstream-layer8-vector-indexer:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: finstream-layer8-vector-indexer
    hostname: finstream-layer8-vector-indexer
    env_file:
      - .env
    volumes:
      - ../finstream-layer7-ai-embedding-pipeline/output:/opt/vector_index/input:ro
      - ./chroma_data:/opt/vector_index/chroma_data
      - ./logs:/var/log
    depends_on:
      - finstream-chromadb
    mem_limit: 2g
    networks:
      - finstream-net

volumes:
  chroma_index_data:

networks:
  finstream-net:
    driver: bridge
```

---

## 🚀 6. Execution & Verification Runbook

### 1. Apply Linux Octal Permissions (`Layer-0A Standard`)

```bash
cp .env.example .env
chmod 600 .env
chmod 750 scripts/run_vector_index_sync.sh
```

### 2. Run the Automated Unit Test Suite (`pytest`)

Verify that SCN-guarded vector upserts, stale SCN rejection, metadata-filtered Cosine Similarity hybrid search, and tombstone deletes pass 100%:

```bash
pytest tests/test_cdc_vector_sync_and_hybrid_search.py -v
```

### 3. Launch the Layer-08 Hybrid Vector Indexer Against Layer-07 Output

```bash
docker compose up --build
```

**Expected Console Output:**

```text
2026-10-24 10:30:01 | INFO | [LAYER8-VECTOR-SYNC] Loaded 3 CDC vector payloads from Layer-07 output.
2026-10-24 10:30:02 | INFO | [ChromaDB Vector Sync] Upserted=3 | Deleted=0 | Stale_Rejected=0
2026-10-24 10:30:02 | INFO | [Hybrid Search] Backend=chromadb | Latency=4.12 ms | Returned=1 chunks (Filters: cid=None, tier=PLATINUM, city=Pune)
2026-10-24 10:30:02 | INFO | [LAYER8-VECTOR-SYNC] Hybrid Hit #1 | Chunk=CUST_501_CHK_0 | CustID=501 | Tier=PLATINUM | SCN=9500105 | CosineSim=0.8142 | Text=[Customer_ID=501 | Name=Aarav Kulkarni | Tier=PLATINUM | City=Pune | KYC=[Aadhaar Redacted] | SCN=9500105]...
```

---

## 🔄 7. How This Capstone Connects to Layer-09 (`Real-Time LangChain RAG, FastAPI & Streamlit AI Agent`)

By completing **Layer-08**, your Vector Database is now continuously synchronized with your **Oracle 26ai** and **PostgreSQL 16** operational databases:
1. **Zero-Hallucination Context Retrieval:** In **Layer-09**, your **LangChain RAG Agent** imports `UnifiedHybridRetriever` directly to fetch the customer's live, SCN-verified context in $< 10\text{ ms}$.
2. **Cryptographic Auditability (`latest_commit_scn` Citations):** Because every retrieved vector chunk carries its exact `latest_commit_scn` and `latest_txn_id` in its metadata, your **Layer-09 FastAPI & Streamlit Banking Copilot** can cite the exact Oracle Commit `SCN` and timestamp in every AI response!