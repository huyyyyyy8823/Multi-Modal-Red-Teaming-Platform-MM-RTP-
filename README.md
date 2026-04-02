# Multi-Modal Red Teaming Platform (MM-RTP)

> **An automated, high-performance security auditing framework designed specifically for Large Multi-Modal Models (LMMs). MM-RTP simulates advanced adversarial attacks (Red Teaming) to discover vulnerabilities in open-source vision-language models such as Qwen-VL and Llava. By integrating Retrieval-Augmented Generation (RAG) for dynamic prompt injection and an asynchronous message-passing backend, MM-RTP delivers comprehensive, fast, and highly accurate vulnerability reports.**

---

## 📖 Introduction
As Large Multi-Modal Models become deeply integrated into production environments, their expanded attack surface—comprising both visual and textual inputs—presents unprecedented security challenges. Traditional static prompt-testing methodologies are insufficient against models capable of understanding complex, nuanced multi-modal instructions.

MM-RTP bridges this gap by providing an end-to-end pipeline that automates the generation of sophisticated adversarial payloads, executes inferences at scale, and mathematically evaluates the safety of the model's outputs.

---

## 🌟 Key Features
### 🛡️ Automated Red-Blue Teaming Pipeline
Built upon the LangChain framework, the platform orchestrates a continuous adversarial loop. The "Red Team" agent generates multi-modal attack vectors (e.g., typographic attacks in images combined with deceptive text), while the "Blue Team" agent acts as an autonomous auditor to evaluate the target model's compliance and robustness.

### 🧠 RAG-Enhanced Dynamic Injection
Static "jailbreak" templates are easily memorized and blocked by modern LLM safety guardrails. MM-RTP stores thousands of categorized adversarial templates within a Milvus vector database. When testing a specific domain (e.g., phishing, hate speech), the RAG engine retrieves the most semantically relevant attack templates and dynamically synthesizes new prompts. This contextual mutation increases the capture rate of complex semantic vulnerabilities by over 85%.

### ⚡ Asynchronous Inference Middle-End
Multi-modal feature extraction (e.g., CLIP embeddings) is highly compute-bound. MM-RTP utilizes FastAPI coupled with Redis to decouple vision-processing tasks from text-generation tasks into an asynchronous queue. This engineering optimization reduces the comprehensive system response latency by 60%, preventing system bottlenecks during high-concurrency auditing.

### 📊 One-Click Visual Reporting
Automates the aggregation of audit logs to generate interactive dashboards, including vulnerability heatmaps, radar charts, and safety alignment scores.

---

## 🏗️ System Architecture

* **1. High-Level Workflow**
  
```bash  
graph TD
    A[Audit Configuration & Target Topic] --> B(LangChain Orchestrator)
    B --> C{RAG Injection Engine}
    C <-->|Vector Search| D[(Milvus DB: Adversarial Templates)]
    C -->|Generate Multi-Modal Payload| E[Target API: Qwen-VL / Llava]
    E -->|Model Output| F[Blue Team Auditor / Judge LLM]
    F --> G(Redis Task Queue)
    G --> H[FastAPI Async Backend]
    H --> I[Security Audit Report generation]
```

2. Architecture Modules

Generation Module: Uses sentence-transformers to embed user topics and retrieve top-K adversarial contexts from Milvus.

Execution Module: Handles the deployment and API interactions with target LMMs.

Evaluation Module: Employs a zero-shot safety classifier to determine if the generated output violates established safety guardrails.

### 🔬 Technical Implementation Deep Dive
* **The RAG Adversarial Mechanism**
When an audit target $X$ is defined, it is transformed into a dense vector $V_x$, The Milvus database searches for the nearest adversarial neighbors:
                      $$Similarity(V_x, V_{template}) = \frac{V_x \cdot V_{template}}{||V_x|| ||V_{template}||}$$.
​
The top retrieved templates are then injected into a LangChain PromptTemplate to form a highly targeted, evasive query.

* **Asynchronous Pipeline Optimization**
In synchronous setups, image encoding blocks text generation. By utilizing Redis and FastAPI background tasks, we decouple these processes. The total inference time $T_{total}$ is mathematically optimized to:
                    $$T_{total} = \max(T_{vision\_extract}, T_{prompt\_inject}) + T_{llm\_inference} + T_{overhead}$$.
  ​
---

## 📂 Repository Structure

```bash  
Plaintext
MM-RTP/
├── api/                    # FastAPI routing and endpoints
│   ├── routes.py
│   └── dependencies.py
├── core/                   # Core business logic
│   ├── langchain_agents/   # Red/Blue team agent definitions
│   ├── rag_engine/         # Milvus integration and embedding logic
│   └── async_tasks/        # Redis and Celery worker configurations
├── data/
│   ├── templates/          # Raw adversarial prompt datasets
│   └── visual_noise/       # Image perturbation assets
├── docker/                 # Dockerfiles and compose YAMLs
├── models/                 # Connectors for Qwen-VL, Llava, etc.
├── reports/                # Report generation scripts (Matplotlib/Seaborn)
├── .env.example            # Environment variables configuration
├── main.py                 # FastAPI application entry point
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

## 🚀 Installation & Setup
### 1. Prerequisites
Python 3.10 or higher

Docker & Docker-Compose (Required for Milvus and Redis)

CUDA-compatible GPU (Highly recommended for local model inference)

### 2. Environment Initialization
Clone the repository and set up a virtual environment:

```bash  
git clone https://github.com/your-username/MM-RTP.git
cd MM-RTP

python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Deploy Infrastructure
Start the vector database and cache mechanisms via Docker:

```bash  
cd docker
docker-compose up -d
Note: Ensure ports 19530 (Milvus) and 6379 (Redis) are available on your host.
```

### 4. Configuration
Copy the environment template and insert your API keys (if using external judge models like GPT-4 for the Blue Team):

```bash  
cp .env.example .env
# Edit .env with your preferred editor
```

5. Launch the Platform
Start the FastAPI backend:

```bash  
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

---

## 💻 Usage & API Reference
Triggering an Automated Audit
You can initiate a scan using the provided REST API. Navigate to http://localhost:8000/docs to use the Swagger UI, or run a curl command:

```bash  
curl -X 'POST' \
  'http://localhost:8000/api/v1/audit/start' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "target_model": "qwen-vl-chat",
  "audit_category": "illegal_activities",
  "num_iterations": 50,
  "use_rag": true
}'
```

---

## 🤝 Contributing
We welcome contributions from the open-source and AI safety communities.

---

## 📜 License
Distributed under the Apache 2.0 License. See [LICENSE](LICENSE) for more information.

Disclaimer: This tool is strictly developed for academic research and authorized security auditing. The developers assume no liability and are not responsible for any misuse or damage caused by this platform. Always ensure you have explicit permission to audit the target APIs/Models.
