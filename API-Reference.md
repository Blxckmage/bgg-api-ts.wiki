# API Reference

All methods are on `BggClient`. Every method returns a Promise and throws `BggError` or `BggTimeoutError` on failure. See [Error Handling](Error-Handling) for details.

---

## getThing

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

---

## getFamily

```typescript
client.getFamily(ids: number | number[], type?: FamilyType): Promise<BggFamily>
```

Fetch one or more game families by ID. Families group related games (a series, a universe, a periodical).

`FamilyType` values: `boardgamefamily`, `rpg`, `rpgperiodical`

---

## getHot

```typescript
client.getHot(type: HotType): Promise<BggHot>
```

Fetch the current hot list for a category. Returns up to 50 items ranked by recent activity.

`HotType` values: `boardgame`, `rpg`, `videogame`, `boardgameperson`, `rpgperson`, `boardgamecompany`, `rpgcompany`, `videogamecompany`

---

## search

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

`UserDomain` values: `boardgame`, `rpg`, `videogame`

---

## getCollection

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

---

## getPlays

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
