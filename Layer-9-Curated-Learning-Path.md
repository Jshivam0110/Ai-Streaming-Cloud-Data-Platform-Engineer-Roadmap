# 🤖 Layer-09: Real-Time RAG & AI Agent Serving Roadmap

### Live CDC-Grounded Retrieval-Augmented Generation (RAG), LangChain Expression Language (LCEL), Zero-Hallucination Prompt Guardrails, FastAPI Microservices & Streamlit Copilot UI

![Layer-9 Curated Roadmap](https://img.shields.io/badge/LAYER--9-REAL--TIME%20RAG%20%26%20AI%20AGENT%20SERVING-2ea44f?style=for-the-badge&labelColor=555555)
![Stack](https://img.shields.io/badge/STACK-LANGCHAIN%20%7C%20FASTAPI%20%7C%20STREAMLIT%20%7C%20GEMINI%20%2F%20OLLAMA-007ec6?style=for-the-badge&labelColor=555555)
![Handoff Ready](https://img.shields.io/badge/HANDOFF%20READY-LAYER--10%20AIRFLOW%20ORCHESTRATION%20%26%20GITHUB%20ACTIONS-e05d44?style=for-the-badge&labelColor=555555)

---

> **Objective:** Master the #1 Enterprise GenAI Orchestration Framework (**LangChain**), the #1 Python High-Performance API Framework (**FastAPI**), and the #1 Data/AI Web UI Framework (**Streamlit**) to connect your **Layer-08 (`Oracle 26ai AI Vector Search` & `ChromaDB / Pinecone`)** hybrid retriever to an LLM (`Sub-Layer 9A`)[cite: 2] and serve a real-time Banking Support & Risk Copilot API + Web Chat UI that answers using transaction changes captured **3 seconds ago** (`Sub-Layer 9B`)[cite: 2].
> **Target Timeline:** Month 11 (Weeks 43–46 | 3 Weeks Study + 1 Buffer/Milestone #3 Capstone Week | ~9 Hours/Week)
> **100% Free Lab Stack:** `LangChain` + `FastAPI` + `Streamlit` (All 100% Free Open-Source Python)[cite: 2] + `Google Gemini API (Free Tier)` / `Ollama` (100% Free Local LLMs).

---

## 🗺️ Layer-09 Sequential Learning Path Flowchart

```text
    (Input from Layer-08: Sub-10ms Hybrid Vector Retriever [Oracle 26ai + ChromaDB])
                                          │
                                          ▼
  [ Step 01 ]  Real-Time RAG Architecture vs. Static RAG & Fine-Tuning
                                          │
                                          ▼
  [ Step 02 ]  Sub-Layer 9A (Part 1): LangChain Core & LCEL (Prompts, ChatModels, Parsers)
                                          │
                                          ▼
  [ Step 03 ]  Sub-Layer 9A (Part 2): Connecting LangChain to Layer-08 Hybrid Vector DBs
                                          │
                                          ▼
  [ Step 04 ]  Sub-Layer 9A (Part 3): Zero-Hallucination Grounding, SCN Citations & PII Guardrails
                                          │
                                          ▼
  [ Step 05 ]  Conversational Memory & Agentic Tool Calling (SQL Metadata Filter Extraction)
                                          │
                                          ▼
  [ Step 06 ]  Sub-Layer 9B (Part 1): Production AI Microservice Serving with FastAPI & Pydantic
                                          │
                                          ▼
  [ Step 07 ]  Sub-Layer 9B (Part 2): Interactive Streaming Chat UI with Streamlit
                                          │
                                          ▼
  [ Step 08 ]  Linux Security (`/etc`, `/opt`, `/var/log`), Cron Health Audits & RAG Evaluation
                                          │
                                          ▼
        🚀 READY FOR LAYER-10 (Apache Airflow End-to-End Orchestration & GitHub Actions CI/CD)
```

---

## 📚 Master Curated Learning Directory (Layer-09 Complete)

Every reference below is verified and selected for **plain, crystal-clear English**, **interactive iPad/whiteboard visual diagrams**, and **hands-on GenAI & API engineering**:

| Step | Skill / Technology Layer | Top Instructor(s) | Curated Video / Playlist Reference (Verified Links) | Official Docs & Free Lab References | Why This Reference is the #1 Pick |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Real-Time RAG Architecture & GenAI Foundations** | **Ansh Lamba** & **Dhaval Patel (`codebasics`)** | • [RAG Tutorial For Data Engineers (From ZERO To PRO) (Ansh Lamba)](http://www.youtube.com/watch?v=71MW5WeHdz8)<br>• [AI TUTORIAL For Data Domain: AI Agents, LLMs, RAG, Vector DB (Ansh Lamba)](http://www.youtube.com/watch?v=kHq77-I1ZjE)<br>• [End to End Gen AI Project Using LangChain in Finance Domain (Codebasics)](http://www.youtube.com/watch?v=MoqgmWV1fm8) | • [LangChain Official RAG Conceptual Guide](https://python.langchain.com/docs/concepts/rag/) | **Ansh Lamba** and **Dhaval Patel** explain RAG from a **Data Engineer's perspective**—showing why live data pipelines (CDC ➔ Vector DB) beat static LLM fine-tuning. |
| **02** | **Sub-Layer 9A: LangChain Core & LCEL Mastery** | **Krish Naik** & **Dhaval Patel (`codebasics`)** | • [Complete RAG Crash Course With LangChain In 2 Hours (Krish Naik)](http://www.youtube.com/watch?v=o126p1QN_RI)<br>• [Agentic AI Crash Course Using LangChain \| LangChain Crash Course 2026 (Codebasics)](http://www.youtube.com/watch?v=D74el9mvNak)<br>• [LangChain Crash Course For Beginners (Codebasics)](http://www.youtube.com/watch?v=nAmC7SoVLd8) | • [LangChain Expression Language (LCEL) Docs](https://python.langchain.com/docs/concepts/lcel/) | **Krish Naik** and **Dhaval** walk step-by-step through `ChatPromptTemplate`, `RunnablePassthrough`, `StrOutputParser`, and Structured JSON Outputs in plain Indian English. |
| **03** | **Sub-Layer 9A: Connecting LangChain to Hybrid Vector DBs (`Oracle 26ai` & `ChromaDB`)** | **Krish Naik** | • [Hybrid Search RAG With LangChain And Pinecone Vector DB (Krish Naik)](http://www.youtube.com/watch?v=CK0ExcCWDP4)<br>• [4-LangChain Series: Getting Started With RAG Pipeline Using LangChain & ChromaDB (Krish Naik)](http://www.youtube.com/watch?v=9Thc6hRw2Gs)<br>• [2-LangChain Series: Building Chatbot Using Paid And Open-Source LLMs With Ollama (Krish Naik)](http://www.youtube.com/watch?v=5CJA1Hbutqc) | • [Oracle AI Vector Search LangChain (`OracleVS`) Integration Docs](https://python.langchain.com/docs/integrations/vectorstores/oracle/)<br>• [LangChain Chroma Integration Docs](https://python.langchain.com/docs/integrations/vectorstores/chroma/) | Shows how to wrap your **Layer-08 Vector Stores** (`Oracle 26ai` and `ChromaDB`)[cite: 2] as custom or native LangChain `BaseRetriever` components with dynamic metadata filters. |
| **04** | **Agentic RAG & Multi-Turn Conversational Memory** | **Krish Naik** & **Dhaval Patel (`codebasics`)** | • [Building Multi-Agentic AI RAG With Vector Database (Krish Naik)](http://www.youtube.com/watch?v=4MTtfTZnH5Y)<br>• [Live Build Agentic AI Chatbot Using LangGraph & LangChain (Krish Naik)](http://www.youtube.com/watch?v=HCSPIH3I-vc)<br>• [Chat With Multiple Documents With LangChain And Google Gemini Pro (Krish Naik)](http://www.youtube.com/watch?v=uus5eLz6smA) | • [LangChain Conversational RAG & Chat History Docs](https://python.langchain.com/docs/tutorials/qa_chat_history/) | Teaches how to extract structured SQL filters (`customer_id=501`, `customer_tier='PLATINUM'`) automatically from a user's natural-language question before querying Layer-08[cite: 2]! |
| **05** | **Sub-Layer 9B (Part 1): Serving LangChain RAG as a REST API with `FastAPI`** | **Krish Naik**, **Navin Reddy (`Telusko`)** & **freeCodeCamp** | • [3-LangChain Series: Production-Grade Deployment LLM As API With LangChain And FastAPI (Krish Naik)](http://www.youtube.com/watch?v=XWB5DXP-DO8)<br>• [FastAPI for Beginners - Python Web Framework Full Course (Telusko)](http://www.youtube.com/watch?v=Lu8lXXlstvM)<br>• [Introduction To FastAPI - How To Create APIs Using FastAPI (Krish Naik)](http://www.youtube.com/watch?v=WU65u9d-97c)<br>• [FastAPI Course for Beginners (freeCodeCamp)](http://www.youtube.com/watch?v=tLKKmouUams) | • [FastAPI Official Tutorial & Swagger UI Docs](https://fastapi.tiangolo.com/tutorial/) | **Krish Naik's** `LangChain + FastAPI` deployment video and **Navin Reddy's (`Telusko`)** course explain async endpoints (`async def`), Pydantic request/response contracts, and OpenAPI `/docs`[cite: 2]. |
| **06** | **Sub-Layer 9B (Part 2): Building the Interactive Web Chat UI with `Streamlit`** | **Sven Bosau**, **Streamlit Team** & **Hackers Realm** | • [Build a Streamlit Chatbot FAST (Sven Bosau)](http://www.youtube.com/watch?v=sBhK-2K9bUc)<br>• [Introducing Streamlit Chat Elements (`st.chat_message` & `st.chat_input`) (Official Streamlit)](http://www.youtube.com/watch?v=4sPnOqeUDmk)<br>• [Creating a ChatGPT-Style Chatbot with Streamlit & LLMs Step-by-Step (Hackers Realm)](http://www.youtube.com/watch?v=jYY24eNTYNg) | • [Streamlit Build a Basic LLM Chat App Official Guide](https://docs.streamlit.io/develop/tutorials/llms/build-conversational-apps) | Shows how to build a clean, ChatGPT-style Banking Copilot UI in pure Python (`st.chat_message`, `st.chat_input`, `st.session_state`) without needing HTML/CSS/React[cite: 2]! |

---

## 🔍 Step-by-Step Deep Dive: Exact Syllabus, CDC-to-RAG Mapping & Mini-Projects

### Step 01: Real-Time RAG vs. Static RAG & LLM Fine-Tuning (Week 43 — Part A)
* **Why Real-Time CDC-Grounded RAG Wins in Enterprise Interviews:**
  In every AI Data Engineer interview, you will be asked: *"Should we fine-tune an LLM on our banking transactions, or use Real-Time RAG?"*
  * **Why Fine-Tuning Fails for Operational Data:** Fine-tuning bakes static patterns into model weights, costs thousands of dollars per run, cannot unlearn deleted customer records (violating privacy laws), and is **instantly outdated** 3 seconds later when a customer's UPI dispute is refunded in Oracle 26ai[cite: 2]!
  * **Why Your Real-Time CDC RAG Pipeline (`Layers 1–9`) Wins:** The LLM stays frozen as a reasoning engine while your **Oracle GoldenGate 26ai + Debezium ➔ Kafka ➔ PySpark ➔ Delta Lake ➔ dbt ➔ Embedding ➔ Vector DB** pipeline injects live facts from **3 seconds ago** directly into the LLM prompt at query time[cite: 2]!

### Step 02: Sub-Layer 9A (Part 1) — LangChain Core & LCEL Mastery (Week 43 — Part B)
* **Why It Matters:** Modern **LangChain (`v0.3+`)** uses **LCEL (LangChain Expression Language)** with the Unix-style pipe operator (`prompt | llm | output_parser`) to compose modular, streaming-ready RAG chains[cite: 2].
* **Exact Topics to Master (`Sub-Layer 9A`):**
  * `- [ ]` **ChatPromptTemplates (`SystemMessage` + `HumanMessage`):** Structuring strict system instructions that separate trusted retrieved database context from untrusted user input.
  * `- [ ]` **Dual-LLM Model Agnostic Setup:**
    1. **Cloud Free Tier (`ChatGoogleGenerativeAI`):** Using `gemini-2.5-flash` / `gemini-1.5-flash` via Google AI Studio Free Tier.
    2. **100% Offline Local LLM (`ChatOllama`):** Running `llama3.2:3b` or `qwen2.5:3b` locally in Docker so your pipeline works even with zero internet access.
  * `- [ ]` **Structured Output Enforcement (`llm.with_structured_output(PydanticModel)`):** Forcing the LLM to return a deterministic Pydantic JSON object containing `answer`, `cited_chunk_ids`, `cited_oracle_scn`, `confidence_score`, and `pii_redacted_verified: bool`.

### Step 03: Sub-Layer 9A (Part 2) — Connecting LangChain to Your Layer-08 Vector DB (Week 44 — Part A)
* **Why It Matters:** Connects **Sub-Layer 9A (`LangChain RAG Pipeline`)** directly to your **Layer-08 (`Oracle 26ai AI Vector Search` & `ChromaDB / Pinecone`)** hybrid index so the LLM answers using data from 3 seconds ago[cite: 2].
* **Exact 1-to-1 Architectural Flow (User Question ➔ Sub-Second Grounded Answer):**

| RAG Execution Stage | Component in `FinStream-AI` | Latency Budget | What Happens Under the Hood |
| :--- | :--- | :--- | :--- |
| **1. Metadata Filter Extraction** | LangChain Query Analyzer / FastAPI Request | `~5 ms` | Extracts hard SQL filters (`customer_id=501`, `customer_tier="PLATINUM"`, `city="Pune"`)[cite: 2]. |
| **2. Query Vectorization** | Layer-07 Embedding Model (`all-MiniLM-L6-v2` / `Gemini`) | `~15 ms` | Converts user question into a normalized `384`/`768`-dim float vector[cite: 2]. |
| **3. Hybrid Vector Retrieval** | **Layer-08 (`Oracle 26ai` `VECTOR_DISTANCE` / `ChromaDB`)** | `~8 ms` | Filters by `WHERE customer_id = 501` and ranks top-K chunks by Cosine Similarity[cite: 2]. |
| **4. Context Assembly & Guardrail** | **Layer-09A (`LangChain LCEL Prompt`)** | `~2 ms` | Formats retrieved chunks with `[Chunk_ID | Oracle_SCN | Updated_At]` and verifies `[Aadhaar Redacted]` compliance. |
| **5. Grounded LLM Generation** | **Layer-09A (`Gemini` / `Ollama` LLM)** | `~600 ms` | Synthesizes the answer strictly from retrieved context and attaches `Oracle Commit SCN` citations. |

### Step 04: Sub-Layer 9A (Part 3) — Zero-Hallucination Prompting, SCN Citations & PII Guardrails (Week 44 — Part B)
* **Why Banking & Enterprise AI Requires Strict Grounding:**
  An enterprise AI Copilot must **never** guess a customer's account balance or invent a refund status. Furthermore, it must **never** echo or expose sensitive government identifiers.
* **Exact Guardrails to Build into Your `Sub-Layer 9A` RAG Chain:**
  * `- [ ]` **1. Closed-World Grounding Rule:** Instruct the LLM: *"Answer strictly and exclusively using the provided `RETRIEVED_CDC_CONTEXT`. If the context does not contain the answer, state: `'Insufficient live database context to verify this request.'` Never extrapolate balances or transaction statuses."*
  * `- [ ]` **2. Mandatory `Oracle SCN` & Timestamp Provenance Citations:** Every answer must cite the exact `chunk_id` and `oracle_scn` (e.g., ``) proving to the user how fresh the data is!
  * `- [ ]` **3. Input & Output PII Sanitization Guardrail:**
    * If a user accidentally types a sensitive national ID or unmasked PAN inside their chat question, scrub it to `[Aadhaar Redacted]` / `AB***1234F` **before** logging or sending the prompt to the LLM[cite: 2].
    * Assert that the LLM's final response preserves `[Aadhaar Redacted]` and contains zero raw forbidden ID digits.
* **Hands-On Mini-Project 9A:** Update Customer `501`'s UPI transaction status from `FAILED` to `REFUNDED` in **Oracle 26ai (`Layer-01`)**, let it propagate through **Layers 2–8**, and immediately ask your LangChain RAG chain: *"What is the current status of Customer 501's UPI dispute and at what Oracle SCN was it updated?"* Verify that the LLM answers `"REFUNDED"` with the new `SCN` within 3 seconds[cite: 2]!

### Step 05: Sub-Layer 9B (Part 1) — Exposing Your AI Agent as a REST API with `FastAPI` (Week 45 — Part A)
* **Why `FastAPI` is the #1 Standard for AI Microservices (`Sub-Layer 9B`[cite: 2]):**
  Data science notebooks (`.ipynb`) cannot be called by mobile banking apps, Slack bots, or web frontends. **FastAPI** wraps your LangChain RAG pipeline into an asynchronous, auto-documented, high-concurrency **REST API microservice**[cite: 2].
* **Exact FastAPI Engineering Concepts to Master (`Sub-Layer 9B`[cite: 2]):**
  * `- [ ]` **Strict Pydantic Request & Response Schemas (`BaseModel`):**
    * `RAGQueryRequest`: `query` (str), `customer_id` (Optional[int]), `customer_tier` (Optional[str]), `city` (Optional[str]), `top_k` (int = 3), `engine` (`"oracle"` | `"chroma"` | `"both"`).
    * `RAGQueryResponse`: `answer` (str), `citations` (List[CitationItem]), `Freshness_max_oracle_scn` (int), `retrieval_latency_ms` (float), `total_latency_ms` (float), `pii_guardrail_passed` (bool).
  * `- [ ]` **Core Production Endpoints to Build:**
    * `GET /health`: Verifies live connectivity to **Oracle 26ai AI Vector Search**, **ChromaDB**, and the **LLM provider**.
    * `POST /api/v1/rag/query`: Executes the end-to-end **Layer-08 Hybrid Search + Layer-09A LangChain RAG chain** and returns the grounded response with `SCN` citations[cite: 2].
    * `POST /api/v1/rag/retrieve-only`: Returns the raw top-K hybrid vector matches and Cosine Similarity scores for debugging retrieval recall without calling the LLM.
  * `- [ ]` **Automatic OpenAPI / Swagger UI (`/docs`):** Testing your AI Agent interactively in the browser at `http://localhost:8090/docs` or via `curl`[cite: 2].

### Step 06: Sub-Layer 9B (Part 2) — Interactive Web Chat UI with `Streamlit` (Week 45 — Part B)
* **Why `Streamlit` Completes Your Portfolio Demo (`Sub-Layer 9B`[cite: 2]):**
  When a hiring manager or VP of Engineering clicks your GitHub repository or watches your 2-minute demo video, a visual **Streamlit Copilot Dashboard** makes your entire 9-layer architecture come alive[cite: 2]!
* **Exact Streamlit Features to Build (`Sub-Layer 9B`[cite: 2]):**
  * `- [ ]` **Sidebar Live CDC & Vector Controls:**
    * Dropdown filters for `Customer ID` (`All`, `501`, `502`, `503`), `Customer Tier` (`All`, `PLATINUM`, `GOLD`, `SILVER`), and `Vector DB Engine` (`Oracle 26ai HNSW` vs. `ChromaDB HNSW`)[cite: 2].
    * Live telemetry badges showing **Latest Synced Oracle Commit `SCN`**, **Retrieval Latency (`ms`)**, and **PII Guardrail Status (`[Aadhaar Redacted]` Verified)**.
  * `- [ ]` **Interactive Chat Interface (`st.chat_message` & `st.chat_input`):**
    * Maintains multi-turn conversation history in `st.session_state.messages`.
    * Displays an expandable **"🔍 View Live Retrieved CDC Context & Vector Similarity Scores"** drawer underneath every AI answer so interviewers can see the exact `chunk_id`, `cosine_similarity`, `oracle_scn`, and `context_md5_hash` fetched from Layer-08[cite: 2]!

### Step 07 & Step 08: Linux Hardening (`/etc`, `/opt`, `/var/log`) & Cron RAG Health Monitoring (Week 46 — Buffer & Milestone #3 Capstone)
* **Why It Completes Layer-09:** Applies your **Linux File System, Octal Permission Model, and Cron Automation** standards[cite: 5] to your production AI Agent microservice:
  * `- [ ]` Install the FastAPI & Streamlit RAG serving application inside `/opt/rag_agent`[cite: 5].
  * `- [ ]` Store sensitive LLM/Vector DB credentials inside `/etc/pipeline/rag_agent.env` locked down with `chmod 600` (`rw-------` — readable and writable only by the `data_eng` owner)[cite: 5].
  * `- [ ]` Secure the automated RAG health & groundedness smoke-test script `/opt/rag_agent/scripts/check_rag_agent_health.sh` with `chmod 750` (`rwxr-x---` — owner `rwx`, `analytics` group `r-x`, others zero access)[cite: 5].
  * `- [ ]` Register a weekday `crontab` job (`*/30 * * * 1-5` — every 30 minutes Monday through Friday) that queries `/health` and runs a synthetic RAG citation check, appending both standard output and error logs to `/var/log/rag_agent_health.log`[cite: 5].

---

## 🏆 Layer-09 Master Capstone Deliverable (Connecting Layer-08 ➔ Layer-09 ➔ Layer-10)

**Project Name:** `finstream-layer9-realtime-rag-agent` — *Real-Time CDC-Grounded Banking AI Copilot (`LangChain` + `FastAPI` + `Streamlit`) Powered by `Oracle 26ai AI Vector Search` & `ChromaDB`*[cite: 2]

### How the Dots Connect Across Layers:
1. **Input from Layer-08:** Connects directly to your sub-10ms **Layer-08 Hybrid Vector Search Engine** (`Oracle 26ai AI Vector Search` & `ChromaDB`) containing live, CDC-synchronized customer 360 embeddings stamped with `oracle_scn` and `context_md5_hash`[cite: 2].
2. **Execution in Layer-09:**
   * **Sub-Layer 9A (LangChain Real-Time RAG Pipeline):** Converts the user's question into a query embedding, executes a metadata-filtered Cosine Similarity search against Layer-08, scrubs any input/output PII (`[Aadhaar Redacted]`), and synthesizes a zero-hallucination answer with mandatory `Oracle Commit SCN` citations[cite: 2].
   * **Sub-Layer 9B (FastAPI + Streamlit Serving):** Exposes the RAG pipeline as a production **FastAPI REST service (`Port 8090`)** consumed by an interactive **Streamlit Banking Copilot UI (`Port 8501`)**[cite: 2].
3. **Output to Layer-10:** Delivers a fully containerized, REST-accessible AI Data Platform ready to be orchestrated end-to-end by **Apache Airflow** and deployed automatically via **GitHub Actions CI/CD** in **Layer-10**—unlocking **Career Milestone #3 (Real-Time AI & Streaming Data Platform Engineer — ₹28–48 LPA)**[cite: 2]!

---

## ✅ Layer-09 Execution Checklist (Weeks 43–46 Tracker)

- [ ] **Week 43 (Part A):** Complete **Step 01 (Real-Time RAG vs. Static RAG & Fine-Tuning)** — Articulate why CDC-driven RAG prevents stale answers and satisfies Right-to-be-Forgotten deletes.
- [ ] **Week 43 (Part B):** Complete **Step 02 (`Sub-Layer 9A`: LangChain & LCEL)** — Master `ChatPromptTemplate`, LCEL pipe chains (`|`), and structured Pydantic outputs with Gemini / Ollama[cite: 2].
- [ ] **Week 44 (Part A):** Complete **Step 03 (`Sub-Layer 9A`: Vector DB Retriever Integration)** — Connect LangChain to your Layer-08 **Oracle 26ai AI Vector Search** and **ChromaDB** hybrid search router[cite: 2].
- [ ] **Week 44 (Part B):** Complete **Step 04 (`Sub-Layer 9A`: Grounding, SCN Citations & PII Guardrails)** — Enforce closed-world prompting, mandatory `Oracle SCN` citations, and `[Aadhaar Redacted]` input/output sanitization.
- [ ] **Week 45 (Part A):** Complete **Step 05 (`Sub-Layer 9B`: FastAPI REST Microservice)** — Build `/health`, `/api/v1/rag/query`, and `/api/v1/rag/retrieve-only` endpoints with Swagger UI (`/docs`)[cite: 2].
- [ ] **Week 45 (Part B):** Complete **Step 06 (`Sub-Layer 9B`: Streamlit Web Chat UI)** — Build the interactive Banking Copilot UI (`st.chat_message`) with live `Oracle SCN` and Cosine Similarity inspection drawers[cite: 2].
- [ ] **Week 46 (Buffer & Milestone #3 Capstone):** Complete **Steps 07, 08 & Layer-09 Master Capstone Project** — Secure `/etc/pipeline/rag_agent.env` (`chmod 600`) and `/opt/rag_agent/scripts/check_rag_agent_health.sh` (`chmod 750`), configure the weekday `crontab` health audit (`*/30 * * * 1-5`) logging to `/var/log/rag_agent_health.log`[cite: 5], and verify a 3-second end-to-end CDC-to-AI answer[cite: 2]!
