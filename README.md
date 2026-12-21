# api-gateway-example

[![CI](https://github.com/lin-community/api-gateway-example/actions/workflows/ci.yml/badge.svg)](https://github.com/lin-community/api-gateway-example/actions/workflows/ci.yml)

Pure-Lin API gateway example built on `std.http` and Lin community packages: `router` routing and middlewares, `jwt` HS256 Bearer authentication, `gzip` response negotiation, `prometheus` metrics, `ulid` request IDs, and `dotenv` configuration.

纯 Lin API 网关示例：基于 `std.http` 与社区包搭建的最小可运行服务，演示 `router` 路由与中间件、`jwt` HS256 Bearer 鉴权、`gzip` 响应协商、`prometheus` 指标、`ulid` 请求 ID 与 `dotenv` 配置。

> This repository is a standalone executable showcase example. It is **not** published as a library package and is **not** registered in the `linlang-dev/packages` index.
>
> 本仓库是独立的可执行实战示例，**不是**发布到 `linlang-dev/packages` 的库包，也不在包索引中注册。

## Requirements / 环境要求

- Lin `>=0.19.2`（CI 通过官方安装脚本安装当前稳定版 Lin）。

## Dependencies / 依赖

`lin.toml` 使用 registry 依赖（`lin fetch` 生成并固定 `lin.lock`，无 path 依赖）：

```toml
[dependencies]
"lin-community/dotenv" = "^0.1.2"
"lin-community/gzip" = "^0.2.0"
"lin-community/jwt" = "^0.1.4"
"lin-community/prometheus" = "^0.1.3"
"lin-community/router" = "^0.1.4"
"lin-community/ulid" = "^0.1.4"
```

```bash
lin fetch
```

> **Note on `dotenv` / `dotenv` 版本说明**：目前固定 `^0.1.2`。`0.1.3` 的扫描器/多行展开修复仍在 `lin-community/dotenv` PR #2 待合并，尚未发布到 registry；本示例只使用 `0.1.2` 已有的 `LoadFile`/`Parse`/`GetOr` API。待 PR #2 合并并发布 `0.1.3` 后可升级为 `^0.1.3` 并刷新 `lin.lock`。
>
> Currently pinned to `^0.1.2`: the `0.1.3` scanner/multiline/expansion fixes are still awaiting merge in `lin-community/dotenv` PR #2 and are not published to the registry yet. This example only relies on the `LoadFile`/`Parse`/`GetOr` API available in `0.1.2`; once PR #2 lands and `0.1.3` is published, the pin can be bumped to `^0.1.3` and `lin.lock` refreshed.

Direct `hmac` is intentionally not a dependency of this example; `jwt` brings its own transitive `hmac` pin.

## Run / 运行

```bash
lin fetch                # 拉取 registry 依赖并生成 lin.lock
lin run .                # 默认监听 127.0.0.1:8080
APP_PORT=18080 lin run . # 通过环境变量覆盖端口
```

可选 `.env`（已在 `.gitignore` 中忽略）：

```dotenv
APP_PORT=8080
APP_SECRET=change-me-in-production
APP_NAME=lin-api-gateway
```

## Endpoints / 接口

| Method / 方法 | Path / 路径 | Description / 说明 |
| :--- | :--- | :--- |
| GET | `/health` | Health check, returns service name / 健康检查，返回服务名 |
| GET | `/metrics` | Prometheus text exposition (`gateway_http_requests_total` / `gateway_http_errors_total`) |
| GET | `/api/v1/token?sub=alice` | Issue an HS256 JWT valid for 1 hour / 签发 1 小时有效的 HS256 JWT |
| POST | `/api/v1/echo` | Requires `Authorization: Bearer <token>`; echoes `sub` and request body; supports `Accept-Encoding: gzip` |
| GET | `/api/v1/items/:id?q=...` | Path and query parameter demo; supports `Accept-Encoding: gzip` |

All responses include `X-Request-Id` (ULID) and CORS headers; panics are converted to HTTP 500 by `router.RecoverMiddleware`.

所有响应带 `X-Request-Id`（ULID）与 CORS 头；panic 由 `router.RecoverMiddleware` 转为 500。

## Test / 测试

```bash
lin fetch
lin fmt --check
lin check --deny-warnings
lin test --no-cache
lin build .
```

CI runs the same gates on Linux, macOS, and Windows. / CI 在 Linux、macOS、Windows 上运行相同门禁。

## License

Apache-2.0 — see [LICENSE](LICENSE).
