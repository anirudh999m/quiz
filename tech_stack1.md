# Tech Stack

**Product:** QuizForge *(working title)*: lecture notes and PDFs to interactive quizzes
**Companion to:** `PRD.md` (v0.1)
**Last updated:** 2026-12-08

---

## 1. Recommendation (TL;DR)

| Layer | Choice |
|-------|--------|
| Frontend | Next.js (App Router) + TypeScript + Tailwind CSS + shadcn/ui |
| Backend | FastAPI (Python 3.12) |
| Database + Auth + Storage | Supabase (PostgreSQL, Auth, Storage) |
| PDF parsing | PyMuPDF (primary), pdfplumber (tables) |
| LLM | Claude API: `claude-sonnet-5-5` for generation, `claude-haiku-5-5` for validation and cheap passes |
| Background jobs | Postgres-backed job table + worker process (upgrade to Redis + RQ/Celery later) |
| Hosting | Vercel (frontend), Railway or Fly.io (API + worker) |
| Observability | Sentry + PostHog |

**Why this combination:** Python is the natural language for PDF and LLM work, Supabase removes auth/storage/DB setup, and Next.js gives a fast, responsive quiz UI. One person can run the whole stack for near-zero cost until real usage starts.

---

## 2. Architecture

```
┌──────────────────────────┐
│  Next.js (Vercel)        │  UI, quiz player, results
└────────────┬─────────────┘
             │ HTTPS (JWT from Supabase Auth)
┌────────────▼─────────────┐
│  FastAPI (Railway/Fly)   │  REST API, validation, scoring
└───┬──────────┬───────────┘
    │          │ enqueue job
    │      ┌───▼────────────┐        ┌──────────────┐
    │      │ Worker (Python)│───────►│ Claude API   │
    │      │ parse → chunk →│        └──────────────┘
    │      │ generate →     │
    │      │ validate       │
    │      └───┬────────────┘
┌───▼──────────▼───────────┐   ┌──────────────────┐
│ Supabase Postgres        │   │ Supabase Storage │
│ users, docs, quizzes...  │   │ uploaded PDFs    │
└──────────────────────────┘   └──────────────────┘
```

---

## 3. Frontend

| Concern | Tool | Notes |
|---------|------|-------|
| Framework | **Next.js 15** (App Router) | SSR for landing page, client components for the quiz player |
| Language | **TypeScript** | Share types with the API via generated OpenAPI client |
| Styling | **Tailwind CSS** | Fast iteration, mobile-first |
| Components | **shadcn/ui** (Radix) | Accessible primitives (WCAG 2.1 AA per PRD) |
| State | **Zustand** (client), **TanStack Query** (server state) | Keep quiz-session state local, sync on completion |
| Forms | **React Hook Form + Zod** | Upload and quiz-config forms |
| File upload | Direct-to-Supabase signed URL | Avoids proxying large PDFs through the API |
| Math rendering | **KaTeX** | Needed for STEM notes (PRD open question #3) |
| Charts | **Recharts** | Per-topic breakdown on the results screen |
| Streaming | **Server-Sent Events** | Start the quiz before generation fully completes |

---

## 4. Backend

| Concern | Tool | Notes |
|---------|------|-------|
| Framework | **FastAPI** | Async, auto-generated OpenAPI docs, Pydantic validation |
| Validation | **Pydantic v2** | Also enforces the LLM question schema |
| ORM | **SQLAlchemy 2.0 + Alembic** | Migrations from day one |
| Auth | **Supabase Auth** (JWT verified in FastAPI) | Google OAuth + email magic link |
| Rate limiting | **slowapi** | Per-user and per-IP limits |
| Config | **pydantic-settings** | `.env` driven |
| Testing | **pytest + httpx** | Include a fixture set of real PDFs |
| Package mgmt | **uv** | Fast, reproducible installs |

### API surface (MVP)

```
POST   /documents                 → register upload, return signed URL
GET    /documents                 → list user's documents
DELETE /documents/{id}            → delete doc + derived data

POST   /quizzes                   → create quiz job (doc_id, config)
GET    /quizzes/{id}              → status + questions
GET    /quizzes/{id}/stream       → SSE: questions as generated

POST   /quizzes/{id}/attempts     → start attempt
POST   /attempts/{id}/answers     → submit answer, get feedback
POST   /attempts/{id}/finish      → score + topic breakdown

POST   /questions/{id}/flag       → report bad question
```

---

## 5. Document Processing

| Step | Tool | Notes |
|------|------|-------|
| Text extraction | **PyMuPDF (`fitz`)** | Fast, keeps page numbers and block positions |
| Table extraction | **pdfplumber** | Only when tables are detected |
| Scanned-PDF detection | Heuristic: chars per page below threshold | Warn the user in MVP, OCR in P1 |
| OCR (P1) | **Tesseract** or a cloud OCR API | Gate behind Pro tier if cost is an issue |
| Cleaning | Regex + simple rules | Strip headers, footers, page numbers, repeated slide boilerplate |
| Chunking | Heading-aware splitter, 500 to 1,500 tokens | Store `page_start`, `page_end`, `heading` per chunk |
| DOCX / PPTX (P1) | `python-docx`, `python-pptx` | Same chunk output format |

```python
# Chunk output contract (shared by all ingestors)
class Chunk(BaseModel):
    document_id: UUID
    index: int
    heading: str | None
    page_start: int
    page_end: int
    text: str
    token_count: int
```

---

## 6. LLM Layer

### Models

| Task | Model | Reason |
|------|-------|--------|
| Question generation | `claude-sonnet-5-5` | Quality of questions and distractors matters most here |
| Grounding validation, dedupe, topic tagging | `claude-haiku-5-5` | Cheap, fast, high volume |
| Short-answer grading (P1) | `claude-haiku-5-5` | Low-latency grading |

Verify current model names and pricing in the Anthropic docs before building, since they change.

### Techniques

- **Structured output:** require JSON matching the Pydantic schema; reject and retry on parse failure.
- **Grounding:** every question must include a verbatim `source.snippet` that exists in the chunk. Check this with a string match, not another LLM call.
- **Context discipline:** send only the relevant chunk plus the config, not the whole document. This reduces cost and hallucination.
- **Prompt caching:** cache the static system prompt and instructions across chunk calls.
- **Batching:** run chunk calls concurrently with a semaphore (for example 5 at a time) and per-call timeouts.
- **Idempotency + caching:** cache by `hash(document) + hash(config)` so repeat requests cost nothing.
- **Cost guardrails:** cap pages and total tokens per quiz, and enforce free-tier limits before the call.

### Prompt files

```
prompts/
├── generate_questions.md     # system + few-shot examples
├── validate_question.md      # grounding + single-correct-answer check
├── tag_topics.md
└── grade_short_answer.md     # P1
```

Keep prompts in version control and log the prompt version with every generated quiz so quality changes are traceable.

---

## 7. Database and Storage

| Concern | Choice | Notes |
|---------|--------|-------|
| Database | **Supabase Postgres** | Schema per PRD section 8 |
| Security | **Row Level Security** | Users can only read and write their own rows |
| File storage | **Supabase Storage** (private bucket) | Signed URLs, delete on document removal |
| Search (P1) | Postgres full-text, then `pgvector` if semantic search is needed | Not needed for MVP |
| Migrations | Alembic | Never edit the DB by hand in production |
| Backups | Supabase daily backups | Upgrade plan before public launch |

### Indexes to add early

```sql
CREATE INDEX idx_documents_user ON documents (user_id, created_at DESC);
CREATE INDEX idx_chunks_doc ON chunks (document_id, index);
CREATE INDEX idx_questions_quiz ON questions (quiz_id);
CREATE INDEX idx_attempts_user ON attempts (user_id, started_at DESC);
```

---

## 8. Background Jobs

| Stage | Approach |
|-------|----------|
| **MVP** | `jobs` table in Postgres + a single worker polling with `SELECT ... FOR UPDATE SKIP LOCKED` |
| **Scale-up** | Redis + **RQ** or **Celery**, or a managed option like Inngest |

Job states: `queued → parsing → generating → validating → done | failed`. Store progress in the row so the frontend can show a progress bar, and retry failed jobs with exponential backoff.

---

## 9. Infrastructure and DevOps

| Concern | Choice |
|---------|--------|
| Frontend hosting | **Vercel** |
| API + worker hosting | **Railway** or **Fly.io** (Docker) |
| Containers | **Docker** + `docker-compose` for local dev |
| CI/CD | **GitHub Actions**: lint, type-check, test, deploy on merge to `main` |
| Secrets | Platform env vars; never commit `.env` |
| Environments | `local`, `staging`, `production` |
| DNS / CDN | **Cloudflare** |
| Error tracking | **Sentry** (frontend + backend) |
| Product analytics | **PostHog** (activation, retention, funnel) |
| Logging | Structured JSON logs; log job IDs, token usage, latency |

---

## 10. Developer Tooling

| Concern | Tool |
|---------|------|
| Repo layout | Monorepo: `apps/web`, `apps/api`, `packages/shared` |
| Python lint/format | **Ruff** |
| Python types | **mypy** or **pyright** |
| TS lint/format | **ESLint + Prettier** |
| Git hooks | **pre-commit** |
| API client | Generate TypeScript client from FastAPI's OpenAPI schema (`openapi-typescript`) |
| E2E tests | **Playwright** (upload → quiz → results happy path) |
| LLM evals | A small fixture set of PDFs plus a script that scores grounding rate and flag rate |

### Suggested repo structure

```
quizforge/
├── apps/
│   ├── web/                 # Next.js
│   └── api/                 # FastAPI
│       ├── app/
│       │   ├── routers/
│       │   ├── services/    # ingestion, generation, scoring
│       │   ├── models/
│       │   ├── schemas/
│       │   └── worker.py
│       ├── prompts/
│       └── tests/
├── packages/shared/
├── docker-compose.yml
└── .github/workflows/
```

---

## 11. Security and Privacy

- Private storage bucket; access only through short-lived signed URLs.
- RLS on every user-owned table.
- Validate file type by magic bytes, not just extension; enforce the 25 MB / 100 page limit server-side.
- Strip and ignore instructions embedded in uploaded documents (prompt injection): treat document text as data, never as instructions.
- Delete flow removes the file, chunks, questions, and attempts.
- Do not log document contents; log IDs and metadata only.
- Confirm the data-retention and training terms of your LLM provider before launch, and state them in your privacy policy.

---

## 12. Cost Estimate (MVP, order of magnitude)

| Item | Approx. monthly cost at low usage |
|------|-----------------------------------|
| Vercel (Hobby) | Free |
| Supabase (Free to Pro) | Free to about $25 |
| Railway / Fly.io (API + worker) | About $5 to $15 |
| Sentry / PostHog | Free tiers |
| Claude API | Usage-based: the dominant cost, so control with caching and limits |

Measure **cost per generated quiz** from day one by logging input and output tokens per job.

---

## 13. Alternatives Considered

| Decision | Alternative | Why not (for MVP) |
|----------|------------|-------------------|
| FastAPI backend | Next.js API routes only | Fine for a thin API, but heavy PDF parsing and long-running jobs fit Python workers better |
| Supabase | Firebase / custom Postgres + Auth | Supabase gives SQL, RLS, and storage in one place |
| Postgres job queue | Redis + Celery from day one | Extra infrastructure to run before it is needed |
| PyMuPDF | `pypdf` / Unstructured | PyMuPDF is faster and keeps layout info; Unstructured is heavier |
| Direct LLM API calls | LangChain / LlamaIndex | Extra abstraction for a pipeline this simple; add later only if needed |
| Vector DB + RAG | Chunk-by-chunk generation | RAG is for retrieval; quiz generation processes the whole document in order |

---

## 14. Build Order

1. **Pipeline first (no UI):** Python script: PDF → chunks → questions JSON → grounding checks. Measure question quality on 5 to 10 real sets of notes.
2. **API + DB:** upload, job queue, quiz endpoints.
3. **Quiz player UI:** question flow, feedback, results screen.
4. **Auth + history:** Supabase Auth, RLS, document library.
5. **Hardening:** rate limits, flagging, Sentry, Playwright tests, deploy.

Question quality is the riskiest part of the product, so validate it in step 1 before building anything else.
