# ML-CaPsule Scoped Course Labs

## What This Is

This private, standalone copy of ML-CaPsule contains five small Python labs for data contracts, leakage-safe splits, an honest regression baseline, fitted preprocessing, and evaluation metrics. Each lab uses only its assigned deterministic synthetic fixture and can be reviewed and tested independently.

## Core Value

Every lab must make its data contract and limitations explicit, and be reproducible offline with CPU-only standard-library tests.

## Requirements

### Validated

- ✓ R41-T051 regression schema validation and non-dropping error reports — Phase 1
- ✓ R41-T052 deterministic split manifest with ID/group/user/time leakage checks — Phase 2
- ✓ R41-T053 training-mean regression baseline and held-out evaluation — Phase 3
- ✓ R41-T055 training-fitted preprocessing and fixed-centroid clustering — Phase 4
- ✓ R41-T054 explicit binary metrics, zero-denominator behavior, and regression MAE — Phase 5
- ✓ Per-lab offline checks and recorded inputs, results, and tool versions — Phases 1–5

### Active

(None — all scoped v1 requirements are implemented and verified.)

### Out of Scope

- Reproducing the named real-world projects or claiming real-dataset performance — the assigned fixtures are synthetic pipeline tests.
- Downloading datasets, training production models, or adding third-party dependencies — offline, CPU-only standard-library behavior is sufficient.
- Modifying or submitting changes to the upstream repository — work stays in the private standalone copy and is not submitted as a PR.

## Context

- Private repository: `kaustubh99990/ML-CaPsule`; upstream source: `s-and-ai-ru-2/ML-CaPsule`.
- The upstream README and contribution guide are retained as source guidance. The scoped labs intentionally use focused Python modules and `unittest` rather than the upstream preference for notebooks, because each assignment requires deterministic executable checks.
- The task definitions and exact fixture requirements are recorded in `.planning/REQUIREMENTS.md`.

## Constraints

- **Data**: Use only the literal synthetic fixtures and split IDs specified for each task.
- **Runtime**: Python 3, offline, CPU-only; use the standard library unless a dependency is essential.
- **Verification**: Each lab must run independently with its prescribed `unittest discover` command and record evidence under `work/R41-T05XX/`.
- **Reviewability**: Keep each lab in its own folder and create a separate commit per lab.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Keep the private copy scoped to the upstream docs and five assigned labs | The upstream repository is large; a full copy was not requested | ✓ Good |
| Use the exact synthetic fixtures and explicitly avoid real-world performance claims | The tasks define synthetic test data, not real dataset access | ✓ Good |
| Maintain one independently testable folder and commit per lab | Makes each assigned task reviewable in isolation | ✓ Good |
| Do not open an upstream pull request | The work is requested on the user's private standalone copy | ✓ Good |

## Evolution

Review requirements, decisions, scope, and project description at phase transitions and milestone boundaries. Mark a requirement validated only after its implementation and recorded checks pass.

---
*Last updated: 2026-12-01 after completion of all five lab phases*
