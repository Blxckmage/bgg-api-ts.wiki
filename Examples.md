# Examples

## Fetch a game

```typescript
const result = await client.getThing(174430, { stats: true });
const game = result.items.item[0];

console.log(game.name[0].value); // "Gloomhaven"
console.log(game.statistics?.ratings.average.value); // 8.4
console.log(game.statistics?.ratings.ranks.rank[0].value); // 1
```

## Fetch multiple games at once

```typescript
const result = await client.getThing([174430, 161936, 167791]);

for (const item of result.items.item) {
  console.log(item.id, item.name[0].value);
}
```

## Search for a game

```typescript
const result = await client.search({ query: "Catan", type: "boardgame", exact: true });
const id = result.items.item?.[0].id; // 13
```

## Get the hot list

```typescript
const result = await client.getHot("boardgame");

for (const item of result.items.item) {
  console.log(item.rank, item.name?.value);
}
```

## Fetch a user profile

```typescript
const result = await client.getUser({ name: "Blxckmage", top: true });

console.log(result.user.country?.value);
for (const item of result.user.top?.item ?? []) {
  console.log(item.rank, item.name);
}
```

## Fetch a user's owned games

```typescript
const result = await client.getCollection({ username: "Blxckmage", own: true, stats: true });

console.log(result.items.totalitems);
for (const item of result.items.item ?? []) {
  console.log(item.name[0].value);
}
```

## Fetch play history with a date range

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

## Paginate through plays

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

## Handle errors

```typescript
import { BggError, BggTimeoutError } from "bgg-api-ts";

try {
  const result = await client.getCollection({ username: "Blxckmage", own: true });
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
