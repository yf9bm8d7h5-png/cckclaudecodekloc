# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

This is a new, currently empty repository hosted at `yf9bm8d7h5-png/cckclaudecodekloc`. No source code, build system, or language stack has been established yet. This CLAUDE.md serves as the foundational conventions document and should be updated as the project evolves.

## Git Workflow

### Branch Naming

AI-driven development branches follow the pattern:

```
claude/<short-description>-<unique-id>
```

Example: `claude/add-claude-documentation-IwbdQ`

Human-driven feature branches should follow:

```
feature/<short-description>
fix/<short-description>
chore/<short-description>
```

### Commit Conventions

- Commits are **signed** (SSH-based GPG signing is configured)
- Write commit messages in the **imperative mood**: "Add feature X", not "Added feature X"
- Keep the subject line under 72 characters
- Include a blank line between subject and body when a body is needed
- Body should explain *why*, not *what*

### Development Flow

1. Create a feature branch from `main` (or the designated base branch)
2. Make focused, atomic commits
3. Push with upstream tracking: `git push -u origin <branch-name>`
4. Open a pull request when the work is complete
5. Never force-push to `main`/`master`

### Push Retry Policy

If a push fails due to a network error, retry with exponential backoff:
- Attempt 1 → wait 2s → Attempt 2 → wait 4s → Attempt 3 → wait 8s → Attempt 4 → wait 16s

## AI Assistant Guidelines

### General Principles

- **Read before editing**: Always read a file before modifying it
- **Minimal footprint**: Only change what the task requires; avoid scope creep
- **No speculative abstractions**: Don't build helpers or utilities for hypothetical future use
- **No unnecessary files**: Don't create documentation, READMEs, or config files unless explicitly asked
- **Prefer editing over creating**: Modify existing files rather than creating new ones when possible

### Code Quality

- Write correct, secure code first; optimize only when necessary
- Do not introduce OWASP Top 10 vulnerabilities (XSS, SQL injection, command injection, etc.)
- Validate inputs only at system boundaries (user input, external APIs); trust internal code
- Do not add error handling for impossible scenarios
- Do not add docstrings, comments, or type annotations to code you did not change

### Risky Actions — Confirm First

Before performing any of the following, confirm with the user:

- Deleting files, branches, or database tables
- Force-pushing (`git push --force`)
- Resetting hard (`git reset --hard`)
- Pushing to shared branches (`main`, `master`, `develop`)
- Modifying CI/CD pipelines
- Actions that affect external services or shared infrastructure

### GitHub Interactions

- Use MCP GitHub tools (`mcp__github__*`) for all GitHub API interactions
- This session is scoped to: `yf9bm8d7h5-png/cckclaudecodekloc`
- Do **not** create pull requests unless the user explicitly asks for one
- Be frugal with comments on issues and PRs — only comment when genuinely necessary

### Commit Signing

Commits in this repo require SSH-based signing. The signing key is configured at `/home/claude/.ssh/commit_signing_key.pub`. Do not use `--no-verify` or bypass signing unless the user explicitly requests it.

## Project Structure

> This section will be updated as the codebase is established.

Currently the repository contains only this `CLAUDE.md` file. When source code is added, document the directory layout here, e.g.:

```
/
├── src/          # Application source code
├── tests/        # Test suite
├── docs/         # Documentation
└── CLAUDE.md     # This file
```

## Development Commands

> This section will be updated once a build system and language stack are chosen.

Common commands to document here once established:
- **Install dependencies**
- **Run tests**
- **Build / compile**
- **Lint / format**
- **Start dev server**

## Key Conventions to Follow

- Keep this `CLAUDE.md` up to date as the project evolves
- When adding a new language, framework, or tool, add its conventions to this file
- When establishing CI/CD, document the pipeline and required checks here
- When defining code style rules, reference the relevant config files (`.eslintrc`, `pyproject.toml`, etc.) here
