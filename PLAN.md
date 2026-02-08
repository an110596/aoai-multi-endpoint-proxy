# PoC Plan (Feature Validation)

This plan lists the parts of the system that should be validated with a proof of concept (PoC) and the areas that are safe to implement directly.

## PoC Recommended

- [ ] **Streaming passthrough** (FastAPI + httpx): validate client disconnect behavior, backpressure, and chunked streaming.
- [ ] **TPM/RPM rate-limit detection**: confirm which status codes / headers / body patterns indicate AOAI rate limits.
- [ ] **Error-rate based switching**: validate switching timing to avoid thrashing or slow recovery.
- [ ] **Logging throughput and rotation**: ensure log I/O and rotation remain stable under expected load.

## Initial Tasks (after PoC validation)

- [ ] Define TOML schema and defaults (align with `configs/example.toml`).
- [ ] Implement config loader + validation (`src/config.py`).
- [ ] Implement client API key auth (`src/auth.py`).
- [ ] Implement routing core (sticky map + round-robin + error-rate tracking) (`src/routing.py`).
- [ ] Implement upstream streaming passthrough (`src/upstream.py`).
- [ ] Implement logging setup + rotation (`src/logging.py`).
- [ ] Add minimal FastAPI app + wiring (`src/app.py`).
- [ ] Add basic tests for config/auth/routing.

## PoC Not Required

- TOML loading and validation.
- Round-robin and sticky-key routing core logic.
- API key replacement (header substitution).
