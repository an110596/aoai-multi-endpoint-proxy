# Architecture Overview (Python-based Reverse Proxy)

This document describes the proposed Python-first architecture for the Azure OpenAI (AOAI) reverse proxy.

## Goals

- Pass-through proxy for AOAI APIs (Chat Completions / Responses / Images) with streaming support.
- Client API key validation and upstream key replacement.
- Dynamic routing with stickiness and error-rate aware fallback.
- File-based logging with rotation and retention.
- TOML configuration, no JSON.

## High-Level Components

- **ASGI App**: FastAPI
- **Server**: Uvicorn (or Hypercorn)
- **HTTP Client**: `httpx` (async + streaming)
- **Config**: TOML (`tomllib` / `tomli`)
- **Logging**: `logging` + rotation handlers
- **State**: in-memory sticky map + error-rate window stats

## Logical Flow

1) Receive request at FastAPI.
2) Validate client API key.
3) Select endpoint using routing policy (sticky → round-robin → error-rate fallback).
4) Replace client key with endpoint’s AOAI key.
5) Stream request/response to/from AOAI.
6) Log request metadata and response status.

## Module Layout (Proposed)

- `src/app.py`: FastAPI entrypoint and request handling
- `src/config.py`: TOML parsing and validation
- `src/auth.py`: client key validation
- `src/routing.py`: sticky map, error-rate tracking, endpoint selection
- `src/upstream.py`: httpx streaming passthrough
- `src/logging.py`: logging setup and rotation

## Routing Strategy

- **Sticky key**: client API key.
- **Default**: round-robin when no mapping exists.
- **Fallback**: choose the endpoint with the lowest recent error rate.
- **Switch trigger**: configurable rate-limit status codes.
- **No retries**: failures are returned as-is; clients retry.

## Error-Rate Tracking (Configurable)

- Time window (e.g., 1–10 minutes)
- Error status set (e.g., 429/5xx)
- Minimum sample size before using error rate

## Streaming Behavior

- `httpx.AsyncClient.stream()` for upstream.
- `StreamingResponse` to clients.
- Client disconnects are logged as errors.
- Streaming timeouts are configurable.

## Request Compatibility

- Proxy is pass-through; no payload transformation.
- Replace only the client API key with upstream AOAI key.
- Forward all other headers unless explicitly unsafe.

## Logging & Retention

- File output.
- Keep 30 days.
- Minimum fields: timestamp, client API key, endpoint, HTTP status.
- No generated content is logged.
- Rotation proposal: daily + size cap (e.g., 100MB).

## Alerting

- Send system notifications when response error rate exceeds a configured threshold.

## Deployment Notes

- Target: intranet server.
- No secrets in repo; configuration stored outside version control.
