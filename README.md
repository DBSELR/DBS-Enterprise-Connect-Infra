# Enterprise Connect – Infrastructure

Docker Compose deployment for Enterprise Connect (Task 8 infra doc, SDD §8).

| File | Purpose |
|---|---|
| `compose.yaml` | Base stack: nginx, api, realtime, worker, PostgreSQL 16, Redis 7, S3 object store |
| `compose.dev.yaml` | Local dev: stores and LiveKit on 127.0.0.1 only |
| `compose.poc.yaml` | Phase 0 test server: TLS on 443 for API and LiveKit, LiveKit on the host network (ports 7881/tcp, 50000-60000/udp) |
| `compose.staging.yaml`, `compose.prod.yaml` | Added in Phase 9 (TLS, LiveKit host networking, backups, monitoring) |
| `nginx/nginx.conf` | `/api` → api, `/ws` → realtime, security headers |
| `livekit/livekit.dev.yaml` | LiveKit dev config (keys via env, never committed) |
| `monitoring/` | Prometheus config; targets added as `/metrics` endpoints land |

Networks: `edge` (nginx), `app`, `data` and `ops` (internal). Only nginx publishes
ports. PostgreSQL, Redis and object-storage admin ports are never exposed publicly.

## Status

Repository structure only (Task 9). `docker compose config` validates; the stack is
first run end to end in the Task 10 PoC.

## Local development

```bash
cp .env.example .env    # fill in values; never commit .env
docker compose -f compose.yaml -f compose.dev.yaml up -d postgres redis objectstore livekit
```
"# DBS-Enterprise-Connect-Infra" 
