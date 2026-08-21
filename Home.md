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

- [[Installation & Auth]] — getting a token, creating a client (string or options object), custom `fetch`/`headers`, environment variables
- [[API Reference]] — all 11 methods + pagination helpers with full parameter tables
- [[Error Handling]] — BggError hierarchy, BggValidationError, HTTP 202/429/500 retries
- [[Examples]] — common use cases including pagination
