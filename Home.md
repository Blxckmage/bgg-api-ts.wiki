# bgg-api-ts

TypeScript wrapper for the [BoardGameGeek XML API v2](https://boardgamegeek.com/wiki/page/BGG_XML_API2). Handles XML parsing and gives you typed objects back.

## Install

```bash
npm install bgg-api-ts
```

## Quick start

```typescript
import { BggClient } from "bgg-api-ts";

const client = new BggClient("https://boardgamegeek.com/xmlapi2/", process.env.BGG_TOKEN);

const result = await client.getThing(174430, { stats: true });
console.log(result.items.item[0].name[0].value); // "Gloomhaven"
```

## Pages

- [[Installation & Auth]] — getting a token, creating a client, environment variables
- [[API Reference]] — all 7 methods with full parameter tables
- [[Error Handling]] — BggError, BggTimeoutError, HTTP 202 retries
- [[Examples]] — common use cases with code snippets
