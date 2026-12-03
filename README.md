# rnd-proposal-analyzer

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![spaCy](https://img.shields.io/badge/spaCy-3.7%2B-09A3D5?logo=spacy&logoColor=white)](https://spacy.io/)
[![Hugging Face Transformers](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/docs/transformers/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-TF--IDF%20%26%20Cosine-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![PostgreSQL 16 + pgvector](https://img.shields.io/badge/PostgreSQL-16%20%2B%20pgvector-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis 7](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

**`rnd-proposal-analyzer`** is a production-grade, Dockerized **NLP Decision Support Microservice** engineered to evaluate Research & Development (R&D) project proposals. Given a technical proposal abstract or document, it performs linguistic preprocessing and Named Entity Recognition (`spaCy`), abstractive summarization and technology domain classification (`Hugging Face Transformers`), and hybrid lexical-semantic duplicate detection (`Scikit-learn` TF-IDF + Dense Embedding Cosine Similarity) against an indexed corpus of historical R&D projects—served through a strictly validated **FastAPI** OpenAPI interface with **PostgreSQL 16 (`pgvector`)** persistence and **Redis 7** inference caching.

> **Project Phase:** Phase 0 (Pre-Coding Engineering Specification & Architecture).  
> Explore the full design specifications: [PROJECT.md](./PROJECT.md) · [ARCHITECTURE.md](./ARCHITECTURE.md) · [V_MODEL_TEST_PLAN.md](./V_MODEL_TEST_PLAN.md)

---

## Key Capabilities

- **Linguistic Preprocessing & NER (`spaCy`):** Cleaning, tokenization, lemmatization, stop-word filtering, technical keyphrase extraction, and named entity recognition.
- **Abstractive Summarization (`DistilBART`):** Generates concise executive summaries of lengthy technical R&D abstracts for review committees.
- **Technology Domain Classification (`DistilBERT`):** Classifies proposals into standardized R&D technology domains with calibrated confidence scores.
- **Hybrid Duplicate & Overlap Detection (`Scikit-learn` + `all-MiniLM-L6-v2`):** Combines dense semantic cosine similarity with TF-IDF lexical cosine similarity via:
  $$S_{\text{hybrid}} = \alpha \cdot S_{\text{semantic}} + (1 - \alpha) \cdot S_{\text{tfidf}} \quad (\text{default } \alpha = 0.70)$$
  classifying overlap risk deterministically into `LOW` ($< 0.40$), `MODERATE` ($0.40\text{–}0.70$), and `HIGH_DUPLICATE` ($> 0.70$).
- **Low-Latency Caching & Auditability:** Redis 7 SHA-256 payload caching with atomic corpus-version invalidation (`rnd:v1:corpus:version`), backed by PostgreSQL 16 audit trails (`similarity_audits`).
- **Contract-First REST API:** Strict Pydantic v2 validation, OpenAPI 3.1 / Swagger UI documentation, and RFC 9457 (`application/problem+json`) structured error responses.

---

## End-to-End NLP & API Architecture

```mermaid
flowchart LR
    Client["Client / Swagger UI / Reviewer Portal"]
    API["FastAPI API Gateway<br/>(Pydantic v2 Strict + RFC 9457)"]
    Redis[("Redis 7 Cache<br/>SHA-256 & Corpus Version")]
    Preproc["spaCy Preprocessor<br/>(Clean, Lemma, NER, Keyphrases)"]
    HF["Hugging Face Pipeline<br/>DistilBART Summarizer<br/>DistilBERT Classifier<br/>all-MiniLM-L6-v2 Embedder"]
    Sim["Scikit-learn Similarity Engine<br/>Hybrid TF-IDF + Dense Cosine<br/>Risk Tier Evaluator"]
    PG[("PostgreSQL 16 + pgvector<br/>rnd_proposals<br/>proposal_embeddings<br/>similarity_audits")]

    Client -->|"HTTP / JSON"| API
    API <-->|"1. Cache Lookup / Store"| Redis
    API -->|"2. Cache Miss"| Preproc
    Preproc -->|"Normalized Tokens & NER"| HF
    HF -->|"Summary, Domain, 384-d Vector"| Sim
    PG <-->|"Historical Vectors & Corpus"| Sim
    Sim -->|"Audit Log Persistence"| PG
    Sim -->|"Structured Analysis JSON"| API
    API -->|"200 OK / RFC 9457 Error"| Client
```

---

## Technology Stack & Architectural Rationale

| Component | Technology | Architectural Rationale |
| :--- | :--- | :--- |
| **Web Framework** | **FastAPI + Pydantic v2** | Async-first I/O for PostgreSQL/Redis calls, automatic OpenAPI 3.1 / Swagger UI generation, and zero-boilerplate strict schema validation. |
| **ASGI Server** | **Uvicorn / Gunicorn** | Production-ready worker management isolating CPU-bound NLP threads from async HTTP request handling. |
| **NLP Preprocessing** | **spaCy (`en_core_web_sm`)** | Cython-accelerated tokenization, lemmatization, stop-word removal, and NER with deterministic throughput on CPU. |
| **Summarization** | **Hugging Face `DistilBART`** | Delivers near-BART abstractive summarization quality with ~40% smaller footprint, making Docker CPU inference practical. |
| **Classification & Embeddings** | **Hugging Face `DistilBERT` & `all-MiniLM-L6-v2`** | Fast zero-shot/fine-tuned domain tagging plus compact 384-dimensional normalized semantic vectors suitable for paraphrased duplicate detection. |
| **Similarity Engine** | **Scikit-learn (`TfidfVectorizer`, `cosine_similarity`)** | Captures exact technical terminology, acronyms, and standards (TF-IDF) to complement semantic embeddings in a transparent hybrid score. |
| **Primary Data Store** | **PostgreSQL 16 + `pgvector`** | ACID-compliant storage for proposals, JSONB NLP metadata, audit logs, and native vector similarity indexing without operating a separate vector DB. |
| **Cache Layer** | **Redis 7** | Eliminates redundant transformer inference on repeated submissions and provides atomic `corpus:version` invalidation after batch re-indexing. |
| **Quality & Testing** | **pytest, httpx, Testcontainers** | Verifies end-to-end behavior against real ephemeral PostgreSQL 16 and Redis 7 containers rather than brittle mocks. |

---

## Port Map & Service Topology

| Service | Container Name | Host Port | Container Port | Purpose / Endpoint |
| :--- | :--- | :---: | :---: | :--- |
| **FastAPI App** | `rnd-analyzer-api` | `8000` | `8000` | REST API, Swagger UI (`/docs`), ReDoc (`/redoc`), Health (`/api/v1/health`) |
| **PostgreSQL 16** | `rnd-analyzer-postgres` | `5432` | `5432` | Proposals, `pgvector` embeddings, and similarity audit logs |
| **Redis 7** | `rnd-analyzer-redis` | `6379` | `6379` | NLP inference cache and corpus version counter |

---

## Quick Start (Docker Compose)

> **Note:** Executable application containers and source code are delivered starting in **Phase 1** per [PROJECT.md](./PROJECT.md). The workflow below defines the target developer onboarding interface.

### 1. Clone and Configure Environment

```bash
git clone https://github.com/sametttclk/rnd-proposal-analyzer.git
cd rnd-proposal-analyzer
cp .env.example .env
```

### 2. Start the Stack

```bash
docker compose up -d --build
```

### 3. Verify Service Readiness & Open Swagger UI

```bash
curl -s http://localhost:8000/api/v1/ready | jq
```

Interactive API documentation is available at:
- **Swagger UI:** `http://localhost:8000/docs`
- **ReDoc:** `http://localhost:8000/redoc`
- **OpenAPI Schema:** `http://localhost:8000/openapi.json`

---

## Example API Usage

### Analyze an R&D Proposal & Detect Overlap

```bash
curl -X POST "http://localhost:8000/api/v1/proposals/analyze" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Federated Anomaly Detection for Industrial Edge Telemetry",
    "abstract": "This project proposes a privacy-preserving federated learning framework deployed on ARM-based edge gateways to detect vibration anomalies in CNC spindles using quantized transformer encoders and MQTT telemetry.",
    "include_similarity": true,
    "top_k": 3
  }'
```

#### Sample Response (`200 OK`)

```json
{
  "request_id": "7f3a1c2e-9b44-4d1a-8e6b-12a34f56c789",
  "cache_hit": false,
  "processing_time_ms": 412,
  "nlp_analysis": {
    "summary": "A privacy-preserving federated learning framework on edge gateways detects CNC spindle vibration anomalies via quantized transformers.",
    "predicted_domain": "AI & Machine Learning",
    "domain_confidence": 0.91,
    "entities": [
      { "text": "ARM", "label": "ORG" },
      { "text": "MQTT", "label": "PRODUCT" }
    ],
    "keyphrases": [
      "federated learning framework",
      "edge gateways",
      "vibration anomalies",
      "quantized transformer encoders"
    ]
  },
  "similarity_report": {
    "alpha_weight": 0.70,
    "highest_hybrid_score": 0.88,
    "risk_level": "HIGH_DUPLICATE",
    "matches": [
      {
        "proposal_id": "3d81e5a4-0f4c-4c32-a210-8a72a614b9d1",
        "external_code": "RND-2025-014",
        "title": "Edge-Based Federated Predictive Maintenance for CNC Machinery",
        "semantic_score": 0.92,
        "tfidf_score": 0.79,
        "hybrid_score": 0.88
      }
    ]
  }
}
```

### Batch Index Historical Proposals

```bash
curl -X POST "http://localhost:8000/api/v1/proposals/batch-index" \
  -H "Content-Type: application/json" \
  -d '{
    "proposals": [
      {
        "external_code": "RND-2025-014",
        "title": "Edge-Based Federated Predictive Maintenance for CNC Machinery",
        "abstract": "Decentralized anomaly detection across factory edge nodes using quantized neural encoders over industrial telemetry streams."
      }
    ]
  }'
```

---

## Documentation Map

| Document | Description |
| :--- | :--- |
| [PROJECT.md](./PROJECT.md) | Project constitution, repository layout, 10 AI Agent engineering rules, and Phase 0–5 roadmap with exit gates. |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | C4 diagrams (C1/C2/C3), spaCy + Hugging Face pipeline internals, hybrid similarity math, PostgreSQL ER schema, Redis key design, and OpenAPI REST contracts. |
| [V_MODEL_TEST_PLAN.md](./V_MODEL_TEST_PLAN.md) | System requirements (`SYS-REQ-01..10`), Requirements Traceability Matrix (RTM), Use Cases (`UC-01..04`), and executable test cases (`TC-01..12`). |

---

## Roadmap Snapshot

- **Phase 0 (Current):** Engineering specification, C4 architecture, V-Model test plan, and repository bootstrap.
- **Phase 1:** Docker Compose stack (FastAPI + PostgreSQL 16 `pgvector` + Redis 7), Alembic schema, and seed R&D corpus.
- **Phase 2:** `spaCy` preprocessor + `Hugging Face` (`DistilBART`, `DistilBERT`, `all-MiniLM-L6-v2`) lazy/singleton NLP pipeline.
- **Phase 3:** `Scikit-learn` hybrid cosine similarity engine, deterministic risk evaluator, and Redis caching layer.
- **Phase 4:** Production OpenAPI/Swagger endpoints, RFC 9457 error handling, and Postman collection.
- **Phase 5:** Full `pytest` + `Testcontainers` verification suite (>= 80% coverage), latency benchmarks, and GitHub Actions CI.
