# Error Handling

Two error types are exported from `bgg-api-ts`.

## BggError

Thrown on HTTP errors from the BGG API. Has a `statusCode` property.

| Status | Cause |
|---|---|
| 401 | Missing or invalid API token |
| 403 | Token does not have access |
| 429 | Too many requests |
| 500 | BGG server error |
| 503 | BGG unavailable |

## BggTimeoutError

Thrown in two cases:

- The request took longer than 30 seconds.
- The server returned HTTP 202 more than 5 times in a row (collection endpoint only).

## Handling Errors

```typescript
import { BggClient, BggError, BggTimeoutError } from "bgg-api-ts";

const client = new BggClient("https://boardgamegeek.com/xmlapi2/", process.env.BGG_TOKEN);

try {
  const result = await client.getCollection({ username: "someuser", own: true });
} catch (err) {
  if (err instanceof BggTimeoutError) {
    console.error("timed out:", err.message);
  } else if (err instanceof BggError) {
    console.error(`http ${err.statusCode}:`, err.message);
  } else {
    throw err;
  }
}
```

## HTTP 202 and the Collection Endpoint

BGG queues collection requests when the data is not cached server-side. It returns HTTP 202 while processing. The client waits 5 seconds and retries automatically, up to 5 times. If BGG still has not finished after 5 retries, `BggTimeoutError` is thrown.

This only affects `getCollection`. All other endpoints return 200 directly.
