<p align="center">
  <img src=".github/readme/banner.svg" alt="Semantic Search Engine" width="100%"/>
</p>

<h1 align="center">Semantic Search Engine</h1>

<p align="center"><b>FastAPI semantic search over documents with a similarity cache</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge" alt="ChromaDB"/>
  <img src="https://img.shields.io/badge/Sentence--Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=white" alt="Sentence-Transformers"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
</p>

<p align="center">
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-problem-statement">Problem</a> •
  <a href="#-solution">Solution</a> •
  <a href="#-workflow">Workflow</a> •
  <a href="#-code-snippet">Code</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **API** | FastAPI + Uvicorn |
| **Vector DB** | ChromaDB |
| **Embeddings** | sentence-transformers |
| **Cache** | Semantic cache with similarity threshold |
| **Deploy** | Docker |

## ❗ Problem Statement

> Keyword search misses results that mean the same thing in different words, and repeating similar queries wastes compute.

## 💡 Solution

Documents are embedded and stored in Chroma. Queries are embedded and matched by meaning. A semantic cache returns stored results when a new query is close enough to an old one.

## 🔄 Workflow

<p align="center">
  <img src=".github/readme/workflow.svg" alt="Workflow diagram" width="100%"/>
</p>

<details>
<summary><b>Step by step</b></summary>

1. User sends query
2. Check semantic cache
3. Cache hit: return result
4. Cache miss: embed query
5. Search ChromaDB
6. Rank results
7. Store in cache and return

</details>

## 🧩 Code Snippet

From [`backend/semantic_cache.py`](backend/semantic_cache.py):

```python
@dataclass
```

## 🚀 Getting Started

```bash
git clone https://github.com/chyk2468/Semantic-Search-Engine.git
cd Semantic-Search-Engine
docker build -t semantic-search .
docker run -p 8000:8000 semantic-search
```

## 📸 Screenshots

<p align="center">
  <img src="screenshots/Screenshot%202026-03-08%20172702.png" alt="Screenshot 2026-03-08 172702.png" width="48%"/>
  <img src="screenshots/Screenshot%202026-03-08%20173840.png" alt="Screenshot 2026-03-08 173840.png" width="48%"/>
  <img src="screenshots/Screenshot%202026-03-08%20173924.png" alt="Screenshot 2026-03-08 173924.png" width="48%"/>
  <img src="screenshots/Screenshot%202026-03-08%20173953.png" alt="Screenshot 2026-03-08 173953.png" width="48%"/>
</p>

## 📁 Project Structure

```text
Semantic-Search-Engine/
├── assets/  (6 files)
├── backend/  (3 files)
├── data/  (22002 files)
├── docs/  (2 files)
├── frontend/  (15 files)
├── screenshots/  (7 files)
├── scripts/  (4 files)
├── static/
├── .dockerignore
├── architecture.html
├── docker-compose.yml
├── Dockerfile
├── process_data.bat
├── README.md
├── requirements.txt
├── run.bat
└── setup.bat
```

---

<p align="center">Built by <a href="https://github.com/chyk2468"><b>@chyk2468</b></a> · ⭐ Star this repo if it helped you</p>
