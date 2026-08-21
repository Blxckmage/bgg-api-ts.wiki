# Installation & Auth

## Install

```bash
npm install bgg-api-ts
```

## Getting a token

BGG requires an API token as of 2025.

1. Go to https://boardgamegeek.com/applications
2. Create an application
3. Generate a token from your application page

## Creating a client

```typescript
import { BggClient } from "bgg-api-ts";

// positional (compat)
const client = new BggClient("https://boardgamegeek.com/xmlapi2/", "your-token");

// options object (recommended) — all fields optional except token
const client2 = new BggClient({
  baseUrl: "https://boardgamegeek.com/xmlapi2/",
  token: "your-token",
  timeoutMs: 30000,
  rateLimitMs: 5000,
  maxRetries: 5,
  headers: { "X-Custom": "1" },
  fetch: globalThis.fetch, // injectable for tests/edge (uses globalThis.fetch by default at call time)
});
```

The token is sent as a `Bearer` header on every request. If you omit it, BGG returns 401 or 403.

`baseUrl` is normalized to a trailing `/` so `new URL(endpoint, baseUrl)` resolves correctly (don't use `www` subdomain). `VERSION` is read from `package.json` at runtime (`src/config.ts`).

Invalid options (`baseUrl` not http(s), empty `token`, negative `rateLimitMs`/`timeoutMs`/`maxRetries`) throw `BggValidationError` before any request.

## Keeping the token secret

Do not use this library in a browser. The token will be visible in network requests. Run it server-side and store the token in an environment variable:

```typescript
const client = new BggClient(
  "https://boardgamegeek.com/xmlapi2/",
  process.env.BGG_TOKEN,
);
```

## Other BGG sites

BGG runs two sibling sites on the same API. Swap the base URL to use them:

```typescript
// RPGGeek
const client = new BggClient("https://rpggeek.com/xmlapi2/", token);

// VideoGameGeek
const client = new BggClient("https://videogamegeek.com/xmlapi2/", token);
```
