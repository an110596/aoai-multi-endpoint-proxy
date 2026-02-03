# PoC Plan (Feature Validation)

This plan lists the parts of the system that should be validated with a proof of concept (PoC) and the areas that are safe to implement directly.

## PoC Recommended

- **Streaming passthrough** (FastAPI + httpx):
  - Validate client disconnect behavior, backpressure, and chunked streaming.
- **TPM/RPM rate-limit detection**:
  - Confirm which status codes / headers / body patterns indicate AOAI rate limits.
- **Error-rate based switching**:
  - Validate switching timing to avoid thrashing or slow recovery.
- **Logging throughput and rotation**:
  - Ensure log I/O and rotation remain stable under expected load.

## PoC Not Required

- TOML loading and validation.
- Round-robin and sticky-key routing core logic.
- API key replacement (header substitution).
