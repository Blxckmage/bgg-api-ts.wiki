# bgg-api-ts

TypeScript wrapper for the [BoardGameGeek XML API v2](https://boardgamegeek.com/wiki/page/BGG_XML_API2). The BGG API speaks XML; this library handles parsing and gives you typed objects back.

---

## Installation

```bash
npm install bgg-api-ts
```

## Getting a Token

BGG requires an API token as of 2025.

1. Go to https://boardgamegeek.com/applications
2. Create an application
3. Generate a token from your application page

## Creating a Client

```typescript
import { BggClient } from "bgg-api-ts";

const client = new BggClient("https://boardgamegeek.com/xmlapi2/", "your-token");
```

The token is sent as a `Bearer` header on every request. If you omit it, BGG will return 401 or 403.

Do not use this library in a browser. The token will be visible in network requests. Run it server-side and use an environment variable:

```typescript
const client = new BggClient(
  "https://boardgamegeek.com/xmlapi2/",
  process.env.BGG_TOKEN,
);
```

## Other BGG Sites

BGG runs two sibling sites on the same API. Swap the base URL to use them:

```typescript
// RPGGeek
const client = new BggClient("https://rpggeek.com/xmlapi2/", token);

// VideoGameGeek
const client = new BggClient("https://videogamegeek.com/xmlapi2/", token);
```

---

## API Reference

All methods are on `BggClient`. Every method returns a Promise and throws `BggError` or `BggTimeoutError` on failure.

### getThing

```typescript
client.getThing(ids: number | number[], options?: BggThingParams): Promise<BggThing>
```

Fetch one or more things by ID. Pass up to 20 IDs at a time.

| Option | Type | Description |
|---|---|---|
| `type` | `ThingType \| ThingType[]` | Filter by item type |
| `stats` | `boolean` | Include ratings and rankings |
| `videos` | `boolean` | Include linked videos |
| `versions` | `boolean` | Include version info |
| `marketplace` | `boolean` | Include marketplace listings |
| `comments` | `boolean` | Include user comments |
| `ratingcomments` | `boolean` | Include rating comments |
| `page` | `number` | Page number for comments/ratings |
| `pagesize` | `number` | Items per page (10-100) |

`ThingType` values: `boardgame`, `boardgameexpansion`, `boardgameaccessory`, `videogame`, `rpgitem`, `rpgissue`

### getFamily

```typescript
client.getFamily(ids: number | number[], type?: FamilyType): Promise<BggFamily>
```

Fetch one or more game families by ID. Families group related games (a series, a universe, a periodical).

`FamilyType` values: `boardgamefamily`, `rpg`, `rpgperiodical`

### getHot

```typescript
client.getHot(type: HotType): Promise<BggHot>
```

Fetch the current hot list for a category. Returns up to 50 items ranked by recent activity.

`HotType` values: `boardgame`, `rpg`, `videogame`, `boardgameperson`, `rpgperson`, `boardgamecompany`, `rpgcompany`, `videogamecompany`

### search

```typescript
client.search(options: BggSearchParams): Promise<BggSearch>
```

Search by name.

| Option | Type | Description |
|---|---|---|
| `query` | `string` | Search term (required) |
| `type` | `SearchType \| SearchType[]` | Filter by item type |
| `exact` | `boolean` | Require exact name match |

`SearchType` values: `boardgame`, `boardgameexpansion`, `boardgameaccessory`, `videogame`, `rpgitem`, `boardgamedesigner`

Results are not paginated. Use `exact: true` or a specific `type` to narrow results.

### getUser

```typescript
client.getUser(options: BggUserParams): Promise<BggUser>
```

Fetch a user profile.

| Option | Type | Description |
|---|---|---|
| `name` | `string` | Username (required) |
| `buddies` | `boolean` | Include buddy list |
| `guilds` | `boolean` | Include guild list |
| `hot` | `boolean` | Include user's hot 10 |
| `top` | `boolean` | Include user's top 10 |
| `domain` | `UserDomain` | Domain for hot/top lists |
| `page` | `number` | Page for buddies/guilds (100 per page) |

`UserDomain` values: `boardgame`, `rpg`, `videogame`

### getCollection

```typescript
client.getCollection(options: BggCollectionParams): Promise<BggCollection>
```

Fetch a user's game collection. BGG sometimes queues these requests (HTTP 202); the client retries automatically up to 5 times.

| Option | Type | Description |
|---|---|---|
| `username` | `string` | Username (required) |
| `subtype` | `CollectionSubtype` | Filter by item type |
| `excludesubtype` | `CollectionSubtype` | Exclude an item type |
| `id` | `number \| number[]` | Filter to specific item IDs |
| `stats` | `boolean` | Include ratings and rankings |
| `brief` | `boolean` | Abbreviated response |
| `own` | `boolean` | Filter owned items |
| `played` | `boolean` | Filter played items |
| `rated` | `boolean` | Filter rated items |
| `comment` | `boolean` | Filter commented items |
| `trade` | `boolean` | Filter items marked for trade |
| `want` | `boolean` | Filter wanted items |
| `wishlist` | `boolean` | Filter wishlist items |
| `wishlistpriority` | `1 \| 2 \| 3 \| 4 \| 5` | Filter by wishlist priority |
| `wanttoplay` | `boolean` | Filter want-to-play items |
| `wanttobuy` | `boolean` | Filter want-to-buy items |
| `preordered` | `boolean` | Filter pre-ordered items |
| `prevowned` | `boolean` | Filter previously owned items |
| `minrating` | `number` | Min personal rating (1-10) |
| `rating` | `number` | Max personal rating (1-10) |
| `minbggrating` | `number` | Min BGG rating (1-10) |
| `bggrating` | `number` | Max BGG rating (1-10) |
| `minplays` | `number` | Min play count |
| `maxplays` | `number` | Max play count |
| `showprivate` | `boolean` | Include private info |
| `collid` | `number` | Filter by collection entry ID |
| `modifiedsince` | `string` | Filter by modification date (`YY-MM-DD`) |

`CollectionSubtype` values: `boardgame`, `boardgameexpansion`, `boardgameaccessory`, `rpgitem`, `rpgissue`, `videogame`

### getPlays

```typescript
client.getPlays(options?: BggPlaysParams): Promise<BggPlays>
```

Fetch play records. Paginated at 100 plays per page.

| Option | Type | Description |
|---|---|---|
| `username` | `string` | Filter by username |
| `id` | `number` | Filter by game ID |
| `type` | `"thing" \| "family"` | Item type for the ID filter |
| `mindate` | `string` | Min date (`YYYY-MM-DD`) |
| `maxdate` | `string` | Max date (`YYYY-MM-DD`) |
| `subtype` | `string` | Limit by subtype (default: `boardgame`) |
| `page` | `number` | Page number |

Either `username` or `id` is required by the BGG API.

---

## Error Handling

Two error types are exported from `bgg-api-ts`.

**`BggError`** is thrown on HTTP errors. Has a `statusCode` property.

| Status | Cause |
|---|---|
| 401 | Missing or invalid API token |
| 403 | Token does not have access |
| 429 | Too many requests |
| 500 | BGG server error |
| 503 | BGG unavailable |

**`BggTimeoutError`** is thrown when the request exceeds 30 seconds, or when the server returns HTTP 202 more than 5 times in a row.

```typescript
import { BggClient, BggError, BggTimeoutError } from "bgg-api-ts";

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

### HTTP 202 and the Collection Endpoint

BGG queues collection requests when the data is not cached server-side. It returns HTTP 202 while processing. The client waits 5 seconds and retries automatically, up to 5 times. If BGG still has not finished after 5 retries, `BggTimeoutError` is thrown.

This only affects `getCollection`. All other endpoints return 200 directly.

---

## Examples

### Fetch a game

```typescript
const result = await client.getThing(174430, { stats: true });
const game = result.items.item[0];

console.log(game.name[0].value); // "Gloomhaven"
console.log(game.statistics?.ratings.average.value); // 8.4
console.log(game.statistics?.ratings.ranks.rank[0].value); // 1
```

### Fetch multiple games at once

```typescript
const result = await client.getThing([174430, 161936, 167791]);

for (const item of result.items.item) {
  console.log(item.id, item.name[0].value);
}
```

### Search for a game

```typescript
const result = await client.search({ query: "Catan", type: "boardgame", exact: true });
const id = result.items.item?.[0].id; // 13
```

### Get the hot list

```typescript
const result = await client.getHot("boardgame");

for (const item of result.items.item) {
  console.log(item.rank, item.name?.value);
}
```

### Fetch a user profile

```typescript
const result = await client.getUser({ name: "Blxckmage", top: true });

console.log(result.user.country?.value);
for (const item of result.user.top?.item ?? []) {
  console.log(item.rank, item.name);
}
```

### Fetch a user's owned games

```typescript
const result = await client.getCollection({ username: "Blxckmage", own: true, stats: true });

console.log(result.items.totalitems);
for (const item of result.items.item ?? []) {
  console.log(item.name[0].value);
}
```

### Fetch play history with a date range

```typescript
const result = await client.getPlays({
  username: "Blxckmage",
  mindate: "2025-01-01",
  maxdate: "2025-12-31",
});

console.log(result.plays.total);
for (const play of result.plays.play ?? []) {
  console.log(play.date, play.item[0].name);
}
```

### Paginate through plays

```typescript
let page = 1;
let total = Infinity;
const plays = [];

while (plays.length < total) {
  const result = await client.getPlays({ username: "Blxckmage", page });
  total = result.plays.total;
  plays.push(...(result.plays.play ?? []));
  page++;
}
```
