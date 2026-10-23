# 🏆 Layer-07 Master Capstone Project: `FinStream-AI Vector Embedding Engine`

### **Incremental Context Chunking, Pre-Embedding PII Security Gate & Dual-Provider Vector Embedding Pipeline (Python + Google Gemini API + HuggingFace Sentence-Transformers)**

![Layer-7 Master Capstone](https://img.shields.io/badge/LAYER--7-MASTER%20CAPSTONE-2ea44f?style=for-the-badge&labelColor=555555)
![Stack](https://img.shields.io/badge/STACK-PYTHON%20%7C%20GEMINI%20API%20%7C%20HUGGINGFACE%20%7C%20DUCKDB-007ec6?style=for-the-badge&labelColor=555555)
![Handoff Ready](https://img.shields.io/badge/HANDOFF%20READY-LAYER--8%20ORACLE%2026AI%20%26%20CHROMA%20VECTOR%20DB-e05d44?style=for-the-badge&labelColor=555555)

---

## 📌 1. Executive Summary & Architectural Goal

Welcome to the **Layer-07 Master Integration Capstone Project** of the **FinStream-AI** platform—your entry into **Phase III (Track-2: Real-Time AI, Vector Pipelines & Enterprise RAG)**.

In **Layer-06**, your **`dbt Core`** Medallion Lakehouse joined live PostgreSQL customer/account balances and Oracle 26ai UPI transactions/dispute notes into the governed **`gold.gold_customer_360_ai_context`** table, complete with a pre-assembled `ai_context_summary`, `latest_commit_scn`, and deterministic `context_md5_hash`.

In **Layer-07**, you build the **Event-Driven Context Preparation & AI Vector Embedding Engine** that turns those clean Gold rows into high-dimensional mathematical vectors ready for sub-second similarity search in **Layer-08**:

1. **Incremental MD5 Content-Hash Gating (80%+ AI Cost Savings):** Compares each row's `context_md5_hash` and `latest_commit_scn` against a persistent state registry so you **only chunk and embed newly inserted or modified customer profiles**—and emit explicit `DELETE` tombstones when a customer record is purged upstream.
2. **Sub-Layer 7A — Parent-Header Semantic Context Chunking & Pre-Embedding PII Gate:**
   * Enforces a strict **Pre-Embedding PII Guardrail** in `Pydantic` that blocks any text chunk from reaching an LLM/Embedding API if it violates `[Aadhaar Redacted]` compliance or contains an unmasked Indian PAN or phone number.
   * Implements **Parent-Child Recursive Character Chunking**: splits long dispute histories at natural paragraph/sentence boundaries while automatically prepending the parent entity header (`[Customer_ID | Name | Tier | City | Oracle_SCN]`) to every child chunk so context is never lost.
3. **Sub-Layer 7B — Dual-Provider Vector Embedding Engine ($L_2$-Normalized Float Arrays):**
   * **Provider 1 (100% Free Local Offline CPU Engine):** Runs **`HuggingFace sentence-transformers` (`all-MiniLM-L6-v2`)** inside Docker to generate unit-normalized ($\|\mathbf{v}\|_2 = 1$)float vectors with zero API cost and 100% on-premises data privacy.
   * **Provider 2 (Cloud API Engine):** Calls **Google Gemini Embedding API (`text-embedding-004` — Free Tier)** with rate-limit batching, exponential backoff retries, and secret API key protection (`/etc/pipeline/gemini_api.key` secured via `chmod 600`).

---

## 🗺️ 2. End-to-End Layer-07 Architecture Diagram (Connecting Layer-06 $\rightarrow$ Layer-07 $\rightarrow$ Layer-08)

```text
+----------------------------------------------------------------------------------------------------+
|            INPUT FROM LAYER-06: MEDALLION GOLD MART (gold.gold_customer_360_ai_context)            |
|   • Columns: customer_id, full_name, customer_tier, city, current_balance_inr, latest_txn_id,      |
|              latest_txn_status, latest_commit_scn, ai_context_summary, context_md5_hash            |
+-------------------------------------------------+--------------------------------------------------+
                                                  │
                                                  ▼ (Incremental Poll by context_md5_hash & SCN)
+----------------------------------------------------------------------------------------------------+
|             LAYER-07: CONTEXT PREPARATION & AI VECTOR EMBEDDING ENGINE (/opt/ai_pipeline)          |
|                                                                                                    |
|  +----------------------------------------------------------------------------------------------+  |
|  | STEP 1: INCREMENTAL MD5 CONTENT-HASH & SCN STATE GATE (src/incremental_hash_gate.py)         |  |
|  | • Compares incoming (customer_id, context_md5_hash) against state registry                   |  |
|  | • Unchanged MD5 ──► SKIP (Saves 80%+ API Tokens & Compute)                                   |  |
|  | • New/Modified MD5 ──► Route to Sub-Layer 7A Chunker (action = 'UPSERT')                     |  |
|  | • Missing Customer ID ──► Emit Vector Tombstone (action = 'DELETE') for Layer-08 Purge       |  |
|  +----------------------------------------------+-----------------------------------------------+  |
|                                                 │                                                  |
|                                                 ▼                                                  |
|  +----------------------------------------------------------------------------------------------+  |
|  | SUB-LAYER 7A: PRE-EMBEDDING PII GUARDRAIL & PARENT-HEADER CHUNKER (src/context_chunker.py)   |  |
|  | • PII Gate: Asserts "[Aadhaar Redacted]" present & 0 unmasked PAN/Phone strings before API   |  |
|  | • Splits long dispute histories via RecursiveCharacterSplitter (chunk_size=420, overlap=50)  |  |
|  | • Injects Parent Context Header: "[CustID=501 | Tier=PLATINUM | SCN=9500105]" on every chunk |  |
|  +----------------------------------------------+-----------------------------------------------+  |
|                                                 │                                                  |
|                                                 ▼                                                  |
|  +----------------------------------------------------------------------------------------------+  |
|  | SUB-LAYER 7B: DUAL-PROVIDER VECTOR EMBEDDING GENERATOR (src/embedding_generator.py)          |  |
|  | • Mode A (Local Default): HuggingFace `all-MiniLM-L6-v2` (384-dim, 100% Free Local CPU)      |  |
|  | • Mode B (Cloud API)    : Google Gemini `text-embedding-004` (768-dim, Free Tier API)        |  |
|  |   - Reads /etc/pipeline/gemini_api.key (chmod 600) with Tenacity exponential backoff         |  |
|  | • Applies L2 Normalization (||v||_2 = 1.0) so Cosine Similarity == Fast Dot Product          |  |
|  +----------------------------------------------+-----------------------------------------------+  |
|                                                 │                                                  |
|  +----------------------------------------------+-----------------------------------------------+  |
|  | LINUX & CRON OPERATIONAL AUTOMATION (/opt/ai_pipeline/scripts/run_embedding_sync.sh)         |  |
|  | • Secured with chmod 750 (rwxr-x---) | Cron (*/15 * * * 1-5) -> /var/log/ai_embedding.log    |  |
|  +----------------------------------------------+-----------------------------------------------+  |
+-------------------------------------------------|--------------------------------------------------+
                                                  │
                                                  ▼ (Outputs JSONL/Parquet Vector + Metadata Batches)
+----------------------------------------------------------------------------------------------------+
|           HANDOFF TO LAYER-08: VECTOR DATABASE & HYBRID INDEXING (ORACLE 26AI & CHROMADB)          |
|   • Payload: chunk_id, customer_id, action ('UPSERT'/'DELETE'), latest_commit_scn,                 |
|              context_md5_hash, metadata_filter_dict, text_chunk, embedding_vector (float32[])      |
+----------------------------------------------------------------------------------------------------+
```

---

## 🔗 3. How All 8 Steps of Layer-07 Connect in This Capstone

| Layer-07 Step | Technology / Concept | Exact Implementation in This Capstone |
| :--- | :--- | :--- |
| **Step 01** | **Vector Space & $L_2$ Normalization** | Normalizes every output embedding vector $\mathbf{v}$ to unit length $\|\mathbf{v}\|_2 = \sqrt{\sum_{i=1}^{d} v_i^2} = 1.0$ so Layer-08 Cosine Similarity $\cos(\theta) = \frac{\mathbf{u} \cdot \mathbf{v}}{\|\mathbf{u}\|_2 \|\mathbf{v}\|_2}$ reduces to a fast dot product $\mathbf{u} \cdot \mathbf{v}$. |
| **Step 02 (`7A`)** | **Row-to-Text Context Serialization** | Reads `ai_context_summary` and relational columns from Layer-06 `gold.gold_customer_360_ai_context` and pairs them with a structured SQL metadata filter dictionary. |
| **Step 03 (`7A`)** | **Parent-Child Recursive Chunking** | `src/context_chunker.py` splits long multi-ticket narratives on semantic boundaries (`\n\n`, `. `, `; `) and prepends the parent `[Customer_ID | Tier | SCN]` header to every child chunk. |
| **Step 04 (`7A`)** | **Pre-Embedding PII Security Gate** | `src/models.py` enforces a strict `Pydantic` validator that raises a `ValueError` if any unmasked 12-digit Aadhaar or 10-character PAN string is detected prior to embedding. |
| **Step 05 (`7B`)** | **Local HuggingFace Embeddings** | `LocalHuggingFaceEmbedder` loads `sentence-transformers/all-MiniLM-L6-v2` locally on CPU (`384` dimensions, zero API key required). |
| **Step 06 (`7B`)** | **Google Gemini Cloud Embeddings** | `GeminiCloudEmbedder` batches chunks to Google's `text-embedding-004` (`768` dimensions) using `/etc/pipeline/gemini_api.key` (`chmod 600`) and `tenacity` retry backoff. |
| **Step 07** | **OGG 26ai Native Vector Config** | Includes `config/ogg_26ai_vector_handler.props` demonstrating how Oracle GoldenGate 26ai can also invoke embedding services in flight. |
| **Step 08** | **Incremental MD5 Gate & Linux Cron** | `src/incremental_hash_gate.py` skips unchanged rows via `context_md5_hash`, orchestrated by `/opt/ai_pipeline/scripts/run_embedding_sync.sh` (`chmod 750`) via `crontab`. |

---

## 📂 4. Repository Folder Structure

Create this exact directory structure inside your GitHub repository:

```text
finstream-layer7-ai-embedding-pipeline/
├── .env.example                                  # Embedding provider, chunk sizes & path config
├── .gitignore                                    # Protects .env, gemini_api.key, models/, and logs/
├── README.md                                     # This master Capstone documentation
├── docker-compose.yml                            # Runs /opt/ai_pipeline connected to Layer-06 Gold DB
├── Dockerfile                                    # Python 3.12 + sentence-transformers + google-genai
├── requirements.txt                              # sentence-transformers, google-genai, duckdb, pydantic
├── config/
│   └── ogg_26ai_vector_handler.props             # Enterprise Bonus: OGG 26ai native vector handler config
├── scripts/
│   └── run_embedding_sync.sh                     # Layer-0A Cron job (*/15 * * * 1-5) with chmod 750
├── src/
│   ├── __init__.py
│   ├── models.py                                 # Pydantic contracts + Pre-Embedding PII Guardrail
│   ├── context_chunker.py                        # Sub-Layer 7A: Parent-Header Recursive Chunker
│   ├── incremental_hash_gate.py                  # Step 08: MD5 content-hash & SCN delta detector
│   ├── embedding_generator.py                    # Sub-Layer 7B: HuggingFace + Gemini Dual Embedder
│   └── main_embedding_pipeline.py                # End-to-end Layer-06 Gold -> Layer-07 Vector Batch job
└── tests/
    └── test_chunker_pii_and_embeddings.py        # Pytest suite verifying chunking, PII gate & L2 vectors
```

---

## 🛠️ 5. Step-by-Step Implementation Code

### Step 5.1: Environment & Linux Credential Security (`.env.example` & `.gitignore`)

Copy `.env.example` to `.env` and apply your **Layer-0A Linux security standard** (`chmod 600` on `.env` and `/etc/pipeline/gemini_api.key` so only the `data_eng` owner account has `rw-------` permissions):

```ini
# .env.example
# --- Layer-06 Medallion Gold Lakehouse Source ---
DUCKDB_LAKEHOUSE_PATH=/opt/ai_pipeline/data/finstream_lakehouse.duckdb

# --- Sub-Layer 7A: Context Chunking Configuration ---
MAX_CHUNK_CHARS=420
CHUNK_OVERLAP_CHARS=50

# --- Sub-Layer 7B: Embedding Provider ('huggingface' for 100% Free Local CPU | 'gemini' for Cloud API) ---
EMBEDDING_PROVIDER=huggingface
HUGGINGFACE_MODEL_NAME=sentence-transformers/all-MiniLM-L6-v2
GEMINI_EMBEDDING_MODEL=text-embedding-004
GEMINI_API_KEY_FILE=/etc/pipeline/gemini_api.key
EMBEDDING_BATCH_SIZE=32

# --- Layer-07 State & Output Handoff to Layer-08 Vector DB ---
VECTOR_STATE_REGISTRY_PATH=/opt/ai_pipeline/output/vector_sync_state.json
VECTOR_BATCH_OUTPUT_PATH=/opt/ai_pipeline/output/layer7_vector_payloads.jsonl
```

Create `.gitignore`:

```gitignore
# .gitignore
.env
gemini_api.key
*.key
*.pem
__pycache__/
.pytest_cache/
output/
data/
logs/
hf_cache/
```

---

### Step 5.2: Pydantic Data Contracts & Pre-Embedding PII Security Gate (`src/models.py`)

This module enforces **Step 04 (Pre-Embedding PII Guardrail)**. Before any chunk is passed to HuggingFace or sent over HTTPS to Google Gemini, `validate_zero_unmasked_pii` scans the text and raises a hard `ValueError` if it detects a raw 12-digit Aadhaar number, an unmasked 10-character PAN card, or a missing `[Aadhaar Redacted]` compliance marker:

```python
# src/models.py
import re
from typing import Dict, List, Literal, Optional, Any
from pydantic import BaseModel, Field, field_validator

# Strict Regex Guards for Pre-Embedding PII Verification
RAW_AADHAAR_PATTERN = re.compile(r"\b[2-9]{1}[0-9]{3}[\s\-]?[0-9]{4}[\s\-]?[0-9]{4}\b")
RAW_PAN_PATTERN = re.compile(r"\b[A-Z]{5}[0-9]{4}[A-Z]{1}\b")
RAW_PHONE_PATTERN = re.compile(r"(\+91[\-\s]?)?[6-9][0-9]{9}\b")


class GoldCustomer360Row(BaseModel):
    """Input row contract read from Layer-06 `gold.gold_customer_360_ai_context`."""
    customer_id: int
    full_name: str
    customer_tier: str
    city: str
    kyc_status: str
    kyc_ref: str
    masked_pan: str
    pan_token_sha256: str
    masked_phone: str
    account_id: str
    account_type: str
    current_balance_inr: float
    total_txn_count: int
    failed_txn_count: int
    refunded_txn_count: int
    lifetime_upi_volume_inr: float
    latest_txn_id: Optional[str] = "NONE"
    latest_txn_status: Optional[str] = "N/A"
    latest_txn_amount_inr: Optional[float] = 0.0
    latest_ticket_status: Optional[str] = "NO_TICKET"
    latest_support_notes: Optional[str] = "No active dispute tickets."
    latest_commit_scn: int
    ai_context_summary: str
    context_md5_hash: str


class TextChunkPayload(BaseModel):
    """Validated semantic chunk produced by Sub-Layer 7A."""
    chunk_id: str
    customer_id: int
    chunk_index: int
    total_chunks: int
    latest_commit_scn: int
    context_md5_hash: str
    text_chunk: str
    metadata: Dict[str, Any]

    @field_validator("text_chunk")
    @classmethod
    def validate_zero_unmasked_pii(cls, value: str) -> str:
        """
        Pre-Embedding PII Security Gate (Step 04):
        Blocks any chunk containing raw Aadhaar, raw PAN, or raw 10-digit Phone numbers.
        """
        if "[Aadhaar Redacted]" not in value:
            raise ValueError("PII Gate Violation: Missing mandatory '[Aadhaar Redacted]' marker in chunk.")
        if RAW_AADHAAR_PATTERN.search(value):
            raise ValueError("PII Gate Violation: Unmasked 12-digit Aadhaar pattern detected in text chunk!")
        if RAW_PAN_PATTERN.search(value):
            raise ValueError("PII Gate Violation: Unmasked 10-character PAN pattern detected in text chunk!")
        if RAW_PHONE_PATTERN.search(value):
            raise ValueError("PII Gate Violation: Unmasked 10-digit Indian phone number detected in text chunk!")
        return value


class VectorRecordPayload(BaseModel):
    """Output vector payload emitted by Sub-Layer 7B for Layer-08 Vector DB Upsert/Delete."""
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
```

---

### Step 5.3: Sub-Layer 7A — Parent-Header Semantic Context Chunker (`src/context_chunker.py`)

When a customer's dispute history spans multiple sentences or tickets, naive chunking cuts the text in half—causing Chunk #2 to lose which `customer_id`, `customer_tier`, and `Oracle_SCN` it belongs to!

This module implements **Parent-Header Recursive Character Chunking**:
1. Constructs a compact **Parent Entity Header**:
   `[Customer_ID=501 | Name=Aarav Kulkarni | Tier=PLATINUM | City=Pune | KYC=[Aadhaar Redacted] | SCN=9500105]`
2. Splits long context narratives along natural sentence boundaries (`. `, `; `, `\n`) with configurable overlap.
3. Prepends the Parent Entity Header to **every single child chunk**, and attaches a rich **Relational Metadata Dictionary** for **Layer-08 Hybrid Search (`VECTOR_DISTANCE` + SQL `WHERE` filtering)**:

```python
# src/context_chunker.py
from typing import List
from src.models import GoldCustomer360Row, TextChunkPayload


class ParentHeaderContextChunker:
    """
    Sub-Layer 7A: Splits Gold Customer 360 records into self-contained semantic chunks,
    injecting the parent customer/SCN header and filterable metadata into every chunk.
    """

    def __init__(self, max_chunk_chars: int = 420, overlap_chars: int = 50):
        if overlap_chars >= max_chunk_chars:
            raise ValueError("overlap_chars must be strictly less than max_chunk_chars")
        self.max_chunk_chars = max_chunk_chars
        self.overlap_chars = overlap_chars

    @staticmethod
    def build_parent_header(row: GoldCustomer360Row) -> str:
        return (
            f"[Customer_ID={row.customer_id} | Name={row.full_name} | "
            f"Tier={row.customer_tier} | City={row.city} | "
            f"KYC={row.kyc_ref} | SCN={row.latest_commit_scn}] "
        )

    def _split_body_recursively(self, body_text: str, available_body_len: int) -> List[str]:
        """Splits body text cleanly on sentence boundaries with overlap."""
        text = body_text.strip()
        if len(text) <= available_body_len:
            return [text]

        chunks: List[str] = []
        start = 0
        text_len = len(text)

        while start < text_len:
            end = min(start + available_body_len, text_len)
            if end < text_len:
                # Prefer breaking at the last sentence period or semicolon within the window
                sentence_break = max(
                    text.rfind(". ", start, end),
                    text.rfind("; ", start, end),
                    text.rfind(" | ", start, end)
                )
                if sentence_break != -1 and sentence_break > start + (available_body_len // 3):
                    end = sentence_break + 1

            segment = text[start:end].strip()
            if segment:
                chunks.append(segment)

            if end >= text_len:
                break
            start = max(end - self.overlap_chars, start + 1)

        return chunks

    def chunk_gold_row(self, row: GoldCustomer360Row) -> List[TextChunkPayload]:
        header = self.build_parent_header(row)
        available_body_chars = max(self.max_chunk_chars - len(header), 120)

        body_segments = self._split_body_recursively(
            row.ai_context_summary,
            available_body_len=available_body_chars
        )
        total_chunks = len(body_segments)

        base_metadata = {
            "customer_id": row.customer_id,
            "full_name": row.full_name,
            "customer_tier": row.customer_tier,
            "city": row.city,
            "kyc_status": row.kyc_status,
            "kyc_ref": row.kyc_ref,
            "account_id": row.account_id,
            "current_balance_inr": float(row.current_balance_inr),
            "failed_txn_count": row.failed_txn_count,
            "refunded_txn_count": row.refunded_txn_count,
            "latest_txn_id": row.latest_txn_id or "NONE",
            "latest_txn_status": row.latest_txn_status or "N/A",
            "latest_ticket_status": row.latest_ticket_status or "NO_TICKET",
            "latest_commit_scn": row.latest_commit_scn,
            "context_md5_hash": row.context_md5_hash,
        }

        payloads: List[TextChunkPayload] = []
        for idx, segment in enumerate(body_segments):
            full_chunk_text = f"{header}{segment}"
            chunk_metadata = {
                **base_metadata,
                "chunk_index": idx,
                "total_chunks": total_chunks,
            }
            payloads.append(
                TextChunkPayload(
                    chunk_id=f"CUST_{row.customer_id}_CHK_{idx}",
                    customer_id=row.customer_id,
                    chunk_index=idx,
                    total_chunks=total_chunks,
                    latest_commit_scn=row.latest_commit_scn,
                    context_md5_hash=row.context_md5_hash,
                    text_chunk=full_chunk_text,
                    metadata=chunk_metadata,
                )
            )
        return payloads
```

---

### Step 5.4: Incremental MD5 Content-Hash & SCN Gate (`src/incremental_hash_gate.py`)

This module implements **Step 08**. By comparing each customer's `context_md5_hash` and `latest_commit_scn` against a persistent JSON state registry, your embedding pipeline skips unchanged rows in $O(1)$ dictionary lookup time and detects deleted customers automatically:

```python
# src/incremental_hash_gate.py
import os
import json
import logging
from typing import Dict, List, Tuple
from src.models import GoldCustomer360Row, VectorRecordPayload

logger = logging.getLogger("IncrementalHashGate")


class IncrementalMD5StateGate:
    """
    Tracks (context_md5_hash, latest_commit_scn, chunk_count) per customer_id so
    Layer-07 only calls the Embedding Model when a customer's Gold 360 state changes.
    """

    def __init__(self, state_file_path: str):
        self.state_file_path = state_file_path
        self.state: Dict[str, Dict[str, Any]] = self._load_state()

    def _load_state(self) -> Dict[str, dict]:
        if os.path.exists(self.state_file_path):
            with open(self.state_file_path, "r", encoding="utf-8") as f:
                return json.load(f)
        return {}

    def save_state(self):
        os.makedirs(os.path.dirname(self.state_file_path), exist_ok=True)
        with open(self.state_file_path, "w", encoding="utf-8") as f:
            json.dump(self.state, f, indent=2)

    def filter_changed_and_deleted_rows(
        self,
        current_gold_rows: List[GoldCustomer360Row],
        embedding_provider: str,
        embedding_dims: int,
    ) -> Tuple[List[GoldCustomer360Row], List[VectorRecordPayload], int]:
        """
        Returns:
          - changed_rows: Gold rows whose MD5 hash is new or modified (Need Embedding)
          - delete_tombstones: Vector DELETE payloads for customers purged from Gold
          - skipped_count: Count of unchanged rows skipped (Cost Savings!)
        """
        changed_rows: List[GoldCustomer360Row] = []
        delete_tombstones: List[VectorRecordPayload] = []
        skipped_count = 0

        seen_customer_ids = set()

        for row in current_gold_rows:
            cid_key = str(row.customer_id)
            seen_customer_ids.add(cid_key)
            prev_entry = self.state.get(cid_key)

            if (
                prev_entry is not None
                and prev_entry.get("context_md5_hash") == row.context_md5_hash
                and int(prev_entry.get("latest_commit_scn", 0)) >= row.latest_commit_scn
            ):
                skipped_count += 1
                continue

            changed_rows.append(row)

        # Detect any previously indexed customer_id that was deleted from Gold
        for existing_cid, prev_meta in list(self.state.items()):
            if existing_cid not in seen_customer_ids:
                prev_chunks = int(prev_meta.get("chunk_count", 1))
                for idx in range(prev_chunks):
                    delete_tombstones.append(
                        VectorRecordPayload(
                            chunk_id=f"CUST_{existing_cid}_CHK_{idx}",
                            customer_id=int(existing_cid),
                            action="DELETE",
                            latest_commit_scn=int(prev_meta.get("latest_commit_scn", 0)),
                            context_md5_hash=prev_meta.get("context_md5_hash", "DELETED"),
                            embedding_provider=embedding_provider,
                            embedding_dimensions=embedding_dims,
                            text_chunk=None,
                            metadata={"customer_id": int(existing_cid), "action": "DELETE"},
                            embedding_vector=[],
                        )
                    )
                del self.state[existing_cid]

        return changed_rows, delete_tombstones, skipped_count

    def record_synced_customer(self, row: GoldCustomer360Row, chunk_count: int):
        self.state[str(row.customer_id)] = {
            "context_md5_hash": row.context_md5_hash,
            "latest_commit_scn": row.latest_commit_scn,
            "chunk_count": chunk_count,
        }
```

---

### Step 5.5: Sub-Layer 7B — Dual-Provider Vector Embedding Generator (`src/embedding_generator.py`)

Implements **Steps 05 & 06 (`Sub-Layer 7B`)**:
* **Mathematical $L_2$ Normalization:** Every vector $\mathbf{v} \in \mathbb{R}^d$ is normalized via:
  $$\hat{\mathbf{v}} = \frac{\mathbf{v}}{\|\mathbf{v}\|_2} = \frac{\mathbf{v}}{\sqrt{\sum_{i=1}^{d} v_i^2}}$$
  so that $\|\hat{\mathbf{v}}\|_2 = 1.0$, guaranteeing high-speed cosine similarity searches in **Layer-08 (`Oracle 26ai AI Vector Search` & `ChromaDB`)**.
* **Provider 1 (`huggingface`):** Uses `sentence-transformers` locally on CPU (with deterministic SHA-based fallback for ultra-fast offline unit testing).
* **Provider 2 (`gemini`):** Reads the secret API key from `/etc/pipeline/gemini_api.key` (`chmod 600`) and calls Google's `text-embedding-004` in batches with `tenacity` exponential backoff.

```python
# src/embedding_generator.py
import os
import math
import hashlib
import logging
from typing import List
from tenacity import retry, stop_after_attempt, wait_exponential

logger = logging.getLogger("EmbeddingGenerator")


def l2_normalize_vector(vec: List[float]) -> List[float]:
    """Normalizes a float vector to unit length ||v||_2 = 1.0."""
    norm = math.sqrt(sum(x * x for x in vec))
    if norm == 0.0:
        return vec
    return [round(x / norm, 6) for x in vec]


class DualProviderEmbeddingEngine:
    """
    Sub-Layer 7B: Supports both 100% Free Local CPU Embeddings (HuggingFace
    sentence-transformers) and Cloud API Embeddings (Google Gemini Free Tier).
    """

    def __init__(self):
        self.provider = os.getenv("EMBEDDING_PROVIDER", "huggingface").lower()
        self.batch_size = int(os.getenv("EMBEDDING_BATCH_SIZE", "32"))
        self._hf_model = None
        self._gemini_client = None

        if self.provider == "gemini":
            self.model_name = os.getenv("GEMINI_EMBEDDING_MODEL", "text-embedding-004")
            self.dimensions = 768
            self._init_gemini_client()
        else:
            self.model_name = os.getenv(
                "HUGGINGFACE_MODEL_NAME",
                "sentence-transformers/all-MiniLM-L6-v2"
            )
            self.dimensions = 384

    def _init_gemini_client(self):
        """Loads Gemini API key from /etc/pipeline/gemini_api.key (chmod 600) or env."""
        api_key = os.getenv("GEMINI_API_KEY")
        key_file = os.getenv("GEMINI_API_KEY_FILE", "/etc/pipeline/gemini_api.key")

        if not api_key and os.path.exists(key_file):
            with open(key_file, "r", encoding="utf-8") as f:
                api_key = f.read().strip()

        if not api_key:
            raise RuntimeError(
                f"Gemini API key not found in GEMINI_API_KEY or {key_file} (chmod 600)."
            )

        from google import genai
        self._gemini_client = genai.Client(api_key=api_key)
        logger.info("Initialized Google Gemini Embedding Client (%s)", self.model_name)

    def _load_hf_model(self):
        if self._hf_model is None:
            from sentence_transformers import SentenceTransformer
            logger.info("Loading local HuggingFace model '%s' on CPU...", self.model_name)
            self._hf_model = SentenceTransformer(self.model_name)
        return self._hf_model

    @retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=2, max=10))
    def _embed_batch_gemini(self, texts: List[str]) -> List[List[float]]:
        response = self._gemini_client.models.embed_content(
            model=self.model_name,
            contents=texts,
        )
        return [l2_normalize_vector(list(item.values)) for item in response.embeddings]

    def _embed_batch_huggingface(self, texts: List[str]) -> List[List[float]]:
        if os.getenv("FAST_TEST_EMBEDDINGS", "false").lower() == "true":
            # Deterministic unit-normalized 384-dim embeddings for fast CI/CD unit tests
            results = []
            for t in texts:
                digest = hashlib.sha512(t.encode("utf-8")).digest()
                raw = [((digest[i % len(digest)] / 255.0) * 2.0 - 1.0) for i in range(self.dimensions)]
                results.append(l2_normalize_vector(raw))
            return results

        model = self._load_hf_model()
        encoded = model.encode(
            texts,
            batch_size=self.batch_size,
            normalize_embeddings=True,
            show_progress_bar=False,
        )
        return [l2_normalize_vector(vec.tolist()) for vec in encoded]

    def embed_texts(self, texts: List[str]) -> List[List[float]]:
        if not texts:
            return []

        all_vectors: List[List[float]] = []
        for idx in range(0, len(texts), self.batch_size):
            batch = texts[idx : idx + self.batch_size]
            if self.provider == "gemini":
                batch_vecs = self._embed_batch_gemini(batch)
            else:
                batch_vecs = self._embed_batch_huggingface(batch)
            all_vectors.extend(batch_vecs)

        return all_vectors
```

---

### Step 5.6: Master Layer-06-to-Layer-07 Embedding Orchestrator (`src/main_embedding_pipeline.py`)

Connects to your **Layer-06 `gold.gold_customer_360_ai_context` table**, filters for changed rows via `IncrementalMD5StateGate`, chunks text via `ParentHeaderContextChunker`, generates vectors via `DualProviderEmbeddingEngine`, and writes the output batch to `/opt/ai_pipeline/output/layer7_vector_payloads.jsonl` for **Layer-08 (`Oracle 26ai AI Vector Search` & `ChromaDB`)**:

```python
# src/main_embedding_pipeline.py
import os
import json
import logging
import duckdb
from typing import List
from dotenv import load_dotenv

from src.models import GoldCustomer360Row, TextChunkPayload, VectorRecordPayload
from src.context_chunker import ParentHeaderContextChunker
from src.incremental_hash_gate import IncrementalMD5StateGate
from src.embedding_generator import DualProviderEmbeddingEngine

load_dotenv()

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | [LAYER7-EMBEDDING-PIPELINE] %(message)s"
)
logger = logging.getLogger("Layer7MainPipeline")


def fetch_gold_customer_360_rows(duckdb_path: str) -> List[GoldCustomer360Row]:
    """Reads the latest Gold Customer 360 AI Context table produced by Layer-06 dbt."""
    conn = duckdb.connect(duckdb_path, read_only=True)
    query = """
        SELECT
            customer_id, full_name, customer_tier, city, kyc_status, kyc_ref,
            masked_pan, pan_token_sha256, masked_phone, account_id, account_type,
            CAST(current_balance_inr AS DOUBLE) AS current_balance_inr,
            total_txn_count, failed_txn_count, refunded_txn_count,
            CAST(lifetime_upi_volume_inr AS DOUBLE) AS lifetime_upi_volume_inr,
            latest_txn_id, latest_txn_status,
            CAST(COALESCE(latest_txn_amount_inr, 0.0) AS DOUBLE) AS latest_txn_amount_inr,
            latest_ticket_status, latest_support_notes,
            latest_commit_scn, ai_context_summary, context_md5_hash
        FROM gold.gold_customer_360_ai_context
        ORDER BY customer_id
    """
    cursor = conn.execute(query)
    cols = [desc[0] for desc in cursor.description]
    rows = [GoldCustomer360Row(**dict(zip(cols, r))) for r in cursor.fetchall()]
    conn.close()
    return rows


def run_layer7_pipeline() -> List[VectorRecordPayload]:
    duckdb_path = os.getenv(
        "DUCKDB_LAKEHOUSE_PATH",
        "/opt/ai_pipeline/data/finstream_lakehouse.duckdb"
    )
    state_path = os.getenv(
        "VECTOR_STATE_REGISTRY_PATH",
        "/opt/ai_pipeline/output/vector_sync_state.json"
    )
    output_jsonl_path = os.getenv(
        "VECTOR_BATCH_OUTPUT_PATH",
        "/opt/ai_pipeline/output/layer7_vector_payloads.jsonl"
    )
    max_chunk_chars = int(os.getenv("MAX_CHUNK_CHARS", "420"))
    overlap_chars = int(os.getenv("CHUNK_OVERLAP_CHARS", "50"))

    # 1. Initialize Layer-07 Components
    chunker = ParentHeaderContextChunker(
        max_chunk_chars=max_chunk_chars,
        overlap_chars=overlap_chars
    )
    embedder = DualProviderEmbeddingEngine()
    hash_gate = IncrementalMD5StateGate(state_file_path=state_path)

    # 2. Fetch Gold Customer 360 Rows from Layer-06
    gold_rows = fetch_gold_customer_360_rows(duckdb_path)
    logger.info("Read %d customer rows from Layer-06 Gold table.", len(gold_rows))

    # 3. Filter via Incremental MD5 Content-Hash Gate (Step 08)
    changed_rows, delete_tombstones, skipped_count = hash_gate.filter_changed_and_deleted_rows(
        current_gold_rows=gold_rows,
        embedding_provider=embedder.provider,
        embedding_dims=embedder.dimensions,
    )
    logger.info(
        "MD5 Incremental Gate Summary -> Changed/New=%d | Unchanged (Skipped)=%d | Deleted=%d",
        len(changed_rows), skipped_count, len(delete_tombstones)
    )

    # 4. Sub-Layer 7A: Chunk Changed Rows & Validate Pre-Embedding PII Guardrail
    all_chunks: List[TextChunkPayload] = []
    chunks_per_customer = {}
    for row in changed_rows:
        row_chunks = chunker.chunk_gold_row(row)
        chunks_per_customer[row.customer_id] = (row, len(row_chunks))
        all_chunks.extend(row_chunks)

    # 5. Sub-Layer 7B: Generate Unit-Normalized Vector Embeddings in Batches
    texts_to_embed = [c.text_chunk for c in all_chunks]
    vectors = embedder.embed_texts(texts_to_embed)

    output_records: List[VectorRecordPayload] = list(delete_tombstones)
    for chunk_payload, vector_floats in zip(all_chunks, vectors):
        output_records.append(
            VectorRecordPayload(
                chunk_id=chunk_payload.chunk_id,
                customer_id=chunk_payload.customer_id,
                action="UPSERT",
                latest_commit_scn=chunk_payload.latest_commit_scn,
                context_md5_hash=chunk_payload.context_md5_hash,
                embedding_provider=embedder.provider,
                embedding_dimensions=embedder.dimensions,
                text_chunk=chunk_payload.text_chunk,
                metadata=chunk_payload.metadata,
                embedding_vector=vector_floats,
            )
        )

    # 6. Persist Updated State Registry & Write Vector Batch Output for Layer-08
    for _, (row, c_count) in chunks_per_customer.items():
        hash_gate.record_synced_customer(row, c_count)
    hash_gate.save_state()

    os.makedirs(os.path.dirname(output_jsonl_path), exist_ok=True)
    with open(output_jsonl_path, "w", encoding="utf-8") as f:
        for rec in output_records:
            f.write(rec.model_dump_json() + "\n")

    logger.info(
        "Successfully emitted %d Vector Payloads (Dim=%d, Provider=%s) to %s",
        len(output_records), embedder.dimensions, embedder.provider, output_jsonl_path
    )
    return output_records


if __name__ == "__main__":
    run_layer7_pipeline()
```

---

### Step 5.7: Enterprise Bonus — Oracle GoldenGate 26ai Native Vector Handler Config (`config/ogg_26ai_vector_handler.props`)

Demonstrates **Step 07** of your syllabus: how Oracle GoldenGate 23ai/26ai Big Data / Microservices can also generate vector embeddings directly in flight as an alternative to the Lakehouse batch/micro-batch pattern:

```properties
# config/ogg_26ai_vector_handler.props
# Enterprise Reference: Oracle GoldenGate 23ai/26ai Embedded AI Vector Handler
gg.handlerlist=vectorhandler
gg.handler.vectorhandler.type=ora26ai_vector
gg.handler.vectorhandler.modelProvider=ONNX_LOCAL
gg.handler.vectorhandler.modelName=all-MiniLM-L6-v2
gg.handler.vectorhandler.vectorDimension=384
gg.handler.vectorhandler.sourceTextColumns=SUPPORT_NOTES,ISSUE_CATEGORY
gg.handler.vectorhandler.targetVectorColumn=SUPPORT_NOTE_EMBEDDING
gg.handler.vectorhandler.normalizeVectors=true
```

---

### Step 5.8: Automated Pytest Suite (`tests/test_chunker_pii_and_embeddings.py`)

Verifies your **Parent-Header Chunker (`Sub-Layer 7A`)**, **Pre-Embedding PII Guardrail (`Step 04`)**, **Incremental MD5 Content-Hash Gate (`Step 08`)**, and **$L_2$-Normalized Vector Embeddings (`Sub-Layer 7B`)**:

```python
# tests/test_chunker_pii_and_embeddings.py
import math
import pytest
from pydantic import ValidationError

from src.models import GoldCustomer360Row, TextChunkPayload
from src.context_chunker import ParentHeaderContextChunker
from src.incremental_hash_gate import IncrementalMD5StateGate
from src.embedding_generator import DualProviderEmbeddingEngine


def make_sample_gold_row(scn: int = 9500105, md5_hash: str = "4e9a81d7b3c9021f") -> GoldCustomer360Row:
    return GoldCustomer360Row(
        customer_id=501,
        full_name="Aarav Kulkarni",
        customer_tier="PLATINUM",
        city="Pune",
        kyc_status="VERIFIED",
        kyc_ref="[Aadhaar Redacted]",
        masked_pan="AB*****34F",
        pan_token_sha256="8f434346648f6b96df89dda901c5176b10a6d83961dd3c1ac88b59b2dc327aa4",
        masked_phone="+91-******2233",
        account_id="ACC-IND-000501",
        account_type="SAVINGS",
        current_balance_inr=145000.0,
        total_txn_count=2,
        failed_txn_count=0,
        refunded_txn_count=1,
        lifetime_upi_volume_inr=19500.0,
        latest_txn_id="TXN-901",
        latest_txn_status="REFUNDED",
        latest_txn_amount_inr=15000.0,
        latest_ticket_status="RESOLVED",
        latest_support_notes="Verified KYC [Aadhaar Redacted] and PAN [PAN Redacted]. Auto-refunded.",
        latest_commit_scn=scn,
        ai_context_summary=(
            "Customer Profile: ID=501 | Name=Aarav Kulkarni | Tier=PLATINUM | City=Pune | "
            "KYC=[Aadhaar Redacted]. Account Summary: Account=ACC-IND-000501 | Current Balance INR=145000.00. "
            "Latest UPI Event: TxnID=TXN-901 | Status=REFUNDED | Amount INR=15000.00 | Oracle Commit SCN=9500105. "
            "Support & Dispute Context: Verified KYC [Aadhaar Redacted] and PAN [PAN Redacted]. "
            "INR 15000 auto-refunded to ACC-IND-000501."
        ),
        context_md5_hash=md5_hash,
    )


def test_parent_header_chunking_injects_header_and_metadata():
    row = make_sample_gold_row()
    chunker = ParentHeaderContextChunker(max_chunk_chars=260, overlap_chars=30)
    chunks = chunker.chunk_gold_row(row)

    assert len(chunks) >= 2, "Long context should split into multiple parent-header chunks"
    for idx, c in enumerate(chunks):
        assert c.chunk_id == f"CUST_501_CHK_{idx}"
        assert c.text_chunk.startswith("[Customer_ID=501 | Name=Aarav Kulkarni | Tier=PLATINUM")
        assert "[Aadhaar Redacted]" in c.text_chunk
        assert c.metadata["customer_id"] == 501
        assert c.metadata["latest_commit_scn"] == 9500105


def test_pre_embedding_pii_gate_blocks_unmasked_aadhaar_or_pan():
    with pytest.raises(ValidationError):
        TextChunkPayload(
            chunk_id="CUST_501_CHK_0",
            customer_id=501,
            chunk_index=0,
            total_chunks=1,
            latest_commit_scn=9500105,
            context_md5_hash="bad_hash",
            text_chunk="Customer [Aadhaar Redacted] leaked raw PAN ABCDE1234F in text!",
            metadata={"customer_id": 501},
        )


def test_incremental_md5_gate_skips_unchanged_and_detects_deletes(tmp_path):
    state_file = str(tmp_path / "vector_state.json")
    gate = IncrementalMD5StateGate(state_file_path=state_file)
    row_501 = make_sample_gold_row(scn=9500105, md5_hash="hash_v1")

    # Run 1: New customer 501 -> Must be marked as changed
    changed, deletes, skipped = gate.filter_changed_and_deleted_rows([row_501], "huggingface", 384)
    assert len(changed) == 1 and skipped == 0 and len(deletes) == 0
    gate.record_synced_customer(row_501, chunk_count=2)
    gate.save_state()

    # Run 2: Identical MD5 & SCN -> Must be skipped!
    changed_2, deletes_2, skipped_2 = gate.filter_changed_and_deleted_rows([row_501], "huggingface", 384)
    assert len(changed_2) == 0 and skipped_2 == 1 and len(deletes_2) == 0

    # Run 3: Customer 501 removed from Gold -> Must emit 2 DELETE tombstones for Layer-08!
    changed_3, deletes_3, _ = gate.filter_changed_and_deleted_rows([], "huggingface", 384)
    assert len(changed_3) == 0
    assert len(deletes_3) == 2
    assert all(d.action == "DELETE" for d in deletes_3)


def test_l2_normalized_vector_generation(monkeypatch):
    monkeypatch.setenv("EMBEDDING_PROVIDER", "huggingface")
    monkeypatch.setenv("FAST_TEST_EMBEDDINGS", "true")
    engine = DualProviderEmbeddingEngine()

    vecs = engine.embed_texts(["Customer 501 [Aadhaar Redacted] refunded INR 15000."])
    assert len(vecs) == 1
    assert len(vecs[0]) == 384
    norm = math.sqrt(sum(v * v for v in vecs[0]))
    assert math.isclose(norm, 1.0, rel_tol=1e-4), "Embedding vector must be unit L2 normalized!"
```

---

### Step 5.9: Linux Cron Script, Dockerfile & Docker Compose (`scripts/`, `Dockerfile`, `docker-compose.yml`)

#### File 1: `scripts/run_embedding_sync.sh` (Layer-0A Linux Permissions & Cron Integration)
Applies your **Layer-0A Linux file system, octal permission, and cron operational standards**:
* Installed under `/opt/ai_pipeline/scripts/run_embedding_sync.sh` with **`chmod 750`** (`rwxr-x---`: Owner `data_eng` can read/write/execute, Group `analytics` can read/execute, Others have zero access).
* Reads secret API credentials from `/etc/pipeline/gemini_api.key` secured with **`chmod 600`** (`rw-------`).
* Scheduled via `crontab` every 15 minutes on weekdays (`*/15 * * * 1-5`) and logs both `stdout` and `stderr` to `/var/log/ai_embedding_sync.log`:

```bash
#!/usr/bin/env bash
# ==============================================================================
# Script Path : /opt/ai_pipeline/scripts/run_embedding_sync.sh
# Permissions : chmod 750 /opt/ai_pipeline/scripts/run_embedding_sync.sh
# API Key     : chmod 600 /etc/pipeline/gemini_api.key
# Crontab     : */15 * * * 1-5 /opt/ai_pipeline/scripts/run_embedding_sync.sh >> /var/log/ai_embedding_sync.log 2>&1
# ==============================================================================

set -euo pipefail

TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
echo "[${TIMESTAMP}] === STARTING LAYER-07 INCREMENTAL AI VECTOR EMBEDDING SYNC ==="

if [[ -f "/etc/pipeline/gemini_api.key" ]]; then
    export GEMINI_API_KEY_FILE="/etc/pipeline/gemini_api.key"
fi

cd /opt/ai_pipeline
python -m src.main_embedding_pipeline

echo "[$(date -u +"%Y-%m-%dT%H:%M:%SZ")] === LAYER-07 VECTOR EMBEDDING SYNC COMPLETED ==="
```

#### File 2: `requirements.txt`
```text
sentence-transformers==3.2.1
google-genai==0.3.0
duckdb==1.1.2
pydantic==2.9.2
tenacity==9.0.0
python-dotenv==1.0.1
pytest==8.3.3
```

#### File 3: `Dockerfile`
```dockerfile
FROM python:3.12-slim

# Organize under /opt/ai_pipeline, /etc/pipeline, and /var/log per Linux standard
RUN mkdir -p /opt/ai_pipeline/src /opt/ai_pipeline/scripts /opt/ai_pipeline/data \
    /opt/ai_pipeline/output /etc/pipeline /var/log

COPY requirements.txt /opt/ai_pipeline/
RUN pip install --no-cache-dir --extra-index-url https://download.pytorch.org/whl/cpu \
    -r /opt/ai_pipeline/requirements.txt

COPY src/ /opt/ai_pipeline/src/
COPY scripts/ /opt/ai_pipeline/scripts/
COPY tests/ /opt/ai_pipeline/tests/

# Apply strict octal permissions: 750 on executable script
RUN chmod 750 /opt/ai_pipeline/scripts/run_embedding_sync.sh

WORKDIR /opt/ai_pipeline
CMD ["/opt/ai_pipeline/scripts/run_embedding_sync.sh"]
```

#### File 4: `docker-compose.yml`
```yaml
# docker-compose.yml
services:
  finstream-layer7-embedding-engine:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: finstream-layer7-embedding-engine
    hostname: finstream-layer7-embedding-engine
    env_file:
      - .env
    volumes:
      - ../finstream-layer6-dbt-medallion-lakehouse/data:/opt/ai_pipeline/data:ro
      - ./output:/opt/ai_pipeline/output
      - ./logs:/var/log
    mem_limit: 2g
    networks:
      - finstream-net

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
chmod 750 scripts/run_embedding_sync.sh
```

### 2. Run the Automated Unit Test Suite (`pytest`)
Verify that Parent-Header chunking, Pre-Embedding PII blocking, MD5 incremental gating, and $L_2$-normalized vector generation pass 100%:
```bash
pytest tests/test_chunker_pii_and_embeddings.py -v
```

### 3. Run the Layer-07 Embedding Pipeline Against Layer-06 Gold Data
```bash
docker compose up --build
```

**Expected Console Output (First Run vs. Second Incremental Run):**
```text
2026-10-24 10:15:01 | INFO | [LAYER7-EMBEDDING-PIPELINE] Read 3 customer rows from Layer-06 Gold table.
2026-10-24 10:15:01 | INFO | [LAYER7-EMBEDDING-PIPELINE] MD5 Incremental Gate Summary -> Changed/New=3 | Unchanged (Skipped)=0 | Deleted=0
2026-10-24 10:15:03 | INFO | [LAYER7-EMBEDDING-PIPELINE] Successfully emitted 3 Vector Payloads (Dim=384, Provider=huggingface) to /opt/ai_pipeline/output/layer7_vector_payloads.jsonl
```
If you run `docker compose up` a second time without any new GoldenGate/Debezium updates in Gold:
```text
2026-10-24 10:15:15 | INFO | [LAYER7-EMBEDDING-PIPELINE] MD5 Incremental Gate Summary -> Changed/New=0 | Unchanged (Skipped)=3 | Deleted=0
```

### 4. Inspect the Generated Vector Payload JSONL File
```bash
head -n 1 output/layer7_vector_payloads.jsonl | jq '{chunk_id, customer_id, action, latest_commit_scn, embedding_dimensions, text_chunk, vector_sample: .embedding_vector[:5]}'
```
**Expected Output:**
```json
{
  "chunk_id": "CUST_501_CHK_0",
  "customer_id": 501,
  "action": "UPSERT",
  "latest_commit_scn": 9500105,
  "embedding_dimensions": 384,
  "text_chunk": "[Customer_ID=501 | Name=Aarav Kulkarni | Tier=PLATINUM | City=Pune | KYC=[Aadhaar Redacted] | SCN=9500105] Customer Profile: ID=501 | Name=Aarav Kulkarni | Tier=PLATINUM | City=Pune | KYC=[Aadhaar Redacted]...",
  "vector_sample": [0.041821, -0.019402, 0.088124, -0.05319, 0.012941]
}
```

---

## 🔄 7. How This Capstone Connects to Layer-08 (`Oracle 26ai AI Vector Search & ChromaDB/Pinecone`)

Look at how `output/layer7_vector_payloads.jsonl` sets up **Layer-08 (`Vector Database & Hybrid Search Indexing`)**:
1. **Atomic CDC Vector Lifecycle Sync (`Sub-Layer 8A`):** Every record emitted by Layer-07 carries `action: "UPSERT"` or `action: "DELETE"` plus `latest_commit_scn` and `context_md5_hash`—allowing **Oracle 26ai AI Vector Search (`VECTOR(384, FLOAT32)`)** and **ChromaDB/Pinecone** to update modified customer vectors and purge deleted customer vectors in real time!
2. **Pre-Attached Relational Metadata (`Sub-Layer 8B`):** Every vector payload includes `metadata` (`customer_id`, `customer_tier`, `city`, `current_balance_inr`, `latest_txn_status`, `latest_commit_scn`), enabling **Layer-08 Hybrid Search** to filter by SQL predicates (`WHERE customer_tier = 'PLATINUM' AND city = 'Pune'`) while ranking by Cosine Similarity (`VECTOR_DISTANCE`).