# Error Handling

Seven error types are exported from `bgg-api-ts` (all extend `BggError` and support `cause`):

## Hierarchy

- `BggError` — base, `statusCode?`, `cause?`
- `BggAuthError` — 401/403 (extends `BggError`)
- `BggRateLimitError` — 429 (extends `BggError`, retried with backoff)
- `BggServerError` — 500/503 (extends `BggError`, retried with backoff)
- `BggParseError` — invalid XML
- `BggTimeoutError` — 30s timeout or 202 exhaustion (5 retries)
- `BggValidationError` — invalid params before request (e.g. `id > 20`, empty `username`, bad `page`)

| Status | Error | Cause |
|---|---|---|
| 401 | `BggAuthError` | Missing or invalid API token |
| 403 | `BggAuthError` | Token does not have access |
| 429 | `BggRateLimitError` | Too many requests (retried) |
| 500 | `BggServerError` | BGG server error (retried) |
| 503 | `BggServerError` | BGG unavailable (retried) |

All carry `cause` for the original `AbortError`/`ParseError`.

## Catching errors

```typescript
import {
  BggClient,
  BggError,
  BggAuthError,
  BggValidationError,
  BggTimeoutError,
} from "bgg-api-ts";

try {
  const result = await client.getCollection({ username: "someuser", own: true });
} catch (err) {
  if (err instanceof BggValidationError) {
    console.error("bad params:", err.message);
  } else if (err instanceof BggTimeoutError) {
    console.error("timed out:", err.message);
  } else if (err instanceof BggAuthError) {
    console.error("auth:", err.message);
  } else if (err instanceof BggError) {
    console.error(`http ${err.statusCode}:`, err.message);
  } else {
    throw err;
  }
}
```

## Retries

- **202** (collection queued): waits `rateLimitMs` (5s default) and retries up to `maxRetries` (5). Only `getCollection` normally triggers this.
- **429/500/503**: waits `rateLimitMs * 2^attempt` with `Retry-After` header support (seconds or HTTP-date), caps at 30s, up to `maxRetries`. `401/403` never retries.
- Timeout uses `AbortController` (`timeoutMs` default 30s) and forwards external `signal` aborts.

## Validation

Invalid `id` (empty, `>20` for `getThing`, `<=0`), bad `page`/`count`, missing `username|id` for `getPlays`, empty `query` for `search`, etc. throw `BggValidationError` synchronously before any `fetch`.
