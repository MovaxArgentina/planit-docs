# PlanificAI

**AI-powered curriculum planning platform for K-12 teachers in Latin America.**

PlanificAI lets teachers generate complete, pedagogically sound lesson plans from a short form — no AI expertise required. The platform uses a multi-agent Claude pipeline backed by RAG over official curriculum documents, so every plan is grounded in real national standards.

---

## What it does

Teachers fill out a brief form (subject, grade level, teaching unit, objectives, content). From there, a six-stage AI pipeline produces a fully written, validated lesson plan that teachers can download as DOCX or PDF.

The platform also ships a corpus management system: administrators upload official curriculum PDFs and guides, which are chunked, embedded, and indexed for retrieval — giving the AI agents accurate, school-appropriate context.

---

## Architecture

### Multi-Agent AI Pipeline

Rather than a single prompt-and-response, lesson plan generation runs through six specialized agents in sequence:

| Stage | Agent | Responsibility |
|---|---|---|
| 0 | RAG Module | Retrieves relevant curriculum chunks via semantic search |
| 1 | CurricularAgent | Aligns objectives with national curriculum standards (NAP) |
| 2 | PedagogyAgent | Designs teaching strategies, activities, and evaluation |
| 3 | WriterAgent | Professionally writes the complete lesson plan document |
| 4 | ValidatorAgent | Scores quality across 6 dimensions (coherence, pedagogy, grade-level fit, …) |
| 5 | AssemblerAgent | Synthesizes all agent outputs into a unified final document |

Each agent receives shared planning context serialized from the user's form data plus the retrieved curriculum context.

### RAG over Curriculum Documents

- Documents are chunked using `RecursiveCharacterTextSplitter` (1 000 chars, 200-char overlap) with semantically-aware separators
- Embeddings: OpenAI `text-embedding-3-large` (1 536 dimensions)
- Vector store: Supabase `pgvector` with an HNSW index for fast approximate nearest-neighbor search
- Filtered by education level at retrieval time
- LangChain `SupabaseVectorStore` orchestrates the query

### Database & Security

- **Supabase (PostgreSQL)** with Row-Level Security enforced at the database level — not just application code
- Service-role vs. user-role separation: corpus indexing uses a service key; all user-facing operations use JWT-authenticated clients
- Schema migrations in versioned SQL files (`001_create_planificaciones.sql`, `002_create_vectors.sql`, `003_create_corpus_curricular.sql`)
- Plan lifecycle state machine: `borrador → generando → generada / revision_requerida → publicada → archivada`

### Backend

| | |
|---|---|
| Runtime | Node.js + Express |
| AI SDK | `@anthropic-ai/sdk` (Claude Sonnet 4) |
| Embeddings | OpenAI `text-embedding-3-large` via LangChain |
| Database | Supabase PostgreSQL + pgvector |
| Auth | Supabase Auth (JWT) |
| Storage | Supabase Storage (S3-compatible) |
| Document export | `docxtemplater` (DOCX) · Puppeteer (PDF) |
| Validation | Zod schema validation |
| Security | Helmet · express-rate-limit · CORS |

### Frontend

| | |
|---|---|
| Framework | Next.js (App Router) + React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| Auth integration | `@supabase/ssr` for SSR-safe session handling |
| Pattern | Authenticated proxy — Next.js API routes attach the Supabase Bearer token and forward to Express |

---

## Technical Highlights

**Semantic curriculum grounding** — every generated plan is retrieved-augmented against official Argentine/Latin American curriculum documents, not just general LLM knowledge.

**Validation as a pipeline stage** — a dedicated ValidatorAgent scores each plan before delivery, catching low-quality outputs automatically rather than surfacing them to users.

**Non-blocking document indexing** — corpus uploads return immediately; chunking and embedding happen asynchronously in the background.

**Database-level security** — RLS policies mean even a misconfigured query can't leak another user's plans.

**Graceful LLM failure handling** — JSON parsing failures on agent outputs are caught and stored as raw text rather than crashing the pipeline.

---

## Stack at a Glance

```
Claude Sonnet 4 (Anthropic)  ·  OpenAI Embeddings  ·  LangChain
Node.js / Express            ·  Next.js 16 / React 19 / TypeScript
Supabase PostgreSQL          ·  pgvector (HNSW)  ·  Supabase Auth & Storage
Tailwind CSS 4               ·  Zod  ·  Puppeteer  ·  docxtemplater
```

---

## Repositories

| Repo | Description |
|---|---|
| `planit-backend` | Express API, multi-agent pipeline, RAG, corpus management, document export |
| `planit-frontend` | Next.js app, teacher-facing UI, corpus admin dashboard |
| `planit-docs` | Architecture docs and shared reference (this repo) |

---

## Author

Built by **Gastón Ferraris Davies** — full-stack engineer.

[gastonferrarisdavies@gmail.com](mailto:gastonferrarisdavies@gmail.com)
