# CyberRAG

**An AI-powered cybersecurity knowledge assistant built with Retrieval-Augmented Generation (RAG).**

CyberRAG helps users explore cybersecurity vulnerability information through natural-language queries and intelligent document retrieval. It combines keyword-based search, semantic vector retrieval, and an LLM-powered response pipeline to deliver relevant, context-grounded answers.

The project currently focuses on the Common Vulnerabilities and Exposures (CVE) knowledge domain, using NVD-derived vulnerability data.

---

## Overview

Cybersecurity information is extensive, technical, and often difficult to navigate efficiently. Finding relevant vulnerability details can require searching multiple records and interpreting complex descriptions.

CyberRAG addresses this problem through a unified retrieval and question-answering system.

Instead of relying exclusively on keyword matching or an LLM's internal knowledge, CyberRAG retrieves relevant vulnerability records and uses the retrieved information as context for answer generation.

The application consists of a React frontend, a FastAPI backend, a hybrid retrieval engine, and an LLM integration layer.

## Features

### Intelligent Search
- Keyword-based CVE search using SQLite Full-Text Search (FTS5).
- Semantic search using vector embeddings.
- Hybrid retrieval combining lexical and semantic relevance.
- Result ranking and metadata-based filtering.

### Vulnerability Exploration
- Search for relevant CVE records.
- Retrieve individual CVE details.
- Filter search results using supported vulnerability metadata, including severity, vendor, product, and CWE.

### AI-Powered Question Answering
- Submit cybersecurity questions in natural language.
- Retrieve relevant vulnerability information.
- Build contextual prompts from retrieved documents.
- Generate responses through an OpenRouter-compatible LLM interface.
- Format responses with associated source information.

### Retrieval Pipeline
- BM25-based lexical retrieval.
- Vector similarity search.
- Weighted score fusion.
- Result reranking.
- Metadata filtering.
- Unified top-K retrieval.

### Application Architecture
- REST API built with FastAPI.
- React and TypeScript frontend.
- Persistent local SQLite database.
- ChromaDB vector storage.
- Optional Turso database connectivity.
- Configurable LLM provider integration.

---

## Architecture

CyberRAG separates retrieval, context construction, language-model interaction, and presentation into dedicated components.

### System Architecture

```mermaid
flowchart TD
    A["User"] --> B["React + TypeScript Frontend"]
    B --> C["FastAPI Backend"]

    C --> D["Search API"]
    C --> E["Question Answering API"]
    C --> F["CVE Detail API"]

    D --> G["Hybrid Retrieval Engine"]
    E --> H["RAG Pipeline"]

    G --> I["BM25 / SQLite FTS5"]
    G --> J["Semantic Vector Search"]

    I --> K["Score Fusion"]
    J --> K

    K --> L["Reranking"]
    L --> M["Metadata Filtering"]
    M --> N["Retrieved Documents"]

    N --> H
    H --> O["Context Builder"]
    O --> P["Prompt Builder"]
    P --> Q["LLM Interface"]
    Q --> R["Response Formatter"]
    R --> B

    F --> S["CVE Database"]
```

### Retrieval Workflow

The retrieval engine combines two complementary search approaches:

1. **Lexical retrieval:** Finds documents based on matching terms using SQLite FTS5.
2. **Semantic retrieval:** Uses Sentence Transformers embeddings and ChromaDB to identify semantically relevant documents.
3. **Score fusion:** Combines normalized retrieval scores using configurable weights.
4. **Reranking:** Reorders candidate documents.
5. **Metadata filtering:** Applies supported filters to the ranked results.
6. **Top-K selection:** Returns the final relevant documents.

The current retrieval pipeline uses equal default weights for BM25 and vector retrieval.

### RAG Workflow

```text
Natural Language Query
         |
         v
Hybrid Retrieval
         |
         v
Retrieved Documents
         |
         v
Context Construction
         |
         v
Prompt Construction
         |
         v
LLM Generation
         |
         v
Response Formatting
         |
         v
Grounded Answer + Sources
```

---

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python 3.13 |
| Backend Framework | FastAPI |
| Frontend Framework | React 19 |
| Frontend Language | TypeScript |
| Frontend Build Tool | Vite |
| Vector Database | ChromaDB |
| Relational Database | SQLite |
| Optional Database | Turso / libSQL |
| Embedding Framework | Sentence Transformers |
| Embedding Model | all-MiniLM-L6-v2 |
| LLM Integration | OpenRouter-compatible API |
| HTTP Client | HTTPX |
| Retry Handling | Tenacity |
| Backend Testing | Pytest |

---

## Project Structure

```text
cyber_rag/
│
├── app/
│   ├── api/
│   │   ├── dependencies.py
│   │   ├── main.py
│   │   ├── models.py
│   │   └── routes.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   ├── db.py
│   │   └── schema.sql
│   │
│   ├── ingestion/
│   │   ├── extractor.py
│   │   ├── importer.py
│   │   └── loader.py
│   │
│   ├── llm/
│   │   ├── client.py
│   │   └── prompt_builder.py
│   │
│   ├── rag/
│   │   ├── context_builder.py
│   │   ├── pipeline.py
│   │   ├── prompt_builder.py
│   │   └── response_formatter.py
│   │
│   ├── retrieval/
│   │   ├── cve_detail.py
│   │   ├── embeddings.py
│   │   ├── filters.py
│   │   ├── hybrid.py
│   │   ├── pipeline.py
│   │   ├── reranker.py
│   │   ├── retriever.py
│   │   ├── search.py
│   │   └── vector_store.py
│   │
│   ├── search/
│   │   └── sqlite_search.py
│   │
│   ├── ui/
│   │
│   └── main.py
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── styles/
│   │   └── utils/
│   ├── package.json
│   └── vite.config.js
│
├── docs/
├── scripts/
├── storage/
│   ├── datasets/
│   ├── vectorstore/
│   └── exports/
│
├── tests/
│   ├── api/
│   ├── core/
│   ├── ingestion/
│   ├── llm/
│   ├── rag/
│   ├── retrieval/
│   └── search/
│
├── .env.example
├── .gitignore
├── Makefile
├── requirements.txt
└── README.md
```

---

## Getting Started

### Prerequisites

Ensure the following are installed:

- Python 3.13
- Node.js and npm
- Git
- An OpenRouter API key for the default LLM configuration

### 1. Clone the Repository

```bash
git clone https://github.com/anoop-808/cyber_rag.git
cd cyber_rag
```

### 2. Set Up the Python Environment

Create a virtual environment:

```bash
python3.13 -m venv .venv
```

Activate it on Linux/macOS:

```bash
source .venv/bin/activate
```

On Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install Backend Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**Note:** The project uses a CPU-only PyTorch dependency configuration to avoid installing unnecessary GPU libraries.

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
OPENROUTER_API_KEY=your_openrouter_api_key

LLM_PROVIDER=openrouter
LLM_MODEL=meta-llama/llama-3-8b-instruct:free
LLM_BASE_URL=https://openrouter.ai/api/v1
```

The API key is required when using OpenRouter. Never commit your actual `.env` file or API credentials.

### 5. Start the Backend

From the project root:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

The API will be available at:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### 6. Configure and Start the Frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Create a `.env.local` file inside the `frontend` directory:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

Start the development server:

```bash
npm run dev
```

Open the local frontend address displayed by Vite, normally:

```text
http://localhost:5173
```

---

## API Reference

CyberRAG exposes the following primary endpoints.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API welcome response |
| GET | `/health` | Basic health status |
| POST | `/ask` | Generate a RAG-based answer |
| POST | `/search` | Retrieve relevant documents using the unified retrieval pipeline |
| GET | `/search` | Search CVEs using keyword retrieval and query filters |
| GET | `/cve/{cve_id}` | Retrieve an individual CVE record |

### Example: Ask a Question

**Request**

```http
POST /ask
Content-Type: application/json
```

```json
{
  "query": "Explain the vulnerability and potential impact of this CVE."
}
```

### Example: Search Documents

**Request**

```http
POST /search
Content-Type: application/json
```

```json
{
  "query": "remote code execution vulnerability",
  "filters": {
    "severity": "CRITICAL"
  }
}
```

### Example: Keyword CVE Search

```http
GET /search?query=remote%20code%20execution&top_k=5
```

### Example: Retrieve CVE Details

```http
GET /cve/CVE-2024-3094
```

For complete request and response schemas, use the FastAPI interactive documentation at `/docs`.

---

## Testing

CyberRAG includes tests covering its API, ingestion, retrieval, RAG pipeline, LLM integration, and database-related functionality.

Run the backend test suite:

```bash
python -m pytest
```

Run a specific test module:

```bash
python -m pytest tests/retrieval/
```

Check Python compilation:

```bash
python -m compileall app
```

Check frontend production compilation:

```bash
cd frontend
npm run build
```

---

## Deployment Status

CyberRAG's application development and deployment are separate milestones.

| Component | Status |
|---|---|
| Backend implementation | Developed |
| Frontend implementation | Developed |
| Retrieval pipeline | Implemented |
| RAG pipeline | Implemented |
| Database integration | Implemented |
| Local development setup | Documented |
| Production deployment | Pending completion |

The repository should not be considered fully production-deployed until the frontend, backend, database configuration, environment variables, and external service connectivity have been deployed and verified together.

Deployment instructions and public application links will be added after successful end-to-end deployment.

---

## Current Scope and Limitations

CyberRAG is currently focused on CVE-oriented cybersecurity knowledge retrieval.

A few important considerations:

- Answer quality depends on the relevance and completeness of the indexed vulnerability data.
- LLM-generated responses may contain inaccuracies and should be independently verified.
- An active and correctly configured LLM provider is required for AI-powered answer generation.
- Local database and vector-store initialization must be completed before relevant search functionality can operate.
- Production deployment and end-to-end production verification remain outstanding.

CyberRAG is an information retrieval and knowledge assistance tool. It is not a replacement for professional vulnerability assessment, security validation, or incident response.

---

## Roadmap

- [x] Backend foundation and REST API
- [x] CVE data ingestion and processing
- [x] SQLite database integration
- [x] Vector embeddings and ChromaDB integration
- [x] Semantic retrieval
- [x] BM25 keyword retrieval
- [x] Hybrid retrieval and score fusion
- [x] Result reranking
- [x] Metadata filtering
- [x] Unified retrieval pipeline
- [x] RAG context and prompt construction
- [x] LLM integration layer
- [x] React and TypeScript frontend
---

## Contributing

Contributions, suggestions, and technical discussions are welcome.

If you would like to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run the relevant tests.
5. Submit a pull request describing your changes.

Please avoid committing credentials, generated databases, private datasets, or unrelated build artifacts.

---

## Acknowledgements

CyberRAG uses the National Vulnerability Database (NVD) as a source of vulnerability information.

- [National Vulnerability Database](https://nvd.nist.gov/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [React](https://react.dev/)
- [ChromaDB](https://www.trychroma.com/)
- [Sentence Transformers](https://www.sbert.net/)
- [OpenRouter](https://openrouter.ai/)

NVD data is provided by the National Institute of Standards and Technology (NIST). CyberRAG is an independent project and is not affiliated with or endorsed by NIST.

---

## License


MIT License

Copyright (c) 2026 B. Giri Anoop

Except where a separate notice or licence applies, the original CyberRAG
source code authored by the copyright holder is licensed under the MIT
License below. This file does not relicense third-party software, datasets,
model weights, trademarks, logos, or other assets; those materials remain
subject to their respective terms and notices.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

**CyberRAG — Making cybersecurity knowledge easier to retrieve, explore, and understand.**
