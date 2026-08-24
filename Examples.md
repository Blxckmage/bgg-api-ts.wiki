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
// manual (still works)
let page = 1;
let total = Infinity;
const plays = [];

while (plays.length < total) {
  const result = await client.getPlays({ username: "Blxckmage", page });
  total = result.plays.total;
  plays.push(...(result.plays.play ?? []));
  page++;
}

// with helpers (handles page size 100, total, and rate-limit for you)
for await (const page of client.paginatePlays({ username: "Blxckmage" })) {
  for (const play of page) console.log(play.date, play.item[0].name);
}
const allPlays = await client.getAllPlays({ username: "Blxckmage" });
console.log(allPlays.length);

// forum threads (50 per page) and guild members (25 per page)
for await (const threads of client.paginateForum({ id: 19 })) {
  console.log(threads.length);
}
for await (const members of client.paginateGuildMembers({ id: 1229 })) {
  console.log(members[0].name);
}

// collection, buddies and guilds (100 per page) — total-aware
for await (const items of client.paginateCollection({ username: "Blxckmage" })) {
  console.log(items[0].name[0].value);
}
const allItems = await client.getAllCollection({ username: "Blxckmage" });

for await (const buddies of client.paginateUserBuddies({ name: "Blxckmage" })) {
  console.log(buddies[0].name);
}
for await (const guilds of client.paginateUserGuilds({ name: "Blxckmage" })) {
  console.log(guilds[0].name);
}
```

## Forum, thread, and guild

```typescript
const forums = await client.getForumList({ id: 13, type: "thing" });
console.log(forums.forums.forum[0].title); // "Reviews"

const forum = await client.getForum({ id: 19 });
console.log(forum.forum.title); // "General Gaming"

const thread = await client.getThread({ id: 1087349 });
console.log(thread.thread.subject);

const guild = await client.getGuild({ id: 1229, members: true });
console.log(guild.guild.name, guild.guild.members.member?.length);
```

## Client options and validation

```typescript
import { BggClient, BggValidationError } from "bgg-api-ts";

try {
  // throws BggValidationError before fetch: >20 ids
  await client.getThing([1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21]);
} catch (err) {
  if (err instanceof BggValidationError) console.error("bad id:", err.message);
}

// custom fetch / headers / retry config
const client2 = new BggClient({
  baseUrl: "https://boardgamegeek.com/xmlapi2/",
  token: process.env.BGG_TOKEN,
  maxRetries: 0, // fail fast on 429/500 in tests
  fetch: myFetch,
});
```
