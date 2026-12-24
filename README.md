<div align="center">

# LearnHub

### Course Q&A & Syllabus Agent

**A class-scoped AI learning platform that turns approved course materials into verifiable, source-grounded answers.**

[![Product preview](https://img.shields.io/badge/Product_preview-learnhub.id.vn-17365D?style=for-the-badge&logo=googlechrome&logoColor=white)](https://learnhub.id.vn/)
[![Backend](https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://github.com/208dongpha/course-qa-agent-be)
[![Frontend](https://img.shields.io/badge/Frontend-Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://github.com/208dongpha/course-qa-agent-fe)

`Python` · `Gemini` · `Hybrid RAG` · `Qdrant` · `PostgreSQL` · `Docker` · `AWS ECS`

[Overview](#overview) · [Demo](#product-preview) · [Architecture](#system-architecture) · [RAG pipeline](#ai-and-data-engineering) · [Evaluation](#retrieval-evaluation) · [Setup](#running-locally)

</div>

<p align="center">
  <img src="docs/learnhub-home.jpg" alt="LearnHub landing page: ask your course materials and get answers with sources" width="100%">
</p>

## Overview

University students often need answers from a specific syllabus, lecture slide or course document rather than from general knowledge. LearnHub combines a structured course workspace with retrieval-augmented generation (RAG), allowing students to find relevant material, inspect citations and ask their instructor for clarification when the evidence is insufficient.

| Challenge | LearnHub's approach |
| --- | --- |
| Course material is scattered across file formats | Normalize documents and index approved materials in a class-specific knowledge base. |
| Generic chatbots can mix courses or hallucinate | Enforce class membership and retrieval filters, then select a source-aware answer route. |
| Search results alone are hard to use | Stream a readable answer with document, page, slide or section references when available. |
| Students still need instructor support | Turn unresolved questions into teacher tickets and surface recurring content gaps. |

Built as a **team AI Engineering internship project at FPT Software**. This repository is the public project overview; the frontend and backend have separate source histories.

## Product preview

**[Explore LearnHub ↗](https://learnhub.id.vn/)**

### Class-specific Q&A workspace

![LearnHub interactive preview: AI course, chat history, A-star question, answer and syllabus panel](docs/learnhub-course-chat.jpg)

Students can keep chat history, select their course and follow the relevant syllabus while asking questions.

<details>
<summary><strong>More screenshots: course switching and material-to-answer workflow</strong></summary>

### Switch classes

![LearnHub interactive preview: Software Engineering selected with sprint-planning question and class-specific syllabus](docs/learnhub-course-switch.jpg)

Switching courses changes the conversation context and syllabus focus shown in the public preview.

### From materials to answers

![LearnHub product page describing upload, retrieval and answers with citations](docs/learnhub-flow.jpg)

</details>

> Screenshots captured from the public website on 24 December 2026. The landing page includes an interactive sample workspace with example conversations. Sending a new question or opening the authenticated workspace requires a provisioned account. The screenshots do not represent a live generation or a production access-control test.

## Core features

| Workspace | Capabilities |
| --- | --- |
| Student | Class-scoped chat, streaming responses, source citations, suggested follow-ups, history, feedback and teacher tickets. |
| Trainer | Course and syllabus management, document upload/approval, indexing, class insights, content gaps, ticket replies and quiz review. |
| Teaching assistant | Supported class-management and enrollment workflows, subject to backend role checks. |
| Administrator | Account and class provisioning, bulk imports, email outbox, Gemini configuration, retrieval settings and system health. |

The newer implementation repositories also contain attendance, scheduling, question-bank, quiz attempts/results and skills modules. Their source code is available for inspection; deployment and feature availability behind the authenticated workspace are not validated by this overview.

## System architecture

<p align="center">
  <img src="docs/architecture.png" alt="LearnHub architecture: role-based Next.js frontend, FastAPI API, PostgreSQL, Qdrant, Gemini and optional web/email integrations" width="100%">
</p>

The application is a **FastAPI modular monolith** with a Next.js frontend. The frontend uses REST APIs for application data and Server-Sent Events (SSE) for streamed chat. PostgreSQL is the relational source of truth for application records; Qdrant indexes chunks and retrieval metadata. Gemini provides embeddings and LLM capabilities. Optional web search and email are separate from the core course-document path.

| Component | Responsibility |
| --- | --- |
| Next.js / React | Role-specific workspaces, conversation UI, document and citation views. |
| FastAPI | Authentication, authorization, course workflows, ingestion, retrieval, LLM routing and SSE. |
| PostgreSQL | Users, classes, enrollments, documents, chat history, tickets and other application records. |
| Qdrant | Class/document-filtered dense embeddings, BM25 sparse vectors and retrieval payloads. |
| Gemini | Embeddings, semantic scope decisions and answer generation. |
| Cross Encoder | Reranking candidate passages for more precise evidence selection. |
| SerpApi / SMTP | Optional web retrieval and email outbox integration. |

[Architecture SVG](docs/architecture.svg) · [Original system workflow](docs/system-workflow.png)

## AI and data engineering

### 1. Document ingestion and indexing

Materials do not become searchable simply because they were uploaded. Trainer-controlled approval, parsing, normalization, structure-aware chunking and indexing form a dedicated data pipeline.

```mermaid
flowchart LR
    A["Upload course materials"] --> B["Trainer approval / relevance validation"]
    B --> C["Parse & normalize to Markdown"]
    C --> D["Preserve document structure"]
    D --> E["Chunk by section, page or slide"]
    E --> F["Gemini dense embeddings"]
    E --> G["BM25 sparse vectors"]
    F --> H[("Qdrant")]
    G --> H
    B --> I[("PostgreSQL document metadata")]
    E --> I
    H --> J["Update indexed / failed status"]
    I --> J
```

- **Multi-format parsing:** PDF, DOCX, PPTX, XLSX, Markdown and plain text.
- **Structure-aware chunking:** supports automatic structure detection and header-based splitting, followed by size-aware chunking. Page/slide markers and inherited section headings are retained where available.
- **Retrieval context:** prepend section paths and relevant table headers for embedding without replacing the source text used for citations.
- **Document metadata:** class ID, document ID, chunk index, source location and version enable filtered retrieval and traceable citations.
- **Syllabus:** parse a syllabus roadmap separately when detected; indexed syllabus changes update the stored roadmap.
- **Retry safety:** clear previously written vectors before a reindex and remove partial writes on failure. Track indexed/failed state and supersede older versions through the document lifecycle.

**Source:** [Ingestion service](https://github.com/208dongpha/course-qa-agent-be/blob/main/app/services/ingestion_service.py) · [Chunking implementation](https://github.com/208dongpha/course-qa-agent-be/blob/main/app/services/ingestion/chunker.py) · [Document service](https://github.com/208dongpha/course-qa-agent-be/blob/main/app/services/document_service.py)

### 2. Hybrid retrieval and reranking

Dense embeddings capture semantic similarity, while sparse BM25 retrieval captures exact terms (e.g. API names, formulas and technical vocabulary). When hybrid search and reranking are enabled, Qdrant combines them using native **Reciprocal Rank Fusion (RRF)**. Otherwise the service supports dense cosine retrieval.

```mermaid
flowchart TD
    Q["Student question + class context"] --> AUTH["Verify class access & quota"]
    AUTH --> SCOPE["Gemini class-scope gate / follow-up rewrite"]
    SCOPE -->|Confidently off-topic| NO["Explain class scope"]
    SCOPE -->|In-scope or uncertain| DENSE["Dense semantic retrieval"]
    SCOPE -->|Hybrid enabled| SPARSE["BM25 sparse retrieval"]
    DENSE --> RET["Class-filtered candidates"]
    SPARSE --> RET
    RET -->|Hybrid| RRF["Reciprocal Rank Fusion"]
    RET -->|Dense-only, viable evidence| RANK["Cross Encoder reranking if enabled"]
    RRF --> RANK
    RET -->|Dense-only, weak cosine score| ROUTE["Evidence routing"]
    RANK --> ROUTE
    ROUTE -->|Usable documents| GEN["Generate with course context"]
    ROUTE -->|Policy permits| WEB["Optional web evidence"]
    ROUTE -->|No usable evidence| NOE["Insufficient-evidence response"]
    WEB --> GEN
    GEN --> SSE["SSE stream + citations + history"]
```

The flow is simplified; optional web consent, provider availability and fallback conditions are handled by the implementation.

**Engineering decisions**

| Decision | Why it matters |
| --- | --- |
| Class-specific filters | Avoid using another class's documents as retrieval evidence. |
| BM25 + dense fusion | Combine exact terminology with contextual matching. |
| Cross Encoder reranking | Re-score candidates before determining what evidence is usable. |
| Distinct score types | Raw cosine and rank-fusion scores have different meanings; weak raw-cosine candidates can skip reranking, while RRF scores require calibration. |
| Sibling continuation | Recover relevant neighboring chunks from the same section and restore natural source order when constructing context. |
| Conditional source routing | Use class documents first; optional web search runs only when the decision and configuration permit it. |
| Explicit evidence gaps | Return an insufficient-evidence response rather than fabricate a confident course answer. |

[Retrieval service](https://github.com/208dongpha/course-qa-agent-be/blob/main/app/services/chat_retrieval_service.py) · [BM25 encoder](https://github.com/208dongpha/course-qa-agent-be/blob/main/app/services/vector_store/bm25_sparse.py) · [Qdrant adapter](https://github.com/208dongpha/course-qa-agent-be/blob/main/app/services/vector_store/qdrant_store.py) · [Gemini scope decision](https://github.com/208dongpha/course-qa-agent-be/blob/main/app/services/decision_service.py)

<details>
<summary><strong>Detailed system question-answering and optional web workflow</strong></summary>

![Detailed question answering, evidence routing, conditional web search and student feedback workflow](docs/rag-and-web-workflow.png)

[Open the vector diagram](docs/rag-and-web-workflow.svg)

</details>

### 3. Source-grounded generation and feedback

The assistant sends streamed text together with source references, suggested follow-ups and progress states. Source locations come from the retrieved document metadata, not invented page numbers. An authenticated student can rate an answer and open a teacher ticket when the explanation is insufficient; recurring questions help instructors identify gaps in course materials.

## Retrieval evaluation

The backend includes a reproducible evaluation harness with **30 labeled in-scope questions and 4 off-topic probes** on a small programming-course corpus. It measures document hit-rate, mean reciprocal rank (MRR), false not-found rate, out-of-scope rejection and retrieval latency.

The checked-in [AI-162 reranker comparison](https://github.com/208dongpha/course-qa-agent-be/blob/main/eval/retrieval/results/ai-162-reranker.md) reports the following measured configurations (chunk size 800, threshold 0.45, top-k 5):

| Metric | Reranker on | Reranker off |
| --- | ---: | ---: |
| Expected document in top-k | 100% | 100% |
| MRR | 1.000 | 1.000 |
| False not-found | 26.7% | 0.0% |
| Out-of-scope rejection | 100% | 0.0% |
| Retrieval p50 | 1,118.5 ms | 430.3 ms |
| Retrieval p95 | 2,167.4 ms | 853.2 ms |

**Trade-off:** the recorded reranking configuration rejected all four off-topic probes but also rejected some valid questions and took longer. This is a small fixed-corpus retrieval experiment, not a measurement of overall answer correctness, learner improvement or production latency.

See the [parameter sweep](https://github.com/208dongpha/course-qa-agent-be/blob/main/eval/retrieval/results/latest.md), [evaluation harness](https://github.com/208dongpha/course-qa-agent-be/tree/main/eval/retrieval) and [evaluation unit tests](https://github.com/208dongpha/course-qa-agent-be/tree/main/tests/eval) for the corpus, labels and metric definitions.

## Reliability, access & deployment

- **Class authorization:** backend checks membership and role permissions; the frontend guard is only a UX convenience.
- **Retryable indexing:** status transitions, superseded document versions and partial-write cleanup protect the searchable index from failed jobs.
- **Database migrations:** Alembic manages schema changes; Docker startup runs migrations before serving the API.
- **Provider configuration:** secrets are environment-managed; Gemini and optional search/email services are configured separately.
- **Deployment:** the backend is containerized and deployed using AWS CodeBuild → ECR → ECS Fargate; the Next.js frontend is deployed on Vercel. The source repositories document deployment and configuration.

```mermaid
flowchart LR
    G["Backend source"] --> CB["AWS CodeBuild"]
    CB --> ECR["Amazon ECR"]
    ECR --> ECS["AWS ECS Fargate"]
    FE["Next.js frontend"] --> V["Vercel / learnhub.id.vn"]
    V -->|HTTPS REST + SSE| ECS
    ECS --> DB[("PostgreSQL")]
    ECS --> VDB[("Qdrant")]
    ECS --> GM["Gemini API"]
```

[Backend deployment documentation](https://github.com/208dongpha/course-qa-agent-be#production-deployment-aws-ecs-fargate) · [Frontend deployment documentation](https://github.com/208dongpha/course-qa-agent-fe#production-deployment-vercel)

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS v4, shadcn/ui |
| Backend | Python 3.12, FastAPI, Pydantic, SQLAlchemy 2, Alembic, uv |
| AI & retrieval | Google Gemini, LangChain, BM25 sparse vectors, dense vector search, RRF, Cross Encoder reranker |
| Storage | PostgreSQL 16, Qdrant |
| Infrastructure | Docker, Docker Compose, AWS ECS Fargate, ECR, CodeBuild, Vercel |
| Quality | pytest, HTTPX, Ruff, Vitest, ESLint, retrieval evaluation harness |

## Running locally

This repository is the project overview only. Clone the two source repositories to run the application.

| Repository | Purpose |
| --- | --- |
| [Course-Q-A-and-Syllabus-Agent](https://github.com/208dongpha/Course-Q-A-and-Syllabus-Agent) | Overview, screenshots and architecture diagrams (this repository). |
| [course-qa-agent-be](https://github.com/208dongpha/course-qa-agent-be) | FastAPI backend, document processing, RAG, migrations, tests and evaluation. |
| [course-qa-agent-fe](https://github.com/208dongpha/course-qa-agent-fe) | Next.js frontend, student and instructor workspaces. |

### Backend

```bash
git clone https://github.com/208dongpha/course-qa-agent-be.git
cd course-qa-agent-be
cp .env.example .env
# Configure local database/Qdrant, JWT and Gemini settings before starting.
docker compose up -d --build
```

Check `http://localhost:8000/health` or explore the FastAPI OpenAPI documentation at `http://localhost:8000/docs`. For a non-container development server, dev-only account seeding and migrations, follow the [backend local run guide](https://github.com/208dongpha/course-qa-agent-be#local-run).

### Frontend

In a separate terminal:

```bash
git clone https://github.com/208dongpha/course-qa-agent-fe.git
cd course-qa-agent-fe
cp .env.example .env.local
# NEXT_PUBLIC_API_URL=http://localhost:8000
npm ci
npm run dev
```

Open `http://localhost:3000`. See [frontend local setup](https://github.com/208dongpha/course-qa-agent-fe#local-run). Use local-only development credentials and your own provider keys; never commit real secrets or use development credentials on production systems.

### Tests

| Backend (from backend repository) | Frontend (from frontend repository) |
| --- | --- |
| `uv run pytest -q` | `npm test` |
| `uv run ruff check .` | `npm run lint` |
| `uv run pytest tests/eval -q` | `npm run build` |

The implementation repositories are the canonical source for setup, current tests and deployment details. This documentation refresh does not assert that every test has been re-run or that all modules are deployed.

## My contribution

**[Phạm Doãn Đông](https://github.com/208dongpha) · AI Engineering intern**

Within the team project, I worked directly on the AI and data pipeline:

- Multi-format ingestion and normalization, hierarchical/structure-aware chunking, and citation metadata.
- Hybrid BM25 + dense retrieval with Qdrant/Gemini and the Gemini decision workflow for RAG.
- PostgreSQL document records, vector-index lifecycle, version handling and retry-safe reindexing.
- Dockerized FastAPI backend deployment to AWS ECS Fargate with CodeBuild and ECR.

This is a team project; other contributors' source history and authorship are preserved in the backend and frontend repositories.

## Scope and limitations

- Production sign-in requires an administrator-provisioned account. The public landing page is a product preview, not unrestricted access to the live RAG service.
- Retrieval quality depends on approved materials, chunking, relevance thresholds and provider availability.
- Optional web search needs a configured provider and an eligible route; it is not used by default for every question.
- The implementation contains quiz review/import/export, blueprint sampling and student quiz/attendance modules; live availability is not verified here. Per-question AI regeneration requires a configured generator.
- The retrieval evaluation is limited to the documented corpus and test conditions; it is not a broad production accuracy guarantee.

<div align="center">

**LearnHub · Learn from your own class material, with evidence.**

[Website](https://learnhub.id.vn/) · [Backend](https://github.com/208dongpha/course-qa-agent-be) · [Frontend](https://github.com/208dongpha/course-qa-agent-fe)

</div>
