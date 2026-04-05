# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Status

This is a newly initialized repository. This document will be updated as the project structure, tooling, and conventions are established.

---

## Git Workflow

- **Development branch**: `claude/add-claude-documentation-Q7XTg`
- **Remote**: `origin` (configured at project init)
- Always develop on the designated feature branch and push with `git push -u origin <branch-name>`.
- Write clear, descriptive commit messages focused on the "why" rather than the "what".
- Never force-push without explicit user approval.
- Never skip hooks (`--no-verify`) without explicit user approval.

### Commit message format
```
<type>: <short summary>

<optional body explaining why, not what>
```
Types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`

---

## Development Principles

- Prefer editing existing files over creating new ones.
- Do not add features, refactoring, or "improvements" beyond what is asked.
- Do not add docstrings, comments, or type annotations to code you didn't change.
- Only add comments where logic is not self-evident.
- Do not create helpers or abstractions for one-time operations.
- Validate only at system boundaries (user input, external APIs); trust internal code.
- Do not introduce security vulnerabilities (injection, XSS, OWASP top 10).

---

## AI Assistant Instructions

- Read files before proposing changes to them.
- Check for an existing `README.md` or docs before creating new documentation.
- When creating a PR, include a summary and a test plan in the body.
- Do not create a PR unless the user explicitly requests one.
- Do not push to branches other than the designated development branch without explicit permission.

---

## Project Structure

> _To be updated once project source code and tooling are added._

| Path | Purpose |
|------|---------|
| _(empty)_ | Repository not yet populated |

---

## Build, Test & Lint

> _To be updated once tooling is configured._

Commands will be documented here when a build system, test framework, and linter are added.

---

## Environment & Dependencies

> _To be updated once dependency management is established._

Document required environment variables, runtime versions, and how to install dependencies here.
