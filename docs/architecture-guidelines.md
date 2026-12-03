# Architecture Decision Rules

Follow [AGENTS.md](AGENTS.md) for workflow and authorization. Use these
guidelines to choose the application shape; [technology-playbook.md](technology-playbook.md)
provides defaults within that choice.

## Architecture Choices

- For local-only, single-user applications, prefer SQLite. For other
  persistent storage, use the technology playbook's defaults.
- Introduce a new runtime, database or service only for a documented
  requirement. Do not add Redis, message queues, vector databases or
  Kubernetes by default.
- Prefer fixed orchestration over agents when the steps are known. A fixed
  sequence of model calls does not require an agent framework.

## Framework Selection

- **Client-only React app:** prefer Vite when server-side rendering is not
  needed and APIs already exist or no backend is needed.
- **Integrated web app:** prefer Next.js when the application needs its own
  server-side rendering, authentication or data access.
- **Independent Python API:** consider FastAPI, especially for Python AI or
  data-processing libraries.
- **Model-driven workflow:** consider an agent framework only when dynamic
  tool selection or adaptive control flow requires it and simpler
  orchestration is insufficient. Evaluate persistence, human approval and
  resumability when needed.

## Framework Decisions

Before implementing a new project or adding or replacing a framework, record
the decision in an ADR covering:

- Project type, expected users, functional and non-functional requirements,
  deployment model and data sensitivity.
- The proposed architecture and framework, if any, requirements satisfied,
  the simplest viable alternative and why it and other options were rejected.
- New dependencies, operational and deployment impact, testing, and an
  exit or migration strategy.

Obtain explicit approval before adding or replacing a framework.
