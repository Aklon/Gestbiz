# CLAUDE.md — Gestbiz

This file provides guidance to AI assistants (Claude and others) working on the Gestbiz repository.

---

## Project State

> **Status:** Freshly initialized repository — no source code has been committed yet.
> This CLAUDE.md establishes the baseline conventions and workflows for the project from day one.
> Update this file as the project evolves.

---

## Repository Overview

**Repository:** Gestbiz
**Remote:** `Aklon/Gestbiz`
**Primary development branch convention:** `claude/<task-id>` branches for AI-assisted work; `main` (or `master`) for stable production code.

---

## Development Branch Rules

- **Never push directly to `main` or `master`** unless explicitly authorized.
- All AI-assisted development must happen on a `claude/` prefixed branch matching the session ID.
- Branch naming pattern: `claude/<task-description>-<session-id>`
- Always push with: `git push -u origin <branch-name>`
- If push fails due to network errors, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

---

## Git Commit Conventions

- Write clear, descriptive commit messages in the imperative mood (e.g., "Add user authentication module").
- Keep the subject line under 72 characters.
- Add a blank line before the body if further explanation is needed.
- Do not commit secrets, credentials, `.env` files, or large binaries.
- Stage specific files by name — avoid `git add -A` or `git add .` unless intentional.
- Do not amend previous commits when a pre-commit hook fails; create a new commit instead.

---

## Project Architecture

> **To be filled in once the initial project structure is committed.**

When the project structure is established, document here:

- **Language / Runtime:** (e.g., Node.js 20, Python 3.12, Go 1.22)
- **Framework:** (e.g., Next.js, FastAPI, Gin, Laravel)
- **Database:** (e.g., PostgreSQL, MySQL, MongoDB, SQLite)
- **ORM / Query layer:** (e.g., Prisma, SQLAlchemy, GORM, Eloquent)
- **Front-end:** (e.g., React, Vue, HTMX)
- **Styling:** (e.g., Tailwind CSS, SCSS, CSS Modules)
- **State management:** (e.g., Zustand, Redux, Pinia)
- **Testing framework:** (e.g., Jest, Pytest, Go test, PHPUnit)

---

## Directory Structure

> **To be filled in once the initial project structure is committed.**

```
Gestbiz/
├── CLAUDE.md          ← This file
├── README.md          ← Human-facing project documentation (add when ready)
├── .gitignore
└── ...                ← Project source code to be added
```

---

## Environment Setup

> **To be filled in once the project is initialized.**

When a setup process exists, document here:

1. **Prerequisites** — list required tools and versions.
2. **Install dependencies** — e.g., `npm install`, `pip install -r requirements.txt`.
3. **Environment variables** — list required variables; use a `.env.example` file committed to the repo.
4. **Database setup** — e.g., `npm run db:migrate`, `alembic upgrade head`.
5. **Run the development server** — e.g., `npm run dev`, `python main.py`, `go run .`.

---

## Common Commands

> **To be filled in once the project tooling is decided.**

Document the canonical commands for:

```
# Development server
<command>

# Run tests
<command>

# Run linter
<command>

# Run formatter / auto-fix
<command>

# Build for production
<command>

# Database migrations
<command>
```

---

## Testing Conventions

> **To be filled in once the project is initialized.**

- Where test files live (e.g., colocated `*.test.ts`, top-level `tests/`, `__tests__/`).
- How to run a single test file or test case.
- Coverage thresholds, if any.
- Mocking and fixture conventions.
- Required: always run tests before committing; never commit code that breaks the test suite.

---

## Code Style & Linting

> **To be filled in once tooling is configured.**

- Linter and formatter used (e.g., ESLint + Prettier, Ruff, golangci-lint, PHP CS Fixer).
- Whether formatting is enforced by a pre-commit hook or CI.
- Key style rules that are not auto-enforceable.
- Rules for AI assistants:
  - Do not add unnecessary comments or docstrings to code you did not write.
  - Do not refactor code outside the scope of the current task.
  - Do not introduce new dependencies without discussion.

---

## Security Conventions

- Never commit secrets, API keys, passwords, or tokens to the repository.
- Use environment variables for all sensitive configuration; reference `.env.example` for required keys.
- Validate all user-supplied input at system boundaries.
- Do not introduce SQL injection, XSS, CSRF, or other OWASP Top 10 vulnerabilities.
- Do not generate or expose internal URLs or credentials in code comments or logs.

---

## AI Assistant Guidelines

These rules apply to all AI-assisted development sessions:

### What to do
- Read files before modifying them.
- Use the `TodoWrite` tool to plan and track multi-step tasks.
- Prefer editing existing files over creating new ones.
- Keep changes minimal and scoped to the requested task.
- Use the correct branch (`claude/<task-id>` prefix) and push when done.
- Run tests and the linter after making changes.

### What not to do
- Do not push to `main`/`master` without explicit authorization.
- Do not add features, refactoring, or "improvements" beyond what was asked.
- Do not add error handling for scenarios that cannot occur.
- Do not create helper abstractions for one-time operations.
- Do not use backwards-compatibility shims when a direct change suffices.
- Do not add emojis or excessive prose to code or documentation.
- Do not estimate time for tasks.

---

## Adding to This File

As the project grows, keep this file up to date:

- **After project initialization:** Fill in Architecture, Directory Structure, Environment Setup, and Common Commands.
- **After tooling decisions:** Fill in Testing Conventions and Code Style sections.
- **After major structural changes:** Update the Directory Structure section.
- **When new conventions are established:** Add them to the relevant section.

This file is the single source of truth for AI assistants working on this codebase.
