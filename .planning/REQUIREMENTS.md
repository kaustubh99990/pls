# Requirements: ML-CaPsule Scoped Course Labs

**Defined:** 2026-12-01
**Core Value:** Every lab makes its data contract and limitations explicit and is reproducible offline with CPU-only standard-library tests.

## v1 Requirements

### Regression Data Contract — R41-T051

- [x] **T051-01**: The lab provides the six-row formula fixture and declares the `(record_id, x1, x2, target)` schema and exact train/validation/test IDs.
- [x] **T051-02**: Validation reports every missing, malformed, non-finite, or duplicate field with record ID, field, and reason; no invalid row is silently dropped.
- [x] **T051-03**: Tests cover valid input, missing IDs, malformed numeric/text/tensor values, duplicates, and the prescribed offline command.

### Split Manifest — R41-T052

- [x] **T052-01**: The six-row fixture produces a stable manifest with train `r1`–`r4`, validation `r5`, and test `r6`.
- [x] **T052-02**: Manifest validation rejects missing/unknown/overlapping record IDs and enforces group/user isolation and chronological ordering when those fields are supplied.
- [x] **T052-03**: Tests prove repeatability, exact split membership, and leakage rejection with the prescribed offline command.

### Regression Baseline — R41-T053

- [x] **T053-01**: The regression baseline fits the mean of training targets only and predicts that constant for held-out rows.
- [x] **T053-02**: Validation and test metrics are computed on the fixed held-out fixture, with synthetic-only claims documented.
- [x] **T053-03**: Tests demonstrate held-out targets do not affect fitted parameters and run with the prescribed offline command.

### Preprocessing and Clustering — R41-T055

- [x] **T055-01**: The literal six-point fixture has stable IDs and an explicit train/validation/test partition.
- [x] **T055-02**: Scaling parameters are fitted from training rows only, retained, and reused by a transform operation that cannot fit on held-out input.
- [x] **T055-03**: Fixed centroids `(0,0)` and `(5,5)` assign the points to `[0,0,0,1,1,1]`; tests cover numeric values, shape, dtype, and contamination rejection.

### Evaluation Metrics — R41-T054

- [x] **T054-01**: The six fictional text rows and binary labels are included and identified as a pipeline fixture, not a real BBC corpus.
- [x] **T054-02**: Binary precision/recall explicitly use positive label `1` and define zero-denominator results as `0.0`.
- [x] **T054-03**: The given classification example returns precision and recall `0.5`; the regression example returns MAE `2/3`; tests run with the prescribed offline command.

### Verification Evidence

- [x] **CHECK-01**: Each lab has an executable check that fails non-zero on test failure and reports a nonzero test count.
- [x] **CHECK-02**: Each `work/R41-T05XX/` records fixture inputs, expected and actual results, test count, and Python/tool versions.

## v2 Requirements

(None planned.)

## Out of Scope

| Feature | Reason |
|---------|--------|
| Real CarDekho, Sonar, Laptop, Wholesale, or BBC datasets | The assignments define deterministic synthetic fixtures; no real-data claims or access are authorized. |
| Production model training, broad ML pipelines, or external dependencies | These focused labs teach contracts, leakage, preprocessing, baselines, and metrics using offline standard-library code. |
| Upstream pull requests or upstream issue comments | The requested deliverable is the user's private standalone copy. |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| T051-01–03 | Phase 1 | Complete |
| T052-01–03 | Phase 2 | Complete |
| T053-01–03 | Phase 3 | Complete |
| T055-01–03 | Phase 4 | Complete |
| T054-01–03 | Phase 5 | Complete |
| CHECK-01–02 | Phases 1–5 | Complete |

**Coverage:**
- v1 requirements: 17 total
- Mapped to phases: 17
- Unmapped: 0

---
*Requirements defined: 2026-12-01*
*Last updated: 2026-12-01 after completion and verification of all five labs*
