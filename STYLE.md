# Style Guide

> 项目已有规范和工具配置优先；没有约定时，可采用下列默认值和示例。工作流程及操作授权遵循 `AGENTS.md`。
>
> 不同工具对 `STYLE.md` 的自动读取方式不同；需要时在项目的 `AGENTS.md` 中引用本文件。

---

## 1. Code Style

### Language-Specific Conventions

These are recommended defaults for Python, C, C++, and TypeScript; use the project's
existing conventions and formatter configuration when they differ.

| Convention | Python | C / C++ | TypeScript |
|-----------|--------|---------|------------|
| Indentation | 4 spaces | 4 spaces | 2 spaces |
| Line length | 100 characters | 100 characters | 100 characters |
| Braces | Not applicable | Opening brace on the same line; closing brace on its own line | Opening brace on the same line; closing brace on its own line |
| Semicolons | Do not use to terminate statements | Use where required by the language | Use to terminate statements |
| Quotes | Use double quotes consistently for strings | Use double quotes for strings and single quotes for characters | Use single quotes for strings; use template literals when interpolation is needed |
| Trailing commas | Use in multiline collections and argument lists | Use in multiline initializer and enum lists where permitted | Use in multiline collections and argument lists |
| Imports / includes | Group standard library, third-party, and local imports; avoid wildcard imports | Include only what is needed; use include guards or `#pragma once` in headers | Group external and local imports; use named imports and `import type` for type-only imports |

### Naming Conventions

| Element | Python | C / C++ | TypeScript |
|---------|--------|---------|------------|
| Variables and functions | `snake_case` (`user_name`, `get_user_by_id`) | `snake_case` (`user_name`, `get_user_by_id`) | `camelCase` (`userName`, `getUserById`) |
| Classes / types | `PascalCase` (`UserService`) | `PascalCase` (`UserService`) | `PascalCase` (`UserService`) |
| Constants | `UPPER_SNAKE_CASE` (`MAX_RETRY_COUNT`) | `UPPER_SNAKE_CASE` (`MAX_RETRY_COUNT`) | `UPPER_SNAKE_CASE` for fixed global constants (`MAX_RETRY_COUNT`); otherwise `camelCase` |
| Files / modules | `snake_case` (`user_service.py`) | `snake_case` (`user_service.h`) | `kebab-case` (`user-service.ts`) |

Use descriptive names; avoid identifiers reserved by the language or
implementation, including leading double underscores in C and C++.

## 2. Documentation Style

### Code Comments

- Comment **why**, not **what**. The code shows what; comments explain reasoning.
- Document public APIs (functions, classes, modules) using the formats below.
- Remove commented-out code. Use version control, not comments, for history.

### Doc Comment Format

- **C / C++:** Use Doxygen comments.
- **Python:** Use docstrings.
- **TypeScript:** Use TSDoc.

```cpp
/**
 * @brief Finds a user by ID.
 * @param user_id User ID.
 * @return The user, or nullptr if not found.
 */
const User* find_user(int user_id);
```

### README and Docs

- Every module or package should have a README explaining its purpose.
- Use short paragraphs (2-5 sentences).
- Lead with the most important information.
- Include runnable examples where possible.

## 3. Commit Message Format

Use [Conventional Commits](https://www.conventionalcommits.org/) or a similar structured format:

```
<type>(<scope>): <short summary>

<optional body: explain what and why, not how>

<optional footer: breaking changes, issue references>
```

### Types

| Type | When to Use |
|------|------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding or updating tests |
| `chore` | Build, CI, tooling changes |

### Examples

```
feat(auth): add JWT token refresh endpoint

Implements automatic token refresh when the access token expires.
Refresh tokens are stored in HTTP-only cookies.

Closes #42
```

```
fix(api): handle null response from external service

The payment gateway occasionally returns null instead of an error
object. Added null check with appropriate error mapping.
```

## 4. Pull Request Format

### PR Title

Follow the same format as commit messages: `<type>(<scope>): <summary>`

### PR Description Template

```markdown
## What

Brief description of what this PR changes.

## Why

Context and motivation for the change.

## How

Key implementation decisions (not a line-by-line walkthrough).

## Testing

How the changes were tested. Include commands to reproduce.

## Checklist

- [ ] Tests pass locally
- [ ] Documentation updated (if applicable)
- [ ] No unrelated changes included
```

## 5. Agent Communication Preferences

When working with AI coding agents, these conventions improve output quality:

### Spec Structure for Agent Stories

- Start with a clear summary of the deliverable.
- List specific files to create or modify.
- Define acceptance criteria as testable conditions.
- Include negative constraints (what the story does NOT do).
- Specify file ownership to prevent overlap with parallel work.

### Review Expectations

- Agent-generated code should pass the same review standards as human-written code.
- Review for correctness, not style (let formatters handle style).
- Every review finding reaches a terminal state: fixed, accepted, or deferred.
- **Fix the class, not the instance.** When a finding names one member of a class, fix the whole class structurally (prefer allowlists to denylists) and add a class-level regression test.
- **Plan holistically.** After any high-severity finding, group open findings by root cause and write one fix plan before editing.
- **Batch review requests.** Request one exact-head review after a complete, validated batch, not one per finding.

### Context Files

- Maintain a `AGENTS.md` (or equivalent agent context file) at the repo root.
- Keep it current. Outdated context files cause agent drift.

## 6. Hard Bans

- No credentials or secrets in source code.
- No `TODO` comments without a linked issue.
- No suppressed linter warnings without a justifying comment.
- No wildcard imports (import only what you use).
