# Roadmap: ML-CaPsule Scoped Course Labs

## Overview

Deliver five small, independently testable Python course labs using only the assigned synthetic fixtures. Each phase adds one lab with explicit data contracts, concise limits, offline tests, and recorded verification evidence.

## Phases

- [x] **Phase 1: Regression Data Contract (R41-T051)** - Validate regression rows and report every failure.
- [x] **Phase 2: Split Manifest (R41-T052)** - Define exact deterministic splits and reject leakage.
- [x] **Phase 3: Regression Baseline (R41-T053)** - Fit a training-mean baseline and evaluate held-out rows.
- [x] **Phase 4: Preprocessing and Clustering (R41-T055)** - Reuse training-fitted scaling and verify fixed-centroid assignments.
- [x] **Phase 5: Evaluation Metrics (R41-T054)** - Define binary precision/recall and regression MAE behavior.

## Phase Details

### Phase 1: Regression Data Contract
**Goal**: Validate the six-row regression fixture against its declared schema without discarding malformed rows.
**Depends on**: Nothing
**Requirements**: T051-01, T051-02, T051-03, CHECK-01, CHECK-02
**Success Criteria** (what must be TRUE):
  1. The declared schema and formula fixture use the exact six rows and split IDs.
  2. Every validation error identifies the record, field, and reason, including missing IDs and malformed values.
  3. The focused unittest command passes and its input, expected/actual results, count, and tool versions are recorded.
**Plans**: 1 plan

Plans:
- [x] 01-01: Implement and verify the regression schema validator

### Phase 2: Split Manifest
**Goal**: Produce a stable exact split manifest and reject ID, group, user, or time leakage.
**Depends on**: Phase 1
**Requirements**: T052-01, T052-02, T052-03, CHECK-01, CHECK-02
**Success Criteria** (what must be TRUE):
  1. Repeated manifest creation returns train `r1`–`r4`, validation `r5`, and test `r6`.
  2. Invalid coverage, overlapping IDs, shared groups/users, and non-chronological time splits are rejected.
  3. The focused unittest command passes and the verification record is complete.
**Plans**: 1 plan

Plans:
- [x] 02-01: Implement and verify deterministic split manifests

### Phase 3: Regression Baseline
**Goal**: Fit an honest constant regression baseline from training targets and score held-out fixture rows.
**Depends on**: Phase 2
**Requirements**: T053-01, T053-02, T053-03, CHECK-01, CHECK-02
**Success Criteria** (what must be TRUE):
  1. The fitted parameter is the training-target mean and held-out labels cannot change it.
  2. Validation and test predictions and MAE are reported without real-data claims.
  3. The focused unittest command passes and the verification record is complete.
**Plans**: 1 plan

Plans:
- [x] 03-01: Implement and verify the training-mean baseline

### Phase 4: Preprocessing and Clustering
**Goal**: Fit and retain a training-only scaler, transform held-out points without refitting, and confirm fixed-centroid assignments.
**Depends on**: Phase 3
**Requirements**: T055-01, T055-02, T055-03, CHECK-01, CHECK-02
**Success Criteria** (what must be TRUE):
  1. Training-only scaler parameters are retained and `transform` applies them unchanged.
  2. Held-out data cannot be supplied to the fit path as training data.
  3. The six centroid assignments match `[0,0,0,1,1,1]`, including tested shape and dtype.
  4. The focused unittest command passes and the verification record is complete.
**Plans**: 1 plan

Plans:
- [x] 04-01: Implement and verify fitted preprocessing and centroid assignment

### Phase 5: Evaluation Metrics
**Goal**: Implement and verify explicit binary classification and regression metrics for fictional pipeline data.
**Depends on**: Phase 4
**Requirements**: T054-01, T054-02, T054-03, CHECK-01, CHECK-02
**Success Criteria** (what must be TRUE):
  1. The six fictional text rows are clearly distinguished from a real corpus.
  2. Binary positive-class averaging and zero-denominator behavior are explicit.
  3. The specified examples return precision/recall `0.5` and MAE `2/3`.
  4. The focused unittest command passes and the verification record is complete.
**Plans**: 1 plan

Plans:
- [x] 05-01: Implement and verify the evaluation metrics

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Regression Data Contract | 1/1 | Complete | 2026-12-01 |
| 2. Split Manifest | 1/1 | Complete | 2026-12-01 |
| 3. Regression Baseline | 1/1 | Complete | 2026-12-01 |
| 4. Preprocessing and Clustering | 1/1 | Complete | 2026-12-01 |
| 5. Evaluation Metrics | 1/1 | Complete | 2026-12-01 |
