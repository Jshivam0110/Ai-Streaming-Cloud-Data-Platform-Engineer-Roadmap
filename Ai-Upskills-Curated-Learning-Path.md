# 🧠 Master AI Engineering Learning Path (Zero to Production Expert)

<div align="center">

![Roadmap](https://img.shields.io/badge/Roadmap-Phase_0_to_Phase_6-2563eb?style=for-the-badge&logo=github)
![Level](https://img.shields.io/badge/Level-Beginner_to_Production_Architect-16a34a?style=for-the-badge)
![Style](https://img.shields.io/badge/Learning_Style-Visual_Diagrams_%2B_Hands--On_Code-9333ea?style=for-the-badge)
![Audience](https://img.shields.io/badge/Curation-Indian_%26_Global_Clarity--First_Educators-ea580c?style=for-the-badge)

</div>

> [!NOTE]
> **Why This Curated Path Works:** Every tutorial below was hand-picked for **visual intuition (animations, lightboards, and architecture flowcharts)**, **plain-English clarity** (featuring top educators like *Krish Naik, Codebasics/Dhaval Patel, StatQuest, 3Blue1Brown, Andrej Karpathy, Andrew Ng, IBM Technology,* and *Dave Ebbelaar*), and **production relevance**.

---

## 🔄 Pedagogical Prerequisite Adjustments (Read Before Starting)

> [!TIP]
> **3 Smart Sequence Adjustments Made for Faster Learning:**
> 1. **Inside Phase 0 (Code First, Then Math):** Complete **Module 0.1 (Typed/Async Python & Pydantic)** *alongside* **Module 0.2 (Vectors & Cosine Similarity)** so you can immediately write Python code to test the math you see in the animations.
> 2. **Inside Phase 2 (Overview Before Deep Dive):** Watch Andrej Karpathy's **1-Hour Intro to LLMs** *before* diving into 3Blue1Brown's **Self-Attention matrix math** and **Tokenizer code** so you see the big picture first.
> 3. **Inside Phase 5 (Pure Python Agents Before Frameworks):** Build a basic agent loop in **Pure Python (using Phase 3 Tool Calling + Pydantic)** *before* learning **LangGraph**, so frameworks never feel like "black-box magic."

---

## 🎨 Color-Coded Master Flowchart (GitHub Mermaid.js)

```mermaid
flowchart TD
    subgraph P0["🟦 PHASE 0: AI MATH INTUITION & PYTHON FOUNDATIONS"]
        direction LR
        P0_1["<b>0.1 Typed/Async Python & Pydantic</b><br/>Type Hints • Pydantic • AsyncIO"] --> P0_2["<b>0.2 Vectors & Cosine Similarity</b><br/>1D Arrays • Dot Product • Cosine Math"] --> P0_3["<b>0.3 Probability & Drift Stats</b><br/>Distributions • p95/p99 • Data Drift"]
    end

    subgraph P1["🟩 PHASE 1: CLASSICAL MACHINE LEARNING & FEATURE ENGINEERING"]
        direction LR
        P1_1["<b>1.1 Supervised & Unsupervised ML</b><br/>Bias/Variance • Classification/Regression"] --> P1_2["<b>1.2 Tabular Models</b><br/>XGBoost • Gradient Boosted Trees"] --> P1_3["<b>1.3 Feature Stores</b><br/>Feast • Offline Iceberg + Online Redis"]
    end

    subgraph P2["🟪 PHASE 2: DEEP LEARNING, TRANSFORMERS & EMBEDDINGS"]
        direction LR
        P2_1["<b>2.1 Neural Nets & Self-Attention</b><br/>Transformers • Q/K/V Attention"] --> P2_2["<b>2.2 Tokenization & Context Windows</b><br/>BPE Tokenizers • Context Limits"] --> P2_3["<b>2.3 Text-to-Vector Embeddings</b><br/>Word2Vec • Dense Semantic Space"]
    end

    subgraph P3["🟧 PHASE 3: PROGRAMMATIC LLM ENGINEERING"]
        direction LR
        P3_1["<b>3.1 Prompt-as-Code & CoT</b><br/>System Prompts • Temp 0.0 • Reasoning"] --> P3_2["<b>3.2 Structured JSON Outputs</b><br/>Pydantic Schemas • Deterministic JSON"] --> P3_3["<b>3.3 Function / Tool Calling</b><br/>External APIs • DB Tool Execution"]
    end

    subgraph P4["🟨 PHASE 4: VECTOR DATABASES & PRODUCTION RAG"]
        direction LR
        P4_1["<b>4.1 Semantic Chunking</b><br/>5 Levels of Splitting • Metadata"] --> P4_2["<b>4.2 Vector DBs & HNSW Indexing</b><br/>Qdrant/Milvus • HNSW Graph Search"] --> P4_3["<b>4.3 Hybrid Search & Reranking</b><br/>Dense Vector + BM25 + Cross-Encoder"]
    end

    subgraph P5["🟥 PHASE 5: AGENTIC AI WORKFLOWS & MODEL CONTEXT PROTOCOL"]
        direction LR
        P5_1["<b>5.1 Workflows vs. Agents</b><br/>Deterministic Flows vs. Autonomous Loops"] --> P5_2["<b>5.2 Stateful Agent Graphs</b><br/>LangGraph • Memory • Checkpointers"] --> P5_3["<b>5.3 Standardized Tooling (MCP)</b><br/>MCP Servers • Client/Host Architecture"]
    end

    subgraph P6["🟫 PHASE 6: LLMOPS, EVALUATION, GUARDRAILS & SECURITY"]
        direction LR
        P6_1["<b>6.1 Quantitative Evals (Ragas)</b><br/>Faithfulness • Context Recall/Precision"] --> P6_2["<b>6.2 PII Masking & Guardrails</b><br/>Prompt Injection • PII Redaction"] --> P6_3["<b>6.3 Observability & Caching</b><br/>Langfuse Tracing • Redis Semantic Cache"]
    end

    P0 --> P1 --> P2 --> P3 --> P4 --> P5 --> P6

    style P0 fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style P1 fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#0f172a
    style P2 fill:#f3e8ff,stroke:#7e22ce,stroke-width:2px,color:#0f172a
    style P3 fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#0f172a
    style P4 fill:#fef9c3,stroke:#a16207,stroke-width:2px,color:#0f172a
    style P5 fill:#ffe4e6,stroke:#be123c,stroke-width:2px,color:#0f172a
    style P6 fill:#f1f5f9,stroke:#334155,stroke-width:2px,color:#0f172a
```

---

## 🟦 PHASE 0: AI Math Intuition & Python Foundations
![Phase 0](https://img.shields.io/badge/Phase_0-Prerequisite_Layer-1d4ed8?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Vectors_%7C_Stats_%7C_Pydantic_%7C_AsyncIO-3b82f6?style=flat-square)

> [!IMPORTANT]
> **Goal:** Strip away the "magic" of AI by seeing how vectors and cosine similarity work visually, while learning how to write strict, asynchronous Python services using `Pydantic` and `asyncio`.

| Order & Module | Learning Type | Curated Video Title & Direct Link | Educator & Style | What You Will Master |
| :--- | :--- | :--- | :--- | :--- |
| **0.1a** Typed Python & Pydantic | 💻 Practical Code | [Pydantic Tutorial • Solving Python's Biggest Problem](https://www.youtube.com/watch?v=XIdQ6gO3Anc) | **pixegami** *(Visual diagrams + clean code)* | Type hints, data validation, JSON serialization, and catching bad data schemas early. |
| **0.1b** Production Pydantic | 🏗️ Architecture | [Why Python Needs Pydantic for Real Applications](https://www.youtube.com/watch?v=502XOB0u8OY) | **ArjanCodes** *(Software architecture)* | Designing clean, production-grade data contracts in Python before connecting to LLMs. |
| **0.1c** Async Python Core | 💻 Practical Code | [Python Tutorial: AsyncIO - Complete Guide with Animations](https://www.youtube.com/watch?v=oAkLSJNr5zY) *(or 25-min fast track: [Asyncio Full Tutorial](https://www.youtube.com/watch?v=Qb9s3UiMSTA))* | **Corey Schafer / Tech With Tim** *(Animated event loops)* | Event loops, `async`/`await`, and running concurrent API/database calls without blocking. |
| **0.2a** Vectors & Dot Product | 📐 Visual Math | [Vectors \| Chapter 1, Essence of Linear Algebra](https://www.youtube.com/watch?v=fNk_zzaMoSs) & [Dot Products and Duality \| Chapter 9](https://www.youtube.com/watch?v=LyGKycYT2v0) | **3Blue1Brown** *(Gold-standard geometric animation)* | Visual intuition for how lists of numbers live in space and how dot products measure alignment. |
| **0.2b** Cosine Similarity | 📐 Visual Math + Code | [Cosine Similarity, Clearly Explained!!!](https://www.youtube.com/watch?v=e9U0QAFbfLI) & [Cosine Similarity & Distance Explained](https://www.youtube.com/watch?v=m_CooIRM3UI) | **StatQuest** & **codebasics (Dhaval Patel)** | Step-by-step math behind vector search, angles between vectors, and why cosine beats Euclidean distance for text. |
| **0.3** Probability & Drift Stats | 📊 Foundation Lecture | [Complete Statistics For Data Science In 6 Hours](https://www.youtube.com/watch?v=LZzq1zSL1bs) | **Krish Naik** *(Whiteboard + Indian-friendly pacing)* | Mean, variance, percentiles (`p50`, `p95`, `p99`), probability distributions, and detecting data shift. |

- [ ] **Phase 0 Milestone Check:** Write an `async` Python script validated with `Pydantic` that calculates the Cosine Similarity between two `NumPy` arrays from scratch.

---

## 🟩 PHASE 1: Classical Machine Learning & Feature Engineering
![Phase 1](https://img.shields.io/badge/Phase_1-Predictive_AI_Core-15803d?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-ML_Foundations_%7C_XGBoost_%7C_Feast_%26_Redis-22c55e?style=flat-square)

> [!IMPORTANT]
> **Goal:** Understand how tabular enterprise data (rows and columns) powers fraud, churn, and recommendation models—and how **Feature Stores (`Feast` + `Redis`)** serve real-time features in `<10ms` without data leakage.

| Order & Module | Learning Type | Curated Video Title & Direct Link | Educator & Style | What You Will Master |
| :--- | :--- | :--- | :--- | :--- |
| **1.1a** ML Core Intuition | 🧠 Concept + Diagrams | [A Gentle Introduction to Machine Learning](https://www.youtube.com/watch?v=Gv9_4yMHFhI) | **StatQuest with Josh Starmer** *(Step-by-step visual diagrams)* | Supervised vs. unsupervised learning, training vs. testing, and how models learn from tables. |
| **1.1b** Overfitting & Leakage | 🧠 Concept + Diagrams | [Machine Learning Fundamentals: Bias and Variance](https://www.youtube.com/watch?v=EuBBz3bI-aA) | **StatQuest with Josh Starmer** *(Visual charts)* | Why models fail in production (overfitting/underfitting) and how to evaluate accuracy properly. |
| **1.2a** XGBoost Internals | 📐 Visual Algorithm | [XGBoost Part 1: Regression](https://www.youtube.com/watch?v=OtD8wVaFm6E) & [XGBoost Part 2: Classification](https://www.youtube.com/watch?v=8b1JEDvenQU) | **StatQuest with Josh Starmer** *(Tree-by-tree visual walkthrough)* | How Gradient Boosted Decision Trees work under the hood—the #1 algorithm for tabular enterprise data. |
| **1.2b** End-to-End XGBoost | 💻 Practical Code | [XGBoost in Python from Start to Finish](https://www.youtube.com/watch?v=GrJP9FLV3FE) | **StatQuest with Josh Starmer** *(Hands-on Python)* | Cleaning missing data, one-hot encoding, hyperparameter tuning, and building an XGBoost pipeline. |
| **1.3a** Feature Store Architecture | 🏗️ Architecture | [What is a Feature Store for Machine Learning?](https://www.youtube.com/watch?v=DESBDukN9gw) | **Hopsworks** *(4-min architecture diagram)* | Dual-database design (Offline lakehouse for training vs. Online low-latency store for live inference) and point-in-time correctness. |
| **1.3b** Feast + Kafka + Redis | 💻 Practical Demo | [Feast as Feature Store in ML \| Live Demo](https://www.youtube.com/watch?v=iZ8R_EUf_pM) & [Real-Time ML Features with Feast, Spark, Redis & Kafka](https://www.youtube.com/watch?v=WvdLydIAD44) | **Ashutosh Tripathi** & **TMLS** *(End-to-end MLOps)* | Defining feature views, preventing data leakage (`get_historical_features`), and materializing live features to `Redis` (`get_online_features`). |

- [ ] **Phase 1 Milestone Check:** Train an `XGBoost` model on tabular data and serve its input features via a local `Feast` + `Redis` online feature store.

---

## 🟪 PHASE 2: Deep Learning, Transformers & Embeddings
![Phase 2](https://img.shields.io/badge/Phase_2-Generative_AI_Internals-7e22ce?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Transformers_%7C_Tokenizers_%7C_Embeddings-a855f7?style=flat-square)

> [!IMPORTANT]
> **Goal:** Understand exactly what happens inside an LLM—how raw text is split into **Tokens**, turned into **Dense Vector Embeddings**, and processed through **Self-Attention layers**.

| Order & Module | Learning Type | Curated Video Title & Direct Link | Educator & Style | What You Will Master |
| :--- | :--- | :--- | :--- | :--- |
| **2.1a** Big-Picture LLM Internals | 🎓 Masterclass | [[1hr Talk] Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) | **Andrej Karpathy** *(Ex-OpenAI/Tesla Director; zero fluff)* | Pre-training vs. fine-tuning, how LLMs "dream" tokens, scaling laws, and LLM system architecture. |
| **2.1b** Transformers & Attention | 📐 Visual Animation | [Transformers, the tech behind LLMs \| Chapter 5](https://www.youtube.com/watch?v=wjZofJX0v4M) & [Attention in Transformers, step-by-step \| Chapter 6](https://www.youtube.com/watch?v=eMlx5fFNoYc) | **3Blue1Brown** *(3D matrix & vector animations)* | Queries (`Q`), Keys (`K`), Values (`V`), self-attention weights, and how context shifts word meaning mathematically. |
| **2.2** Tokenization & Context | 💻 Concept + Code | [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) | **Andrej Karpathy** *(Step-by-step coding lecture)* | Byte-Pair Encoding (BPE), why LLMs struggle with spelling/arithmetic, token costs, and context window mechanics. |
| **2.3a** Embeddings Intuition | 🧠 Lightboard Diagram | [What are Word Embeddings?](https://www.youtube.com/watch?v=wgfSDrqYMJ4) | **IBM Technology** *(9-min lightboard diagram)* | How words, sentences, and database rows map into multi-dimensional semantic vector coordinates. |
| **2.3b** Word2Vec & Vector Math | 💻 Concept + Code | [What is Word2Vec? A Simple Explanation](https://www.youtube.com/watch?v=hQwFeIupNP0) | **codebasics (Dhaval Patel)** *(Simple visual analogies + Python)* | Semantic arithmetic (`King - Man + Woman = Queen`), fixed-size embedding dimensions, and generating vectors in Python. |

- [ ] **Phase 2 Milestone Check:** Convert 1,000 text records into 1,536-dimensional vector embeddings using `Sentence-Transformers` and inspect their similarity scores.

---

## 🟧 PHASE 3: Programmatic LLM Engineering
![Phase 3](https://img.shields.io/badge/Phase_3-Reliable_Model_Interfaces-c2410c?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Prompt_as_Code_%7C_Pydantic_JSON_%7C_Tool_Calling-f97316?style=flat-square)

> [!IMPORTANT]
> **Goal:** Stop using LLMs like chat websites and start programming them like deterministic backend microservices using **Prompt-as-Code**, **Pydantic Structured JSON Outputs**, and **Function/Tool Calling**.

| Order & Module | Learning Type | Curated Video Title & Direct Link | Educator & Style | What You Will Master |
| :--- | :--- | :--- | :--- | :--- |
| **3.1** Prompt-as-Code & CoT | 🎓 Full Course | [Full AI Prompting Course with Andrew Ng](https://www.youtube.com/watch?v=8ib4Qnh2HFE) | **DeepLearning.AI (Andrew Ng)** *(Clear slides + Python notebooks)* | System prompts, delimiters, few-shot prompting, Chain-of-Thought (CoT) reasoning, and iterative prompt development. |
| **3.2a** Structured JSON Outputs | 💻 Practical Code | [OpenAI Structured Output - All You Need to Know](https://www.youtube.com/watch?v=fuMKrKlaku4) | **Dave Ebbelaar** *(Production Python walkthrough)* | Forcing LLMs to adhere 100% to strict `Pydantic` schemas so downstream databases and pipelines never break. |
| **3.2b** Type-Safe AI Pipelines | 💻 Practical Code | [How to Build AI Agents with PydanticAI (Beginner Tutorial)](https://www.youtube.com/watch?v=zcYtSckecD8) | **Dave Ebbelaar** *(Clean Python code)* | Dependency injection, schema validation, and type-safe structured responses in production Python apps. |
| **3.3a** Tool Calling Architecture | 🧠 Lightboard Diagram | [What is Tool Calling? Connecting LLMs to Your Data](https://www.youtube.com/watch?v=h8gMhXYAv1k) | **IBM Technology** *(5-min lightboard flowchart)* | How an LLM decides *which* function to call, generates the JSON arguments, and reads back the API/DB result. |
| **3.3b** Deep-Dive Function Calling | 💻 Practical Code | [LLM Function Calling - AI Tools Deep Dive](https://www.youtube.com/watch?v=gMeTK6zzaO4) & [OpenAI Function Calling Beginner Tutorial](https://www.youtube.com/watch?v=aqdWSYWC_LI) | **Adam Lucek** & **Dave Ebbelaar** *(Code-along)* | Writing Python tool definitions, handling multi-tool execution loops, and connecting LLMs to live SQL databases. |

- [ ] **Phase 3 Milestone Check:** Build a Python service that takes unstructured customer text, calls an LLM with `Pydantic` Structured Outputs + Function Calling, and inserts validated JSON rows into PostgreSQL.

---

## 🟨 PHASE 4: Vector Databases & Production RAG
![Phase 4](https://img.shields.io/badge/Phase_4-Grounding_AI_in_Enterprise_Data-a16207?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Semantic_Chunking_%7C_HNSW_%7C_Hybrid_RAG_%26_Reranking-eab308?style=flat-square)

> [!IMPORTANT]
> **Goal:** Architect enterprise **Retrieval-Augmented Generation (RAG)** pipelines that split documents intelligently, index millions of vectors via **HNSW graphs**, and combine **BM25 Keyword + Dense Vector Search + Cross-Encoder Reranking**.

| Order & Module | Learning Type | Curated Video Title & Direct Link | Educator & Style | What You Will Master |
| :--- | :--- | :--- | :--- | :--- |
| **4.1** Semantic Chunking | 🎓 Masterclass | [The 5 Levels Of Text Splitting For Retrieval](https://www.youtube.com/watch?v=8OJC21T2SL4) | **Greg Kamradt** *(The industry-standard visual + code guide)* | Character splitting ➔ Recursive structure splitting ➔ Document-specific (Markdown/Code) ➔ Semantic embedding-based chunking ➔ Agentic chunking. |
| **4.2a** Vector DB Architecture | 🧠 Lightboard + Visual | [What is a Vector Database?](https://www.youtube.com/watch?v=gl1r1XV0SLw) & [Vector Databases Simply Explained! (Embeddings & Indexes)](https://www.youtube.com/watch?v=dN0lsF2cvm4) | **IBM Technology** & **AssemblyAI** *(Lightboard + animations)* | Why relational databases fail at high-dimensional search and how Vector DBs store embeddings + metadata payloads. |
| **4.2b** HNSW Graph Internals | 📐 Visual Algorithm | [Vector Database Search - HNSW Explained](https://www.youtube.com/watch?v=77QH0Y2PYKg) & [HNSW Algorithm Explained](https://www.youtube.com/watch?v=cZyTZ-EMskI) | **DataMListic** & **Redis** *(Animated multi-layer graphs)* | How **Hierarchical Navigable Small World (HNSW)** skip-lists and proximity graphs achieve sub-10ms approximate nearest neighbor (ANN) search. |
| **4.3a** Complete RAG Pipeline | 💻 Crash Course | [Complete RAG Crash Course With LangChain In 2 Hours](https://www.youtube.com/watch?v=o126p1QN_RI) | **Krish Naik** *(End-to-end architecture + code)* | Document loaders, chunking, embedding models, vector stores, and retrieval chains explained from scratch. |
| **4.3b** Hybrid Search + Reranking | 💻 Production Code | [The Complete Guide to Hybrid Search in RAG (BM25 + Embeddings + Reranker)](https://www.youtube.com/watch?v=XvKiTfd6Xvo) & [Advanced RAG 03 - Hybrid Search BM25](https://www.youtube.com/watch?v=lYxGYXjfrNI) | **Dave Ebbelaar** & **Sam Witteveen** *(Production RAG code)* | Combining Sparse Keyword Search (`BM25`) + Dense Vector Search via Reciprocal Rank Fusion (`RRF`), followed by Cross-Encoder Reranking. |

- [ ] **Phase 4 Milestone Check:** Deploy a `Qdrant` or `Milvus` Vector DB using `HNSW` indexing that runs Hybrid Search (`BM25` + Dense Vector) and Cross-Encoder Reranking over enterprise documents.

---

## 🟥 PHASE 5: Agentic AI Workflows & Model Context Protocol (MCP)
![Phase 5](https://img.shields.io/badge/Phase_5-Autonomous_Reasoning_%26_Tools-be123c?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Workflows_vs_Agents_%7C_LangGraph_%7C_MCP_Servers-f43f5e?style=flat-square)

> [!IMPORTANT]
> **Goal:** Know when to use deterministic **Workflows** vs. autonomous **Agents**, build stateful cyclic graphs with **LangGraph**, and expose enterprise databases safely using **Model Context Protocol (MCP) Servers**.

| Order & Module | Learning Type | Curated Video Title & Direct Link | Educator & Style | What You Will Master |
| :--- | :--- | :--- | :--- | :--- |
| **5.1a** Workflows vs. Agents | 🧠 Visual Concept | [AI Agents, Clearly Explained](https://www.youtube.com/watch?v=FwOTs4UxQS4) & [Agentic AI: Workflows vs. Agents](https://www.youtube.com/watch?v=Qd6anWv0mv0) | **Jeff Su** & **Google Cloud Tech** *(High-clarity diagrams)* | The exact architectural difference between a fixed LLM prompt pipeline (Workflow) and a reasoning/acting loop (Agent). |
| **5.1b** Agents in Pure Python | 💻 Prerequisite Code | [Building AI Agents in Pure Python - Beginner Course](https://www.youtube.com/watch?v=bZzyPscbtI8) | **Dave Ebbelaar** *(Framework-free Python)* | Building agent control flows, routing, memory, and tool loops in pure Python *before* touching any framework. |
| **5.2** Stateful Graphs (LangGraph) | 💻 Crash Course | [Getting Started With LangGraph - Building Stateful Multi AI Agents](https://www.youtube.com/watch?v=gqvFmK7LpDo) & [Agentic AI Crash Course](https://www.youtube.com/watch?v=D74el9mvNak) | **Krish Naik** & **codebasics** *(Diagram + code)* | Nodes, conditional edges, shared `State` schemas, persistence checkpointers, and human-in-the-loop approval gates. |
| **5.3a** MCP Architecture | 🧠 Visual Concept | [Model Context Protocol Clearly Explained \| MCP Beyond the Hype](https://www.youtube.com/watch?v=tzrwxLNHtRY) & [How MCP Actually Works](https://www.youtube.com/watch?v=cGuyrANVi4A) | **codebasics (Dhaval Patel)** & **Google Cloud Tech** | Why MCP is the "USB-C port for AI applications"—understanding MCP Hosts, Clients, Servers, Tools, and Resources. |
| **5.3b** Building Custom MCP Servers | 💻 Practical Code | [Build Anything With a CUSTOM MCP Server - Python Tutorial](https://www.youtube.com/watch?v=-8k9lGpGQ6g) & [Agentic AI With LangGraph And MCP Crash Course](https://www.youtube.com/watch?v=dIb-DujRNEo) | **Tech With Tim** & **Krish Naik** *(Hands-on Python)* | Writing custom Python MCP servers from scratch and connecting them to `LangGraph` agents and enterprise databases. |

- [ ] **Phase 5 Milestone Check:** Build a stateful `LangGraph` agent connected to a custom Python `MCP Server` that safely queries a read-only database and asks for human approval before executing updates.

---

## 🟫 PHASE 6: LLMOps, Evaluation, Guardrails & Security
![Phase 6](https://img.shields.io/badge/Phase_6-Expert_Production_AI-334155?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Ragas_Evals_%7C_PII_Guardrails_%7C_Langfuse_%26_Redis_Cache-64748b?style=flat-square)

> [!CAUTION]
> **Why Phase 6 Separates Seniors from Juniors:** Anyone can build a demo RAG chatbot in a weekend. Senior AI Engineers earn top-tier compensation because they build **Quantitative CI/CD Evals (`Ragas`)**, **Privacy/PII Guardrails**, **Distributed Tracing (`Langfuse`)**, and **Semantic Caching (`Redis`)**.

| Order & Module | Learning Type | Curated Video Title & Direct Link | Educator & Style | What You Will Master |
| :--- | :--- | :--- | :--- | :--- |
| **6.1a** RAGAS Metrics Intuition | 🧠 Visual Concept | [RAG Evaluation: Precision, Recall, Faithfulness, RAGAS Explained Clearly](https://www.youtube.com/watch?v=7_LTU0LA374) | **Logical Lenses** *(12-min visual formula breakdown)* | Clear visual math behind **Context Precision**, **Context Recall**, **Faithfulness (Hallucination check)**, and **Answer Relevance**. |
| **6.1b** Automated Evals in Code | 💻 Practical Code | [Mastering LLM Chatbots And RAG Evaluation Crash Course](https://www.youtube.com/watch?v=NebOSOTp-zA) & [How to Systematically Setup LLM Evals](https://www.youtube.com/watch?v=a3SMraZWNNs) | **Krish Naik** & **Dave Ebbelaar** *(CI/CD Eval code)* | Running automated evaluation datasets, LLM-as-a-Judge scoring, and failing CI/CD builds if Faithfulness drops below `0.85`. |
| **6.2** PII Masking & Guardrails | 🛡️ Security + Code | [Guardrails with LangChain: Complete Crash Course for Safe AI Agents](https://www.youtube.com/watch?v=ruiLq0OzjkI) & [AI Agent Guardrails Simplified - Prompt Injection, PII & More](https://www.youtube.com/watch?v=9Ek2cvIHq1c) | **Krish Naik** & **Sanjay Kumar** *(Architecture + code)* | Blocking prompt injection/jailbreaks, redacting PII (PAN, Aadhaar, phone, email) in transit, and enforcing output guardrails. |
| **6.3a** LLM Observability (Langfuse) | 📊 Ops Walkthrough | [10 min Walkthrough of Langfuse – Open Source LLM Observability & Tracing](https://www.youtube.com/watch?v=2E8iTvGo9Hs) | **Langfuse Official** *(Dashboard + Python SDK)* | Tracing every step of a RAG/Agent execution, tracking token costs, monitoring `p95`/`p99` latency, and managing prompt versions. |
| **6.3b** Redis Semantic Caching | ⚡ Cost & Latency Ops | [What is a Semantic Cache?](https://www.youtube.com/watch?v=AtVTT_s8AGc) & [Caching Strategies to Slash Your LLM Bill (Demo)](https://www.youtube.com/watch?v=j9wVKM89XFU) | **Redis** & **MadeForCloud** *(Diagram + Demo)* | Caching verified LLM responses by vector similarity in `Redis` to slash API token bills and drop response latency from seconds to `<10ms`. |
| **6.4** Full End-to-End Integration | 🏆 Master Revision | [Complete Agentic AI Course In 10 Hours - LangChain, LangGraph, RAG, Guardrails, Evals](https://www.youtube.com/watch?v=rV3HJ4LEZ7k) | **Krish Naik** *(Complete 2026 end-to-end reference)* | Bringing RAG, Stateful Agents, Guardrails, and Evaluations together into one unified production system. |

- [ ] **Phase 6 Milestone Check:** Wrap your RAG + Agent pipeline with a `Ragas` evaluation gate, PII redaction guardrails, `Langfuse` tracing, and a `Redis` semantic cache.

---

## 🗓️ Recommended Study Rhythm (8–10 Hours/Week)

```diff
+ HOURS 1–3 (Concept & Visual Intuition):
  Watch the Visual/Lightboard lectures (3Blue1Brown, StatQuest, IBM Technology, Codebasics)
  at 1.0x–1.25x speed and sketch the architecture diagram in your own notebook.

! HOURS 4–7 (Hands-On Code-Along):
  Follow the Practical Code tutorials (Krish Naik, Dave Ebbelaar, Tech With Tim, Greg Kamradt)
  inside a local Docker + VS Code environment. Never copy-paste without typing and breaking the code.

# HOURS 8–10 (GitHub Portfolio Commit):
  Push a clean, modular mini-project for the current module to your GitHub repository
  with a Mermaid architecture diagram and unit tests.
```
