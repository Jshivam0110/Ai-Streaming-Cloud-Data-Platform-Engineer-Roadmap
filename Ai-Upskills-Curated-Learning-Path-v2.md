# 🧠 Master AI Engineering Curriculum & Curated Learning Path (Zero to Production Expert)

<div align="center">

![Curriculum](https://img.shields.io/badge/Curriculum-Phase_0_to_Phase_6_(Zero_to_Expert)-2563eb?style=for-the-badge&logo=github)
![Quality](https://img.shields.io/badge/Curation-Audited_Gold--Standard_Lectures_(100K_to_25M%2B_Views)-16a34a?style=for-the-badge&logo=youtube)
![Pedagogy](https://img.shields.io/badge/Approach-Visual_Diagrams_%2B_Intuition_%2B_Hands--On_Code-9333ea?style=for-the-badge)
![Learner Fit](https://img.shields.io/badge/Indian_Learner_Friendly-CampusX_%7C_Krish_Naik_%7C_Codebasics_%7C_3Blue1Brown_%7C_StatQuest-ea580c?style=for-the-badge)

</div>

> [!NOTE]
> **Strict Audit & Selection Standard Used for This Learning Path:**
> 1. **Zero-Knowledge Entry:** Starts from absolute scratch (explaining what AI, ML, DL, and GenAI actually mean in plain English before touching math or code).
> 2. **Chronological Prerequisite Order:** Every module builds directly on the previous module—no concept appears before its prerequisite is taught.
> 3. **Verified High-Clarity Educators Only:** Audited for high viewership, genuine community ratings, visual animations/whiteboards, and clear English/Hinglish-friendly delivery from **CampusX (Nitish Singh)**, **codebasics (Dhaval Patel)**, **Krish Naik**, **3Blue1Brown (Grant Sanderson)**, **StatQuest (Josh Starmer)**, **Andrej Karpathy**, **DeepLearning.AI (Andrew Ng)**, **IBM Technology**, **freeCodeCamp**, and **Dave Ebbelaar**.

---

## 🗺️ Master Color-Coded Chronological Architecture (Mermaid.js)

```mermaid
flowchart TD
    subgraph P0["🟦 PHASE 0: AI LITERACY, MATH INTUITION & PYTHON FOUNDATIONS (Absolute Beginner)"]
        direction LR
        S0_1["<b>Step 0.1: AI Literacy</b><br/>AI vs ML vs DL vs GenAI vs Agents"] --> S0_2["<b>Step 0.2: Vectors & Cosine Math</b><br/>1D Arrays • Dot Product • NumPy"] --> S0_3["<b>Step 0.3: Probability & Stats</b><br/>Distributions • p95/p99 • Drift"] --> S0_4["<b>Step 0.4: Modern Python Core</b><br/>Pydantic • AsyncIO • FastAPI"]
    end

    subgraph P1["🟩 PHASE 1: CLASSICAL MACHINE LEARNING & FEATURE ENGINEERING (Predictive AI Core)"]
        direction LR
        S1_1["<b>Step 1.1: ML Foundations</b><br/>Supervised/Unsupervised • Bias/Variance"] --> S1_2["<b>Step 1.2: Tabular Models</b><br/>XGBoost • Gradient Boosted Trees"] --> S1_3["<b>Step 1.3: Feature Engineering & Stores</b><br/>Scaling • Leakage • Feast + Redis"]
    end

    subgraph P2["🟪 PHASE 2: DEEP LEARNING, TRANSFORMERS & EMBEDDINGS (Generative AI Internals)"]
        direction LR
        S2_1["<b>Step 2.1: Neural Nets & Transformers</b><br/>Weights • Gradient Descent • Self-Attention"] --> S2_2["<b>Step 2.2: LLM Internals & Tokenizers</b><br/>Pre-training • BPE Tokenization • Context"] --> S2_3["<b>Step 2.3: Text-to-Vector Embeddings</b><br/>Word2Vec • Dense Semantic Space"]
    end

    subgraph P3["🟧 PHASE 3: PROGRAMMATIC LLM ENGINEERING (Building Reliable Model Interfaces)"]
        direction LR
        S3_1["<b>Step 3.1: Prompt-as-Code & CoT</b><br/>System Prompts • Temp 0.0 • Reasoning"] --> S3_2["<b>Step 3.2: Structured JSON Outputs</b><br/>Pydantic Schemas • Type-Safe Parsing"] --> S3_3["<b>Step 3.3: Function / Tool Calling</b><br/>Tool Definitions • Live API & DB Calls"]
    end

    subgraph P4["🟨 PHASE 4: VECTOR DATABASES & PRODUCTION RAG (Grounding AI in Enterprise Data)"]
        direction LR
        S4_1["<b>Step 4.1: Ingestion & Semantic Chunking</b><br/>Loaders • 5 Levels of Splitting"] --> S4_2["<b>Step 4.2: Vector DBs & HNSW Index</b><br/>Embeddings Storage • HNSW Graph Search"] --> S4_3["<b>Step 4.3: Production Hybrid RAG</b><br/>Dense Vector + BM25 + Reranking"]
    end

    subgraph P5["🟥 PHASE 5: AGENTIC AI WORKFLOWS & MODEL CONTEXT PROTOCOL (Autonomous Reasoning)"]
        direction LR
        S5_1["<b>Step 5.1: Workflows vs. AI Agents</b><br/>Agent Loops • Pure Python Agents"] --> S5_2["<b>Step 5.2: Stateful Graphs (LangGraph)</b><br/>Nodes • Conditional Edges • Memory"] --> S5_3["<b>Step 5.3: Standardized Tooling (MCP)</b><br/>MCP Architecture • Custom Python Servers"]
    end

    subgraph P6["🟫 PHASE 6: LLMOPS, EVALUATION, GUARDRAILS & SECURITY (Expert Production AI)"]
        direction LR
        S6_1["<b>Step 6.1: Quantitative Evals (Ragas)</b><br/>Faithfulness • Context Recall • CI Gates"] --> S6_2["<b>Step 6.2: PII Masking & Guardrails</b><br/>Prompt Injection • Safe AI Agents"] --> S6_3["<b>Step 6.3: Observability, MLOps & Cache</b><br/>MLflow • Langfuse Tracing • Redis Cache"]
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

## 🟦 PHASE 0: AI Literacy, Math Intuition & Python Foundations
![Phase 0](https://img.shields.io/badge/Phase_0-Absolute_Beginner_Prerequisite-1d4ed8?style=flat-square)
![Prerequisites](https://img.shields.io/badge/Prerequisites-Basic_Python_%26_SQL_Only-3b82f6?style=flat-square)

> [!TIP]
> **How to Study Phase 0:** Start with **Step 0.1** to build a clear mental map of the AI landscape. Then learn **Vectors & Cosine Similarity (Step 0.2)** alongside **NumPy** so you immediately turn geometric animations into working Python arrays.

### 🔹 Step 0.1: Zero-to-One AI Literacy (Vocabulary & Big Picture)
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **1** | [AI Basics for Beginners](https://www.youtube.com/watch?v=VGFpV3Qj4as) | **codebasics (Dhaval Patel)**<br/>`1.02M+ Views • 14.6K+ Likes` | `1h 00m`<br/>Visual Slides + Diagrams | Plain-English breakdown of AI vs. Machine Learning vs. Deep Learning, neural networks, and real-world enterprise use cases. |
| **2** | [Generative AI vs AI Agents vs Agentic AI](https://www.youtube.com/watch?v=O2gerCxEXvc) | **codebasics (Dhaval Patel)**<br/>`719K+ Views • 12.6K+ Likes` | `10m`<br/>Animated Flowchart | Crystal-clear distinction between LLMs (GenAI), tool-using AI Agents, and multi-step Agentic AI systems. |

### 🔹 Step 0.2: Vectors, Matrices, Cosine Similarity & NumPy
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **3** | [Vectors \| Chapter 1, Essence of Linear Algebra](https://www.youtube.com/watch?v=fNk_zzaMoSs) | **3Blue1Brown**<br/>`12.9M+ Views • 241K+ Likes` | `10m`<br/>Geometric Animation | How lists of numbers (`1D arrays`) represent coordinates and directions in space—the foundation of all AI embeddings. |
| **4** | [Dot Products and Duality \| Chapter 9](https://www.youtube.com/watch?v=LyGKycYT2v0) | **3Blue1Brown**<br/>`3.4M+ Views • 64K+ Likes` | `14m`<br/>Geometric Animation | Why multiplying vector coordinates together (Dot Product) measures directional alignment and similarity. |
| **5** | [Cosine Similarity, Clearly Explained!!!](https://www.youtube.com/watch?v=e9U0QAFbfLI) | **StatQuest (Josh Starmer)**<br/>`190K+ Views • 7.0K+ Likes` | `10m`<br/>Step-by-Step Diagrams | Exact visual math of Cosine Similarity—how Vector Databases measure if two sentences have the same meaning. |
| **6** | [Cosine Similarity and Cosine Distance Explained](https://www.youtube.com/watch?v=m_CooIRM3UI) | **codebasics (Dhaval Patel)**<br/>`96K+ Views • 2.1K+ Likes` | `12m`<br/>Diagrams + Python | Practical Python demonstration of why Cosine Similarity beats Euclidean distance when comparing documents. |
| **7** | [Python NumPy Tutorial for Beginners](https://www.youtube.com/watch?v=QUT1VHiLmmI) | **freeCodeCamp.org**<br/>`2.29M+ Views • 51.7K+ Likes` | `58m`<br/>Hands-On Code | Creating `1D` vectors and `2D` matrices in Python, broadcasting, matrix multiplication, and vectorized speed. |

### 🔹 Step 0.3: Probability Distributions, Percentiles & Drift Statistics
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **8** | [Complete Statistics For Data Science In 6 Hours](https://www.youtube.com/watch?v=LZzq1zSL1bs) | **Krish Naik**<br/>`2.05M+ Views • 36.0K+ Likes` | `5h 28m`<br/>Whiteboard + Python | Mean, variance, standard deviation, percentiles (`p50`, `p95`, `p99`), normal distributions, and detecting data distribution shifts. |

### 🔹 Step 0.4: Typed Python, Pydantic Validation, AsyncIO & FastAPI
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **9** | [Pydantic Tutorial • Solving Python's Biggest Problem](https://www.youtube.com/watch?v=XIdQ6gO3Anc) | **pixegami**<br/>`521K+ Views • 14.8K+ Likes` | `11m`<br/>Diagrams + Code | Enforcing strict type hints, `BaseModel` schema validation, and JSON serialization (essential for LLM structured outputs). |
| **10** | [Python Tutorial: AsyncIO - Complete Guide with Animations](https://www.youtube.com/watch?v=oAkLSJNr5zY) | **Corey Schafer**<br/>`199K+ Views • 6.5K+ Likes` | `1h 42m`<br/>Animated Event Loops | How `async`/`await`, coroutines, and event loops work so your AI pipelines can run 50 concurrent API/DB calls without freezing. |
| **11** | [Python FastAPI Tutorial: Build a REST API in 15 Minutes](https://www.youtube.com/watch?v=iWS9ogMPOI0) | **pixegami**<br/>`624K+ Views • 12.9K+ Likes` | `15m`<br/>Hands-On Code | Wrapping your `Pydantic` models and `async` functions into a production-ready REST API endpoint. |

- [ ] **Phase 0 Mastery Check:** Build an asynchronous `FastAPI` + `Pydantic` endpoint that accepts two arrays of numbers and returns their Cosine Similarity using `NumPy`.

---

## 🟩 PHASE 1: Classical Machine Learning & Feature Engineering
![Phase 1](https://img.shields.io/badge/Phase_1-Predictive_AI_Core-15803d?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-ML_Lifecycle_%7C_XGBoost_%7C_Feature_Engineering_%7C_Feast_%26_Redis-22c55e?style=flat-square)

> [!IMPORTANT]
> **Why Phase 1 Matters:** Enterprise fraud detection, credit scoring, and churn prediction run on structured database tables using **Gradient Boosted Trees (`XGBoost`)** and **Feature Stores (`Feast` + `Redis`)**. Mastering this connects your database background directly to predictive AI.

### 🔹 Step 1.1: Supervised & Unsupervised ML Foundations
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **12** | [What is Machine Learning? \| 100 Days of Machine Learning](https://www.youtube.com/watch?v=ZftI2fEz0Fw) | **CampusX (Nitish Singh)**<br/>`3.31M+ Views • 31.2K+ Likes` | `20m`<br/>Intuitive Storytelling | How traditional rule-based programming differs from Machine Learning, explained from zero. |
| **13** | [A Gentle Introduction to Machine Learning](https://www.youtube.com/watch?v=Gv9_4yMHFhI) | **StatQuest (Josh Starmer)**<br/>`1.75M+ Views • 27.4K+ Likes` | `13m`<br/>Visual Charts | Features vs. target labels, training vs. testing splits, and cross-validation. |
| **14** | [Machine Learning Fundamentals: Bias and Variance](https://www.youtube.com/watch?v=EuBBz3bI-aA) | **StatQuest (Josh Starmer)**<br/>`1.80M+ Views • 47.5K+ Likes` | `7m`<br/>Visual Charts | Visual intuition for **Overfitting** (high variance) vs. **Underfitting** (high bias) and how models generalize to unseen production data. |
| **15** | [Scikit-Learn Crash Course - Machine Learning Library for Python](https://www.youtube.com/watch?v=0B5eIE_1vpU) | **freeCodeCamp.org**<br/>`776K+ Views • 16.0K+ Likes` | `2h 09m`<br/>Hands-On Code | Building `Scikit-Learn` pipelines, preprocessing transformers, evaluation metrics (Precision, Recall, F1, ROC-AUC), and model persistence. |

### 🔹 Step 1.2: Tabular Models — XGBoost & Gradient Boosted Trees
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **16** | [Introduction to XGBOOST \| Machine Learning](https://www.youtube.com/watch?v=C6aDw4y8qJ0) | **CampusX (Nitish Singh)**<br/>`179K+ Views • 4.4K+ Likes` | `1h 19m`<br/>Architecture + Code | Why `XGBoost` dominates tabular enterprise competitions and production workloads, system optimizations, and intuition. |
| **17** | [XGBoost Part 1: Regression](https://www.youtube.com/watch?v=OtD8wVaFm6E) & [Part 2: Classification](https://www.youtube.com/watch?v=8b1JEDvenQU) | **StatQuest (Josh Starmer)**<br/>`1.23M+ Combined Views` | `51m Total`<br/>Visual Tree Math | Step-by-step visual walkthrough of residuals, similarity scores, tree pruning, and learning rates. |
| **18** | [XGBoost in Python from Start to Finish](https://www.youtube.com/watch?v=GrJP9FLV3FE) | **StatQuest (Josh Starmer)**<br/>`290K+ Views • 7.6K+ Likes` | `57m`<br/>End-to-End Code | Handling missing values, one-hot encoding, confusion matrices, and training a production `XGBoost` classifier. |

### 🔹 Step 1.3: Feature Engineering & Feature Stores (Feast + Redis)
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **19** | [What is Feature Engineering \| Day 23](https://www.youtube.com/watch?v=sluoVhT0ehg) & [Feature Scaling \| Day 24](https://www.youtube.com/watch?v=1Yw9sC0PNwY) | **CampusX (Nitish Singh)**<br/>`749K+ Combined Views` | `57m Total`<br/>Diagrams + Code | Transforming raw database columns into predictive features, standardization vs. normalization, and preventing data leakage. |
| **20** | [What is a Feature Store for Machine Learning?](https://www.youtube.com/watch?v=DESBDukN9gw) | **Hopsworks**<br/>`18.7K+ Views` | `4m`<br/>Architecture Diagram | Why enterprises need a dual-store architecture (**Offline Lakehouse** for training + **Online Redis Store** for `<10ms` live inference) and point-in-time correctness. |
| **21** | [Feast as Feature Store in Machine Learning \| Live Demo](https://www.youtube.com/watch?v=iZ8R_EUf_pM) | **Ashutosh Tripathi**<br/>`12.5K+ Views` | `1h 09m`<br/>Hands-On MLOps | Installing `Feast`, defining entities and feature views, running `get_historical_features` (without time leakage), and materializing to an online store. |

- [ ] **Phase 1 Mastery Check:** Engineer 5 rolling time-window features on a transactions dataset, register them in `Feast`, and train an `XGBoost` fraud detector.

---

## 🟪 PHASE 2: Deep Learning, Transformers & Embeddings
![Phase 2](https://img.shields.io/badge/Phase_2-Generative_AI_Internals-7e22ce?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Neural_Networks_%7C_Self--Attention_%7C_Tokenizers_%7C_Embeddings-a855f7?style=flat-square)

> [!IMPORTANT]
> **Why Phase 2 Matters:** Before connecting databases to LLMs, you must understand how **Neural Networks**, **Transformers**, **Tokenizers**, and **Embeddings** work under the hood so you can diagnose context truncation, embedding drift, and retrieval failures.

### 🔹 Step 2.1: Neural Networks & Transformer Self-Attention
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **22** | [But what is a neural network? \| Deep Learning Chapter 1](https://www.youtube.com/watch?v=aircAruvnKk) | **3Blue1Brown**<br/>`25.0M+ Views • 568K+ Likes` | `19m`<br/>3D Visual Animation | The most acclaimed neural network explanation on YouTube—neurons, layers, weights, biases, and activation functions. |
| **23** | [Gradient descent, how neural networks learn \| Chapter 2](https://www.youtube.com/watch?v=IHZwWFHWa-w) | **3Blue1Brown**<br/>`9.7M+ Views • 191K+ Likes` | `21m`<br/>3D Visual Animation | Visual intuition for loss functions and how models adjust millions of weights during training. |
| **24** | [Transformers, the tech behind LLMs \| Chapter 5](https://www.youtube.com/watch?v=wjZofJX0v4M) | **3Blue1Brown**<br/>`11.5M+ Views • 238K+ Likes` | `27m`<br/>3D Matrix Animation | How information flows through a Transformer model from input tokens to next-token probabilities. |
| **25** | [Attention in Transformers, step-by-step \| Chapter 6](https://www.youtube.com/watch?v=eMlx5fFNoYc) | **3Blue1Brown**<br/>`4.8M+ Views • 92K+ Likes` | `26m`<br/>3D Matrix Animation | Visual breakdown of **Queries (`Q`)**, **Keys (`K`)**, **Values (`V`)**, and Multi-Head Self-Attention. |
| **26** | [Complete Transformers For NLP Deep Learning One Shot](https://www.youtube.com/watch?v=3bPhDUSAUYI) | **Krish Naik**<br/>`208K+ Views • 3.6K+ Likes` | `5h 01m`<br/>Handwritten Notes | Detailed Indian-classroom style walkthrough of Encoder-Decoder blocks, Positional Encoding, LayerNorm, and BERT/GPT architectures. |

### 🔹 Step 2.2: LLM Architecture, Tokenization & Context Windows
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **27** | [[1hr Talk] Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) | **Andrej Karpathy (Ex-OpenAI)**<br/>`4.27M+ Views • 104K+ Likes` | `1h 00m`<br/>Executive Masterclass | How base models are pre-trained on internet text, fine-tuned into assistants, and why LLMs act as an emerging "Operating System." |
| **28** | [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) | **Andrej Karpathy (Ex-OpenAI)**<br/>`10.1M+ Views • 140K+ Likes` | `3h 31m`<br/>Comprehensive Lecture | Pre-training data pipelines, tokenization stages, post-training RLHF, reasoning/thinking models, and hallucinations. |
| **29** | [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) | **Andrej Karpathy (Ex-OpenAI)**<br/>`1.24M+ Views • 29.6K+ Likes` | `2h 13m`<br/>Code-Along | Byte-Pair Encoding (BPE) from scratch in Python—why token counts affect API latency, cost, and context-window truncation. |

### 🔹 Step 2.3: Text-to-Vector Semantic Embeddings
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **30** | [Word Embedding and Word2Vec, Clearly Explained!!!](https://www.youtube.com/watch?v=viZrOnJclY0) | **StatQuest (Josh Starmer)**<br/>`616K+ Views • 13.6K+ Likes` | `16m`<br/>Visual Diagrams | How neural networks learn numerical coordinates for words based on surrounding context (`CBOW` and `Skip-Gram`). |
| **31** | [What are Word Embeddings?](https://www.youtube.com/watch?v=wgfSDrqYMJ4) | **IBM Technology**<br/>`299K+ Views • 6.6K+ Likes` | `9m`<br/>Lightboard Diagram | How modern sentence and document embedding models map entire paragraphs into dense semantic vectors. |
| **32** | [What is Word2Vec? A Simple Explanation](https://www.youtube.com/watch?v=hQwFeIupNP0) | **codebasics (Dhaval Patel)**<br/>`246K+ Views • 5.5K+ Likes` | `18m`<br/>Intuition + Python | Intuitive tabular explanation of feature dimensions (`300D` to `1536D`) and semantic vector arithmetic in Python. |

- [ ] **Phase 2 Mastery Check:** Write a Python script using `Sentence-Transformers` that tokenizes and embeds 500 database records and retrieves the top-3 closest semantic matches using Cosine Similarity.

---

## 🟧 PHASE 3: Programmatic LLM Engineering
![Phase 3](https://img.shields.io/badge/Phase_3-Reliable_Model_Interfaces-c2410c?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Prompt_as_Code_%7C_Pydantic_Structured_JSON_%7C_Tool_Calling-f97316?style=flat-square)

> [!IMPORTANT]
> **Why Phase 3 Matters:** Production data pipelines cannot consume conversational paragraphs. You must force LLMs to behave like deterministic software components using **Prompt-as-Code (`temperature=0.0`)**, **Pydantic Structured Outputs**, and **Function/Tool Calling**.

### 🔹 Step 3.1: Prompt-as-Code, System Prompts & Chain-of-Thought
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **33** | [Full AI Prompting Course with Andrew Ng](https://www.youtube.com/watch?v=8ib4Qnh2HFE) | **DeepLearning.AI (Andrew Ng)**<br/>`649K+ Views • 12.9K+ Likes` | `2h 28m`<br/>Jupyter Notebooks | System vs. user prompts, structured delimiters, few-shot examples, Chain-of-Thought (CoT) reasoning, and programmatic prompt templates. |
| **34** | [Prompts in LangChain \| Generative AI using LangChain \| Video 4](https://www.youtube.com/watch?v=3TGqlQxpuU0) | **CampusX (Nitish Singh)**<br/>`378K+ Views • 8.5K+ Likes` | `1h 18m`<br/>Diagrams + Python | Static vs. dynamic prompts, `PromptTemplate`, `ChatPromptTemplate`, message history management, and reusable prompt serialization. |

### 🔹 Step 3.2: Deterministic Structured JSON Outputs (Pydantic)
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **35** | [Structured Output in LangChain \| Video 5](https://www.youtube.com/watch?v=y5EmRr1O1h4) | **CampusX (Nitish Singh)**<br/>`271K+ Views • 6.8K+ Likes` | `1h 08m`<br/>Diagrams + Python | Forcing LLMs to output strict schemas using `TypedDict`, `Pydantic`, and `JSONSchema` via `.with_structured_output()`. |
| **36** | [OpenAI Structured Output - All You Need to Know](https://www.youtube.com/watch?v=fuMKrKlaku4) | **Dave Ebbelaar**<br/>`64.8K+ Views • 1.4K+ Likes` | `25m`<br/>Production Python | Native SDK constrained decoding—guaranteeing 100% schema compliance for downstream SQL/Data Lakehouse ingestion. |

### 🔹 Step 3.3: Function / Tool Calling & External API Execution
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **37** | [What is Tool Calling? Connecting LLMs to Your Data](https://www.youtube.com/watch?v=h8gMhXYAv1k) | **IBM Technology**<br/>`63K+ Views • 1.0K+ Likes` | `5m`<br/>Lightboard Flowchart | Visual architecture of how an LLM emits a JSON tool-call request, your code executes the SQL/API query, and the LLM synthesizes the answer. |
| **38** | [Tools in LangChain (Video 16)](https://www.youtube.com/watch?v=etnLX7m2MiA) & [Tool Calling in LangChain (Video 17)](https://www.youtube.com/watch?v=EzYaFF7ahKw) | **CampusX (Nitish Singh)**<br/>`246K+ Combined Views` | `1h 44m Total`<br/>Diagrams + Python | Creating custom `@tool` functions, `StructuredTool`, binding tools to LLMs (`.bind_tools()`), and executing end-to-end tool loops. |
| **39** | [OpenAI Function Calling - Full Beginner Tutorial](https://www.youtube.com/watch?v=aqdWSYWC_LI) | **Dave Ebbelaar**<br/>`116K+ Views • 2.5K+ Likes` | `28m`<br/>Pure SDK Code | Writing raw function-calling loops in pure Python without any wrapper library so you understand the underlying protocol. |

- [ ] **Phase 3 Mastery Check:** Build a Python pipeline that reads unstructured support tickets, extracts validated `Pydantic` JSON objects, and invokes a Python database tool function automatically.

---

## 🟨 PHASE 4: Vector Databases & Production RAG
![Phase 4](https://img.shields.io/badge/Phase_4-Grounding_AI_in_Enterprise_Data-a16207?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Semantic_Chunking_%7C_HNSW_Index_%7C_Hybrid_BM25_%2B_Vector_%7C_Reranking-eab308?style=flat-square)

> [!IMPORTANT]
> **Why Phase 4 Matters:** Enterprise LLMs cannot be retrained every time a database row changes. **Retrieval-Augmented Generation (RAG)** grounds LLMs in private enterprise data using **Semantic Chunking**, **Vector Databases (`HNSW` indexing)**, and **Hybrid Search (`BM25` + Dense Vectors + Rerankers)**.

### 🔹 Step 4.1: Document Ingestion & Semantic Chunking Strategies
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **40** | [Document Loaders in LangChain \| Video 10](https://www.youtube.com/watch?v=bL92ALSZ2Cg) | **CampusX (Nitish Singh)**<br/>`191K+ Views • 5.8K+ Likes` | `57m`<br/>Diagrams + Python | Loading PDFs, CSVs, directories, and web pages into standardized `Document` objects (`page_content` + `metadata`). |
| **41** | [Text Splitters in LangChain \| Video 11](https://www.youtube.com/watch?v=SEWS9P4ODmc) | **CampusX (Nitish Singh)**<br/>`154K+ Views • 5.5K+ Likes` | `59m`<br/>Diagrams + Python | Length-based splitting, text-structured recursive splitting, document-structured splitting, and semantic meaning-based splitting. |
| **42** | [The 5 Levels Of Text Splitting For Retrieval](https://www.youtube.com/watch?v=8OJC21T2SL4) | **Greg Kamradt**<br/>`153K+ Views • 5.0K+ Likes` | `1h 09m`<br/>Visual + Jupyter Code | The definitive deep-dive into how chunk size, chunk overlap, and embedding-distance breakpoints impact retrieval accuracy. |

### 🔹 Step 4.2: Vector Databases & HNSW Graph Indexing Internals
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **43** | [What is a Vector Database? Powering Semantic Search & AI](https://www.youtube.com/watch?v=gl1r1XV0SLw) | **IBM Technology**<br/>`1.00M+ Views • 21.0K+ Likes` | `10m`<br/>Lightboard Diagram | Why relational databases fail at high-dimensional similarity search and how Vector DBs manage embeddings, metadata filters, and CRUD updates. |
| **44** | [Vector Databases Simply Explained! (Embeddings & Indexes)](https://www.youtube.com/watch?v=dN0lsF2cvm4) | **AssemblyAI**<br/>`696K+ Views • 14.0K+ Likes` | `4m`<br/>Visual Animation | Intuitive animation showing how Approximate Nearest Neighbor (`ANN`) indexes avoid scanning millions of vectors one by one. |
| **45** | [Vector Database Search - HNSW Explained](https://www.youtube.com/watch?v=77QH0Y2PYKg) | **DataMListic**<br/>`62K+ Views • 2.0K+ Likes` | `8m`<br/>3D Graph Animation | Step-by-step visual animation of **Hierarchical Navigable Small World (`HNSW`)** multi-layer skip-list graphs. |
| **46** | [Vector Stores in LangChain \| Video 12](https://www.youtube.com/watch?v=k13WK0bxQP0) | **CampusX (Nitish Singh)**<br/>`159K+ Views • 5.5K+ Likes` | `51m`<br/>Diagrams + Python | Indexing, updating, deleting, and querying embeddings with metadata filters in Vector Databases. |

### 🔹 Step 4.3: End-to-End RAG, Hybrid Search (BM25 + Vector) & Reranking
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **47** | [Retrieval Augmented Generation \| What is RAG & How RAG Works](https://www.youtube.com/watch?v=X0btK9X0Xnk) | **CampusX (Nitish Singh)**<br/>`489K+ Views • 9.1K+ Likes` | `59m`<br/>Architecture + Code | Complete architectural walkthrough of Indexing ➔ Retrieval ➔ Augmentation ➔ Generation from first principles. |
| **48** | [Retrievers in LangChain \| Video 13](https://www.youtube.com/watch?v=pJdMxwXBsk0) | **CampusX (Nitish Singh)**<br/>`151K+ Views • 5.1K+ Likes` | `51m`<br/>Diagrams + Python | Maximum Marginal Relevance (`MMR`), Multi-Query Retriever, Contextual Compression, and Metadata Filtering. |
| **49** | [Complete RAG Crash Course With LangChain In 2 Hours](https://www.youtube.com/watch?v=o126p1QN_RI) | **Krish Naik**<br/>`719K+ Views • 14.0K+ Likes` | `2h 08m`<br/>Hands-On Project | End-to-end practical implementation connecting document loaders, chunkers, vector stores, and LLMs. |
| **50** | [The Complete Guide to Hybrid Search in RAG (BM25 + Embeddings + Reranker)](https://www.youtube.com/watch?v=XvKiTfd6Xvo) | **Dave Ebbelaar**<br/>`42K+ Views • 1.1K+ Likes` | `59m`<br/>Production RAG Code | Combining exact keyword search (`BM25`) + semantic vector search via Reciprocal Rank Fusion (`RRF`) + Cross-Encoder Reranking. |
| **51** | [Production RAG with LangChain & Vector Databases – Full Course](https://www.youtube.com/watch?v=mHxLXzYjQRE) | **freeCodeCamp.org**<br/>`311K+ Views • 6.2K+ Likes` | `7h 38m`<br/>Production Deep Dive | Scaling RAG from prototype to production: query routing, query construction, indexing pipelines, and advanced retrieval patterns. |

- [ ] **Phase 4 Mastery Check:** Build a Hybrid RAG pipeline over 1,000 documents using Semantic Chunking, `HNSW` vector indexing, `BM25` + Vector fusion, and a Cross-Encoder Reranker.

---

## 🟥 PHASE 5: Agentic AI Workflows & Model Context Protocol (MCP)
![Phase 5](https://img.shields.io/badge/Phase_5-Autonomous_Reasoning_%26_Standardized_Tools-be123c?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Workflows_vs_Agents_%7C_LangGraph_%7C_MCP_Servers-f43f5e?style=flat-square)

> [!IMPORTANT]
> **Why Phase 5 Matters:** In 2026, enterprises build stateful **Agentic Workflows (`LangGraph`)** that plan, reflect, and query databases and internal APIs through standardized **Model Context Protocol (`MCP`) Servers**.

### 🔹 Step 5.1: Workflows vs. Autonomous Agents & Pure Python Foundations
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **52** | [AI Agents, Clearly Explained](https://www.youtube.com/watch?v=FwOTs4UxQS4) | **Jeff Su**<br/>`5.54M+ Views • 117K+ Likes` | `10m`<br/>Visual Animation | The highest-viewed visual explanation of how AI Agents combine a Model, Tools, Memory, and Reasoning loops. |
| **53** | [Generative AI vs Agentic AI (Video 1)](https://www.youtube.com/watch?v=xdA0pGDiUPE) & [What is Agentic AI? (Video 2)](https://www.youtube.com/watch?v=GWnSsjT4V68) | **CampusX (Nitish Singh)**<br/>`388K+ Combined Views` | `2h 03m Total`<br/>Deep Architecture | Autonomy, goal decomposition, reflection loops, and when to use deterministic workflows vs. autonomous agents. |
| **54** | [Building AI Agents in Pure Python - Beginner Course](https://www.youtube.com/watch?v=bZzyPscbtI8) | **Dave Ebbelaar**<br/>`471K+ Views • 11.8K+ Likes` | `47m`<br/>Framework-Free Code | Implementing prompt chaining, routing, parallelization, and orchestrator-worker patterns in pure Python *before* using frameworks. |

### 🔹 Step 5.2: Stateful Agent Graphs with LangGraph
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **55** | [LangChain vs LangGraph: A Tale of Two Frameworks](https://www.youtube.com/watch?v=qAF1NjEVHhY) | **IBM Technology**<br/>`685K+ Views • 13.1K+ Likes` | `10m`<br/>Lightboard Diagram | Why linear chains (`DAGs`) fail for complex reasoning and why cyclic graphs (`LangGraph`) are required for stateful agents. |
| **56** | [LangGraph Core Concepts (Video 4)](https://www.youtube.com/watch?v=D5KhiCDM9XQ) & [Conditional Workflows (Video 7)](https://www.youtube.com/watch?v=I-dvZqTz-Wc) | **CampusX (Nitish Singh)**<br/>`271K+ Combined Views` | `1h 39m Total`<br/>Diagrams + Python | `StateGraph`, typed `State` schemas, Nodes, Conditional Edges, Reducers, Persistence Checkpointers, and Human-in-the-Loop interrupts. |
| **57** | [Agentic AI Crash Course using LangChain & LangGraph](https://www.youtube.com/watch?v=D74el9mvNak) | **codebasics (Dhaval Patel)**<br/>`328K+ Views • 5.3K+ Likes` | `2h 24m`<br/>Hands-On Crash Course | Building stateful multi-tool agents with memory and conditional routing from scratch. |

### 🔹 Step 5.3: Standardized Data & Tool Integration (Model Context Protocol / MCP)
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **58** | [What is MCP? Integrate AI Agents with Databases & APIs](https://www.youtube.com/watch?v=eur8dUO9mvE) | **IBM Technology**<br/>`778K+ Views • 12.0K+ Likes` | `4m`<br/>Lightboard Diagram | Fast architectural overview of how Model Context Protocol standardizes connections between AI agents and enterprise data sources. |
| **59** | [Model Context Protocol Clearly Explained \| MCP Beyond the Hype](https://www.youtube.com/watch?v=tzrwxLNHtRY) | **codebasics (Dhaval Patel)**<br/>`630K+ Views • 7.8K+ Likes` | `15m`<br/>Animated Diagrams | Why MCP solves the `N × M` integration problem—understanding MCP Hosts, Clients, Servers, Tools, Resources, and Prompts. |
| **60** | [How Model Context Protocol (MCP) Actually Works](https://www.youtube.com/watch?v=cGuyrANVi4A) | **Google Cloud Tech**<br/>`406K+ Views • 9.6K+ Likes` | `8m`<br/>System Architecture | Transport layers (`stdio` vs. `SSE`/`Streamable HTTP`), JSON-RPC message lifecycle, and enterprise security boundaries. |
| **61** | [Build Anything With a CUSTOM MCP Server - Python Tutorial](https://www.youtube.com/watch?v=-8k9lGpGQ6g) | **Tech With Tim**<br/>`249K+ Views • 5.2K+ Likes` | `26m`<br/>Hands-On Python | Writing a custom Python MCP server using the official `mcp` SDK and exposing database/API tools to an AI client. |
| **62** | [Agentic AI With LangGraph And MCP Crash Course](https://www.youtube.com/watch?v=dIb-DujRNEo) | **Krish Naik**<br/>`277K+ Views • 4.8K+ Likes` | `2h 27m`<br/>End-to-End Code | Connecting custom MCP servers directly into a stateful `LangGraph` multi-agent system. |

- [ ] **Phase 5 Mastery Check:** Build a stateful `LangGraph` agent connected to a custom Python `MCP Server` that safely queries a database and pauses for human approval before modifying records.

---

## 🟫 PHASE 6: LLMOps, Evaluation, Guardrails & Security
![Phase 6](https://img.shields.io/badge/Phase_6-Expert_Production_AI-334155?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Ragas_Evals_%7C_PII_Guardrails_%7C_MLflow_%7C_Langfuse_%7C_Semantic_Cache-64748b?style=flat-square)

> [!CAUTION]
> **Why Phase 6 Is Your Senior Differentiator:** In enterprise GCCs and product companies, no AI pipeline goes to production without **Quantitative Evaluations (`Ragas`)**, **Safety/PII Guardrails**, **Experiment & Drift Tracking (`MLflow` / `Langfuse`)**, and **Cost/Latency Optimization (`Redis` Semantic Caching)**.

### 🔹 Step 6.1: Quantitative RAG & Agent Evaluation (Ragas & LLM-as-a-Judge)
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **63** | [How to Systematically Setup LLM Evals (Metrics, Unit Tests, LLM-as-a-Judge)](https://www.youtube.com/watch?v=a3SMraZWNNs) | **Dave Ebbelaar**<br/>`128K+ Views • 2.8K+ Likes` | `55m`<br/>Production Python | Designing golden test datasets, deterministic assertions vs. LLM-as-a-Judge metrics, and automated CI/CD evaluation gates. |
| **64** | [Mastering LLM Chatbots And RAG Evaluation Crash Course](https://www.youtube.com/watch?v=NebOSOTp-zA) | **Krish Naik**<br/>`77.7K+ Views • 1.3K+ Likes` | `1h 06m`<br/>Hands-On Code | Evaluating RAG pipelines quantitatively on **Context Precision**, **Context Recall**, **Faithfulness (Hallucination score)**, and **Answer Relevance**. |
| **65** | [RAGAS: How to Evaluate a RAG Application Like a Pro](https://www.youtube.com/watch?v=5fp6e5nhJRk) | **Mervin Praison**<br/>`69.7K+ Views • 1.6K+ Likes` | `9m`<br/>Quick Code Guide | Fast, focused walkthrough of integrating the `ragas` Python library into an existing RAG pipeline. |

### 🔹 Step 6.2: PII Masking, Safety Guardrails & Prompt Injection Defense
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **66** | [Guardrails with LangChain: A Complete Crash Course for Building Safe AI Agents](https://www.youtube.com/watch?v=ruiLq0OzjkI) | **Krish Naik**<br/>`67.7K+ Views • 1.1K+ Likes` | `38m`<br/>Architecture + Code | Input/output guardrails, PII detection and redaction (masking sensitive customer data before LLM ingestion), and blocking prompt-injection attacks. |

### 🔹 Step 6.3: MLOps, LLM Observability (Langfuse) & Semantic Caching (Redis)
| # | Video / Course Title & Direct Link | Educator & Credibility | Duration & Format | Core Concepts Covered |
| :-: | :--- | :--- | :--- | :--- |
| **67** | [MLFlow Tutorial \| MLOps Tutorial](https://www.youtube.com/watch?v=6ngxBkx05Fs) | **codebasics (Dhaval Patel)**<br/>`194K+ Views • 3.7K+ Likes` | `51m`<br/>Diagrams + Python | Experiment tracking, model registry, versioning parameters/metrics, and managing model lifecycles in production. |
| **68** | [MLOps Course – Build Machine Learning Production Grade Projects](https://www.youtube.com/watch?v=-dJPoLm_gtE) | **freeCodeCamp.org**<br/>`550K+ Views • 8.4K+ Likes` | `3h 01m`<br/>Production Pipeline | End-to-end production ML engineering: modular pipelines, CI/CD automation, containerization, and deployment monitoring. |
| **69** | [10 min Walkthrough of Langfuse – Open Source LLM Observability & Tracing](https://www.youtube.com/watch?v=2E8iTvGo9Hs) | **Langfuse Official**<br/>`67.4K+ Views • 714 Likes` | `10m`<br/>Dashboard + SDK | Tracing multi-step RAG and Agent calls, monitoring token usage and cost per user, tracking `p95`/`p99` latency, and versioning prompts. |
| **70** | [What is a Semantic Cache?](https://www.youtube.com/watch?v=AtVTT_s8AGc) | **Redis Official**<br/>`6.8K+ Views` | `3m`<br/>Architecture Diagram | How vector-based semantic caching in `Redis` intercepts similar user queries, cutting LLM API costs by up to 80% and dropping latency to `<10ms`. |
| **71** | [Complete Agentic AI Course In 10 Hours - LangChain, LangGraph, RAG, Guardrails, Evals](https://www.youtube.com/watch?v=rV3HJ4LEZ7k) | **Krish Naik**<br/>`1.35M+ Views • 29.1K+ Likes` | `11h 13m`<br/>Master Capstone Ref | Full end-to-end revision tying together RAG, Vectorless/Hybrid RAG, LangGraph Agents, Safety Guardrails, and Evaluations in one unified course. |

- [ ] **Phase 6 Mastery Check:** Add automated `Ragas` evaluation tests, PII redaction guardrails, `Langfuse` distributed tracing, and `Redis` semantic caching to your Capstone platform.

---

## 📊 Complete Progress Tracker (Copy-Paste Status Table)

| Phase | Module Focus | Videos | Est. Study + Code Hours | Status |
| :--- | :--- | :-: | :-: | :-: |
| **🟦 Phase 0** | AI Literacy, Vectors/Cosine Math, Stats, Pydantic & AsyncIO | `#1 – #11` | `~35 Hours` | ⬜ Not Started |
| **🟩 Phase 1** | Classical ML Foundations, XGBoost, Feature Engineering & Feast | `#12 – #21` | `~40 Hours` | ⬜ Not Started |
| **🟪 Phase 2** | Neural Networks, Transformers, Self-Attention, Tokenizers & Embeddings | `#22 – #32` | `~35 Hours` | ⬜ Not Started |
| **🟧 Phase 3** | Prompt-as-Code, Pydantic Structured JSON & Function/Tool Calling | `#33 – #39` | `~30 Hours` | ⬜ Not Started |
| **🟨 Phase 4** | Semantic Chunking, Vector DBs (`HNSW`), Hybrid Search & Reranking | `#40 – #51` | `~45 Hours` | ⬜ Not Started |
| **🟥 Phase 5** | AI Agents, Stateful Graphs (`LangGraph`) & Custom `MCP` Servers | `#52 – #62` | `~40 Hours` | ⬜ Not Started |
| **🟫 Phase 6** | Quantitative Evals (`Ragas`), PII Guardrails, `MLflow`, `Langfuse` & Cache | `#63 – #71` | `~40 Hours` | ⬜ Not Started |
