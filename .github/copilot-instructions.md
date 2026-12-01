<!-- GSD:project-start source:PROJECT.md -->

## Project

**ML-CaPsule Scoped Course Labs**

This private, standalone copy of ML-CaPsule contains five small Python labs for data contracts, leakage-safe splits, an honest regression baseline, fitted preprocessing, and evaluation metrics. Each lab uses only its assigned deterministic synthetic fixture and can be reviewed and tested independently.

**Core Value:** Every lab must make its data contract and limitations explicit, and be reproducible offline with CPU-only standard-library tests.

### Constraints

- **Data**: Use only the literal synthetic fixtures and split IDs specified for each task.
- **Runtime**: Python 3, offline, CPU-only; use the standard library unless a dependency is essential.
- **Verification**: Each lab must run independently with its prescribed `unittest discover` command and record evidence under `work/R41-T05XX/`.
- **Reviewability**: Keep each lab in its own folder and create a separate commit per lab.

<!-- GSD:project-end -->

<!-- GSD:stack-start source:STACK.md -->

## Technology Stack

Technology stack not yet documented. Will populate after codebase mapping or first phase.
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.github/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-fast` for a trivial task inline, with no subagents and no PLAN.md
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
