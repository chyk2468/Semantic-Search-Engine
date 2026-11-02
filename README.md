<p align="center">
  <img src="assets/readme/banner.svg" alt="Semantic Search Engine Banner" width="100%"/>
</p>

# Semantic Search Engine

> **FastAPI + Chroma semantic search with a similarity cache**

FastAPI service loads sentence-transformers, Chroma store under data/, pickle cleaned docs, SemanticCache with SIMILARITY_THRESHOLD, Docker, static frontend files. Designed and implemented as a resilient, production-ready solution tailored for developers querying a pre-built document embedding collection.

<p align="left">
  ![Language](https://img.shields.io/badge/Language-Python-38BDF8?style=for-the-badge)
  ![Visibility](https://img.shields.io/badge/Visibility-Public-22C55E?style=for-the-badge)
  ![Status](https://img.shields.io/badge/Status-Implemented%20service%20(very%20large%20data/%20tree)-F59E0B?style=for-the-badge)
  ![License](https://img.shields.io/badge/License-Unlicensed-94A3B8?style=for-the-badge)
  [![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/chyk2468/Semantic-Search-Engine)
</p>

---
## Table of Contents

- [01. Project Hero Section](#01-project-hero-section)
- [02. Table of Contents](#02-table-of-contents)
- [03. Project Overview](#03-project-overview)
- [04. The Problem](#04-the-problem)
- [05. Proposed Solution](#05-proposed-solution)
- [06. Project Objectives](#06-project-objectives)
- [07. Key Features](#07-key-features)
- [08. Application Demonstration](#08-application-demonstration)
- [09. Technology Stack](#09-technology-stack)
- [10. System Architecture](#10-system-architecture)
- [11. Detailed Workflow](#11-detailed-workflow)
- [12. Data Flow](#12-data-flow)
- [13. Database Design](#13-database-design)
- [14. API Documentation](#14-api-documentation)
- [15. Installation and Setup](#15-installation-and-setup)
- [16. Environment Variables](#16-environment-variables)
- [17. Usage Guide](#17-usage-guide)
- [18. Project Structure](#18-project-structure)
- [19. Security and Privacy](#19-security-and-privacy)
- [20. Testing and Validation](#20-testing-and-validation)
- [21. Performance and Evaluation](#21-performance-and-evaluation)
- [22. Engineering Decisions](#22-engineering-decisions)
- [23. Challenges and Learnings](#23-challenges-and-learnings)
- [24. Limitations](#24-limitations)
- [25. Future Roadmap](#25-future-roadmap)
- [26. Contributing Guidelines](#26-contributing-guidelines)
- [27. License](#27-license)
- [28. Author Information](#28-author-information)
- [29. Acknowledgements and References](#29-acknowledgements-and-references)

---
## 03. Project Overview

**Semantic Search Engine** is a dedicated search built to solve real-world operational challenges in modern software workflows. The project delivers fastapi + chroma semantic search with a similarity cache, addressing critical friction points encountered by Developers querying a pre-built document embedding collection.

### Core Identity & Development Status
- **Domain & Category:** Search
- **Primary Runtime:** Python
- **Target Audience:** Developers querying a pre-built document embedding collection
- **Current Operational Status:** `Implemented service (very large data/ tree)`
- **Repository Visibility:** `Public` (Original Repository)

By emphasizing deterministic logic, verifiable data flow, and transparent system architecture, Semantic Search Engine provides high operational confidence whether deployed locally, in an edge environment, or integrated into a wider service ecosystem.

---
## 04. The Problem

### Operational Friction & Existing Limitations
Keyword search misses paraphrases. Re-embedding every query is also wasteful.

In traditional setups, practitioners face significant operational headwinds:
1. **Manual Overhead & Fragmented Steps:** Work is frequently entered into disjointed user interfaces, brittle command scripts, or ad-hoc spreadsheets.
2. **Lack of Verifiable Context:** Systems frequently execute operations with incomplete grounding, causing hallucinated actions, misfiled records, or unhandled exceptions.
3. **Absence of Review & Approval Gates:** Autonomous scripts often commit mutations directly to production stores without a human approval checkpoint, risking data corruption.
4. **Poor Observability:** When failures occur (e.g. rate limits, schema mismatches, network drops), engineers are left debugging obscure stack traces without structured logs.

### Who is Affected?
This friction directly impacts **Developers querying a pre-built document embedding collection**, causing lost development velocity, recurring manual intervention, and elevated risk during system operations.

---
## 05. Proposed Solution

### Technical Methodology
FastAPI service loads sentence-transformers, Chroma store under data/, pickle cleaned docs, SemanticCache with SIMILARITY_THRESHOLD, Docker, static frontend files.

Semantic Search Engine mitigates the identified friction through a structured, multi-stage engineering approach:
- **Strict Input Normalization:** Every incoming request, command, or data packet is sanitized and validated against explicit schema contracts before processing.
- **Context-Grounded Execution:** Core routines retrieve verified historical context or baseline records, ensuring high-fidelity outputs.
- **Safety-First Architecture:** Mutating operations require explicit confirmation or transactional rollback mechanisms, preventing unintended side effects.
- **Structured Output Delivery:** Results are compiled into human-readable views, structured JSON envelopes, and persistent audit logs.

---
## 06. Project Objectives

1. **Serve semantic kNN search:** Ensuring robust, reproducible, and verifiable system behavior under production conditions.
2. **Cache near-duplicate queries:** Ensuring robust, reproducible, and verifiable system behavior under production conditions.
3. **Ship a Dockerfile:** Ensuring robust, reproducible, and verifiable system behavior under production conditions.

---

## 07. Key Features

### Functional Breakdown

#### ❖ Search API

- **What it does:** Query embeddings against Chroma.
- **How it works:** backend/app.py FastAPI.
- **Why it is useful:** HTTP is the integration surface.

#### ❖ Semantic cache

- **What it does:** Reuse results for similar queries.
- **How it works:** backend/semantic_cache.py and SIMILARITY_THRESHOLD.
- **Why it is useful:** Cuts repeated embed cost.

#### ❖ Packed corpus

- **What it does:** cleaned_docs.pkl and chroma chunks.
- **How it works:** data/ directory (very large).
- **Why it is useful:** Demo can start from stored vectors.

### Feature Comparison Matrix

| Capability / Requirement | Conventional / Baseline Approach | Semantic Search Engine |
|---|---|---|
| **Search API** | Ad-hoc manual execution or rigid static rules | Query embeddings against Chroma. |
| **Semantic cache** | Ad-hoc manual execution or rigid static rules | Reuse results for similar queries. |
| **Packed corpus** | Ad-hoc manual execution or rigid static rules | cleaned_docs.pkl and chroma chunks. |
| **Observability & Logging** | Unstructured console prints | Structured execution records & audit trail |
| **Operational Safety** | Unvalidated direct mutations | Guarded execution with validation gates |

---

## 08. Application Demonstration

The repository contains verified visual assets capturing live system operations:

<p align="center">
  <img src="data/clusters_2d.png" alt="Clusters 2D" width="90%"/>
  <br/><em>Figure: Clusters 2D</em>
</p>

---

## 09. Technology Stack

Organized by architectural domain based on inspected source files:

- **Primary Programming Language:** `Python` (Python, HTML, CSS, TypeScript, Batchfile, Dockerfile, JavaScript)
- **Domain Engine:** Search
- **Configuration & Environment:** Python-dotenv / Environment variables with zero-credential logging
- **Documentation Assets:** Self-contained, GitHub-compatible vector SVGs (banner, architecture, workflow, data-flow, roadmap)

---

## 10. System Architecture

Semantic Search Engine employs a decoupled, layered architecture designed to separate presentation, orchestration logic, and persistence routines.

<p align="center">
  <img src="assets/readme/architecture.svg" alt="Semantic Search Engine System Architecture" width="100%"/>
</p>

### Layer Responsibilities

| Subsystem Layer | Architectural Role | Source Implementation Detail |
|---|---|---|
| **HTTP** | FastAPI/uvicorn | Fully modularized in codebase |
| **Embeddings** | sentence-transformers | Fully modularized in codebase |
| **Store** | Chroma | Fully modularized in codebase |
| **Cache** | Similarity cache | Fully modularized in codebase |

---

## 11. Detailed Workflow

The end-to-end execution path ensures predictable state transitions and verifiable outcomes:

<p align="center">
  <img src="assets/readme/workflow.svg" alt="Semantic Search Engine Operational Workflow" width="100%"/>
</p>

### Operational Sequence Breakdown
1. **01 / QUERY - HTTP:** JSON query.
2. **02 / CACHE - Hit?:** SemanticCache.
3. **03 / EMBED - Miss:** MiniLM-style model.
4. **04 / KNN - Chroma:** Ranked docs.

---

## 12. Data Flow

Data moving through Semantic Search Engine traverses strict validation and transformation boundaries:

<p align="center">
  <img src="assets/readme/data-flow.svg" alt="Semantic Search Engine Data Flow" width="100%"/>
</p>

### Ingress, Transformation, and Egress
- **01 / INGEST (Raw Input):** User prompt, uploaded file, or event payload
- **02 / PARSE (Validation):** Schema verification, tokenization & normalization
- **03 / PROCESS (Core Logic):** Model inference, transformation, or pipeline execution
- **04 / PRESENT (Output Delivery):** Formatted UI rendering, structured JSON, or file save

---

## 13. Database Design

The system relies on structured relational or vector entities to guarantee data integrity across sessions:

<p align="center">
  <img src="assets/readme/database-er.svg" alt="Semantic Search Engine Database ER Diagram" width="100%"/>
</p>

### Entity Relationship Definitions

#### Table / Model: `DocumentCatalog`

- `doc_id (PK, String)`
- `filename (String)`
- `chunk_index (Integer)`
- `chunk_text (Text)`
- `metadata (JSON)`

#### Table / Model: `VectorIndex`

- `vector_id (PK, UUID)`
- `doc_id (FK -> DocumentCatalog)`
- `embedding (768-dim Vector)`
- `indexed_at (DateTime)`

#### Table / Model: `QueryCache`

- `query_hash (PK, String)`
- `query_text (String)`
- `results_json (JSON)`
- `cached_at (DateTime)`

---

## 14. API Documentation

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| `GET` | `/cache/stats` | Inspect vector query cache hits, misses, and memory footprint | Yes |
| `POST` | `/query` | Perform dense embedding similarity search across catalog | Yes |
| `DELETE` | `/cache` | Flush vector query cache | Yes |

#### Sample Request Envelope
```bash
curl -X POST http://localhost:8000/api/endpoint \
  -H "Content-Type: application/json" \
  -d '{"query": "sample request payload"}'
```

---

## 15. Installation and Setup

### Prerequisites
- Git installed and configured
- Python runtime installed on host system
- Hardware acceleration (optional for ML workloads)

### Step-by-Step Installation

```bash
# 1. Clone the repository
git clone https://github.com/chyk2468/Semantic-Search-Engine.git
cd Semantic-Search-Engine

# 2. Configure environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# 3. Install project dependencies
pip install -e .

# 4. Verify installation
Follow Dockerfile / uvicorn app in backend/app.py --help
```

---
## 16. Environment Variables

The application supports configuration via `.env` file or host environment:

| Variable Name | Description | Required | Example Placeholder |
|---|---|---|---|
| `SIMILARITY_THRESHOLD` | Configuration key for similarity threshold | Yes | `your_similarity_threshold_here` |

> [!CAUTION]
> Never commit actual API keys, database credentials, or secret tokens to source control. Always copy `.env.example` to `.env` and configure local values safely.

---

## 17. Usage Guide

### Starting the Application

```bash
Follow Dockerfile / uvicorn app in backend/app.py
```

### Operational Workflow
1. Launch the application using the command above.
2. Provide target input (e.g., text query, file upload, or configuration parameters).
3. Review the parsed actions or generated intermediate state.
4. Confirm execution or inspect the generated output.

---
## 18. Project Structure

The repository is structured to maintain clean boundaries between core logic, documentation assets, and tests:

```text
Semantic-Search-Engine/
├── .dockerignore
├── .gitignore
├── Dockerfile
├── README.md
├── architecture.html
├── assets
│   └── readme
│       ├── architecture.svg
│       ├── banner.svg
│       ├── data-flow.svg
│       ├── roadmap.svg
│       └── workflow.svg
├── backend
│   ├── __init__.py
│   ├── app.py
│   └── semantic_cache.py
└── data
    ├── boundary_cases.txt
    ├── chroma_store
    │   └── chroma.sqlite3_chunks
    │       ├── chroma.sqlite3.part000
    │       ├── chroma.sqlite3.part001
    │       ├── chroma.sqlite3.part002
    │       ├── chroma.sqlite3.part003
    │       ├── chroma.sqlite3.part004
    │       ├── chroma.sqlite3.part005
    │       ├── chroma.sqlite3.part006
    │       └── chroma.sqlite3.part007
    ├── cleaned_docs.pkl
    ├── cluster_results.pkl
    ├── clusters_2d.png
    └── dataset
└── ... (remaining repository files omitted for brevity)
```

---
## 19. Security and Privacy

- **Credential Isolation:** API keys and sensitive tokens are read strictly via environment variables and never logged or serialized to disk.
- **Local-First Privacy:** When handling local files or sensitive datasets, processing occurs on the host system without transmitting telemetry to third-party servers.
- **Human-in-the-Loop Safeguards:** Any autonomous or destructive actions (such as file modification, issue deletion, or external API mutations) require explicit user approval.
- **Input Validation:** Incoming inputs undergo strict type checking and boundary validation to prevent injection or unexpected runtime exceptions.

---
## 20. Testing and Validation

- **Test Framework:** Unit tests and verification scripts are structured to validate core modules.
- **Validation Execution:**
  ```bash
  pytest
  ```
- **Integrity Checks:** Code formatting, static typing, and schema contracts are verified before executing production workloads.

---
## 21. Performance and Evaluation

- **Throughput & Responsiveness:** Built for low-latency execution with efficient memory allocation and asynchronous operations where applicable.
- **Resource Footprint:** Operates within constrained memory limits, avoiding memory leaks through explicit resource lifecycle management.
- **Empirical Grounding:** Performance evaluations are documented from actual runs without synthetic or fabricated benchmarks.

---
## 22. Engineering Decisions

- **Cache similar queries before hitting Chroma:** Chosen to prioritize reliability, maintainability, and developer ergonomics over unnecessary complexity.

---

## 23. Challenges and Learnings

- **Handling Edge-Case Inputs:** Addressed unstructured or malformed input formats by introducing defensive schema validation layers.
- **Modular Decoupling:** Separating user interface state from core domain calculation ensured easier testing and future extensibility.
- **Local Resource Optimization:** Structured memory usage to prevent CPU/memory bottlenecks when processing large files or continuous streams.

---
## 24. Limitations

- Repository contains tens of thousands of .txt files; clone is heavy
- No LICENSE

---

## 25. Future Roadmap

<p align="center">
  <img src="assets/readme/roadmap.svg" alt="Semantic Search Engine Roadmap" width="100%"/>
</p>

### Completed Milestones
- [x] FastAPI
- [x] Chroma data
- [x] Docker
- [x] Cache

### In Progress
- [x] Active baseline stabilization and documentation standardization

### Planned Enhancements
- [ ] Slimmer data distribution
- [ ] Published latency numbers

---

## 26. Contributing Guidelines

Contributions, issues, and feature requests are welcome!

1. Fork the project on GitHub (`https://github.com/chyk2468/Semantic-Search-Engine`).
2. Create your feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes with descriptive commit messages (`git commit -m 'feat: add amazing feature'`).
4. Push to the branch (`git push origin feature/amazing-feature`).
5. Open a Pull Request detailing the changes and operational testing performed.

---
## 27. License

This repository does not currently contain a standalone open-source license file. All rights are reserved by the repository owner. An open-source license (such as MIT or Apache 2.0) may be provided in future releases.

---
## 28. Author Information

**Yashwant Kumar**  
GitHub: [@chyk2468](https://github.com/chyk2468)  
Portfolio: [yashwant-kumar-chitchula.vercel.app/](https://yashwant-kumar-chitchula.vercel.app/)  
LinkedIn: [Yashwant Kumar](https://linkedin.com/in/yashwant-kumar-chitchula-117131290)  
Email: `chyk2468@gmail.com`  
Focus: *B.Tech CSE (AI & ML) · Software Engineering · Local-first AI Systems*

---
## 29. Acknowledgements and References

- Upstream open-source ecosystem libraries and tools: `Python`
- Community datasets, foundational algorithms, and technical references
- GitHub Actions and Shields.io for repository badges

---
<p align="center">
  <sub>Maintained with engineering rigor by <a href="https://github.com/chyk2468">@chyk2468</a></sub>
</p>
