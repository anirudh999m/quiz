# Architecture

**Product:** QuizForge *(working title)*: lecture notes and PDFs to interactive quizzes
**Companion to:** `PRD.md` (v0.1), `tech_stack.md`
**Last updated:** 2026-12-08

---

## 1. Overview

A client-server web app with an **asynchronous generation pipeline**. The web client uploads a document directly to object storage, the API creates a quiz job, a background worker parses the document and calls the LLM, and questions stream back to the client as they are generated.

### Design principles

| Principle | Implication |
|-----------|-------------|
| **Async by default** | Parsing and LLM calls never run inside a request/response cycle |
| **Grounded output** | No question is persisted unless its source snippet is verified in the document |
| **Progressive delivery** | The user can start the quiz before generation finishes |
| **Private by default** | Every user-owned row and file is isolated by user ID |
| **Cheap to run** | Cache, cap, and measure tokens on every job |
| **Replaceable parts** | Ingestors, the LLM provider, and the queue sit behind interfaces |

---

## 2. System Context

```mermaid
flowchart LR
    U[Student] -->|browser| W[Web App<br/>Next.js]
    W -->|REST + SSE| A[API<br/>FastAPI]
    A --> DB[(PostgreSQL)]
    A --> S[(Object Storage)]
    A -->|enqueue| Q[Job Queue]
    Q --> WK[Worker]
    WK --> S
    WK --> DB
    WK -->|prompts| L[LLM API<br/>Claude]
    W -->|signed upload| S
    A -.->|errors| OBS[Sentry / PostHog]
    WK -.->|errors, metrics| OBS
```

---

## 3. Component Architecture

```mermaid
flowchart TB
    subgraph Client
        UI[UI: upload, config, player, results]
        ST[Client state: Zustand + TanStack Query]
        SSE[SSE client]
    end

    subgraph API["API (FastAPI)"]
        AUTH[Auth middleware<br/>JWT verify]
        RL[Rate limiter]
        DOC[Document router]
        QZ[Quiz router]
        AT[Attempt router]
        SCR[Scoring service]
    end

    subgraph Worker
        PICK[Job picker]
        ING[Ingestion<br/>extract, clean, chunk]
        GEN[Generation service]
        VAL[Validation service]
        ASM[Assembler]
    end

    subgraph Data
        PG[(Postgres)]
        OBJ[(Storage)]
    end

    UI --> ST --> AUTH
    SSE --> QZ
    AUTH --> RL --> DOC & QZ & AT
    AT --> SCR
    DOC & QZ & AT & SCR --> PG
    DOC --> OBJ
    QZ -->|insert job| PG
    PICK -->|poll| PG
    PICK --> ING --> GEN --> VAL --> ASM --> PG
    ING --> OBJ
```

### Component responsibilities

| Component | Responsibility | Does not do |
|-----------|---------------|-------------|
| **Web app** | UI, quiz session state, upload via signed URL | Scoring authority, LLM calls |
| **API** | Auth, validation, CRUD, job creation, scoring, SSE | Parsing PDFs, calling the LLM |
| **Worker** | Parsing, chunking, generation, validation | Serving user requests |
| **Postgres** | Source of truth, job queue (MVP), progress state | File storage |
| **Object storage** | Raw uploaded files | Derived data |
| **LLM API** | Question generation, validation passes | Persistence |

---

## 4. Core Flows

### 4.1 Upload and quiz creation

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant S as Storage
    participant DB as Postgres
    participant W as Worker

    C->>A: POST /documents (filename, size)
    A->>DB: insert document (status=pending)
    A-->>C: signed upload URL
    C->>S: PUT file (direct upload)
    C->>A: POST /documents/{id}/complete
    A->>DB: status=uploaded
    C->>A: POST /quizzes (doc_id, config)
    A->>DB: insert quiz + job (status=queued)
    A-->>C: 202 {quiz_id}
    C->>A: GET /quizzes/{id}/stream (SSE)
    W->>DB: claim job (SKIP LOCKED)
```

### 4.2 Generation pipeline

```mermaid
flowchart LR
    A[Fetch PDF] --> B[Extract text<br/>per page]
    B --> C{Extraction<br/>quality OK?}
    C -- no --> X[Fail job:<br/>unreadable / scanned]
    C -- yes --> D[Clean + chunk]
    D --> E[Select chunks<br/>by coverage]
    E --> F[Generate questions<br/>per chunk, concurrent]
    F --> G[Validate]
    G -->|fail| H[Drop or retry]
    G -->|pass| I[Dedupe + tag topics]
    H --> F
    I --> J[Persist question]
    J --> K[Emit progress event]
    K --> L{All chunks<br/>done?}
    L -- no --> F
    L -- yes --> M[Mark quiz done]
```

### 4.3 Taking a quiz and scoring

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant DB as Postgres

    C->>A: POST /quizzes/{id}/attempts
    A->>DB: insert attempt
    loop each question
        C->>A: POST /attempts/{id}/answers (question_id, response)
        A->>DB: store answer, evaluate on server
        A-->>C: is_correct, explanation, source
    end
    C->>A: POST /attempts/{id}/finish
    A->>DB: compute score + topic breakdown
    A-->>C: results
```

> The correct answer is **not** sent to the client until the user has submitted an answer for that question. Scoring is always computed server-side.

---

## 5. Job Lifecycle

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> parsing: worker claims job
    parsing --> generating: chunks ready
    parsing --> failed: unreadable file
    generating --> validating: batch returned
    validating --> generating: more chunks remain
    validating --> done: all chunks processed
    generating --> failed: retries exhausted
    failed --> queued: manual or auto retry
    done --> [*]
```

| Field | Purpose |
|-------|---------|
| `status` | Current state (above) |
| `progress` | Chunks completed / chunks total (drives the progress bar) |
| `attempts` | Retry counter, with exponential backoff |
| `locked_by`, `locked_at` | Worker claim; a stale lock is reclaimed after a timeout |
| `error` | Last failure reason (sanitized, no document text) |
| `tokens_in`, `tokens_out` | Cost tracking per job |

### Claiming jobs safely

```sql
UPDATE jobs
SET status = 'parsing', locked_by = :worker_id, locked_at = now()
WHERE id = (
  SELECT id FROM jobs
  WHERE status = 'queued'
  ORDER BY created_at
  FOR UPDATE SKIP LOCKED
  LIMIT 1
)
RETURNING *;
```

---

## 6. Generation Service Design

### 6.1 Stages and contracts

| Stage | Input | Output | Failure handling |
|-------|-------|--------|------------------|
| Extract | PDF bytes | `Page[]` (text, page number) | Fail job with a user-readable reason |
| Clean | `Page[]` | Cleaned pages | Never fails; falls back to raw text |
| Chunk | Cleaned pages | `Chunk[]` with page metadata | Fallback to fixed-size windows |
| Select | `Chunk[]`, config | Ordered chunk list with question quota per chunk | Even distribution fallback |
| Generate | Chunk + config | Raw question JSON | Retry up to 2 times on parse failure |
| Validate | Question + chunk | Pass / fail + reason | Drop question on fail |
| Dedupe + tag | Question set | Final question set | Skip tagging on failure |

### 6.2 Validation rules (all must pass)

1. Output parses against the Pydantic `Question` schema.
2. `source.snippet` is found in the chunk text (normalized string match).
3. MCQ has exactly one correct option and no duplicate options.
4. The correct option is not trivially identifiable (for example, the longest option every time). A cheap model checks this.
5. The prompt does not reference "the text" or "the passage" (questions must stand alone).
6. Not a near-duplicate of an existing question (embedding or fuzzy match).

### 6.3 Question quota allocation

```
quota(chunk) = round(total_questions * weight(chunk) / sum(weights))
weight(chunk) = token_count adjusted by heading importance
```

Over-generate by about 20% so that validation drops still leave the requested count.

### 6.4 Prompt injection defense

- Document text is passed inside clearly delimited data blocks and labeled as untrusted content.
- The system prompt states that instructions inside the document must be ignored.
- Output is schema-constrained, so injected text cannot change the response shape.
- The worker has no tools, no network access to user data, and no write access beyond its own job.

---

## 7. Data Architecture

### 7.1 Entity relationships

```mermaid
erDiagram
    USERS ||--o{ DOCUMENTS : owns
    DOCUMENTS ||--o{ CHUNKS : contains
    DOCUMENTS ||--o{ QUIZZES : source_of
    USERS ||--o{ QUIZZES : creates
    QUIZZES ||--|| JOBS : generated_by
    QUIZZES ||--o{ QUESTIONS : contains
    QUIZZES ||--o{ ATTEMPTS : taken_in
    USERS ||--o{ ATTEMPTS : makes
    ATTEMPTS ||--o{ ANSWERS : has
    QUESTIONS ||--o{ ANSWERS : answered_by
    QUESTIONS ||--o{ FLAGS : reported_in
```

### 7.2 Ownership and deletion

| Action | Cascade |
|--------|---------|
| Delete document | File in storage, chunks, quizzes, questions, attempts, answers, jobs |
| Delete account | All of the above for every document, then the user row |
| Flag question | Sets `flagged = true`; excluded from retries and future quizzes of the same document |

Deletion is **hard delete** in MVP, matching the privacy requirement in the PRD.

### 7.3 Access control

- Row Level Security on every table with a `user_id` (directly or through a parent).
- The API uses the user's JWT for reads and writes. The worker uses a service role and always scopes its queries by `job.user_id`.
- Storage bucket is private; downloads use signed URLs that expire within minutes.

---

## 8. API and Realtime Design

### 8.1 Conventions

| Topic | Decision |
|-------|----------|
| Style | REST, JSON, versioned under `/v1` |
| Auth | `Authorization: Bearer <JWT>` |
| IDs | UUIDv7 (sortable) |
| Errors | `{ "error": { "code", "message", "details" } }` |
| Long operations | `202 Accepted` + resource ID, then poll or stream |
| Idempotency | `Idempotency-Key` header on `POST /quizzes` |
| Pagination | Cursor-based on list endpoints |

### 8.2 Streaming events (SSE)

```
event: progress
data: {"stage":"generating","done":3,"total":8}

event: question
data: {"id":"q_123","type":"mcq", ... }

event: done
data: {"question_count":10}

event: error
data: {"code":"EXTRACTION_FAILED","message":"This PDF appears to be scanned."}
```

- The client reconnects with `Last-Event-ID`; the API replays questions created after that ID.
- If SSE is unavailable (proxy or network issue), the client falls back to polling `GET /quizzes/{id}` every 2 s.

---

## 9. Frontend Architecture

### 9.1 Route map

| Route | Purpose | Rendering |
|-------|---------|-----------|
| `/` | Landing page | Static |
| `/new` | Upload + configure | Client |
| `/quiz/[id]` | Generation progress + player | Client |
| `/quiz/[id]/results/[attemptId]` | Results and retry | Client |
| `/library` | Documents and quiz history | Client + query cache |
| `/login` | Auth | Client |

### 9.2 Quiz player state machine

```mermaid
stateDiagram-v2
    [*] --> loading
    loading --> waiting: no questions yet
    loading --> answering: first question ready
    waiting --> answering: question arrives
    answering --> feedback: answer submitted
    feedback --> answering: next, more questions
    feedback --> waitingMore: next, none ready
    waitingMore --> answering: question arrives
    feedback --> finished: last question
    finished --> [*]
```

### 9.3 Frontend rules

- Quiz session state lives in memory and syncs per answer, so a refresh resumes the attempt.
- Optimistic UI is not used for correctness; feedback comes from the server response.
- Keyboard shortcuts: `1` to `4` select an option, `Enter` submits or continues.
- All interactive elements have ARIA labels; focus moves to the feedback region after each answer.

---

## 10. Deployment Architecture

```mermaid
flowchart LR
    DEV[Developer] -->|push| GH[GitHub]
    GH -->|Actions: lint, test| CI{Pass?}
    CI -->|yes, main| DEPLOY
    subgraph DEPLOY[Deploy]
        V[Vercel: web]
        R[Railway / Fly: api + worker]
        M[Alembic migration]
    end
    V --> CDN[Cloudflare]
    R --> SB[(Supabase)]
```

| Environment | Purpose | Data |
|-------------|---------|------|
| `local` | Development (`docker-compose`) | Local Postgres, test bucket |
| `staging` | Pre-release checks | Separate Supabase project, synthetic documents |
| `production` | Live | Real user data |

### Release rules

- Migrations run before the new API version starts and must be backward-compatible with the previous version (expand, then contract).
- The worker and API are deployed from the same repo and the same image, started with different commands.
- Feature flags (PostHog) gate P1 features.

---

## 11. Scalability Plan

| Stage | Load | Change |
|-------|------|--------|
| **MVP** | Up to about 100 concurrent users | One API instance, one worker, Postgres job queue |
| **Growth** | Up to about 1,000 concurrent users | Scale workers horizontally, add connection pooling (PgBouncer), cache hot reads |
| **Scale** | Beyond that | Move queue to Redis or a managed service, split ingestion and generation workers, add a CDN for static assets, read replicas |

### Expected bottlenecks (in order)

1. **LLM throughput and rate limits.** Mitigate with a concurrency semaphore, backoff, and a global token budget.
2. **Worker CPU on large PDFs.** Mitigate with page limits and per-job timeouts.
3. **Database connections.** Mitigate with pooling.
4. **Cost.** Mitigate with caching, quotas, and model tiering.

---

## 12. Reliability and Failure Handling

| Failure | Behavior |
|---------|----------|
| Worker crashes mid-job | Lock times out, job is reclaimed; completed questions are kept (resume from the last finished chunk) |
| LLM call fails or times out | Retry with backoff; after retries, skip the chunk and continue |
| LLM returns invalid JSON | Retry once with a repair instruction; otherwise drop |
| Too few valid questions | Mark the quiz `done` with a notice ("generated 8 of 10") instead of failing |
| Unreadable or scanned PDF | Fail fast with a clear message and a "paste text instead" suggestion |
| Duplicate request | Return the existing quiz via the idempotency key or the document+config cache |
| SSE connection drops | Auto-reconnect, replay from `Last-Event-ID`, then poll fallback |

**Idempotency rule:** every worker stage must be safe to run twice for the same job without producing duplicate questions.

---

## 13. Observability

| Signal | Tool | What to capture |
|--------|------|-----------------|
| Errors | Sentry | Exceptions with job ID and user ID (never document text) |
| Product analytics | PostHog | Upload, quiz created, first answer, quiz completed, retry used, flag |
| Metrics | Logs or dashboard | Job duration by stage, tokens per job, cost per quiz, validation pass rate, flag rate |
| Tracing | Request and job IDs in every log line | Correlate API request to worker job to LLM calls |

### Alerts

- Job failure rate above 10% over 15 minutes
- Median time-to-first-question above 45 s
- Validation pass rate drops below baseline
- Daily LLM spend above budget

---

## 14. Security Architecture

| Threat | Control |
|--------|---------|
| Unauthorized data access | RLS, JWT verification, ownership checks on every endpoint |
| Malicious file upload | Magic-byte validation, size and page caps, parse in an isolated worker with timeouts |
| Prompt injection via document | Untrusted-data delimiting, schema-constrained output, tool-less worker |
| Abuse and cost attacks | Per-user and per-IP rate limits, quotas on pages and quizzes, guest limit of one quiz |
| Data leakage | Private bucket, signed URLs, no document text in logs |
| Answer scraping | Correct answers withheld until the answer is submitted |
| Secrets exposure | Platform secret store, no secrets in the client bundle |

---

## 15. Architecture Decisions (ADR Summary)

| # | Decision | Reason | Revisit when |
|---|----------|--------|--------------|
| ADR-1 | Async job pipeline, not inline generation | LLM calls take tens of seconds | Never |
| ADR-2 | Postgres as the job queue | One less service for the MVP | Queue depth or latency grows |
| ADR-3 | Direct-to-storage upload | Keeps large files off the API | Never |
| ADR-4 | SSE over WebSockets | One-way stream, simpler infra, auto-reconnect | Realtime multiplayer (P2) |
| ADR-5 | Chunk-by-chunk generation, no RAG | Quiz coverage needs the whole document in order | Chat-with-notes (P2) |
| ADR-6 | Server-side scoring | Prevents tampering and answer leaks | Never |
| ADR-7 | Verbatim snippet grounding check | Cheap, deterministic hallucination filter | Snippet matching is too strict for paraphrased sources |
| ADR-8 | Hard delete on user request | Privacy commitment | Compliance requires retention |
| ADR-9 | Monolith repo, two deployables (API + worker) | Simple for a small team | Teams or load force separation |

---

## 16. Open Architecture Questions

1. How should math-heavy PDFs be extracted (LaTeX-aware parser vs. vision model on page images)?
2. Should short-answer grading run synchronously on submit or asynchronously?
3. Is guest access stored server-side (anonymous session) or only in the browser?
4. Should generated quizzes be cached across users for identical public documents? (This has a privacy trade-off.)
5. What is the data-retention policy for old attempts and documents?
