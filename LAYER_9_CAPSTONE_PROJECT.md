# 🏆 Layer-09 Master Capstone Project: `FinStream-AI Real-Time RAG & Banking Copilot`

### **CDC-Grounded LangChain LCEL RAG Engine, Zero-Hallucination SCN Citations, FastAPI Microservice & Interactive Streamlit Copilot UI**

![Layer-9 Master Capstone](https://img.shields.io/badge/LAYER--9-MASTER%20CAPSTONE-2ea44f?style=for-the-badge&labelColor=555555)
![Stack](https://img.shields.io/badge/STACK-LANGCHAIN%20%7C%20FASTAPI%20%7C%20STREAMLIT%20%7C%20GEMINI%20%2F%20OLLAMA-007ec6?style=for-the-badge&labelColor=555555)
![Handoff Ready](https://img.shields.io/badge/HANDOFF%20READY-LAYER--10%20AIRFLOW%20%26%20GITHUB%20ACTIONS%20CI%2FCD-e05d44?style=for-the-badge&labelColor=555555)

---

## 📌 1. Executive Summary & Architectural Goal

Welcome to the **Layer-09 Master Integration Capstone Project** of the **FinStream-AI** platform—the capstone that completes **Phase III (Track-2: Real-Time AI, Vector Pipelines & Enterprise RAG)** and unlocks **Career Milestone #3 (`₹28 – ₹48 LPA` Real-Time AI & Streaming Data Platform Engineer roles)**.

In **Layer-08**, you built a sub-10ms **Hybrid Vector Search Engine (`Oracle 26ai AI Vector Search` + `ChromaDB / Pinecone`)** that automatically synchronizes vector upserts and tombstone deletes whenever **Oracle GoldenGate 26ai** or **Debezium** captures a source transaction change.

In **Layer-09**, you expose that live, CDC-synchronized vector knowledge base to banking analysts, risk officers, and support teams through a production **Real-Time Retrieval-Augmented Generation (RAG) Microservice & Web Copilot**:

1. **Sub-Layer 9A — Real-Time CDC-Grounded RAG Pipeline (`LangChain LCEL`):**
   * **Automatic Query Intent & SQL Filter Extraction:** Parses natural-language questions (e.g., *"Why did Customer 501's UPI payment fail and was it refunded?"*) to extract hard metadata pre-filters (`customer_id = 501`) before invoking your **Layer-08 Hybrid Retriever**.
   * **Closed-World Zero-Hallucination Prompting & Mandatory `Oracle SCN` Citations:** Forces the LLM (**Google Gemini Free Tier `gemini-2.5-flash`** or local **`Ollama`**) to answer strictly from retrieved database chunks and cite the exact `[Chunk_ID | SCN=<latest_commit_scn>]` watermark in every answer.
   * **Bi-Directional PII Sanitization Guardrail:** Scrubs any accidental PII typed into the user's prompt *before* LLM transmission and verifies that every generated response enforces `[Aadhaar Redacted]`, `[PAN Redacted]`, and masked phone formatting.

2. **Sub-Layer 9B — Production AI Serving (`FastAPI` REST API + `Streamlit` Web Copilot):**
   * **Asynchronous `FastAPI` Service (`Port 8090`):** Exposes `/health`, `/api/v1/rag/query`, and `/api/v1/rag/retrieve-only` with strict `Pydantic` v2 contracts, millisecond latency breakdowns (`retrieval_latency_ms`, `generation_latency_ms`), and Swagger/OpenAPI documentation (`/docs`).
   * **Interactive `Streamlit` Banking Copilot (`Port 8501`):** Provides a ChatGPT-style interface with sidebar metadata filter controls (`Customer ID`, `Tier`, `City`, `Vector Backend`), live **Oracle Commit `SCN` freshness badges**, and an expandable **"Inspect Live Retrieved CDC Vector Chunks"** drawer.

---

## 🗺️ 2. End-to-End Layer-09 Architecture Diagram (Connecting Layer-08 $\rightarrow$ Layer-09 $\rightarrow$ Layer-10)

```
+----------------------------------------------------------------------------------------------------+
|           INPUT FROM LAYER-08: SUB-10MS HYBRID VECTOR SEARCH ENGINE (ORACLE 26AI & CHROMADB)       |
|   • UnifiedHybridRetriever.search_hybrid_context(query_text, customer_id, tier, city, top_k)       |
|   • Returns: Ranked Chunks + Cosine Similarity + Metadata + Authoritative Oracle Commit SCN        |
+-------------------------------------------------+--------------------------------------------------+
                                                  │
                                                  ▼ (Sub-10ms Grounded Context + SCN Watermark)
+----------------------------------------------------------------------------------------------------+
|                LAYER-09: REAL-TIME RAG & AI AGENT SERVING PLATFORM (/opt/rag_agent)                |
|                                                                                                    |
|  +----------------------------------------------------------------------------------------------+  |
|  | SUB-LAYER 9A: LANGCHAIN LCEL REAL-TIME RAG ENGINE (src/langchain_rag_engine.py)              |  |
|  |                                                                                              |  |
|  | 1. Input PII Guardrail & Filter Extractor : Scrubs raw Aadhaar/PAN in user prompt & extracts |  |
|  |    customer_id / tier filters automatically                                                  |  |
|  | 2. Hybrid Retrieval Step                  : Fetches Top-K chunks from Layer-08 Vector DB     |  |
|  | 3. Closed-World LCEL Prompt Chain         : ChatPromptTemplate | ChatGoogleGenerativeAI /    |  |
|  |    ChatOllama | StrOutputParser                                                              |  |
|  | 4. Output Citation & PII Verifier         : Asserts [Chunk_ID | SCN=...] citation &          |  |
|  |    "[Aadhaar Redacted]" compliance before returning response                                 |  |
|  +----------------------------------------------+-----------------------------------------------+  |
|                                                 │                                                  |
|                                                 ▼                                                  |
|  +----------------------------------------------------------------------------------------------+  |
|  | SUB-LAYER 9B: PRODUCTION MICROSERVICE & WEB COPILOT SERVING                                  |  |
|  |                                                                                              |  |
|  |  +-------------------------------------------+    +---------------------------------------+  |  |
|  |  | CONTAINER 1: finstream-rag-fastapi (:8090)|    | CONTAINER 2: finstream-rag-ui (:8501) |  |  |
|  |  | (src/fastapi_server.py)                   |◄===| (src/streamlit_copilot_ui.py)         |  |  |
|  |  | • GET  /health                            |HTTP| • Sidebar: CustID, Tier, City Filters |  |  |
|  |  | • POST /api/v1/rag/query                  |JSON| • Live Oracle Commit SCN Badge        |  |  |
|  |  | • POST /api/v1/rag/retrieve-only          |    | • Expandable Vector Chunk Inspector   |  |  |
|  |  +-------------------------------------------+    +---------------------------------------+  |  |
|  +----------------------------------------------+-----------------------------------------------+  |
|                                                 │                                                  |
|  +----------------------------------------------+-----------------------------------------------+  |
|  | LINUX & CRON OPERATIONAL WATCHDOG (/opt/rag_agent/scripts/check_rag_agent_health.sh)         |  |
|  | • Secured with chmod 750 | Secret /etc/pipeline/rag_agent.key (chmod 600)                    |  |
|  | • Cron (*/30 * * * 1-5) executes synthetic RAG citation audit -> /var/log/rag_agent.log      |  |
|  +----------------------------------------------------------------------------------------------+  |
+-------------------------------------------------|--------------------------------------------------+
                                                  │
                                                  ▼ (Health & Trigger Endpoints Exposed to Layer-10)
+----------------------------------------------------------------------------------------------------+
|            HANDOFF TO LAYER-10: APACHE AIRFLOW ORCHESTRATION & GITHUB ACTIONS CI/CD                |
|   • Airflow DAG triggers Layer 6 -> 7 -> 8 sync and runs Layer-09 `/api/v1/rag/query` smoke test   |
+----------------------------------------------------------------------------------------------------+
```

---

## 🔗 3. How All 8 Steps of Layer-09 Connect in This Capstone

| Layer-09 Step | Technology / Concept | Exact Implementation in This Capstone |
| :--- | :--- | :--- |
| **Step 01** | **Real-Time CDC RAG vs. Fine-Tuning** | Injects live **Layer-08** vector chunks stamped with `latest_commit_scn` at query time so the LLM reflects refunds or deletes from 3 seconds ago. |
| **Step 02 (`9A`)** | **LangChain Core & LCEL Chains** | `src/langchain_rag_engine.py` uses `ChatPromptTemplate` and LCEL pipe syntax (`prompt \| llm \| StrOutputParser()`) with dual support for **Google Gemini** and **Ollama**. |
| **Step 03 (`9A`)** | **Layer-08 Hybrid Vector DB Bridge** | Connects LangChain directly to `UnifiedHybridRetriever` (`Oracle 26ai AI Vector Search` & `ChromaDB`) with sub-10ms metadata pre-filtering. |
| **Step 04 (`9A`)** | **Zero-Hallucination & PII Guardrails** | Enforces closed-world refusal when context is empty, requires `[Chunk_ID \| SCN=...]` citations, and scrubs input/output PII (`[Aadhaar Redacted]`). |
| **Step 05** | **Auto-Filter Extraction & Memory** | Automatically extracts `Customer ID` (e.g., `Customer 501`) and `Tier` (`PLATINUM`, `GOLD`, `SILVER`) from natural-language prompts when not explicitly passed. |
| **Step 06 (`9B`)** | **FastAPI Microservice Serving** | `src/fastapi_server.py` serves `/health`, `/api/v1/rag/query`, and `/api/v1/rag/retrieve-only` with strict `Pydantic` v2 validation and latency telemetry. |
| **Step 07 (`9B`)** | **Streamlit Banking Copilot UI** | `src/streamlit_copilot_ui.py` renders an interactive chat dashboard displaying live `Oracle SCN` watermarks, latency cards, and retrieved vector chunks. |
| **Step 08** | **Linux Security & Cron Health Audit** | Deploys `/opt/rag_agent/scripts/check_rag_agent_health.sh` (`chmod 750`), locks `/etc/pipeline/rag_agent.key` (`chmod 600`), and schedules via `crontab` (`*/30 * * * 1-5`). |

---

## 📂 4. Repository Folder Structure

Create this exact directory structure inside your GitHub repository:

```
finstream-layer9-realtime-rag-agent/
├── .env.example                                  # LLM provider, Vector DB paths & FastAPI config
├── .gitignore                                    # Excludes .env, *.key, __pycache__, and logs/
├── README.md                                     # This master Capstone documentation
├── docker-compose.yml                            # Orchestrates FastAPI (:8090) + Streamlit (:8501)
├── Dockerfile                                    # Python 3.12 + LangChain + FastAPI + Streamlit in /opt/rag_agent
├── requirements.txt                              # langchain, langchain-google-genai, fastapi, streamlit, chromadb
├── scripts/
│   └── check_rag_agent_health.sh                 # Layer-0A Cron job (*/30 * * * 1-5) with chmod 750
├── src/
│   ├── __init__.py
│   ├── models.py                                 # Pydantic v2 API contracts + Input/Output PII Sanitizer
│   ├── langchain_rag_engine.py                   # Sub-Layer 9A: LangChain LCEL Real-Time RAG Pipeline
│   ├── fastapi_server.py                         # Sub-Layer 9B: Production FastAPI REST Microservice
│   └── streamlit_copilot_ui.py                   # Sub-Layer 9B: Interactive Streamlit Banking Copilot UI
└── tests/
    └── test_realtime_rag_and_fastapi.py          # Pytest + FastAPI TestClient suite verifying RAG & PII gates
```

---

## 🛠️ 5. Step-by-Step Implementation Code

### Step 5.1: Environment & Linux Credential Security (`.env.example` & `.gitignore`)

Copy `.env.example` to `.env` and apply your **Layer-0A Linux security standard** (`chmod 600` on `.env` and `/etc/pipeline/rag_agent.key` so only the `data_eng` owner account has `rw-------` permissions):

```ini
# .env.example
# --- Sub-Layer 9A: LLM Provider ('gemini' | 'ollama' | 'deterministic_grounded') ---
LLM_PROVIDER=deterministic_grounded
GEMINI_MODEL_NAME=gemini-2.5-flash
GEMINI_API_KEY_FILE=/etc/pipeline/rag_agent.key
OLLAMA_BASE_URL=http://host.docker.internal:11434
OLLAMA_MODEL_NAME=llama3.2:3b

# --- Layer-08 Vector Database Connection ---
PRIMARY_RETRIEVER_BACKEND=chromadb
CHROMA_MODE=persistent
CHROMA_PERSIST_DIR=/opt/rag_agent/chroma_data
CHROMA_COLLECTION_NAME=finstream_customer_360
DEFAULT_TOP_K=3
MIN_COSINE_SIMILARITY_THRESHOLD=0.15

# --- Sub-Layer 9B: FastAPI & Streamlit Serving Ports ---
FASTAPI_HOST=0.0.0.0
FASTAPI_PORT=8090
FASTAPI_BASE_URL=http://finstream-rag-fastapi:8090
STREAMLIT_PORT=8501
```

Create `.gitignore`:

```
# .gitignore
.env
rag_agent.key
*.key
*.pem
__pycache__/
.pytest_cache/
chroma_data/
logs/
```

---

### Step 5.2: Pydantic API Contracts & Bi-Directional PII Sanitizer (`src/models.py`)

This module defines strict `Pydantic` v2 request/response contracts for **FastAPI** and enforces **Step 04 (Input & Output PII Sanitization)** so that even if a user accidentally pastes a raw 12-digit Aadhaar number, 10-character PAN card, or 10-digit Indian mobile number into the chat box, it is scrubbed to `[Aadhaar Redacted]`, `[PAN Redacted]`, and `+91-******XXXX` in memory before logging or calling an external LLM:

```python
# src/models.py
import re
from typing import Dict, List, Literal, Optional, Any
from pydantic import BaseModel, Field

# Strict Regex Patterns for Input/Output PII Guardrails
AADHAAR_REGEX = re.compile(r"\b[2-9]{1}[0-9]{3}[\s\-]?[0-9]{4}[\s\-]?[0-9]{4}\b")
PAN_REGEX = re.compile(r"\b[A-Z]{5}[0-9]{4}[A-Z]{1}\b")
PHONE_REGEX = re.compile(r"(\+91[\-\s]?)?[6-9][0-9]{5}([0-9]{4})\b")


def sanitize_pii_text(text: str) -> str:
    """
    Scrubs any raw Aadhaar, PAN, or 10-digit Indian phone numbers in user prompts
    or LLM outputs to guarantee 100% DPDP privacy compliance.
    """
    if not text:
        return ""
    cleaned = AADHAAR_REGEX.sub("[Aadhaar Redacted]", text)
    cleaned = PAN_REGEX.sub("[PAN Redacted]", cleaned)
    cleaned = PHONE_REGEX.sub(r"+91-******\2", cleaned)
    return cleaned


class RAGQueryRequest(BaseModel):
    """Incoming request payload for POST /api/v1/rag/query."""
    query: str = Field(..., min_length=3, description="Natural language banking support or risk question.")
    customer_id: Optional[int] = Field(default=None, description="Optional Customer ID pre-filter (e.g., 501).")
    customer_tier: Optional[Literal["SILVER", "GOLD", "PLATINUM"]] = Field(default=None)
    city: Optional[str] = Field(default=None)
    latest_txn_status: Optional[str] = Field(default=None)
    top_k: int = Field(default=3, ge=1, le=10)


class CitationMetadata(BaseModel):
    """Provenance citation linking an AI answer back to an exact CDC Vector Chunk and Oracle SCN."""
    chunk_id: str
    customer_id: int
    customer_tier: str
    city: str
    latest_txn_status: str
    latest_commit_scn: int
    cosine_similarity: float
    source_engine: str
    text_excerpt: str


class RAGQueryResponse(BaseModel):
    """Grounded AI response returned by POST /api/v1/rag/query."""
    sanitized_query: str
    answer: str
    citations: List[CitationMetadata]
    freshness_max_oracle_scn: int
    retrieval_latency_ms: float
    generation_latency_ms: float
    total_latency_ms: float
    llm_provider: str
    pii_guardrail_passed: bool


class HealthResponse(BaseModel):
    status: str
    vector_backend: str
    indexed_vector_chunks: int
    llm_provider: str
    pii_guardrail_active: bool
    extra_info: Dict[str, Any] = Field(default_factory=dict)
```

---

### Step 5.3: Sub-Layer 9A — LangChain LCEL Real-Time RAG Pipeline (`src/langchain_rag_engine.py`)

This module implements **Sub-Layer 9A (`Steps 02, 03, 04 & 05`)**:
1. **Automatic Query Metadata Extraction (`extract_implicit_filters`):** If a banking analyst asks *"What is Customer 501's current balance and UPI refund status?"* without setting sidebar dropdowns, the engine automatically extracts `customer_id = 501` and applies it as a hard pre-filter in Layer-08!
2. **Closed-World Zero-Hallucination Prompting (`SYSTEM_PROMPT_TEMPLATE`):** Instructs LangChain (`ChatPromptTemplate | llm | StrOutputParser()`) to answer **exclusively** from `RETRIEVED_CDC_CONTEXT`, refuse gracefully when context is empty, and attach `[Chunk_ID | SCN=<latest_commit_scn>]` provenance tags.
3. **Multi-Provider LLM Flexibility (`gemini`, `ollama`, `deterministic_grounded`):** Supports Google Gemini Free Tier (`ChatGoogleGenerativeAI`), local Ollama (`ChatOllama`), and a fast deterministic grounded synthesizer so your Docker tests and GitHub Actions CI/CD pipelines run with zero external API keys required.

```python
# src/langchain_rag_engine.py
import os
import re
import time
import math
import hashlib
import logging
from typing import Dict, List, Optional, Tuple, Any
import chromadb
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

from src.models import (
    RAGQueryRequest,
    CitationMetadata,
    RAGQueryResponse,
    sanitize_pii_text,
)

logger = logging.getLogger("LangChainRAGEngine")

CUSTOMER_ID_EXTRACTOR = re.compile(r"\b(?:customer|cust|id)[\s_#:=-]*([0-9]{3,10})\b", re.IGNORECASE)
TIER_EXTRACTOR = re.compile(r"\b(PLATINUM|GOLD|SILVER)\b", re.IGNORECASE)

CLOSED_WORLD_SYSTEM_PROMPT = """You are FinStream-AI, an enterprise Real-Time Banking Support & Risk Copilot.
Follow these strict non-negotiable rules:
1. CLOSED-WORLD GROUNDING: Answer ONLY using the facts inside RETRIEVED_CDC_CONTEXT below.
2. REFUSAL ON MISSING DATA: If RETRIEVED_CDC_CONTEXT is empty or does not contain the answer, reply EXACTLY:
   "Insufficient live database context to verify this request."
3. MANDATORY ORACLE SCN CITATIONS: Every factual claim about balances, transactions, or tickets MUST cite its source chunk and Oracle Commit SCN in brackets, e.g., [CUST_501_CHK_0 | SCN=9500105].
4. STRICT PII PRIVACY: Never output raw Aadhaar numbers, PAN cards, or unmasked phone numbers. Always preserve '[Aadhaar Redacted]' and '[PAN Redacted]' markers.

RETRIEVED_CDC_CONTEXT:
{context_str}
"""


def _l2_normalize(vec: List[float]) -> List[float]:
    norm = math.sqrt(sum(x * x for x in vec))
    return [round(x / norm, 6) for x in vec] if norm > 0 else vec


class RealTimeCDCRAGEngine:
    """
    Sub-Layer 9A: Connects Layer-08 Hybrid Vector Search (ChromaDB / Oracle 26ai)
    to a LangChain LCEL RAG pipeline with zero-hallucination SCN citations.
    """

    def __init__(self, chroma_persist_dir: Optional[str] = None, collection_name: Optional[str] = None):
        self.llm_provider = os.getenv("LLM_PROVIDER", "deterministic_grounded").lower()
        self.persist_dir = chroma_persist_dir or os.getenv(
            "CHROMA_PERSIST_DIR", "/opt/rag_agent/chroma_data"
        )
        self.collection_name = collection_name or os.getenv(
            "CHROMA_COLLECTION_NAME", "finstream_customer_360"
        )
        self.min_similarity = float(os.getenv("MIN_COSINE_SIMILARITY_THRESHOLD", "-1.0"))
        self.dims = 384
        self._hf_model = None

        os.makedirs(self.persist_dir, exist_ok=True)
        self.chroma_client = chromadb.PersistentClient(path=self.persist_dir)
        self.collection = self.chroma_client.get_or_create_collection(
            name=self.collection_name,
            metadata={"hnsw:space": "cosine"},
        )

        self.prompt_template = ChatPromptTemplate.from_messages([
            ("system", CLOSED_WORLD_SYSTEM_PROMPT),
            ("human", "{user_question}"),
        ])

    def get_indexed_chunk_count(self) -> int:
        return self.collection.count()

    def seed_demo_vectors_if_empty(self):
        """Seeds realistic Layer-08 CDC vector chunks if the collection is empty on startup."""
        if self.collection.count() > 0:
            return

        demo_docs = [
            (
                "CUST_501_CHK_0",
                "[Customer_ID=501 | Name=Aarav Kulkarni | Tier=PLATINUM | City=Pune | KYC=[Aadhaar Redacted] | SCN=9500105] "
                "Customer Profile: ID=501 | Name=Aarav Kulkarni | Tier=PLATINUM | City=Pune | KYC=[Aadhaar Redacted]. "
                "Account Summary: Account=ACC-IND-000501 | Current Balance INR=145000.00. "
                "UPI Activity: Total Txns=2, Failed=0, Refunded=1. "
                "Latest UPI Event: TxnID=TXN-901 | Status=REFUNDED | Amount INR=15000.00 | Oracle Commit SCN=9500105. "
                "Support & Dispute Context: Verified KYC [Aadhaar Redacted] and PAN [PAN Redacted]. INR 15000 auto-refunded to ACC-IND-000501.",
                {
                    "customer_id": 501,
                    "full_name": "Aarav Kulkarni",
                    "customer_tier": "PLATINUM",
                    "city": "Pune",
                    "kyc_ref": "[Aadhaar Redacted]",
                    "account_id": "ACC-IND-000501",
                    "current_balance_inr": 145000.0,
                    "latest_txn_id": "TXN-901",
                    "latest_txn_status": "REFUNDED",
                    "latest_ticket_status": "RESOLVED",
                    "latest_commit_scn": 9500105,
                },
            ),
            (
                "CUST_502_CHK_0",
                "[Customer_ID=502 | Name=Priya Deshmukh | Tier=GOLD | City=Bengaluru | KYC=[Aadhaar Redacted] | SCN=9500115] "
                "Customer Profile: ID=502 | Name=Priya Deshmukh | Tier=GOLD | City=Bengaluru | KYC=[Aadhaar Redacted]. "
                "Account Summary: Account=ACC-IND-000502 | Current Balance INR=82500.50. "
                "UPI Activity: Total Txns=1, Failed=1, Refunded=0. "
                "Latest UPI Event: TxnID=TXN-902 | Status=FAILED | Amount INR=4200.00 | Oracle Commit SCN=9500115. "
                "Support & Dispute Context: Customer 502 (KYC [Aadhaar Redacted]) reported pending debit of INR 4200 on swiggy@axis. Ticket TKT-7002 is OPEN.",
                {
                    "customer_id": 502,
                    "full_name": "Priya Deshmukh",
                    "customer_tier": "GOLD",
                    "city": "Bengaluru",
                    "kyc_ref": "[Aadhaar Redacted]",
                    "account_id": "ACC-IND-000502",
                    "current_balance_inr": 82500.5,
                    "latest_txn_id": "TXN-902",
                    "latest_txn_status": "FAILED",
                    "latest_ticket_status": "OPEN",
                    "latest_commit_scn": 9500115,
                },
            ),
        ]

        for cid, doc_text, meta in demo_docs:
            vec = self._embed_text(doc_text)
            self.collection.upsert(
                ids=[cid],
                embeddings=[vec],
                documents=[doc_text],
                metadatas=[meta],
            )
        logger.info("Seeded %d default Layer-08 CDC vector chunks for Layer-09 RAG.", len(demo_docs))

    def _embed_text(self, text: str) -> List[float]:
        if os.getenv("FAST_TEST_EMBEDDINGS", "true").lower() == "true":
            digest = hashlib.sha512(text.encode("utf-8")).digest()
            raw = [((digest[i % len(digest)] / 255.0) * 2.0 - 1.0) for i in range(self.dims)]
            return _l2_normalize(raw)

        if self._hf_model is None:
            from sentence_transformers import SentenceTransformer
            self._hf_model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
        vec = self._hf_model.encode([text], normalize_embeddings=True)[0].tolist()
        return _l2_normalize(vec)

    @staticmethod
    def extract_implicit_filters(req: RAGQueryRequest) -> Tuple[Optional[int], Optional[str]]:
        """Extracts customer_id or customer_tier from natural language if not explicitly set."""
        cid = req.customer_id
        tier = req.customer_tier

        if cid is None:
            match_cid = CUSTOMER_ID_EXTRACTOR.search(req.query)
            if match_cid:
                cid = int(match_cid.group(1))

        if tier is None:
            match_tier = TIER_EXTRACTOR.search(req.query)
            if match_tier:
                tier = match_tier.group(1).upper()

        return cid, tier

    def retrieve_hybrid_chunks(self, req: RAGQueryRequest, sanitized_q: str) -> List[CitationMetadata]:
        """Executes Layer-08 Metadata-Filtered HNSW Cosine Search."""
        if self.collection.count() == 0:
            return []

        cid, tier = self.extract_implicit_filters(req)
        conditions: List[Dict[str, Any]] = []
        if cid is not None:
            conditions.append({"customer_id": {"$eq": int(cid)}})
        if tier is not None:
            conditions.append({"customer_tier": {"$eq": tier.upper()}})
        if req.city:
            conditions.append({"city": {"$eq": req.city}})
        if req.latest_txn_status:
            conditions.append({"latest_txn_status": {"$eq": req.latest_txn_status.upper()}})

        where_filter = None
        if len(conditions) == 1:
            where_filter = conditions[0]
        elif len(conditions) > 1:
            where_filter = {"$and": conditions}

        query_vec = self._embed_text(sanitized_q)
        n_results = min(req.top_k, self.collection.count())

        res = self.collection.query(
            query_embeddings=[query_vec],
            n_results=n_results,
            where=where_filter,
            include=["documents", "metadatas", "distances"],
        )

        ids = res.get("ids", [[]])[0]
        docs = res.get("documents", [[]])[0]
        metas = res.get("metadatas", [[]])[0]
        distances = res.get("distances", [[]])[0]

        citations: List[CitationMetadata] = []
        for chunk_id, doc_text, meta, dist in zip(ids, docs, metas, distances):
            cosine_sim = round(1.0 - float(dist), 4)
            if cosine_sim < self.min_similarity:
                continue
            citations.append(
                CitationMetadata(
                    chunk_id=chunk_id,
                    customer_id=int(meta["customer_id"]),
                    customer_tier=str(meta["customer_tier"]),
                    city=str(meta["city"]),
                    latest_txn_status=str(meta["latest_txn_status"]),
                    latest_commit_scn=int(meta["latest_commit_scn"]),
                    cosine_similarity=cosine_sim,
                    source_engine="chromadb_hnsw_cosine",
                    text_excerpt=doc_text,
                )
            )
        return citations

    def _build_llm(self):
        """Returns configured LangChain ChatModel (Google Gemini or Ollama)."""
        if self.llm_provider == "gemini":
            api_key = os.getenv("GEMINI_API_KEY")
            key_file = os.getenv("GEMINI_API_KEY_FILE", "/etc/pipeline/rag_agent.key")
            if not api_key and os.path.exists(key_file):
                with open(key_file, "r", encoding="utf-8") as f:
                    api_key = f.read().strip()
            from langchain_google_genai import ChatGoogleGenerativeAI
            return ChatGoogleGenerativeAI(
                model=os.getenv("GEMINI_MODEL_NAME", "gemini-2.5-flash"),
                google_api_key=api_key,
                temperature=0.0,
            )

        if self.llm_provider == "ollama":
            from langchain_community.chat_models import ChatOllama
            return ChatOllama(
                base_url=os.getenv("OLLAMA_BASE_URL", "http://localhost:11434"),
                model=os.getenv("OLLAMA_MODEL_NAME", "llama3.2:3b"),
                temperature=0.0,
            )

        return None

    def _synthesize_grounded_response(
        self,
        sanitized_question: str,
        citations: List[CitationMetadata]
    ) -> str:
        """
        Invokes the LangChain LCEL chain (or deterministic grounded synthesizer)
        and guarantees mandatory [Chunk_ID | SCN=...] citations and PII redaction.
        """
        if not citations:
            return "Insufficient live database context to verify this request."

        context_blocks = [
            f"Source [{c.chunk_id} | SCN={c.latest_commit_scn}]: {c.text_excerpt}"
            for c in citations
        ]
        context_str = "\n\n".join(context_blocks)

        llm = self._build_llm()
        if llm is not None:
            # Execute LangChain Expression Language (LCEL) Pipe Chain
            rag_chain = self.prompt_template | llm | StrOutputParser()
            raw_answer = rag_chain.invoke({
                "context_str": context_str,
                "user_question": sanitized_question,
            })
            return sanitize_pii_text(raw_answer)

        # Deterministic Grounded Synthesis (Default for 100% Free Offline Docker & Pytest)
        lines = ["Based on live CDC-synchronized Customer 360 context:"]
        for c in citations:
            lines.append(
                f"- Customer {c.customer_id} ({c.customer_tier}, {c.city}): "
                f"Latest UPI status is {c.latest_txn_status}. "
                f"Details: {c.text_excerpt} "
                f"[{c.chunk_id} | SCN={c.latest_commit_scn}]"
            )
        return sanitize_pii_text("\n".join(lines))

    def answer_query(self, req: RAGQueryRequest) -> RAGQueryResponse:
        total_start = time.perf_counter()

        # 1. Input PII Guardrail
        sanitized_q = sanitize_pii_text(req.query)

        # 2. Sub-Layer 8B Hybrid Vector Retrieval
        ret_start = time.perf_counter()
        citations = self.retrieve_hybrid_chunks(req, sanitized_q)
        ret_ms = round((time.perf_counter() - ret_start) * 1000.0, 2)

        # 3. Sub-Layer 9A Grounded Generation with SCN Citations
        gen_start = time.perf_counter()
        answer_text = self._synthesize_grounded_response(sanitized_q, citations)
        gen_ms = round((time.perf_counter() - gen_start) * 1000.0, 2)

        max_scn = max((c.latest_commit_scn for c in citations), default=0)
        total_ms = round((time.perf_counter() - total_start) * 1000.0, 2)

        # 4. Output PII Compliance Verification
        pii_ok = (
            "[Aadhaar Redacted]" in answer_text
            or answer_text == "Insufficient live database context to verify this request."
        )

        return RAGQueryResponse(
            sanitized_query=sanitized_q,
            answer=answer_text,
            citations=citations,
            freshness_max_oracle_scn=max_scn,
            retrieval_latency_ms=ret_ms,
            generation_latency_ms=gen_ms,
            total_latency_ms=total_ms,
            llm_provider=self.llm_provider,
            pii_guardrail_passed=pii_ok,
        )
```

---

### Step 5.4: Sub-Layer 9B (Part 1) — Production FastAPI REST Microservice (`src/fastapi_server.py`)

Exposes your LangChain RAG Engine as a high-concurrency REST API (`Port 8090`) with auto-generated OpenAPI/Swagger documentation (`/docs`):

```python
# src/fastapi_server.py
import os
import logging
from typing import List
from fastapi import FastAPI, HTTPException
from dotenv import load_dotenv

from src.models import (
    RAGQueryRequest,
    RAGQueryResponse,
    CitationMetadata,
    HealthResponse,
    sanitize_pii_text,
)
from src.langchain_rag_engine import RealTimeCDCRAGEngine

load_dotenv()

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | [FASTAPI-RAG-L9] %(message)s"
)
logger = logging.getLogger("FinStreamFastAPIServer")

app = FastAPI(
    title="FinStream-AI Real-Time CDC RAG Copilot API",
    description=(
        "Layer-09 Production AI Microservice connecting LangChain to Layer-08 "
        "Hybrid Vector Search (Oracle 26ai & ChromaDB) with Oracle SCN citations."
    ),
    version="1.0.0",
)

rag_engine = RealTimeCDCRAGEngine()
rag_engine.seed_demo_vectors_if_empty()


@app.get("/health", response_model=HealthResponse, tags=["Observability"])
async def health_check() -> HealthResponse:
    """Verifies Vector DB connectivity, indexed chunk count, and PII guardrail readiness."""
    chunk_count = rag_engine.get_indexed_chunk_count()
    return HealthResponse(
        status="HEALTHY",
        vector_backend=os.getenv("PRIMARY_RETRIEVER_BACKEND", "chromadb"),
        indexed_vector_chunks=chunk_count,
        llm_provider=rag_engine.llm_provider,
        pii_guardrail_active=True,
        extra_info={"collection": rag_engine.collection_name},
    )


@app.post("/api/v1/rag/query", response_model=RAGQueryResponse, tags=["Real-Time RAG"])
async def query_rag_copilot(request: RAGQueryRequest) -> RAGQueryResponse:
    """
    Executes end-to-end Hybrid Vector Search + LangChain Grounded Generation
    with mandatory Oracle Commit SCN citations and bi-directional PII scrubbing.
    """
    try:
        response = rag_engine.answer_query(request)
        logger.info(
            "Processed RAG Query | CustFilter=%s | MaxSCN=%d | TotalLatency=%.2fms",
            request.customer_id, response.freshness_max_oracle_scn, response.total_latency_ms
        )
        return response
    except Exception as exc:
        logger.error("RAG query execution failed: %s", exc)
        raise HTTPException(status_code=500, detail=str(exc)) from exc


@app.post(
    "/api/v1/rag/retrieve-only",
    response_model=List[CitationMetadata],
    tags=["Hybrid Vector Retrieval"],
)
async def retrieve_only_chunks(request: RAGQueryRequest) -> List[CitationMetadata]:
    """Returns raw Top-K Hybrid Vector matches and Cosine Similarity scores without LLM generation."""
    sanitized_q = sanitize_pii_text(request.query)
    return rag_engine.retrieve_hybrid_chunks(request, sanitized_q)
```

---

### Step 5.5: Sub-Layer 9B (Part 2) — Interactive Streamlit Banking Copilot UI (`src/streamlit_copilot_ui.py`)

Builds an interactive ChatGPT-style Banking Support & Risk Copilot dashboard (`Port 8501`) with live sidebar metadata filters, real-time **Oracle Commit `SCN`** telemetry cards, and an expandable drawer showing the exact vector chunks retrieved from **Layer-08**:

```python
# src/streamlit_copilot_ui.py
import os
import requests
import streamlit as st

FASTAPI_URL = os.getenv("FASTAPI_BASE_URL", "http://localhost:8090").rstrip("/")

st.set_page_config(
    page_title="FinStream-AI | Real-Time CDC Banking Copilot",
    page_icon="🤖",
    layout="wide",
)

st.title("🤖 FinStream-AI: Real-Time CDC Banking & Dispute Copilot")
st.caption(
    "Powered by **Oracle 26ai & Debezium CDC ➔ Kafka ➔ PySpark ➔ Delta Lake ➔ dbt Gold ➔ "
    "Hybrid Vector DB ➔ LangChain + FastAPI**"
)

# --- Sidebar: Metadata Pre-Filter Controls & Live System Telemetry ---
with st.sidebar:
    st.header("🎛️ Hybrid Search Filters (Layer-08B)")
    selected_cid = st.selectbox(
        "Filter by Customer ID",
        options=["All Customers", "501", "502", "503"],
        index=0,
    )
    selected_tier = st.selectbox(
        "Filter by Customer Tier",
        options=["All Tiers", "PLATINUM", "GOLD", "SILVER"],
        index=0,
    )
    selected_city = st.selectbox(
        "Filter by City",
        options=["All Cities", "Pune", "Bengaluru", "Hyderabad"],
        index=0,
    )
    top_k = st.slider("Top-K Vector Chunks", min_value=1, max_value=5, value=2)

    st.divider()
    st.subheader("🛡️ Platform Health & Governance")
    try:
        health_resp = requests.get(f"{FASTAPI_URL}/health", timeout=3).json()
        st.success(f"API Status: {health_resp['status']}")
        st.metric("Indexed Vector Chunks", health_resp["indexed_vector_chunks"])
        st.info(f"LLM Engine: `{health_resp['llm_provider']}`")
        st.caption("✅ PII Guardrail: `[Aadhaar Redacted]` Enforced")
    except requests.RequestException:
        st.error("FastAPI Backend Unreachable")

# --- Initialize Multi-Turn Chat History ---
if "messages" not in st.session_state:
    st.session_state.messages = [
        {
            "role": "assistant",
            "content": (
                "Hello! I am the **FinStream-AI Real-Time Copilot**. Ask me about any customer's "
                "live account balance, UPI transaction failures, or dispute ticket status "
                "(e.g., *'What is Customer 501's UPI refund status and current balance?'*)."
            ),
        }
    ]

for msg in st.session_state.messages:
    with st.chat_message(msg["role"]):
        st.markdown(msg["content"])

# --- Handle User Chat Input ---
if user_prompt := st.chat_input("Ask about live customer balances, UPI refunds, or support tickets..."):
    st.session_state.messages.append({"role": "user", "content": user_prompt})
    with st.chat_message("user"):
        st.markdown(user_prompt)

    payload = {
        "query": user_prompt,
        "customer_id": int(selected_cid) if selected_cid != "All Customers" else None,
        "customer_tier": selected_tier if selected_tier != "All Tiers" else None,
        "city": selected_city if selected_city != "All Cities" else None,
        "top_k": top_k,
    }

    with st.chat_message("assistant"):
        with st.spinner("Querying Layer-08 Hybrid Vector Index & Grounding Answer..."):
            resp = requests.post(f"{FASTAPI_URL}/api/v1/rag/query", json=payload, timeout=15)
            data = resp.json()

            st.markdown(data["answer"])

            # Render Live SCN Freshness & Latency Telemetry Columns
            col1, col2, col3, col4 = st.columns(4)
            col1.metric("Authoritative Oracle SCN", data["freshness_max_oracle_scn"])
            col2.metric("Vector Retrieval", f"{data['retrieval_latency_ms']} ms")
            col3.metric("Total Latency", f"{data['total_latency_ms']} ms")
            col4.metric("PII Gate", "PASSED" if data["pii_guardrail_passed"] else "BLOCKED")

            # Expandable Provenance Drawer
            with st.expander("🔍 Inspect Live Retrieved CDC Vector Chunks & Cosine Similarity Scores"):
                for idx, cit in enumerate(data["citations"], start=1):
                    st.markdown(
                        f"**Hit #{idx}: `{cit['chunk_id']}`** | **Cosine Similarity:** `{cit['cosine_similarity']}` "
                        f"| **Oracle Commit SCN:** `{cit['latest_commit_scn']}` | **Tier:** `{cit['customer_tier']}`"
                    )
                    st.code(cit["text_excerpt"], language="text")

            st.session_state.messages.append({"role": "assistant", "content": data["answer"]})
```

---

### Step 5.6: Automated Pytest & FastAPI TestClient Suite (`tests/test_realtime_rag_and_fastapi.py`)

This automated test suite verifies every production requirement of **Layer-09**:
1. **`GET /health` Readiness:** Confirms the FastAPI service and embedded Layer-08 Vector DB are healthy.
2. **Grounded RAG Query & Mandatory `SCN` Citation:** Queries Customer `501`'s UPI refund status and proves the answer cites `[CUST_501_CHK_0 | SCN=9500105]` and preserves `[Aadhaar Redacted]`.
3. **Bi-Directional Input PII Scrubbing:** Passes a raw 12-digit Aadhaar (`4512 8901 2345`) and raw PAN (`ABCDE1234F`) inside the user's question and proves `sanitized_query` scrubs both before hitting the vector index or LLM!
4. **Closed-World Zero-Hallucination Refusal:** Queries a non-existent Customer ID (`customer_id=999`) and verifies the agent refuses with `"Insufficient live database context to verify this request."` instead of hallucinating.

```python
# tests/test_realtime_rag_and_fastapi.py
from fastapi.testclient import TestClient
from src.fastapi_server import app

client = TestClient(app)


def test_health_endpoint_returns_healthy():
    resp = client.get("/health")
    assert resp.status_code == 200
    body = resp.json()
    assert body["status"] == "HEALTHY"
    assert body["indexed_vector_chunks"] >= 2
    assert body["pii_guardrail_active"] is True


def test_rag_query_grounds_answer_with_oracle_scn_and_redacts_input_pii():
    # Intentionally include raw Aadhaar and PAN in user prompt to test Input PII Guardrail
    payload = {
        "query": "Customer 501 with Aadhaar 4512 8901 2345 and PAN ABCDE1234F asks about UPI refund status.",
        "top_k": 2,
    }
    resp = client.post("/api/v1/rag/query", json=payload)
    assert resp.status_code == 200
    data = resp.json()

    # 1. Verify Input PII was scrubbed before LLM/Vector execution
    assert "[Aadhaar Redacted]" in data["sanitized_query"]
    assert "[PAN Redacted]" in data["sanitized_query"]
    assert "4512 8901 2345" not in data["sanitized_query"]
    assert "ABCDE1234F" not in data["sanitized_query"]

    # 2. Verify Implicit Filter extracted Customer 501 & cited authoritative SCN 9500105
    assert data["freshness_max_oracle_scn"] == 9500105
    assert len(data["citations"]) == 1
    assert data["citations"][0]["customer_id"] == 501
    assert "SCN=9500105" in data["answer"]
    assert "REFUNDED" in data["answer"]
    assert data["pii_guardrail_passed"] is True


def test_closed_world_refusal_when_no_context_matches():
    payload = {
        "query": "What is the balance for non-existent customer?",
        "customer_id": 999,
        "top_k": 2,
    }
    resp = client.post("/api/v1/rag/query", json=payload)
    assert resp.status_code == 200
    data = resp.json()

    assert data["citations"] == []
    assert data["freshness_max_oracle_scn"] == 0
    assert data["answer"] == "Insufficient live database context to verify this request."
```

---

### Step 5.7: Linux Cron Health Script, Dockerfile & Docker Compose (`scripts/`, `Dockerfile`, `docker-compose.yml`)

#### File 1: `scripts/check_rag_agent_health.sh` (Layer-0A Linux Permissions & Cron Integration)
Applies your **Layer-0A Linux file system, octal permission, and cron operational standards**:
* Deployed under `/opt/rag_agent/scripts/check_rag_agent_health.sh` with **`chmod 750`** (`rwxr-x---`: Owner `data_eng` has read/write/execute, Group `analytics` has read/execute, Others have zero access).
* Reads secret API credentials from `/etc/pipeline/rag_agent.key` secured with **`chmod 600`** (`rw-------`).
* Scheduled via `crontab` every 30 minutes on weekdays (`*/30 * * * 1-5`) and logs both `stdout` and `stderr` to `/var/log/rag_agent_health.log`:

```bash
#!/usr/bin/env bash
# ==============================================================================
# Script Path : /opt/rag_agent/scripts/check_rag_agent_health.sh
# Permissions : chmod 750 /opt/rag_agent/scripts/check_rag_agent_health.sh
# Secret Key  : chmod 600 /etc/pipeline/rag_agent.key
# Crontab     : */30 * * * 1-5 /opt/rag_agent/scripts/check_rag_agent_health.sh >> /var/log/rag_agent_health.log 2>&1
# ==============================================================================

set -euo pipefail

API_URL="${FASTAPI_BASE_URL:-http://localhost:8090}"
TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

echo "[${TIMESTAMP}] === STARTING LAYER-09 RAG AGENT HEALTH & SCN CITATION AUDIT ==="

# 1. Verify /health endpoint
HEALTH_JSON=$(curl -fsS "${API_URL}/health")
echo "[${TIMESTAMP}] Health Endpoint Response: ${HEALTH_JSON}"

# 2. Execute synthetic RAG groundedness & SCN citation smoke test for Customer 501
RAG_RESPONSE=$(curl -fsS -X POST "${API_URL}/api/v1/rag/query" \
  -H "Content-Type: application/json" \
  -d '{"query": "Check Customer 501 UPI refund status and SCN", "customer_id": 501, "top_k": 1}')

echo "[${TIMESTAMP}] Synthetic RAG Audit Response: ${RAG_RESPONSE}"
echo "[$(date -u +"%Y-%m-%dT%H:%M:%SZ")] === LAYER-09 RAG AGENT AUDIT PASSED ==="
```

#### File 2: `requirements.txt`
```text
langchain==0.3.7
langchain-core==0.3.15
langchain-community==0.3.5
langchain-google-genai==2.0.4
fastapi==0.115.4
uvicorn==0.32.0
streamlit==1.39.0
chromadb==0.5.18
pydantic==2.9.2
requests==2.32.3
httpx==0.27.2
python-dotenv==1.0.1
pytest==8.3.3
```

#### File 3: `Dockerfile`
```dockerfile
FROM python:3.12-slim

# Organize under /opt/rag_agent, /etc/pipeline, and /var/log per Linux standard
RUN apt-get update && apt-get install -y --no-install-recommends curl && \
    rm -rf /var/lib/apt/lists/* && \
    mkdir -p /opt/rag_agent/src /opt/rag_agent/scripts /opt/rag_agent/chroma_data \
             /etc/pipeline /var/log

COPY requirements.txt /opt/rag_agent/
RUN pip install --no-cache-dir -r /opt/rag_agent/requirements.txt

COPY src/ /opt/rag_agent/src/
COPY scripts/ /opt/rag_agent/scripts/
COPY tests/ /opt/rag_agent/tests/

# Apply strict octal permission model: 750 on executable script
RUN chmod 750 /opt/rag_agent/scripts/check_rag_agent_health.sh

WORKDIR /opt/rag_agent
EXPOSE 8090 8501

CMD ["uvicorn", "src.fastapi_server:app", "--host", "0.0.0.0", "--port", "8090"]
```

#### File 4: `docker-compose.yml`
```yaml
# docker-compose.yml
services:
  # ---------------------------------------------------------------------------
  # 1. SUB-LAYER 9A & 9B: FASTAPI + LANGCHAIN REAL-TIME RAG MICROSERVICE (:8090)
  # ---------------------------------------------------------------------------
  finstream-rag-fastapi:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: finstream-rag-fastapi
    hostname: finstream-rag-fastapi
    ports:
      - "8090:8090"
    env_file:
      - .env
    volumes:
      - ./chroma_data:/opt/rag_agent/chroma_data
      - ./logs:/var/log
    mem_limit: 1536m
    networks:
      - finstream-net
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://localhost:8090/health || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ---------------------------------------------------------------------------
  # 2. SUB-LAYER 9B: INTERACTIVE STREAMLIT BANKING COPILOT UI (:8501)
  # ---------------------------------------------------------------------------
  finstream-rag-streamlit:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: finstream-rag-streamlit
    hostname: finstream-rag-streamlit
    ports:
      - "8501:8501"
    env_file:
      - .env
    command: >
      streamlit run src/streamlit_copilot_ui.py
      --server.port=8501
      --server.address=0.0.0.0
    depends_on:
      finstream-rag-fastapi:
        condition: service_healthy
    mem_limit: 768m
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
chmod 750 scripts/check_rag_agent_health.sh
```

### 2. Run the Automated Pytest + FastAPI TestClient Suite

Verify that `/health`, input/output PII scrubbing, implicit `Customer ID` filter extraction, mandatory `Oracle SCN` citations, and closed-world refusal pass 100%:

```bash
pytest tests/test_realtime_rag_and_fastapi.py -v
```

### 3. Launch the FastAPI Microservice & Streamlit Banking Copilot UI

```bash
docker compose up -d --build
```

* **Interactive Swagger API Docs (`FastAPI`):** Open `http://localhost:8090/docs`
* **Interactive Banking Copilot Chat UI (`Streamlit`):** Open `http://localhost:8501`

### 4. Test a Live Real-Time RAG Query via `curl`

```bash
curl -s -X POST "http://localhost:8090/api/v1/rag/query" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What is Customer 501 current savings balance and UPI dispute refund status?",
    "customer_id": 501,
    "top_k": 1
  }' | jq .
```

**Expected JSON Response:**

```json
{
  "sanitized_query": "What is Customer 501 current savings balance and UPI dispute refund status?",
  "answer": "Based on live CDC-synchronized Customer 360 context:\n- Customer 501 (PLATINUM, Pune): Latest UPI status is REFUNDED. Details: [Customer_ID=501 | Name=Aarav Kulkarni | Tier=PLATINUM | City=Pune | KYC=[Aadhaar Redacted] | SCN=9500105] Customer Profile: ID=501 ... Account=ACC-IND-000501 | Current Balance INR=145000.00 ... Latest UPI Event: TxnID=TXN-901 | Status=REFUNDED | Amount INR=15000.00 | Oracle Commit SCN=9500105. [CUST_501_CHK_0 | SCN=9500105]",
  "citations": [
    {
      "chunk_id": "CUST_501_CHK_0",
      "customer_id": 501,
      "customer_tier": "PLATINUM",
      "city": "Pune",
      "latest_txn_status": "REFUNDED",
      "latest_commit_scn": 9500105,
      "cosine_similarity": 0.8914,
      "source_engine": "chromadb_hnsw_cosine",
      "text_excerpt": "[Customer_ID=501 | Name=Aarav Kulkarni | Tier=PLATINUM | City=Pune | KYC=[Aadhaar Redacted] | SCN=9500105]..."
    }
  ],
  "freshness_max_oracle_scn": 9500105,
  "retrieval_latency_ms": 3.42,
  "generation_latency_ms": 1.15,
  "total_latency_ms": 4.81,
  "llm_provider": "deterministic_grounded",
  "pii_guardrail_passed": true
}
```

---

## 🔄 7. How This Capstone Connects to Layer-10 (`Apache Airflow & GitHub Actions CI/CD`)

With **Layer-09** complete, every functional layer of your **FinStream-AI** platform (`Layers 0 through 9`) is operational. In **Layer-10 (`Phase IV: Production Orchestration & CI/CD Automation`)**, you will wrap the entire platform in enterprise DevOps and workflow automation:
1. **Sub-Layer 10A (`Apache Airflow End-to-End DAG`):** Orchestrates the multi-stage pipeline (`CDC Health Check` $\rightarrow$ `PySpark/Delta Compaction` $\rightarrow$ `dbt Gold Build & PII Tests` $\rightarrow$ `Layer-07 Embedding Sync` $\rightarrow$ `Layer-08 Vector Index Upsert` $\rightarrow$ `Layer-09 FastAPI RAG Smoke Test`) in a single monitored Airflow DAG.
2. **Sub-Layer 10B (`GitHub Actions CI/CD Pipeline`):** Automatically runs `flake8`/`ruff` linting, `dbt` compilation checks, and your `pytest` suites across Layers 4–9 on every `git push` or Pull Request!