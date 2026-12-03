# Engineering Technology Playbook

Use the existing project stack and conventions first. Choose the application
shape using [architecture-guidelines.md](architecture-guidelines.md). The
choices below are a candidate baseline for TypeScript web applications, not a
universal best AI stack; use only what the requirements justify. General
workflow and authorization follow
[AGENTS.md](AGENTS.md); code style follows [STYLE.md](STYLE.md).

## Technology Decisions

- Prefer mature, maintained libraries; for TypeScript projects, prefer
  libraries with TypeScript support.
- Prefer explicit versions, a committed lockfile, a clear project structure
  and documented validation commands so development agents can reproduce the
  project environment and checks.
- Prefer deterministic parsing. Use AI extraction when parsing fails or
  semantic interpretation is required.
- Isolate third-party libraries behind internal interfaces where a boundary
  helps manage integration or replacement; avoid unnecessary abstractions.
- Record significant or difficult-to-reverse decisions as ADRs.

## TypeScript Web Baseline

| Area | Candidate | Notes |
|---|---|---|
| Web | Next.js App Router | For an integrated product UI and BFF; see architecture guidance |
| Language | TypeScript | Enable strict mode for TypeScript projects |
| UI | React + shadcn/ui | Reuse existing primitives |
| Styling | Tailwind CSS | Use design tokens for shared values |
| Database | PostgreSQL | Transactional storage; see architecture guidance for local-only apps |
| ORM | Drizzle or Prisma | Choose one per project |
| Validation | Zod | Input and configuration validation |
| Background jobs | BullMQ | When a Redis-backed queue is justified; consider Temporal for durable workflows |
| Testing | Vitest + Playwright | Unit and, when needed, end-to-end testing |
| Logging | Pino | Structured JSON logging |

### Python Projects

Use the project's existing Python stack. For new Python APIs, consider
FastAPI with Pydantic for request and configuration validation, and pytest
for tests. Do not introduce TypeScript-specific tools such as Zod or Vitest
into a Python service.

## AI Applications

These are application design requirements, not a mandate to use an agent
framework:

- Choose models, providers and SDKs against task quality, latency, cost,
  privacy and deployment requirements; evaluate representative inputs.
- When retrieval is needed, start with the simplest approach that meets
  quality requirements, such as existing database or keyword search. Add
  embeddings or a vector database only when evaluation justifies them.
- Use the model provider's SDK for straightforward model calls and fixed
  workflows. Add an agent framework only when dynamic tool selection or
  adaptive control flow justifies it; see
  [architecture-guidelines.md](architecture-guidelines.md).
- Validate model output and tool arguments against explicit schemas.
- Enforce least-privilege tool access, bounded execution and cost limits;
  require human approval for consequential actions.
- Make long-running or resumable workflows persist state explicitly. Keep
  traceable execution records without logging secrets or unnecessary
  sensitive content.
- Evaluate representative success and failure cases. Keep deterministic
  tests for parsing, validation, permissions and workflow boundaries; do not
  treat model output as deterministic.

## Document and Link Processing

- Preserve the original source separately from normalized Markdown, along
  with source metadata needed for traceability.
- Treat uploaded documents and external HTML as untrusted input.
- Surface parsing failures; do not silently discard content.
- Validate parser choices against the actual inputs. Basic text extraction
  may not preserve scanned pages, complex tables, layout or other structure;
  add OCR or specialized processing only when required.

| Input or operation | Preferred library | Output or purpose |
|---|---|---|
| DOCX | Mammoth | HTML, then Markdown |
| PDF | unpdf | Text and document metadata |
| Web page | Mozilla Readability | Main-content HTML |
| HTML parsing | JSDOM | DOM for Readability |
| HTML conversion | Turndown | Markdown |
| File type detection | file-type | MIME type inferred from bytes |
