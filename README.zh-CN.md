# api-gateway-example

[![CI](https://github.com/lin-community/api-gateway-example/actions/workflows/ci.yml/badge.svg)](https://github.com/lin-community/api-gateway-example/actions/workflows/ci.yml)

双平面纯 Lin API 网关标杆（`0.3.0`）：**L7 HTTP 控制平面**（`std.http` + `router` + `jwt` HS256 + 智能 `gzip` + `prometheus` + `ulid` + `dotenv`）与 **L4 TCP 实时推送平面**（`smart-socket@0.2.0` 长度前缀成帧 + `SharedBytes` 零拷贝房间广播）。

> 本仓库是独立的可执行实战标杆，**不是**发布到 `linlang-dev/packages` 的库包，也不在包索引中注册。
> English documentation: [README.md](README.md)。

## 架构总览

```text
HTTP/1.1 Clients ──► [L7 HTTP :8080] std.http + router
                      • /health, /readyz, /metrics, /api/v1/push/stats
                      • /api/v1/token, /api/v1/items/:id, /api/v1/echo
                      • POST /api/v1/broadcast?room=<r> (JWT) ──┐ 1 次编码 SharedBytes
                                                                ▼
TCP Push Clients ◄── [L4 TCP :9000] smart-socket@0.2.0 (SessionHub.BroadcastShared)
                      • 4 字节大端长度头 + UTF-8 帧
                      • PING / AUTH <jwt> / SUB <room> / UNSUB <room>
                      • DropNewest 背压 + ReadIdle 自动踢僵尸连接
```

## 环境要求

- Lin `>=0.21.0`（已在官方 `0.21.0` 验证）。

## 依赖

全部依赖均解析自官方包索引（零 `path =`、零 FFI）：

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

## 运行

```bash
lin fetch .
lin run .                          # HTTP :8080 + TCP 推送 :9000
APP_PORT=18080 PUSH_PORT=19000 lin run .
PUSH_PORT=-1 lin run .             # 仅启动 HTTP 平面
```

### 环境变量（`.env`，可选）

| 变量 | 默认值 | 范围 / 说明 |
| :--- | :--- | :--- |
| `APP_HOST` / `APP_PORT` | `127.0.0.1` / `8080` | `1..65535` |
| `APP_SECRET` | `change-me-in-production` | HS256 JWT 密钥（生产环境必须替换） |
| `APP_NAME` | `lin-api-gateway` | 健康检查与指标服务标签 |
| `CORS_ALLOW_ORIGIN` | `""` | 留空禁用 CORS |
| `ENABLE_DEMO_TOKEN` | `false` | 置 `true` 启用演示签发接口 `/api/v1/token` |
| `MAX_BODY_BYTES` | `1048576` | `1..67108864` |
| `MIN_GZIP_BYTES` | `256` | `0..1048576` |
| `RATE_LIMIT_BURST` / `RATE_LIMIT_PER_SEC` | `0` / `0` | `0` 关闭限流 |
| `PUSH_HOST` / `PUSH_PORT` | `127.0.0.1` / `9000` | `-1` 禁用、`0` 临时端口、`1..65535` |
| `PUSH_MAX_SESSIONS` | `4096` | `1..100000` |
| `PUSH_MAX_FRAME_BYTES` | `65536` | `256..1048576` |
| `PUSH_READ_IDLE_MS` | `30000` | `0..3600000`（`0` 关闭空闲踢出） |
| `PUSH_MAX_ROOMS` | `16` | 单连接最多订阅房间数 `1..128` |

## HTTP 接口

| 方法 | 路径 | 说明 |
| :--- | :--- | :--- |
| `GET` | `/health` | 存活探针（豁免限流） |
| `GET` | `/readyz` | 就绪探针（豁免限流） |
| `GET` | `/metrics` | Prometheus `0.0.4` 文本输出，含 9 个无高基数标签 `gateway_push_*` 指标 |
| `GET` | `/api/v1/push/stats` | 推送平面聚合统计（零 PII，豁免限流） |
| `GET` | `/api/v1/token?sub=alice` | 演示 HS256 JWT 签发（默认 `403` 禁用） |
| `POST` | `/api/v1/echo` | 需 HS256 Bearer；回显 `sub` 与请求体；智能 `gzip` |
| `POST` | `/api/v1/broadcast?room=<r>` | 需 HS256 Bearer；校验房间名 `[a-zA-Z0-9._-]{1,64}` 并零拷贝扇出 `SharedBytes` |
| `GET` | `/api/v1/items/:id?q=...` | 动态路径示例（指标标签收敛为 `/api/v1/items/:id`） |

## TCP 推送帧协议（`LengthFieldProtocol(4, false, pushMaxFrameBytes)`）

| 上行命令帧 | 需认证？ | 服务端响应帧 |
| :--- | :---: | :--- |
| `PING` | 否 | `PONG` |
| `AUTH <jwt>` | 否 | `OK auth:<sub>` / `ERR invalid_token` |
| `SUB <room>` | 是 | `OK sub:<room>` / `ERR unauthorized` / `ERR invalid_room` / `ERR room_limit` |
| `UNSUB <room>` | 是 | `OK unsub:<room>` / `ERR unauthorized` / `ERR invalid_room` |
| 其他 / 非法 UTF-8 | — | `ERR unknown_command` / `ERR invalid_utf8`（不回显输入） |

下行推送帧示例：

```json
{"type":"broadcast","room":"orders","from":"alice","payload":"order-42-created"}
```

## 测试与基准

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 3 --time 100ms
lin build .
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
