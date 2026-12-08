# Product Requirements Document (PRD)

**Product:** QuizForge *(working title)*: turn lecture notes and PDFs into interactive quizzes
**Version:** 0.1 (Draft)
**Status:** Draft for MVP scoping
**Last updated:** 2026-12-08

---

## 1. Summary

A web app where students upload lecture notes or PDFs and get an interactive, auto-generated quiz in under a minute. The app tracks results, surfaces weak topics, and supports spaced re-testing so students study actively instead of re-reading.

**One-line pitch:** Upload your notes. Get quizzed. Know what you don't know.

---

## 2. Problem Statement

- Students re-read notes and highlight, which is low-retention passive study.
- Writing good practice questions by hand is slow, so most students never do it.
- Existing quiz tools require manual question entry (Quizlet-style) or produce generic, low-quality questions with no link to the source material.

**Opportunity:** LLMs can extract concepts from unstructured documents and generate grounded questions at near-zero marginal cost.

---

## 3. Goals and Non-Goals

### Goals
| # | Goal | Measure |
|---|------|---------|
| G1 | Fast time-to-first-quiz | Upload to playable quiz in under 60 s for a 20-page PDF |
| G2 | High question quality | At least 85% of generated questions rated "good" (accurate, answerable from source) |
| G3 | Active learning loop | At least 40% of users take a second quiz within 7 days |
| G4 | Trust | Every question links back to its source page or passage |

### Non-Goals (MVP)
- Social or classroom features (leaderboards, shared classes)
- Native mobile apps (responsive web only)
- Handwritten-note OCR at high accuracy
- LMS integrations (Canvas, Moodle, Google Classroom)
- Video or audio lecture ingestion

---

## 4. Target Users

### Primary persona: University student
- Has 10 to 100 pages of notes or slides per course module
- Studies in short sessions, often on a phone or laptop
- Wants fast feedback before exams

### Secondary personas
- **Self-learner:** studies from textbooks or papers
- **Tutor or teacher:** wants a quick quiz from their own material (post-MVP focus)

---

## 5. User Stories

### Upload and ingest
- As a student, I can upload a PDF, or paste text, so that I can generate a quiz from it.
- As a student, I can choose page ranges or sections, so the quiz covers only what I'm studying.

### Quiz generation
- As a student, I can set the number of questions, difficulty, and question types.
- As a student, I can see a progress indicator while the quiz generates.

### Taking the quiz
- As a student, I get instant feedback and an explanation after each answer.
- As a student, I can see which page or passage a question came from.
- As a student, I can flag a bad question so it is excluded and reported.

### Review and progress
- As a student, I can see my score and a per-topic breakdown after each quiz.
- As a student, I can retake only the questions I got wrong.
- As a student, I can revisit past quizzes and uploaded documents.

---

## 5.1 Functional Requirements

### P0: MVP (must ship)

| ID | Requirement |
|----|-------------|
| FR-1 | Upload PDF (text-based), max 25 MB / 100 pages |
| FR-2 | Paste raw text as an alternative input |
| FR-3 | Extract text and structure (headings, pages) from PDF |
| FR-4 | Generate quizzes with configurable count (5 to 30), difficulty (easy / medium / hard) |
| FR-5 | Question types: multiple choice (single answer), true/false, short answer (self-graded or AI-graded) |
| FR-6 | Each question includes: prompt, correct answer, distractors (MCQ), explanation, source reference (page and snippet) |
| FR-7 | Interactive quiz player: one question at a time, progress bar, instant feedback |
| FR-8 | Results screen: score, time taken, per-topic breakdown, list of missed questions |
| FR-9 | Retry missed questions |
| FR-10 | Flag or report a question |
| FR-11 | Email or OAuth (Google) sign-in; guests can generate one quiz without an account |
| FR-12 | Quiz history and document library per user |

### P1: Soon after MVP

| ID | Requirement |
|----|-------------|
| FR-13 | Additional inputs: DOCX, PPTX, Markdown, images (OCR), URLs |
| FR-14 | More question types: multi-select, fill-in-the-blank, matching, ordering |
| FR-15 | Flashcard mode generated from the same content |
| FR-16 | Spaced repetition scheduling for missed questions |
| FR-17 | Export quiz as PDF / CSV; shareable quiz link |
| FR-18 | Edit questions before or after generation |

### P2: Future

| ID | Requirement |
|----|-------------|
| FR-19 | Classroom mode: teacher creates quiz, students join by code |
| FR-20 | LMS integrations |
| FR-21 | Adaptive difficulty |
| FR-22 | Chat with your notes (Q&A over the document) |
| FR-23 | Mobile apps |

---

## 6. User Flow

```
Landing page
   -> Sign in / continue as guest
   -> Upload PDF or paste text
   -> (Optional) select pages / sections
   -> Configure quiz (count, difficulty, types)
   -> Generation (progress screen)
   -> Quiz player (question -> answer -> feedback -> next)
   -> Results (score, topic breakdown, missed questions)
   -> Retry missed / New quiz / View history
```

---

## 7. System Design Overview

### 7.1 Architecture

```
Client (Next.js / React)
   |
API layer (REST or tRPC)
   |-- Auth service
   |-- Document service  -> Object storage (PDF files)
   |-- Ingestion worker  -> PDF parser -> text chunks (with page metadata)
   |-- Generation worker -> LLM API -> validated question JSON
   |-- Quiz service      -> attempts, answers, scoring
   |
Database (PostgreSQL)
```

### 7.2 Generation pipeline

1. **Extract:** parse PDF to text per page, preserving headings and page numbers.
2. **Clean:** strip headers, footers, and page numbers; normalize whitespace.
3. **Chunk:** split into semantically coherent sections (about 500 to 1,500 tokens) with page metadata.
4. **Select:** pick or weight chunks to cover the document evenly (or the user's selected range).
5. **Generate:** prompt the LLM per chunk or batch to produce structured JSON questions.
6. **Validate:** check JSON schema, ensure the answer is grounded in the source snippet, dedupe near-identical questions, verify one correct option for MCQs.
7. **Assemble:** order questions, tag topics, persist.
8. **Stream:** return questions progressively so the user can start before generation fully completes.

### 7.3 Question schema (example)

```json
{
  "id": "q_123",
  "type": "mcq",
  "prompt": "Which protocol guarantees ordered delivery of packets?",
  "options": ["UDP", "TCP", "ICMP", "ARP"],
  "correct_index": 1,
  "explanation": "TCP uses sequence numbers and acknowledgements to ensure ordered, reliable delivery.",
  "topic": "Transport layer",
  "difficulty": "medium",
  "source": { "page": 12, "snippet": "TCP provides reliable, ordered..." }
}
```

### 7.4 Suggested tech stack (adjust freely)

| Layer | Option |
|-------|--------|
| Frontend | Next.js + TypeScript + Tailwind |
| Backend | Next.js API routes or FastAPI (Python) |
| PDF parsing | PyMuPDF / pdfplumber (text), Tesseract or cloud OCR (scanned, P1) |
| LLM | Claude API with structured JSON output |
| Database | PostgreSQL (Supabase or Neon) |
| Storage | S3-compatible (Supabase Storage, R2) |
| Auth | Supabase Auth / NextAuth |
| Queue | Simple job table + worker, or a managed queue (e.g. Inngest, BullMQ) |
| Hosting | Vercel (web) + a small worker host |

---

## 8. Data Model (high level)

| Entity | Key fields |
|--------|-----------|
| `users` | id, email, created_at |
| `documents` | id, user_id, title, file_url, page_count, status, created_at |
| `chunks` | id, document_id, page_start, page_end, text, heading |
| `quizzes` | id, user_id, document_id, config (json), status, created_at |
| `questions` | id, quiz_id, type, prompt, options (json), answer, explanation, topic, difficulty, source_page, source_snippet, flagged |
| `attempts` | id, quiz_id, user_id, score, started_at, finished_at |
| `answers` | id, attempt_id, question_id, response, is_correct, time_ms |

---

## 9. Non-Functional Requirements

| Area | Requirement |
|------|-------------|
| **Performance** | First question available within 30 s for a 20-page PDF; full quiz within 60 s |
| **Reliability** | Generation jobs are retried on failure; partial results are never lost |
| **Accuracy** | Questions must be answerable from the provided text; ungrounded questions are dropped |
| **Security** | Files encrypted at rest; per-user access control; signed URLs for downloads |
| **Privacy** | User documents are not used for model training; user can delete documents and all derived data |
| **Scalability** | Handle concurrent generation via queue; per-user rate limits |
| **Accessibility** | WCAG 2.1 AA: keyboard navigation, screen reader labels, sufficient contrast |
| **Responsiveness** | Fully usable on screens from 360 px wide |
| **Cost control** | Cap pages and tokens per quiz; cache by document hash plus config |

---

## 10. Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Hallucinated or wrong questions | Loss of trust | Source-grounded generation, snippet validation, "flag question" flow, show source on each answer |
| Poor PDF extraction (scanned, multi-column, math-heavy) | Garbage in, garbage out | Detect low-quality extraction and warn; OCR fallback in P1; allow paste-text |
| LLM cost per quiz | Margin erosion | Chunk selection, caching, model tiering (cheaper model for easy questions), free-tier limits |
| Copyright / privacy of uploaded material | Legal exposure | Private by default, clear ToS, no public sharing of uploaded content in MVP |
| Weak distractors in MCQs | Low learning value | Prompt for plausible distractors; second-pass validation; user ratings |
| Academic integrity concerns | Reputation | Position as a study tool, not for proctored assessment |

---

## 11. Success Metrics

### Activation
- % of new users who generate a quiz in their first session (target at least 60%)
- Median time from upload to first answered question (target under 90 s)

### Engagement
- Quizzes per active user per week
- Retry-missed-questions usage rate
- 7-day return rate (target at least 40%)

### Quality
- Question flag rate (target under 5% of questions)
- Average thumbs-up rate on quizzes
- Answer-grounding validation pass rate

### Business (post-MVP)
- Free-to-paid conversion
- Cost per generated quiz vs. revenue per user

---

## 12. Monetization (Hypothesis)

| Tier | Offer |
|------|-------|
| **Free** | Limited quizzes per month, up to about 30 pages per document |
| **Pro** | Higher limits, larger files, spaced repetition, flashcards, export, priority generation |
| **Teams / Institutions** | Classroom mode, shared libraries, analytics (future) |

---

## 13. Milestones

| Phase | Scope | Deliverable |
|-------|-------|-------------|
| **0. Validation** | Interview 10 to 15 students; test the pipeline manually on real notes | Validated problem + question-quality baseline |
| **1. Core pipeline** | Upload, extraction, generation, JSON validation | CLI or minimal page that outputs a quiz |
| **2. Quiz player** | Interactive UI, feedback, results screen | Playable end-to-end MVP |
| **3. Accounts and history** | Auth, document library, quiz history, retry-missed | Private beta |
| **4. Quality and polish** | Flagging, source links, perf tuning, accessibility | Public beta |
| **5. Growth features (P1)** | More formats, flashcards, spaced repetition, export | v1.0 |

---

## 14. Open Questions

1. Which user segment first: university STEM students, exam-prep (competitive exams), or school students?
2. Should short-answer grading be AI-graded in the MVP, or self-graded only?
3. How should math-heavy and diagram-heavy content be handled (LaTeX rendering, image-based questions)?
4. Free tier limits: per quiz, per day, or per month?
5. Do we need offline or PWA support for students with unreliable connectivity?
6. Which languages beyond English should be supported at launch?

---

## 15. Appendix: Acceptance Criteria (MVP)

- [ ] A user can upload a 20-page text-based PDF and receive a 10-question quiz in under 60 s.
- [ ] Every question shows an explanation and a source page reference after answering.
- [ ] Results screen shows score, per-topic breakdown, and a "Retry missed" action.
- [ ] A user can flag a question, and flagged questions are excluded from future retries.
- [ ] Uploaded documents can be deleted, and all derived questions and attempts are removed.
- [ ] The app is usable on a 360 px-wide mobile viewport and fully keyboard-navigable.
