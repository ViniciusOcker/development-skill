---
name: test-workflow
description: Require at least 80% coverage focused on critical paths using unit, integration, and system tests.
---

# Test Workflow

## Coverage & Priorities

- Maintain **at least 80% test coverage**, concentrating effort on critical business logic, security boundaries, data integrity, error handling, and public contracts.
- Do not write superficial tests solely to inflate coverage numbers; prioritize high-risk paths and edge cases.

## Test Levels

1. **Unit tests:** Isolate business rules, domain logic, validators, and pure utilities. Fast, deterministic, no external I/O.
2. **Integration tests:** Verify interactions with databases, caches, queues, repositories, APIs, and serialization layers.
3. **System / E2E tests:** Validate critical end-to-end flows from the user or external client perspective when applicable.

## Execution Rules

- Run the relevant unit, integration, and system test suites before considering a task complete or merging into `develop`.
- Fix regressions caused by the task before merging.
- Report:
  - Which test suites and commands were run.
  - Pass/fail results and coverage metrics (if available).
  - Any tests omitted or blocked, with clear reasoning and remaining risk.
- Never claim tests passed unless they were actually executed in the current session.