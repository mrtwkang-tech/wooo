# CLAUDE.md

Guidelines for AI assistants working with this repository.

## Repository Overview

- **Name**: wooo
- **Owner**: mrtwkang-tech
- **Status**: New repository (initialized March 2026)

## Project Structure

This is a newly initialized repository. As the project grows, document the directory layout here.

```
wooo/
├── CLAUDE.md          # AI assistant guidelines (this file)
└── (no other files yet)
```

## Development Workflow

### Git

- **Default branch**: `main`
- **Branch naming**: Use descriptive branch names (e.g., `feature/add-auth`, `fix/login-bug`)
- Write clear, concise commit messages describing *why* a change was made
- Keep commits focused — one logical change per commit

### Getting Started

```sh
git clone <repo-url>
cd wooo
# (Add setup steps as the project evolves)
```

## Conventions

### Code Style

- Document language-specific style rules here as the project adopts tooling (linters, formatters, etc.)
- Prefer consistency with existing code over personal preference

### File Organization

- Keep related files together
- Avoid deeply nested directory structures unless warranted
- Name files descriptively

## Key Commands

Document build, test, lint, and other commands here as they are added:

```sh
# Example (update when tooling is configured):
# npm test        — Run tests
# npm run build   — Build the project
# npm run lint    — Run linter
```

## Architecture Notes

Document architectural decisions, patterns, and design choices here as the project develops.

## Important Notes for AI Assistants

- Read existing code before proposing changes
- Follow established patterns and conventions already in the codebase
- Do not introduce new dependencies without justification
- Keep changes minimal and focused on the task at hand
- Run tests and linters before committing (once configured)
- Update this file when adding significant new tooling, structure, or conventions
