# Work Division

**Product:** QuizForge *(working title)*: lecture notes and PDFs to interactive quizzes
**Companion to:** `PRD.md`, `tech_stack.md`, `architecture.md`
**Last updated:** 2026-12-08

---

## 1. Summary

Work is split into **five workstreams** with clear ownership and interfaces. The same plan works for **1 to 5 people**: each person owns one or more workstreams (section 3). The plan assumes an **8-week MVP timeline**, so adjust the dates if yours differs.

| Workstream | Code | Owns |
|-----------|------|------|
| Product and Design | **PD** | Validation, requirements, Figma, UX copy, pitch material |
| Frontend | **FE** | Next.js app, quiz player, results, library |
| Backend and Data | **BE** | FastAPI, database, auth, jobs, scoring |
| AI and Pipeline | **AI** | PDF parsing, chunking, prompts, validation, evals |
| Platform and Quality | **PQ** | CI/CD, deployment, monitoring, testing, security |

---

## 2. Workstream Details

### PD: Product and Design

| Area | Responsibilities |
|------|-----------------|
| Validation | Interview 10 to 15 students, collect sample notes, define target segment |
| Requirements | Maintain `PRD.md`, prioritize P0/P1, answer open questions |
| Design | Figma wireframes and prototype, design tokens, accessibility checks |
| Content | Landing page copy, onboarding text, error messages |
| Metrics | Define events for analytics, review the dashboard weekly |
| Go-to-market | Beta recruitment, feedback loop, pitch deck, lean canvas |

**Deliverables:** validated problem statement, Figma prototype, event tracking plan, beta feedback log, pitch deck.

### FE: Frontend

| Area | Responsibilities |
|------|-----------------|
| Foundation | Next.js project, Tailwind, shadcn/ui, layout, auth screens |
| Upload flow | File picker, direct upload, page-range selector, quiz config form |
| Quiz player | Question display, feedback, progress, keyboard support, SSE handling with polling fallback |
| Results | Score, per-topic chart, missed-question list, retry action |
| Library | Document list, quiz history, delete flows |
| Quality | Responsive layout from 360 px, WCAG 2.1 AA, KaTeX rendering |

**Deliverables:** deployed web app that consumes the OpenAPI client, with a component library and Playwright happy-path test.

### BE: Backend and Data

| Area | Responsibilities |
|------|-----------------|
| Foundation | FastAPI skeleton, config, error format, OpenAPI export |
| Data | Schema, Alembic migrations, RLS policies, indexes |
| Auth | Supabase JWT verification, guest limit |
| Documents | Signed upload URLs, validation, deletion cascade |
| Jobs | Job table, worker claim loop, retries, progress updates |
| Quiz and attempts | Endpoints, server-side scoring, topic breakdown, flagging |
| Streaming | SSE endpoint with `Last-Event-ID` replay |
| Limits | Rate limiting, quotas, idempotency keys |

**Deliverables:** documented API, migrations, job worker shell that runs the AI pipeline as a plug-in function.

### AI: AI and Pipeline

| Area | Responsibilities |
|------|-----------------|
| Ingestion | PDF text extraction, cleaning, chunking with page metadata, scanned-PDF detection |
| Generation | Prompts, structured output, concurrency, prompt caching |
| Validation | Schema check, snippet grounding, MCQ rules, dedupe, topic tagging |
| Evals | Fixture set of real notes, scripts measuring grounding rate, pass rate, and cost per quiz |
| Tuning | Difficulty control, distractor quality, question-type mix |
| Cost | Token logging, caps, model tiering |

**Deliverables:** a Python package `pipeline` with one entry point, `generate_quiz(document, config) -> Iterator[Question]`, plus an eval report.

### PQ: Platform and Quality

| Area | Responsibilities |
|------|-----------------|
| Repo | Monorepo layout, pre-commit, linting, type-checking |
| CI/CD | GitHub Actions, preview deploys, migration step |
| Environments | Local docker-compose, staging, production, secrets |
| Observability | Sentry, PostHog, structured logging, alerts |
| Testing | Test strategy, E2E suite, load test of the generation queue |
| Security | Upload validation review, RLS review, prompt-injection tests, dependency scanning |

**Deliverables:** green pipeline, staging and production environments, dashboards, security checklist signed off.

---

## 3. Team-Size Mapping

| Team size | Assignment |
|-----------|-----------|
| **1 (solo)** | Do AI first, then BE, then FE. PD runs in parallel through user conversations. PQ is minimal: CI, Sentry, deploy. |
| **2** | Person 1: **AI + BE**. Person 2: **FE + PD**. PQ shared. |
| **3** | Person 1: **AI**. Person 2: **BE + PQ**. Person 3: **FE + PD**. |
| **4** | AI, BE, FE, and **PD + PQ**. |
| **5** | One person per workstream. |

**Rule:** if one person owns two workstreams, they still treat the interface between them as a contract (section 5) so work can be handed off later.

### Solo build note

When working alone, use AI-assisted coding for boilerplate (CRUD endpoints, form components, tests) and keep your own time for the parts that decide product quality: prompts, validation rules, and quiz UX.

---

## 4. Responsibility Matrix (RACI)

**R** = Responsible (does it), **A** = Accountable (final say), **C** = Consulted, **I** = Informed

| Deliverable | PD | FE | BE | AI | PQ |
|-------------|----|----|----|----|----|
| User validation and personas | **A/R** | I | I | C | I |
| Figma prototype | **A/R** | C | I | I | I |
| API contract (OpenAPI) | C | C | **A/R** | C | I |
| Question JSON schema | C | C | C | **A/R** | I |
| Database schema and RLS | I | I | **A/R** | C | C |
| PDF parsing and chunking | I | I | C | **A/R** | I |
| Prompts and validation rules | C | I | I | **A/R** | I |
| Quiz player UI | C | **A/R** | C | I | I |
| Scoring logic | I | I | **A/R** | C | C |
| Job queue and worker shell | I | I | **A/R** | C | C |
| CI/CD and environments | I | C | C | C | **A/R** |
| Security review | I | C | C | C | **A/R** |
| Analytics events | **A** | R | R | I | C |
| Pitch deck and lean canvas | **A/R** | C | C | C | I |

---

## 5. Interfaces (Contracts Between Workstreams)

Agree on these in **Week 1** and change them only through a short written proposal.

| Contract | Between | Format | Owner |
|----------|---------|--------|-------|
| **Question schema** | AI ↔ BE ↔ FE | Pydantic model plus JSON example in `packages/shared` | AI |
| **REST + SSE API** | BE ↔ FE | OpenAPI spec, generated TypeScript client | BE |
| **Pipeline entry point** | AI ↔ BE | `generate_quiz(document, config) -> Iterator[Question]` | AI |
| **Job states and progress fields** | BE ↔ FE | Enum plus progress object | BE |
| **Analytics event list** | PD ↔ FE/BE | Table of event names and properties | PD |
| **Design tokens and components** | PD ↔ FE | Figma variables mapped to Tailwind config | PD |

### Unblocking rule

No one waits on another workstream:

- **FE** builds against a **mock API** (fixed JSON and a fake SSE stream) from Week 1.
- **BE** builds the worker with a **stub pipeline** that returns canned questions.
- **AI** works from a **CLI script** with no dependency on the API or UI.

Integration happens in Week 4 (section 6).

---

## 6. Timeline (8 Weeks)

### Overview

```mermaid
gantt
    title 8-week MVP plan
    dateFormat  YYYY-MM-DD
    axisFormat  W%W
    section PD
    Validation + interviews      :pd1, 2026-12-14, 14d
    Figma prototype              :pd2, 2026-12-21, 14d
    Beta recruitment + feedback  :pd3, 2027-01-18, 21d
    Pitch deck + lean canvas     :pd4, 2027-02-01, 14d
    section AI
    Parsing + chunking           :ai1, 2026-12-14, 14d
    Generation + validation      :ai2, 2026-12-28, 21d
    Evals + tuning               :ai3, 2027-01-18, 28d
    section BE
    Skeleton + schema + auth     :be1, 2026-12-14, 14d
    Documents + jobs + SSE       :be2, 2026-12-28, 21d
    Attempts + scoring + limits  :be3, 2027-01-11, 14d
    section FE
    Foundation + mock API        :fe1, 2026-12-21, 14d
    Upload + quiz player         :fe2, 2027-01-04, 21d
    Results + library + polish   :fe3, 2027-01-18, 21d
    section PQ
    CI + environments            :pq1, 2026-12-14, 14d
    Observability + E2E          :pq2, 2027-01-11, 21d
    Security + hardening         :pq3, 2027-01-25, 21d
```

*Dates are placeholders; shift the start date to match your own calendar.*

### Weekly plan

| Week | Focus | Exit criteria |
|------|-------|---------------|
| **1** | Validation, contracts, scaffolding | 5+ student interviews done; question schema, OpenAPI skeleton, and pipeline signature agreed; repo and CI running |
| **2** | Core pieces in isolation | Pipeline CLI turns a PDF into a quiz JSON; API skeleton with auth and schema; Figma wireframes; FE shell with mock data |
| **3** | Generation quality and job flow | Grounding checks working; upload and job endpoints working with stub pipeline; upload UI built |
| **4** | **Integration** | Real pipeline plugged into the worker; upload → generate → stream works end to end (ugly is fine) |
| **5** | Quiz experience | Quiz player, feedback, and scoring complete; results screen; first real users try it |
| **6** | Retention features and quality | Retry-missed, flagging, library, history; eval report with pass and flag rates; accessibility pass |
| **7** | Hardening | Rate limits, quotas, deletion flow, security review, load test, Sentry and PostHog dashboards |
| **8** | Beta launch | Public beta, feedback loop running, pitch deck and lean canvas finished, retrospective |

---

## 7. Task Backlog by Workstream (MVP / P0)

Task IDs are referenced in issues and pull requests.

### PD

| ID | Task | Week |
|----|------|------|
| PD-1 | Draft interview script, recruit 10 to 15 students | 1 |
| PD-2 | Collect 5 to 10 real sets of notes for the eval fixtures | 1 to 2 |
| PD-3 | Wireframes: upload, config, player, results, library | 2 |
| PD-4 | Clickable Figma prototype and design tokens | 3 |
| PD-5 | Analytics event plan | 3 |
| PD-6 | Usability test with 5 users on the prototype | 3 to 4 |
| PD-7 | Beta feedback form and tracking sheet | 6 |
| PD-8 | Pitch deck and lean canvas | 7 to 8 |

### AI

| ID | Task | Week |
|----|------|------|
| AI-1 | Define question schema and example set | 1 |
| AI-2 | PDF extraction with page metadata, cleaning rules | 1 to 2 |
| AI-3 | Heading-aware chunker | 2 |
| AI-4 | Scanned and low-quality PDF detection | 2 |
| AI-5 | Generation prompts for MCQ, true/false, short answer | 2 to 3 |
| AI-6 | Validation: schema, snippet grounding, MCQ rules | 3 |
| AI-7 | Dedupe and topic tagging | 4 |
| AI-8 | Concurrency, retries, token logging, prompt caching | 4 |
| AI-9 | Eval harness and baseline report | 5 |
| AI-10 | Difficulty and distractor tuning from user flags | 6 to 8 |

### BE

| ID | Task | Week |
|----|------|------|
| BE-1 | FastAPI skeleton, config, error format, OpenAPI export | 1 |
| BE-2 | Schema, migrations, RLS | 1 to 2 |
| BE-3 | Supabase JWT auth and guest handling | 2 |
| BE-4 | Document upload endpoints and deletion cascade | 3 |
| BE-5 | Job table, worker claim loop, retries, progress | 3 |
| BE-6 | Quiz creation endpoint with idempotency and cache | 3 to 4 |
| BE-7 | SSE streaming with replay | 4 |
| BE-8 | Attempts, answers, server-side scoring, topic breakdown | 5 |
| BE-9 | Flagging and retry-missed logic | 6 |
| BE-10 | Rate limits and quotas | 7 |

### FE

| ID | Task | Week |
|----|------|------|
| FE-1 | Next.js scaffold, Tailwind, shadcn/ui, layout | 2 |
| FE-2 | Mock API and generated client | 2 |
| FE-3 | Auth screens | 3 |
| FE-4 | Upload flow and quiz config form | 3 to 4 |
| FE-5 | Quiz player with SSE and polling fallback | 4 to 5 |
| FE-6 | Results screen with topic chart | 5 to 6 |
| FE-7 | Library and history | 6 |
| FE-8 | KaTeX, keyboard shortcuts, accessibility pass | 6 to 7 |
| FE-9 | Landing page and analytics events | 7 |

### PQ

| ID | Task | Week |
|----|------|------|
| PQ-1 | Monorepo, linting, pre-commit | 1 |
| PQ-2 | GitHub Actions: lint, type-check, test | 1 |
| PQ-3 | Docker-compose local environment | 2 |
| PQ-4 | Staging and production deployment | 3 to 4 |
| PQ-5 | Sentry and structured logging | 4 |
| PQ-6 | Playwright E2E: upload → quiz → results | 5 to 6 |
| PQ-7 | Security checklist: upload, RLS, prompt injection | 7 |
| PQ-8 | Load test and alert rules | 7 |

---

## 8. Dependencies and Critical Path

```mermaid
flowchart LR
    S[Schema + contracts<br/>Week 1] --> AI2[Pipeline CLI<br/>Week 2 to 3]
    S --> BE2[API + jobs<br/>Week 2 to 4]
    S --> FE2[FE on mock API<br/>Week 2 to 4]
    AI2 --> INT[Integration<br/>Week 4]
    BE2 --> INT
    FE2 --> INT
    INT --> PLAY[Quiz player live<br/>Week 5]
    PLAY --> BETA[Beta<br/>Week 8]
    AI2 --> EVAL[Evals<br/>Week 5+]
    EVAL --> BETA
```

**Critical path:** contracts (Week 1) → pipeline quality (Weeks 2 to 3) → integration (Week 4). If the pipeline does not reach acceptable question quality by Week 4, everything else is polish on a weak product, so protect that time first.

---

## 9. Working Agreements

| Topic | Agreement |
|-------|-----------|
| **Branching** | Short-lived feature branches, pull request into `main`, squash merge |
| **Pull requests** | Under about 400 lines, linked task ID, one reviewer (self-review checklist when solo) |
| **Commits** | Conventional format: `feat(be): add attempt scoring (BE-8)` |
| **Issues** | One issue per task ID, labeled by workstream and week |
| **Standup** | 10 minutes, async or live, 3 questions: done, next, blocked |
| **Weekly demo** | End of each week: show something running, not slides |
| **Contract changes** | Written proposal, approved by the owner and affected consumers |
| **Decisions** | Logged in `architecture.md` section 15 (ADRs) |
| **AI-assisted code** | Allowed; the author remains responsible for review, tests, and security |

### Definition of Done

- [ ] Code merged to `main` through a reviewed pull request
- [ ] Lint, type-check, and tests pass in CI
- [ ] Tests added for new logic (unit for BE and AI, component or E2E for FE)
- [ ] Deployed to staging and checked
- [ ] No secrets or document text in logs
- [ ] Docs or OpenAPI updated if an interface changed

---

## 10. Risks to the Plan

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Question quality is not good enough by Week 4 | Product value at risk | Start AI work in Week 1, collect real notes early, make eval results visible every week |
| Integration surprises in Week 4 | Schedule slip | Contract-first development, stubs and mocks, early smoke test in Week 3 |
| Scope creep into P1 features | Missed beta date | PRD priorities are the gate; anything P1 goes to a "post-beta" list |
| One person is a bottleneck (for example, solo or two-person teams) | Delays | Keep the weekly exit criteria small and cut scope before cutting quality checks |
| Not enough real users for feedback | Weak validation | Start recruitment in Week 1, offer early access to the interviewees |
| LLM cost overruns during testing | Budget | Token logging from the first day, caps per quiz, small fixture set for evals |

---

## 11. Scope Cut List (If Time Runs Short)

Cut in this order, from first to last:

1. Short-answer question type (keep MCQ and true/false)
2. Per-topic chart on results (keep the score and the missed list)
3. Page-range selection (use the whole document)
4. Library and history UI (keep only "my latest quiz")
5. Google OAuth (keep email magic link)

**Never cut:** grounding validation, server-side scoring, document deletion, and basic accessibility.
