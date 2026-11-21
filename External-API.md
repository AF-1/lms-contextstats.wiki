Context Stats provides its statistics lists through a read-only external API, so apps that use neither the web UI nor Jivelite can use them as well. The API is available since **Context Stats 1.1.6**.

See also: [all plugins with an external API](https://github.com/AF-1/sobras/wiki/External-API-Overview)

## Basics

- The API is a set of LMS queries. It works over the JSON-RPC interface (`/jsonrpc.js`, default port 9000).
- It is read-only. Nothing is changed in your library or in the plugin settings.
- Two queries exist: `contextstats lists` returns the available lists, `contextstats items` returns the results of one list.
- Data can be requested for a context (artist, album, genre, year or playlist) or without one (all tracks, albums or artists).
- The results are equivalent to the web UI and Jivelite versions.
- A player ID is not required. Pass `-` instead. If you pass a real player ID, the virtual library selected for that player is applied. This changes the results and the `count`.
- The API `limit` and the web UI list limit setting are independent of each other.
- With large libraries and more complex queries, allow a response time of a few seconds.

<br><br>

## Query `contextstats lists`

Returns the lists that are available for a list type and a context. The available lists differ per list type and context. Lists that need APC or Ratings Light are only included if that plugin is enabled.

| Parameter | Required | Description |
|---|---|---|
| `listtype:` | yes | `tracks`, `albums` or `artists` |
| `context:` | no | `all` (default), `artist`, `album`, `genre`, `year` or `playlist` |

> [!NOTE]
> Not every list type works with every context. Albums, for example, cannot be requested in an album context.

Request:

```json
{"id":1,"method":"slim.request","params":["-",["contextstats","lists","listtype:tracks","context:album"]]}
```

Response (shortened to the first two lists):

```json
{"result":{"count":34,"lists_loop":[{"id":"LastPlayed","name":"Last Played"},{"id":"LastSkipped","name":"Last Skipped"}]}}
```

Use the `id` values with the `list:` parameter of `contextstats items`.

<br><br>

## Query `contextstats items`

Returns the items of one list.

```
contextstats items <start> <limit> listtype:<type> list:<id> [context:<context> objectid:<id> [usedecade:1]]
```

| Parameter | Required | Description |
|---|---|---|
| `<start>` | no | Position of the first item, starting at 0. Default 0 |
| `<limit>` | no | Maximum number of items. Default 50, maximum 500 |
| `listtype:` | yes | `tracks`, `albums` or `artists` |
| `list:` | yes | List ID as returned by `contextstats lists` |
| `context:` | no | `all` (default), `artist`, `album`, `genre`, `year` or `playlist` |
| `objectid:` | for every context except `all` | ID of the artist, album, genre, playlist, or the year |
| `usedecade:` | no | `1` with `context:year`: use the decade of the given year (`objectid:1985` means 1980-1989) |

Request (50 albums of the 1980s that were never played):

```json
{"id":1,"method":"slim.request","params":["-",["contextstats","items",0,50,"listtype:albums","list:NeverPlayed","context:year","objectid:1985","usedecade:1"]]}
```

<br>

### Paging

`count` is the total number of items of the list (for the given context and virtual library), independent of `start` and `limit`. The order is stable, so you can page through a list by increasing `start` by `limit`. A `start` behind the last item returns an empty list and the unchanged `count`:

```json
{"result":{"count":15289}}
```

<br>

### Returned item fields

Fields without a value are omitted. Ratings are on a 0-100 scale for all list types (100 = 5 stars).

**Tracks**

| Field | Description |
|---|---|
| `id` | Track ID |
| `title` | Track title |
| `album_id`, `album_title` | Album |
| `artist_id`, `artist_name` | Artist |
| `artwork_id` | Cover artwork ID (see Artwork) |
| `year` | Year, omitted if unknown |
| `rating` | Rating (0-100) |
| `play_count` | Play count<sup>1</sup> |
| `skip_count`, `dpsv` | Skip count and dynamic played/skipped value. Only if APC is enabled |
| `prev_rating`, `last_rated` | Only for the lists *Rating Changed*, *Rating Raised* and *Rating Lowered* (Ratings Light) |
| `last_played` | Time of the last play (Unix time in seconds). Omitted if never played<sup>1</sup> |
| `added` | Time the track was added to the library (Unix time in seconds) |
| `last_skipped` | Time of the last skip (Unix time in seconds). Omitted if never skipped. Only if APC is enabled |

<br>

**Albums**

| Field | Description |
|---|---|
| `id`, `title` | Album ID and title |
| `artist_id`, `artist_name` | Album artist |
| `artwork_id` | Cover artwork ID (see Artwork) |
| `year` | Year, omitted if unknown |
| `avg_rating`, `total_rating` | Average and total rating of the album tracks (0-100) |
| `avg_play_count`, `total_play_count` | Average and total play count<sup>1</sup> |
| `avg_skip_count`, `total_skip_count`, `avg_dpsv` | Only if APC is enabled |
| `last_played` | Most recent play time of the album tracks (Unix time in seconds). Omitted if never played<sup>1</sup> |
| `added` | Most recent added time of the album tracks (Unix time in seconds) |
| `last_skipped` | Most recent skip time of the album tracks (Unix time in seconds). Omitted if never skipped. Only if APC is enabled |

<br>

**Artists**

| Field | Description |
|---|---|
| `id`, `name` | Artist ID and name |
| `portrait_id` | Artist picture ID (see Artwork). Only if the server supports artist pictures and they are enabled |
| `avg_rating`, `total_rating` | Average and total rating of the artist tracks (0-100) |
| `avg_play_count`, `total_play_count` | Average and total play count<sup>1</sup> |
| `avg_skip_count`, `total_skip_count`, `avg_dpsv` | Only if APC is enabled |
| `last_played` | Most recent play time of the artist tracks (Unix time in seconds). Omitted if never played<sup>1</sup> |
| `added` | Most recent added time of the artist tracks (Unix time in seconds) |
| `last_skipped` | Most recent skip time of the artist tracks (Unix time in seconds). Omitted if never skipped. Only if APC is enabled |

<br>

### Artwork

The API returns IDs, not images. Build the image URL from your server address:

- Cover: `http://<server>:9000/music/<artwork_id>/cover_100x100_o`
- Artist picture: `http://<server>:9000/contributor/<portrait_id>/image_100x100_o`

The size part (`100x100_o`) can be changed.

<br>

### Errors

Invalid parameters (unknown list type, context or list, or a missing or invalid `objectid`) do not produce an error in the server log. The response contains an `error` message and a `count` of 0:

```json
{"result":{"error":"invalid listtype, context or list","count":0}}
```

Possible messages: `invalid listtype or context` (query `lists`), `invalid listtype, context or list` and `missing or invalid objectid` (query `items`).

<br><br>

## Examples

### Tracks of a playlist, most played (playlist ID 2781973)

```bash
curl -s -X POST http://127.0.0.1:9000/jsonrpc.js -d '{"id":1,"method":"slim.request","params":["-",["contextstats","items",0,50,"listtype:tracks","list:MostPlayed","context:playlist","objectid:2781973"]]}'
```

```json
{"result":{"count":3,"items_loop":[{"id":2532210,"title":"Sos","album_id":206664,"album_title":"ABBA","artist_id":453508,"artist_name":"ABBA","artwork_id":"fe42e04d","year":1975,"rating":40,"play_count":9,"skip_count":1,"dpsv":-9},{"id":2532190,"title":"The Day Before You Came","album_id":206646,"album_title":"Bonus Tracks","artist_id":453508,"artist_name":"ABBA","artwork_id":"a9fffa3f","year":2008,"rating":0,"play_count":6,"skip_count":1,"dpsv":-25},{"id":2532203,"title":"Take a Chance on Me","album_id":206658,"album_title":"The Album","artist_id":453508,"artist_name":"ABBA","artwork_id":"6344e630","year":1977,"rating":20,"play_count":1,"skip_count":0,"dpsv":0}]}}
```

<br>

### Artists of a genre, most played (genre ID 1449)

```bash
curl -s -X POST http://127.0.0.1:9000/jsonrpc.js -d '{"id":1,"method":"slim.request","params":["-",["contextstats","items",0,50,"listtype:artists","list:MostPlayed","context:genre","objectid:1449"]]}'
```

```json
{"result":{"count":1,"items_loop":[{"id":453498,"name":"Cat Power","avg_rating":20,"total_rating":20,"avg_play_count":1,"total_play_count":1,"avg_skip_count":0,"total_skip_count":0,"avg_dpsv":49}]}}
```

<br>

### All albums that were never played, second page

```bash
curl -s -X POST http://127.0.0.1:9000/jsonrpc.js -d '{"id":1,"method":"slim.request","params":["-",["contextstats","items",50,50,"listtype:albums","list:NeverPlayed"]]}'
```

<br>

### With a player (applies the player's virtual library)

```bash
curl -s -X POST http://127.0.0.1:9000/jsonrpc.js -d '{"id":1,"method":"slim.request","params":["aa:bb:cc:dd:ee:ff",["contextstats","items",0,50,"listtype:albums","list:NeverPlayed"]]}'
```
<br>
<hr>
<sup>1</sup> Values come from APC if APC is enabled and Context Stats is set to use APC values, otherwise from LMS.

<br>