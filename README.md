# truth-os-ple-harness

Deterministic agent harness for **Physical-Engineering's Last Exam (PLE)** built on Truth OS and Bare Truth Logic governance principles.

## Architecture
- **Bounded Proposals:** The model proposes engineering steps within scoped context.
- **External Control Plane:** Schema gates, unit/boundary checks, correlation IDs, and rollback/escalation rules run outside model weights.
- **Auditability:** Snapshots record `correlation_id`, `envelope_sha256`, and explicit `PENDING_SIGNATURE` / review boundaries.

## Repository Layout
- `submission.yaml` — Competition manifest and Stage 2 `model_api` configuration.
- `serve.py` — Harness entrypoint exposing `solve()`.
- `artifacts/` — Reproducible evaluation/reference outputs (no symlinks or Git LFS).
- `LICENSE` — Apache-2.0.

## Verification
Run the competition kit checks before pinning the commit SHA:
```bash
uv run python -m kit check
uv run python -m kit artifacts
