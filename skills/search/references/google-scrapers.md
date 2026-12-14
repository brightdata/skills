# Google scrapers - the verticals that are their own dataset

Each entry below is a Web Scraper API dataset, not a SERP mode. SERP returns about 10 results in one fast call. These run as a job and return that scraper's fixed schema. The trigger, poll, download mechanics live in the `scrape` skill's `references/web-scraper-api.md`.

## The catalogue

| Scraper | dataset_id |
|---|---|
| Google SERP 100 results | `gd_mfz5x93lmsjjjylob` |
| Google Shopping | `gd_ltppk50q18kdw67omz` |
| Google Shopping products search US | `gd_m31f2k0d2m1bah4f3b` |
| Google Maps full information | `gd_m8ebnr0q2qlklc02fz` |
| Google Flights | `gd_mhng7wen1rw0a3gvpf` |
| Google Hotels | `gd_mg3gjfmg12tc2n5d4d` |
| Google Images | `gd_m0cda3zn1y9cr8l8yr` |
| Google Maps reviews | see the `scrape` skill |
| Google AI Mode search | see `answer-engines.md` |

`bdata pipelines info <gd_ id>` lists a scraper's methods, and `bdata pipelines info <gd_ id> <method>` prints that method's input fields, output fields and an example input. `bdata pipelines search "<site or data type>"` finds a scraper not listed here. Both are free. If an id is rejected as unknown, do not guess a replacement: search again.

The family is documented at docs.brightdata.com/products/scrapers/google/introduction. Two endpoints serve all of them, and the answer engines in `answer-engines.md` as well:

| Endpoint | Shape | Limit |
|---|---|---|
| `POST https://api.brightdata.com/datasets/v3/scrape` | synchronous, records in the response; after one minute it returns 202 with a `snapshot_id` to poll | one input recommended |
| `POST https://api.brightdata.com/datasets/v3/trigger` | asynchronous, returns a `snapshot_id` | up to 1 GB of input per job |

## Top 100 Google results

Dataset id `gd_mfz5x93lmsjjjylob`. Google removed the `num=100` parameter, so this job walks the pages and hands back one result set. About 10 results per page, so pages 1 to 10 is the top 100. Documented at docs.brightdata.com/products/serp-api/get-top-100-google-results.

```
POST https://api.brightdata.com/datasets/v3/trigger?dataset_id=gd_mfz5x93lmsjjjylob&include_errors=true
     Authorization: Bearer $BRIGHTDATA_API_KEY
     Content-Type: application/json
     [{"url":"https://www.google.com/","keyword":"pizza","language":"en","country":"US","start_page":1,"end_page":10}]

GET  https://api.brightdata.com/datasets/v3/progress/<snapshot_id>    poll until status is ready
GET  https://api.brightdata.com/datasets/v3/snapshot/<snapshot_id>?format=json
```

| Input | Required | Meaning |
|---|---|---|
| `url` | **yes, the only one** | the search domain, e.g. `https://www.google.com/` |
| `keyword` | no | the query. Always send it |
| `language` | no | ISO 639-1, e.g. `en`, `de` |
| `country` | no | ISO 3166-1, e.g. `US`, `DE` |
| `start_page`, `end_page` | no | first and last page. `1` to `10` is the top 100 |
| `collapse_aio` | no | `true` collapses the AI Overview; `false`, the default, leaves it expanded |
| `brd_mobile` | no | mobile results |
| `udm_web` | no | `true` returns the Web tab. Cannot be combined with `tbm` |
| `include_paginated_html` | no | `true` adds each page's raw HTML |

The schema also accepts `uule`, `tbs`, `tbm`, `nfpr` and `index`.

After a REST trigger, the CLI can wait for it and read the records:

```
bdata pipelines status <snapshot_id> --wait
bdata pipelines results <snapshot_id>
```

Cost belongs to the `billing` skill.

## Shopping

Google Shopping (`gd_ltppk50q18kdw67omz`) has two methods: `collect_by_url` takes a product `url`, and `discover_by_keyword` takes `keyword` and `country`, both required.

```
bdata pipelines run gd_ltppk50q18kdw67omz collect_by_url "<url>" --pretty
```

Google Shopping products search US (`gd_m31f2k0d2m1bah4f3b`) takes `url` only: a Google Shopping search URL (`https://www.google.com/search?q=<query>&udm=28`). For one fast page of shopping results, use SERP with `udm=28`.

## Maps

Finding places from a query is Google Maps full information, `gd_m8ebnr0q2qlklc02fz`, method `discover_by_location`: `country` and `keyword` required, `lat`, `long` and `zoom_level` optional. Its `collect_by_url` method takes a known place URL.

Pulling reviews from a place you already know is the `scrape` skill.

## Flights and Hotels

`collect_by_url` takes a Google URL the user already holds. A discovery method takes plain inputs and runs the search itself.

| Scraper | dataset_id | Discovery method |
|---|---|---|
| Google Flights | `gd_mhng7wen1rw0a3gvpf` | `discover_by_input_filters`. Required: `origin`, `destination`, `trip_type`, `adults`. Optional: `departure`, `return`, `children`, `infants_in_seat`, `infants_on_lap`, `cabin`, `currency`, `language`, `country` |
| Google Hotels | `gd_mg3gjfmg12tc2n5d4d` | `discover_by_search`. Required: `search_term`, `check_in_date`, `check_out_date`, `guest_number`. Optional: `country`, `currency`, `sort_by`, `accommodation_type`, `property_type`. A second method, `discover_by_filter_url`, takes a `google.com/travel/search` URL with optional `country` and `currency` |

On REST, a discovery method needs `&type=discover_new&discover_by=input_filters` (Flights) or `&type=discover_new&discover_by=search` (Hotels) appended to the request URL.

## Images

Google Images, `gd_m0cda3zn1y9cr8l8yr`, has one method, `collect_by_url`, and one input, `url`: a Google image search URL with `udm=2`. One synchronous page of image results is a SERP call with the same `udm=2`, see `serp.md`.
