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

const client = new BggClient("https://boardgamegeek.com/xmlapi2/", "your-token");
```

The token is sent as a `Bearer` header on every request. If you omit it, BGG returns 401 or 403.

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
