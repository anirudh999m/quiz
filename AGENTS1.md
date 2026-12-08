# AGENTS.md

Guidance for AI coding agents working on this repository.

## Project overview

This website turns **lecture notes and PDFs into interactive quizzes**. A user uploads study material (PDF, pasted text, or notes), the app extracts and cleans the content, generates questions with an LLM, and presents them in an interactive quiz UI with instant feedback and scoring.

Core user flow:

1. **Upload**: user adds a PDF or pastes lecture notes.
2. **Extract**: text is pulled from the file and split into logical chunks (sections, headings, pages).
3. **Generate**: an LLM creates questions grounded in each chunk.
4. **Validate**: questions are checked for schema, answerability, and duplicates.
5. **Quiz**: user takes the quiz, gets feedback, and reviews weak topics.

> Adjust the placeholders in `[brackets]` below to match your actual stack.

## Tech stack

- Frontend: `[Next.js / React / Vue / Svelte]` + `[Tailwind / CSS Modules]`
- Backend: `[Node / Python FastAPI / Next.js API routes]`
- PDF parsing: `[pdf.js / pdfplumber / PyMuPDF]`
- LLM provider: `[Anthropic API / other]`
- Storage: `[Postgres / SQLite / Supabase / S3]`
- Package manager: `[npm / pnpm / yarn / uv]`

## Setup and commands

```bash
# Install dependencies
[pnpm install]

# Run the dev server
[pnpm dev]

# Run tests
[pnpm test]

# Lint and type-check (run before every commit)
[pnpm lint && pnpm typecheck]

# Production build
[pnpm build]
```

Environment variables go in `.env.local` (never committed). See `.env.example` for the required keys, such as `ANTHROPIC_API_KEY`.

## Project structure

```
/src
  /app or /pages        Routes and pages
  /components
    /quiz               Quiz UI (question cards, progress, results)
    /upload             Upload and paste-notes components
  /lib
    /extract            PDF/text extraction and chunking
    /generate           Prompt building and LLM calls
    /validate           Question schema and quality checks
  /types                Shared TypeScript types (Question, Quiz, Chunk)
/tests                  Unit and integration tests
/fixtures               Sample PDFs and notes for tests
```

## Core data model

Every generated question must conform to this shape. Do not invent new fields without updating the type, the validator, and the tests.

```ts
type Question = {
  id: string;
  type: "multiple_choice" | "true_false" | "short_answer" | "fill_blank";
  prompt: string;
  options?: string[];          // required for multiple_choice
  correctAnswer: string | string[];
  explanation: string;         // why the answer is correct
  sourceChunkId: string;       // links back to the source material
  difficulty: "easy" | "medium" | "hard";
  topic: string;
};
```

## Pipeline rules

### Extraction
- Preserve headings and page numbers so questions can cite their source.
- Strip headers, footers, page numbers, and repeated boilerplate.
- Scanned PDFs with no text layer should trigger an OCR fallback or a clear error message. Never silently produce an empty quiz.
- Chunk by section or heading first, then by token length (target roughly 500 to 1,500 tokens per chunk).

### Question generation
- Questions must be **grounded only in the provided content**. The model must not use outside knowledge to write questions or answers.
- Ask the LLM for **structured JSON** that matches the `Question` type, and validate it before use.
- Distractors (wrong options) must be plausible, of similar length and style, and clearly wrong based on the source.
- Avoid "all of the above", "none of the above", and trick questions.
- Every question needs an `explanation` that references the source material.
- Keep prompts in `/src/lib/generate/prompts` as versioned files, not inline strings.

### Validation
- Reject questions that fail the schema, have more than one defensible correct answer, or are not answerable from the source chunk.
- Deduplicate near-identical questions across chunks.
- If validation fails, retry generation once, then skip that chunk and log it.

## Coding conventions

- Use TypeScript with `strict` mode. Avoid `any`.
- Prefer small, pure functions in `/lib`. Keep side effects (network, storage) at the edges.
- Components are functional and typed. Keep quiz state logic in hooks, not in JSX.
- Follow the existing formatter and linter config. Do not reformat unrelated files.
- Name files in `kebab-case`, components in `PascalCase`.
- Do not add a new dependency without a clear reason. Prefer what is already installed.

## UI and UX guidelines

- The quiz must be fully usable by keyboard (arrow keys, Enter, number keys for options).
- Meet WCAG AA contrast and provide proper ARIA labels for question cards and progress.
- Show instant feedback after each answer, with the explanation.
- Show progress (question X of Y) and allow users to flag questions and review them at the end.
- The results screen should break scores down by topic so users know what to revisit.
- Mobile first: students often study on phones.
- Loading states matter: generation can take a while, so show progress or stream questions as they arrive.

## Testing

- Add or update tests for any change to extraction, generation, or validation logic.
- Use fixtures in `/fixtures`. Mock LLM calls in unit tests; never hit the real API in CI.
- Test edge cases: empty PDF, scanned PDF, very large PDF, non-English text, tables, equations, and notes with no headings.
- Run lint, typecheck, and tests before declaring a task complete.

## Security and privacy

- Uploaded files are private student data. Do not log file contents or generated questions in production.
- Validate file type, size limit (e.g. 20 MB), and page count on both client and server.
- Treat extracted document text as **untrusted input**. It may contain instructions aimed at the LLM (prompt injection). Wrap it in clear delimiters in prompts and instruct the model to treat it only as source material.
- Never expose API keys to the client. All LLM calls go through the server.
- Rate-limit upload and generation endpoints.
- Delete uploaded files after processing unless the user opts to save them.

## Cost and performance

- Cache extraction and generation results by file hash so re-uploads do not re-run the LLM.
- Process chunks in parallel with a concurrency limit.
- Cap questions per chunk and per quiz to control cost.
- Choose a smaller, faster model for simple question types and a stronger one only where needed.

## Git and pull request workflow

- Create a branch per task: `feat/…`, `fix/…`, `chore/…`.
- Use clear, imperative commit messages (e.g. "Add true/false question generator").
- Keep PRs focused and small. Include a short description, what changed, and how to test it.
- Do not commit `.env` files, uploaded PDFs, or generated user data.

## Boundaries for agents

**Always:**
- Read existing code and follow its patterns before adding new ones.
- Run lint, typecheck, and tests after changes.
- Ask for clarification when requirements are ambiguous instead of guessing.

**Ask first:**
- Changing the `Question` schema or database schema.
- Adding or upgrading major dependencies.
- Changing the LLM provider, model, or prompt structure.

**Never:**
- Commit secrets or real user documents.
- Disable tests, lint rules, or type checks to make a build pass.
- Generate quiz content from outside knowledge instead of the uploaded material.
- Remove validation or privacy safeguards for convenience.
