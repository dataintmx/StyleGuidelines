# Changelog

Changes to rules: additions, changes and withdrawals, each with a date and the rule ID.

## Unreleased

API rules.

- Added `PY-API-001`: read CORS origins from configuration, never `*` with credentials.
- Added `PY-API-002`: rate limit at the edge, and in the app for credential endpoints and costly operations.
- Added `TS-API-001`: read `detail` from the error body, never `message`, and show `trace_id` on 5xx.
- New topic code `API` in the root README.
- Changed the examples of `DKR-IMG-002` and `PY-DEP` to the pinned `python:3.13.18-slim-bookworm`, so both follow the exact-version rule.

Phase 2, first batch.

- Added `GEN-CMT-001`, `GEN-CFG-001`.
- Added `PY-LOG-001` to `PY-LOG-004` and `PY-OBS-001` to `PY-OBS-004`.
- Added `PY-RUN-001` to `PY-RUN-003`, `PY-CEL-001` to `PY-CEL-003`, `PY-DEP-001`, `PY-DEP-002`.
- Added `PY-TST-001`, `PY-TST-002`.
- Added `TF-K8S-001` to `TF-K8S-003`.
- Added `CI-PIP-001` to `CI-PIP-004`, `CI-DPL-001`.
- New topic codes `PIP` (pipeline) and `DPL` (deploy) in the root README.

Phase 2, second batch (TypeScript).

- Added `TS-STY-001`, `TS-STY-002`, `TS-CFG-001`, `TS-LNT-001`, `TS-TYP-001`, `TS-TYP-002`, `TS-ARC-001`, `TS-ARC-002`, `TS-NAM-001`, `TS-INT-001`, `TS-SEC-001`, `TS-SEC-002`, `TS-TST-001`.
- New topic codes `LNT` (lint), `TYP` (types), `ARC` (architecture) and `INT` (internationalization) in the root README.

Phase 2, third batch.

- Added `GEN-SEC-001`, `PY-STY-001`, `PY-STY-002`, `PY-NAM-001`, `PY-CFG-001`, `PY-CFG-002`, `PY-OBS-005`, `PY-OBS-006`, `PY-TST-003`.
- Added `DKR-IMG-001`, `DKR-IMG-002`, `DKR-USR-001`, `DKR-IGN-001`, `DKR-SEC-001`.
- Added `SH-SAF-001`, `SH-SAF-002`, `SH-SEC-001`, `SH-LNT-001`.
- Added `TF-K8S-004`, `TF-K8S-005`, `TF-SEC-001`, `TF-LNT-001`, `TF-MOD-001`.
- Added `CSS-STY-001`, `CSS-ACC-001` to `CSS-ACC-003`.
- New topic codes `ACC` (accessibility), `IMG` (image), `USR` (container user), `IGN` (ignore files), `SAF` (script safety) and `MOD` (modules) in the root README.

## 2026-11-23

- Restructured the repository into `rules/`, `config/`, `scripts/` and `docs/`. No rules added yet.
- Previous guide kept in `legacy/README.md`; Pylint configuration moved to `config/legacy/.pylintrc`.
- Decisions P1–P5 recorded in the root README.
