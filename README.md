# api-gateway-example

[![CI](https://github.com/lin-community/api-gateway-example/actions/workflows/ci.yml/badge.svg)](https://github.com/lin-community/api-gateway-example/actions/workflows/ci.yml)

Dual-plane pure-Lin API gateway showcase (`0.3.0`): **L7 HTTP control plane** (`std.http` + `router` + `jwt` HS256 + smart `gzip` + `prometheus` + `ulid` + `dotenv`) paired with an **L4 TCP realtime push plane** (`smart-socket@0.2.0` length-prefixed framing + `SharedBytes` zero-copy room broadcast).

> This repository is a standalone executable showcase example. It is **not** published as a library package and is **not** registered in the `linlang-dev/packages` index.
> 中文文档见 [README.zh-CN.md](README.zh-CN.md)。

## Architecture

```text
HTTP/1.1 Clients ──► [L7 HTTP :8080] std.http + router
                      • /health, /readyz, /metrics, /api/v1/push/stats
                      • /api/v1/token, /api/v1/items/:id, /api/v1/echo
                      • POST /api/v1/broadcast?room=<r> (JWT) ──┐ 1x SharedBytes encode
                                                                ▼
TCP Push Clients ◄── [L4 TCP :9000] smart-socket@0.2.0 (SessionHub.BroadcastShared)
                      • 4B BE length prefix + UTF-8 frame
                      • PING / AUTH <jwt> / SUB <room> / UNSUB <room>
                      • DropNewest backpressure + ReadIdle eviction
```

## Requirements

- Lin `>=0.21.0` (verified on official `0.21.0`).

## Dependencies

All dependencies resolve from the public registry (zero `path =`, zero FFI):

```toml
[dependencies]
"lin-community/dotenv" = ">=0.1.3"
"lin-community/gzip" = ">=0.3.0"
"lin-community/jwt" = ">=0.4.0"
"lin-community/prometheus" = ">=0.2.0"
"lin-community/router" = ">=0.1.10"
smart_socket = { pkg = "lin-community/smart-socket", version = ">=0.2.0" }
"lin-community/ulid" = ">=0.2.0"
```

## Run

```bash
lin fetch .
lin run .                          # HTTP :8080 + TCP push :9000
APP_PORT=18080 PUSH_PORT=19000 lin run .
PUSH_PORT=-1 lin run .             # HTTP-only mode
```

### Environment Variables (`.env`, optional)

| Variable | Default | Range / Notes |
| :--- | :--- | :--- |
| `APP_HOST` / `APP_PORT` | `127.0.0.1` / `8080` | `1..65535` |
| `APP_SECRET` | `change-me-in-production` | HS256 JWT secret (override in prod) |
| `APP_NAME` | `lin-api-gateway` | Service label in health/metrics |
| `CORS_ALLOW_ORIGIN` | `""` | Empty disables CORS header |
| `ENABLE_DEMO_TOKEN` | `false` | Enables `GET /api/v1/token` when `true` |
| `MAX_BODY_BYTES` | `1048576` | `1..67108864` |
| `MIN_GZIP_BYTES` | `256` | `0..1048576` |
| `RATE_LIMIT_BURST` / `RATE_LIMIT_PER_SEC` | `0` / `0` | `0` disables rate limiter |
| `PUSH_HOST` / `PUSH_PORT` | `127.0.0.1` / `9000` | `-1` disables, `0` ephemeral, `1..65535` |
| `PUSH_MAX_SESSIONS` | `4096` | `1..100000` |
| `PUSH_MAX_FRAME_BYTES` | `65536` | `256..1048576` |
| `PUSH_READ_IDLE_MS` | `30000` | `0..3600000` (`0` disables idle eviction) |
| `PUSH_MAX_ROOMS` | `16` | `1..128` rooms per TCP session |

## HTTP Endpoints

| Method | Path | Notes |
| :--- | :--- | :--- |
| `GET` | `/health` | Liveness probe (rate-limit exempt) |
| `GET` | `/readyz` | Readiness probe (rate-limit exempt) |
| `GET` | `/metrics` | Prometheus text `0.0.4` incl. 9 `gateway_push_*` zero-PII gauges |
| `GET` | `/api/v1/push/stats` | Aggregated push-plane counters (zero PII, rate-limit exempt) |
| `GET` | `/api/v1/token?sub=alice` | Demo HS256 JWT issuer (disabled `403` by default) |
| `POST` | `/api/v1/echo` | HS256 Bearer required; echoes `sub` + body; smart `gzip` |
| `POST` | `/api/v1/broadcast?room=<r>` | HS256 Bearer required; validates room `[a-zA-Z0-9._-]{1,64}` and fans out zero-copy `SharedBytes` |
| `GET` | `/api/v1/items/:id?q=...` | Dynamic path demo (collapsed to `/api/v1/items/:id` in metrics) |

## TCP Push Wire Protocol (`LengthFieldProtocol(4, false, pushMaxFrameBytes)`)

| Client Frame | Auth Required | Server Reply |
| :--- | :---: | :--- |
| `PING` | No | `PONG` |
| `AUTH <jwt>` | No | `OK auth:<sub>` / `ERR invalid_token` |
| `SUB <room>` | Yes | `OK sub:<room>` / `ERR unauthorized` / `ERR invalid_room` / `ERR room_limit` |
| `UNSUB <room>` | Yes | `OK unsub:<room>` / `ERR unauthorized` / `ERR invalid_room` |
| Other / invalid UTF-8 | — | `ERR unknown_command` / `ERR invalid_utf8` (no input echo) |

Broadcast downlink frame:

```json
{"type":"broadcast","room":"orders","from":"alice","payload":"order-42-created"}
```

## Test & Bench

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 3 --time 100ms
lin build .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
