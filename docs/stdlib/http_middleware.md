# `std::http::middleware`

Status: experimental

Composable middleware: request_id, cors, security_headers, hsts, cache_control, etag, rate_limit, body_limit, timeout, compress_gzip, logger, recoverer, basic_auth, bearer_auth, safe_defaults.

## Items

| Item | Signature | Description |
|---|---|---|
| `Handler` | `trait Handler` | Anything serving (Request, Params) -> Response. |
| `new_request_id` | `fn new_request_id() -> String` | Generate a process-monotonic request id string. |
| `tag` | `fn tag(handler: http::Handler) -> middleware::Chain` | Wrap a handler (`tag(inner) -> Chain`), prepending `mw:` to each response body. Deterministic composition primitive; available in interp + compiled. |
| `accepts_gzip` | `fn accepts_gzip(request: http::Request) -> bool` | Check an Accept-Encoding header for a gzip token. |
| `decode_basic_auth` | `fn decode_basic_auth(request: http::Request) -> Option<(String, String)>` | Decode a Basic-auth Authorization header into (user, password). |
| `bearer_ok` | `fn bearer_ok(request: http::Request, verify: Fn(String) -> bool) -> bool` | Run a verify closure on the request's Bearer token; false (without calling verify) when no Bearer header is present. |
| `Chain` | `type Chain` | A handler wrapped in middleware: what every wrapper here answers, and what the next one wraps. Serve it (`server.serve(chain)`), keep it in a field, return it from a function, or answer one request with `chain.serve(request) -> Response`, which is the response the server would send, a 500 when the handler fails. |
| `CorsConfig` | `type CorsConfig` | CORS configuration. `CorsConfig::permissive()` allows any origin and the common verbs; `CorsConfig::new(origin, methods, headers, max_age)` spells one out. |
| `HstsConfig` | `type HstsConfig` | HSTS configuration. `HstsConfig::safe_default()` is one year for this host; `HstsConfig::strict()` is two years with subdomains and preload. |
| `SecurityHeaders` | `type SecurityHeaders` | Security-header preset. `SecurityHeaders::strict()` adds CSP / COOP / Permissions-Policy on top of the baseline; `SecurityHeaders::off()` emits nothing. |
| `CacheControl` | `type CacheControl` | Cache-Control policy. `CacheControl::no_store()` never caches; `CacheControl::immutable_for(seconds)` marks a content-hashed asset immutable. |
| `RateLimit` | `type RateLimit` | Token-bucket budget. `RateLimit::per_ip(capacity, refill_per_sec)`. |
| `request_id` | `fn request_id(inner: T) -> middleware::Chain` | `request_id(inner) -> Chain` - stamps `X-Request-Id` on every response, using a process-monotonic `req-<n>` counter so a chain's output is identical on every tier. |
| `cors` | `fn cors(inner: T, config: String) -> middleware::Chain` | `cors(inner, config: CorsConfig) -> Chain` - CORS response headers. Example: `middleware::cors(app, middleware::CorsConfig::permissive())`. |
| `security_headers` | `fn security_headers(inner: T, preset: String) -> middleware::Chain` | `security_headers(inner, preset: SecurityHeaders) -> Chain` - X-Content-Type-Options, X-Frame-Options, and Referrer-Policy; the `strict` preset adds CSP, COOP, and Permissions-Policy. Example: `middleware::security_headers(app, middleware::SecurityHeaders::strict())`. |
| `etag` | `fn etag(inner: T) -> middleware::Chain` | `etag(inner) -> Chain` - sets a strong `ETag` derived from the response body, so the same body always yields the same validator. |
| `rate_limit` | `fn rate_limit(inner: T, config: String) -> middleware::Chain` | `rate_limit(inner, config: RateLimit) -> Chain` - token-bucket limiter; past the budget the response becomes 429 with `Retry-After`. Example: `middleware::rate_limit(app, middleware::RateLimit::per_ip(100, 10))`. |
| `hsts` | `fn hsts(inner: T, config: String) -> middleware::Chain` | `hsts(inner, config: HstsConfig) -> Chain` - sets `Strict-Transport-Security`. Example: `middleware::hsts(app, middleware::HstsConfig::safe_default())`. |
| `cache_control` | `fn cache_control(inner: T, config: String) -> middleware::Chain` | `cache_control(inner, config: CacheControl) -> Chain` - sets `Cache-Control`. Example: `middleware::cache_control(app, middleware::CacheControl::no_store())`. |
| `body_limit` | `fn body_limit(inner: T, max_bytes: i64) -> middleware::Chain` | `body_limit(inner, max_bytes: i64) -> Chain` - responses larger than the budget become 413. |
| `compress_gzip` | `fn compress_gzip(inner: T, level: i64 = 6) -> middleware::Chain` | `compress_gzip(inner, level: i64 = 6) -> Chain` - gzips, at `level` (`0`, stored, to `9`, smallest), a response body of 1 KiB or more for a client whose `Accept-Encoding` takes gzip, setting `Content-Encoding: gzip`; a response whose body is large enough to compress gets `Vary: Accept-Encoding`. |
| `logger` | `fn logger(inner: T) -> middleware::Chain` | `logger(inner) -> Chain` - writes one `[http] <status> <bytes>b` line per response to stderr. |
| `recoverer` | `fn recoverer(inner: T) -> middleware::Chain` | `recoverer(inner) -> Chain` - replaces a 5xx response body with a fixed `internal server error`, so handler internals never leak. |
| `timeout` | `fn timeout(inner: T, budget_ms: i64) -> middleware::Chain` | `timeout(inner, budget_ms: i64) -> Chain` - stamps the budget as `X-Timeout-Ms` for downstream proxies. |
| `basic_auth` | `fn basic_auth(inner: T, realm: String) -> middleware::Chain` | `basic_auth(inner, realm: String) -> Chain` - adds `WWW-Authenticate: Basic realm="..."` to a 401 response. Decode credentials with `middleware::decode_basic_auth`. |
| `bearer_auth` | `fn bearer_auth(inner: T, realm: String) -> middleware::Chain` | `bearer_auth(inner, realm: String) -> Chain` - adds `WWW-Authenticate: Bearer` to a 401 response. Verify tokens with `middleware::bearer_ok`. |
| `safe_defaults` | `fn safe_defaults(inner: T) -> middleware::Chain` | `safe_defaults(inner) -> Chain` - strict security headers, HSTS, and a request id in one wrapper. |

<!-- hand-maintained from here: preserved by `gos doc --emit-stdlib` -->
