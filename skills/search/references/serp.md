# SERP API - the fast path from a query to a results list

SERP returns about 10 results per request in one synchronous call. More depth, a Google vertical with its own dataset, or an answer engine is a job instead: see `google-scrapers.md` and `answer-engines.md`.

## The fast path - CLI

```
bdata search "<query>" --engine google --country us --language en --type web --page 0 --pretty
```

Every flag is optional.

| Flag | Values |
|---|---|
| `--engine` | `google` (default), `bing`, `yandex` |
| `--type` | `web` (default), `news`, `images`, `shopping` |
| `--country` | Country code, e.g. `us`, `de` |
| `--language` | Language code, e.g. `en`, `fr` |
| `--page` | Results page, **0-indexed**, default `0` |
| `--device` | `desktop`, `mobile` |
| `--zone` | Zone name |
| `--timing` | Print request timing on stderr |
| `-o` | Write the result to a file |
| `--json` | Force JSON output |
| `--pretty` | Pretty-print JSON output |

What the flags really send:

- `--country` and `--language` become `gl` and `hl` on google, `cc` and `setLang` on bing, and are ignored on yandex.
- `--page` becomes `start` on google and `first` on bing, and is ignored on yandex.
- `--device mobile` sends `brd_mobile=1`. `--device desktop` sends nothing.
- `--type` adds Google's own parameter (`tbm=nws`, `tbm=isch`, `udm=28`) whatever the engine, so on bing and yandex it is not a real vertical switch.
- On google, without `--json` or `--pretty` the terminal shows a table and `-o` writes markdown. Add one of them for the full parsed JSON.

## What comes back - the organic array

Parsed Google JSON puts the results in an **`organic` array**. Each entry carries `rank`, `global_rank`, `title`, `link` and `description`. `rank` is the position inside the organic array. `global_rank` is the position on the page, so for a rank report read `global_rank`.

```json
{"organic": [
  {"rank": 1, "global_rank": 4, "title": "Pizza",
   "link": "https://en.wikipedia.org/wiki/Pizza",
   "description": "Pizza is an Italian dish ...",
   "display_link": "https://en.wikipedia.org › wiki › Pizza"}
]}
```

**Cite `link`, never `display_link`.** `link` is the real URL. `display_link` is the text Google prints under the title, not an address.

## Zones - one has to resolve, and a stale config value can block it

The CLI resolves the zone in this order:

1. The `--zone` flag
2. The `BRIGHTDATA_SERP_ZONE` environment variable
3. The config key `default_zone_serp`
4. The `BRIGHTDATA_UNLOCKER_ZONE` environment variable
5. The config key `default_zone_unlocker`

With none of the five it stops with `No zone specified.` It never discovers or creates a zone on its own. `bdata login` writes only `default_zone_unlocker`, so after a plain login the order falls through to the unlocker zone.

The CLI does not check that the zone it reads still exists. A leftover `default_zone_serp` naming a deleted or never-created zone stops the order at step 3, the unlocker fallback never runs, and every `bdata search` fails with a zone not found error.

Detect it with `bdata config get default_zone_serp`, then check the name against `bdata zones --json`:

- **The name is in the zone list.** Fine. Make the call.
- **The key is unset.** Also fine. `config get` prints `is not set` and exits 1 for this healthy case.
- **The name is not in the zone list.** Stale. Run `bdata config set default_zone_serp <zone>` with a real zone from `bdata zones --json`, or pass `--zone` on the call, which beats the config.

## The fast path - REST

One synchronous POST. The search is an ordinary search URL inside the body.

```
POST https://api.brightdata.com/request
     Authorization: Bearer $BRIGHTDATA_API_KEY
     Content-Type: application/json
     {
       "zone": "<your serp zone>",
       "url": "https://www.google.com/search?q=pizza&hl=en&gl=us&brd_json=1",
       "format": "raw"
     }
```

`zone`, `url` and `format` are required. Take the zone name from `bdata zones --json`.

| Output wanted | How |
|---|---|
| Parsed JSON | `"format": "raw"` and `brd_json=1` in the search URL |
| Raw HTML | `"format": "raw"` and no `brd_json` in the URL |
| Top 10 organic results plus Top Stories only, faster | `"data_format": "parsed_light"` in the body |
| Markdown | `"data_format": "markdown"` in the body |

## Engines

The CLI's `--engine` flag covers google, bing and yandex. DuckDuckGo, Baidu, Yahoo and Naver are REST only, with that engine's own search URL in `url`.

Parsing exists for Google and Bing only. On the CLI, `--engine bing` returns the raw results page unless you add `--json` or `--pretty`, which send `brd_json=1`. Yandex comes back raw.

For Bing results in Bing API's shape, call REST with:

```
POST https://api.brightdata.com/request
     {"search_engine":"bing","query":"<query>","data_format":"parsed_bing_api",
      "format":"json","zone":"<your serp zone>"}
```

Results are in `webPages.value`, each with a `name`, `url` and `snippet`.

## Google verticals and query parameters

Everything below goes in the search URL, not in the JSON body.

| Vertical | How to select it |
|---|---|
| Web | default, nothing to add |
| News | `tbm=nws` (CLI `--type news`) |
| Images | `udm=2`. The CLI's `--type images` still sends the deprecated `tbm=isch` |
| Shopping | `udm=28` (CLI `--type shopping`) |
| Videos | `tbm=vid` |
| Short videos | `udm=39` |
| Local and places | `tbm=lcl` or `udm=1` |
| Jobs | `ibp=htl;jobs` |
| Maps | `google.com/maps/search/<query>/` |
| Hotels | a `google.com/travel/hotels/<name>/entity/<id>` URL the user already holds |
| Flights | a `google.com/travel/flights/search?tfs=<blob>` URL the user already holds |
| Trends | `trends.google.com/trending` (the Trending now tab only) |
| Reviews | `google.com/reviews?fid=<id>` |
| Lens | `lens.google.com/uploadbyurl?url=<image url>` |

Hotels and Flights from a plain ask need the scrapers in `google-scrapers.md`. AI Mode has its own scraper, in `answer-engines.md`.

| Parameter | Meaning |
|---|---|
| `gl` | two-letter country code |
| `hl` | two-letter language code |
| `uule` | encoded location, or `lat,lon,radius` coordinates (BETA) |
| `start` | result offset, for paging |
| `brd_mobile` | `0` desktop, `1` mobile, or `ios`, `iphone`, `ipad`, `ios_tablet`, `android`, `android_tablet` |
| `brd_json` | `1` returns parsed JSON instead of raw HTML |

`num` is deprecated and no longer returns more results. For the top 100 use the dataset job in `google-scrapers.md`.

## Rank tracking - the agent writes the timer

SERP has no scheduler. Write the schedule into the user's project, as a cron line or a scheduled CI workflow that runs:

```
bdata search "<keyword>" --country us --json -o "rank-$(date +%F).json"
```

A fresh CI runner has no CLI config, so give the job `BRIGHTDATA_API_KEY` as a secret and a zone, through `--zone` or `BRIGHTDATA_UNLOCKER_ZONE`. Without a zone the command stops with `No zone specified.` Never put the key in a committed file.
