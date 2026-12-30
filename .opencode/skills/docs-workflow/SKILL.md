---
name: docs-workflow
description: Keep README.md concise and maintain detailed documentation inside docs/ after changes.
---

# Documentation Workflow

## Structure & Separation

1. **`README.md` (summary only):** Keep concise and scannable — project overview, quick start, key commands, and links to detailed guides in `docs/`.
2. **`docs/` (detailed documentation):** Store architecture notes, API/contract details, domain rules, setup guides, configuration references, and operational decisions here.

## Update Rules

- Update documentation whenever a task changes behavior, public contracts, configuration, architecture, setup steps, or user-facing flows.
- Keep `README.md` high-level; move detailed explanations, diagrams, and step-by-step guides into `docs/`.
- Ensure commands, paths, and examples match the actual implementation after the change.
- Complete documentation updates **before** merging the task branch into `develop`.
- Report which documentation files were updated or confirm that no documentation update was required and why.