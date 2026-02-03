# Repository Guidelines

This repository is for building an Azure OpenAI (AOAI) reverse proxy for internal use on a company intranet. Until implementation details are finalized, keep this document updated as the source of truth for requirements and contributor expectations.

## Project Structure & Module Organization

No source layout is defined yet. When code is added, prefer a simple layout:
- `src/`: proxy implementation
- `tests/`: automated tests
- `configs/`: runtime configuration (TOML)
- `scripts/`: dev and ops helpers

## Build, Test, and Development Commands

No build/test commands exist yet. When tooling is introduced, document exact commands here with short explanations, for example:
- `make build`: build/package the proxy
- `make test`: run the test suite
- `./scripts/dev.sh`: run locally

## Configuration & Runtime Behavior

- **Auth**: client API key only. The proxy validates the client key and replaces it with an upstream AOAI key.
- **APIs**: Chat Completions, Responses, Images. Streaming is required.
- **Compatibility**: requests are passed through without transformation (key replacement only).
- **Routing**:
  - Stickiness is keyed by client API key.
  - Round-robin when no prior mapping exists.
  - “Lowest recent error rate” is used to pick an alternative endpoint.
  - No endpoint weighting.
  - Failures are returned to the client as-is; clients handle retries.
- **Rate limits**: AOAI TPM/RPM errors should trigger a switch to an available endpoint.
- **Key mapping**:
  - Dynamic: client API key → endpoint (sticky with switching).
  - Static: endpoint → AOAI API key.
- **Config format**: TOML (JSON is not allowed).
- **Tunable via config**:
  - Rate-limit status codes (list).
  - Error-rate window, error status set, and minimum sample size.
  - Sticky TTL.
  - Streaming timeouts.

## Logging & Observability

- Write logs to a file.
- Retain logs for 1 month.
- Minimum fields: timestamp, client API key, HTTP status code (e.g., 404).
- Do not log generated content.
- Treat stream interruptions as errors.
- Log rotation proposal: daily rotation with size cap (e.g., 100MB), keep 30 days.

## Configuration Schema (TOML)

Recommended top-level sections:
- `endpoints`: list of upstream AOAI endpoints and their API keys.
- `routing`: sticky TTL, error-rate window, minimum samples, rate-limit codes.
- `logging`: path, rotation policy, retention days.
- `timeouts`: connect/read/streaming timeouts.
- `auth`: client key list and optional labels.

Client API key format (proposal):
- ASCII, 32–64 chars, `A-Z`, `a-z`, `0-9`, `-`, `_`.

## Testing Guidelines

No testing framework is configured. When tests are added, document:
- the framework
- test naming conventions
- how to run unit/integration tests

## Commit & Pull Request Guidelines

No commit convention is established. Until one exists:
- use concise, descriptive commit messages (e.g., `feat: add routing policy`)
- PRs should include a summary, how to test, and any ops notes

## Security & Deployment Notes

- Deployment target is an intranet server.
- Do not commit secrets; keep keys in config files outside version control.
- Alerting: send system notifications when response error rate exceeds a configured threshold.
