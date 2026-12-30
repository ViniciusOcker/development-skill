# AGENTS.md

Project instructions for coding agents. Adapt every `[ADJUST: ...]` section to match this repository before using in active development.

## Project Overview

- **Name:** `[ADJUST: Project name]`
- **Purpose:** `[ADJUST: Short summary of what the project does]`
- **Stack:** `[ADJUST: Languages, frameworks, database, runtime, package manager]`
- **Architecture:** `[ADJUST: High-level layout, e.g., backend/, frontend/, infra/, docs/]`

## Key Commands

- **Install / Build:** `[ADJUST: e.g., npm install && npm run build / mvn clean package / go build ./...]`
- **Run (dev):** `[ADJUST: e.g., npm run dev / docker compose up -d]`
- **Test (unit):** `[ADJUST: e.g., npm test / mvn test / pytest]`
- **Test (integration / system):** `[ADJUST: e.g., npm run test:e2e / mvn verify]`
- **Lint / Format:** `[ADJUST: e.g., npm run lint]`

## Required Skills

Load and follow these local skills according to the task phase:

1. **Git Workflow (`.opencode/skills/git-workflow/SKILL.md`)** — Load at the start of any task that modifies repository files, and before committing or merging.
2. **Test Workflow (`.opencode/skills/test-workflow/SKILL.md`)** — Load when planning, writing, or running tests, and before finalizing any code change.
3. **Documentation Workflow (`.opencode/skills/docs-workflow/SKILL.md`)** — Load after validating changes and before merging into `develop`.

## General Rules

- Read existing code and docs in `docs/` before proposing or making changes.
- Keep each task focused on a single cohesive scope; avoid unrelated refactors.
- Never commit directly to `main`.
- Do not merge into `develop` until tests pass and documentation is updated.
- Never rebase, merge into, or push to `main` — integration into `main` is strictly manual by the human maintainer.