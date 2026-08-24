# API Reference

All methods live on `BggClient`. Every method is async and throws `BggError` (or a subclass) on failure. See [[Error Handling]] for details. The client accepts either `new BggClient(url, token)` or `new BggClient({ baseUrl, token, fetch, timeoutMs, rateLimitMs, maxRetries, headers })` — see [[Installation & Auth]].

Client is rate-limited (5s default, configurable) and retries `202`/`429`/`500`/`503` with backoff. Invalid params throw `BggValidationError` before any request.

---

## getThing

```typescript
client.getThing(ids: number | number[], options?: BggThingParams): Promise<BggThing>
```

Fetch one or more things by ID. Up to 20 IDs per request.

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

`ThingType`: `boardgame` `boardgameexpansion` `boardgameaccessory` `videogame` `rpgitem` `rpgissue`

---

## getFamily

```typescript
client.getFamily(ids: number | number[], type?: FamilyType): Promise<BggFamily>
```

Fetch one or more game families by ID. Families group related games (a series, a universe, a periodical).

`FamilyType`: `boardgamefamily` `rpg` `rpgperiodical`

---

## getHot

```typescript
client.getHot(type: HotType): Promise<BggHot>
```

Fetch the current hot list for a category. Returns up to 50 items ranked by recent activity.

`HotType`: `boardgame` `rpg` `videogame` `boardgameperson` `rpgperson` `boardgamecompany` `rpgcompany` `videogamecompany`

---

## search

```typescript
client.search(options: BggSearchParams): Promise<BggSearch>
```

Search by name. Results are not paginated; use `exact: true` or a specific `type` to narrow them.

| Option | Type | Description |
|---|---|---|
| `query` | `string` | Search term (required) |
| `type` | `SearchType \| SearchType[]` | Filter by item type |
| `exact` | `boolean` | Require exact name match |

`SearchType`: `boardgame` `boardgameexpansion` `boardgameaccessory` `videogame` `rpgitem` `boardgamedesigner`

---

## getUser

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

`UserDomain`: `boardgame` `rpg` `videogame`

---

## getCollection

```typescript
client.getCollection(options: BggCollectionParams): Promise<BggCollection>
```

Fetch a user's game collection. BGG sometimes queues these requests and returns HTTP 202; the client retries automatically up to 5 times. See [[Error Handling]].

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
| `page` | `number` | Page number (100 per page) |

`CollectionSubtype`: `boardgame` `boardgameexpansion` `boardgameaccessory` `rpgitem` `rpgissue` `videogame`

---

## getPlays

```typescript
client.getPlays(options?: BggPlaysParams): Promise<BggPlays>
```

Fetch play records. Paginated at 100 plays per page. Either `username` or `id` is required by the BGG API.

| Option | Type | Description |
|---|---|---|
| `username` | `string` | Filter by username |
| `id` | `number` | Filter by game ID |
| `type` | `"thing" \| "family"` | Item type for the ID filter |
| `mindate` | `string` | Min date (`YYYY-MM-DD`) |
| `maxdate` | `string` | Max date (`YYYY-MM-DD`) |
| `subtype` | `string` | Limit by subtype (default: `boardgame`) |
| `page` | `number` | Page number |

---

## getForumList

```typescript
client.getForumList(params: BggForumListParams): Promise<BggForumList>
```

List forums for a thing or family.

| Option | Type | Description |
|---|---|---|
| `id` | `number` | Thing/family ID (required) |
| `type` | `"thing" \| "family"` | Item type (required) |

---

## getForum

```typescript
client.getForum(params: BggForumParams): Promise<BggForum>
```

Fetch a forum and its threads. Paginated at 50 threads per page.

| Option | Type | Description |
|---|---|---|
| `id` | `number` | Forum ID (required) |
| `page` | `number` | Page number |

---

## getThread

```typescript
client.getThread(params: BggThreadParams): Promise<BggThread>
```

Fetch a thread and its articles.

| Option | Type | Description |
|---|---|---|
| `id` | `number` | Thread ID (required) |
| `count` | `number` | Max articles to return |
| `minarticleid` | `number` | Filter articles >= ID |
| `minarticledate` | `string` | Filter articles >= date (`YYYY-MM-DD`) |

---

## getGuild

```typescript
client.getGuild(params: BggGuildParams): Promise<BggGuild>
```

Fetch a guild profile and optionally its members.

| Option | Type | Description |
|---|---|---|
| `id` | `number` | Guild ID (required) |
| `members` | `boolean` | Include member roster |
| `sort` | `"username" \| "date"` | Sort for members list |
| `page` | `number` | Page for members (25 per page) |

---

## Pagination helpers

```typescript
client.paginateCollection(params: BggCollectionParams): AsyncGenerator<BggCollectionItem[]>
client.getAllCollection(params: BggCollectionParams): Promise<BggCollectionItem[]>
client.paginatePlays(params: BggPlaysParams): AsyncGenerator<BggPlay[]>
client.getAllPlays(params: BggPlaysParams): Promise<BggPlay[]>
client.paginateForum(params: BggForumParams): AsyncGenerator<BggForumThread[]>
client.paginateGuildMembers(params: BggGuildParams): AsyncGenerator<BggGuildMember[]>
client.paginateUserBuddies(params: BggUserParams): AsyncGenerator<BggUserBuddy[]>
client.paginateUserGuilds(params: BggUserParams): AsyncGenerator<BggUserGuild[]>
```

Helpers handle `page` increment and page-size limits automatically (`collection`/`buddies`/`guilds` 100/page with `totalitems`/`total` awareness, `plays` 100/page, `forum` 50/page, `guild members` 25/page) so you don't write `while` loops. See [[Examples#Paginate-through-plays]].

Standalone helpers are also exported: `paginateCollection`, `getAllCollection`, `paginatePlays`, `collectPlaysAll`, `paginateForum`, `paginateGuildMembers`, `paginateUserBuddies`, `paginateUserGuilds` from `bgg-api-ts`.
