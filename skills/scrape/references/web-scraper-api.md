# Web Scraper API - the popular scrapers and how to call them

Answers the question "which ready scraper covers these fields, and how do I call it".

Bright Data maintains these scrapers. Each call runs live against the site, so nothing here is stored data.

## The table is a cache, not the catalogue

The table below covers the common cases with zero discovery calls. It is not the whole library. When it has no match, search the live catalogue:

| Looking for | Call |
|---|---|
| Scrapers for a site or data type | `bdata pipelines search "<site or data type>"` |
| One scraper's methods, then one method's input and output fields | `bdata pipelines info <gd_ id>`, then `bdata pipelines info <gd_ id> <method>` |
| One scraper by id, without the CLI | `curl -H "Authorization: Bearer $BRIGHTDATA_API_KEY" "https://api.brightdata.com/datasets/v3/scrapers?dataset_id=<gd_ id>"` |
| Every scraper for one site, without the CLI | `curl -H "Authorization: Bearer $BRIGHTDATA_API_KEY" "https://api.brightdata.com/datasets/v3/scrapers?domain=<domain>"` |

All four are free reads. `GET /datasets/v3/scrapers` returns 401 without the API key header. It takes two filters, `?dataset_id=` and `?domain=`. Unfiltered, the answer is several megabytes.

The CLI's own usage messages print `brightdata`, which is the same binary as `bdata`.

If a bundled `dataset_id` is rejected as unknown, do not retry it and do not guess a replacement. Search the catalogue by name. A trigger that answers "This dataset does not support collection" hit a marketplace dataset, which is a download for sale, not a scraper.

## The input is not always a URL

One scraper carries several methods, and each method has its own required inputs. The Discovery column of the table below names every bundled scraper's discovery methods. Example, one id, two methods:

| Scraper | dataset_id | Method | Required | Optional |
|---|---|---|---|---|
| TikTok - Posts | `gd_lu702nij2f790tmv9h` | `collect_by_url` | `url` (url) | `discovery_input` (object), `country` (text) |
| TikTok - Posts | `gd_lu702nij2f790tmv9h` | `discover_by_keyword` | `search_keyword` (text) | `num_of_posts` (number), `posts_to_not_include` (array), `country` (text) |

Over REST a discovery method triggers with `&type=discover_new&discover_by=<suffix>` on the trigger URL, the suffix being the method name without `discover_by_`.

```
POST https://api.brightdata.com/datasets/v3/trigger?dataset_id=gd_lu702nij2f790tmv9h&type=discover_new&discover_by=keyword
     Content-Type: application/json
     {"input":[{"search_keyword":"#artist","country":""}],"limit_per_input":10}
```

That body is a real trigger, billed per record. A discovery method's record count is open-ended, so always send `limit_per_input`, which caps the records per input (10 here).

## 25 ready scrapers, grouped by platform

Every row is the scraper's `collect_by_url` input. Input types are in brackets. The Discovery column lists the scraper's other methods as the suffix after `discover_by_`.

<!-- generated from GET /datasets/v3/scrapers on 2026-09-06 by the maintainers' table tool (not in this repo); do not edit by hand -->

### YouTube

| Scraper | dataset_id | Required | Optional | Discovery |
|---|---|---|---|---|
| Videos | `gd_lk56epmy2i5g7lzu0k` | `url` (url) | `discovery_input` (object), `subscribers` (number), `country` (text), `transcription_language` (text) | keyword, url, search_filters, hashtag, explore, podcast_url |
| Comments | `gd_lk9q0ew71spt1mxywf` | `url` (url) | `load_replies` (number), `num_of_comments` (number), `sort_by` (text), `include_comments` (array) | none |
| Channels | `gd_lk538t2k2p1k3oos71` | `url` (url) | `discovery_input` (object) | keyword |

### Facebook

| Scraper | dataset_id | Required | Optional | Discovery |
|---|---|---|---|---|
| Pages posts by profile URL | `gd_lkaxegm826bjpoo9m5` | `url` (url) | `num_of_posts` (number), `posts_to_not_include` (array), `start_date` (text), `end_date` (text), `include_profile_data` (boolean), `country` (text) | none |
| Posts by group URL | `gd_lz11l67o2cb3r0lkj3` | `url` (url) | `num_of_posts` (number), `posts_to_not_include` (array), `start_date` (text), `end_date` (text), `user_to_not_include` (array) | none |
| Comments | `gd_lkay758p1eanlolqw8` | `url` (url) | `get_all_replies` (boolean), `limit_records` (number), `comments_sort` (text), `include_comments` (array) | none |

### TikTok

| Scraper | dataset_id | Required | Optional | Discovery |
|---|---|---|---|---|
| Posts | `gd_lu702nij2f790tmv9h` | `url` (url) | `discovery_input` (object), `country` (text) | profile_url, keyword, url |
| Profiles | `gd_l1villgoiiidt09ci` | `url` (url) | `discovery_input` (object), `country` (text) | search_url |

### Instagram

| Scraper | dataset_id | Required | Optional | Discovery |
|---|---|---|---|---|
| Posts | `gd_lk5ns7kz21pck8jpis` | `url` (url) | `discovery_input` (object), `country` (text) | url |
| Profiles | `gd_l1vikfch901nx3by4` | `url` (url) | none | user_name |
| Reels | `gd_lyclm20il4r5helnj` | `url` (url) | `posts_count` (number), `followers` (number), `following` (number), `country_code` (country), `views` (number), `video_play_count` (number) | url, url_all_reels |

### LinkedIn

| Scraper | dataset_id | Required | Optional | Discovery |
|---|---|---|---|---|
| Person profile | `gd_l1viktl72bvl7bjuj0` | `url` (url) | none | none |
| Posts | `gd_lyy3tktm25m4avu764` | `url` (url) | `num_connections` (number) | url, profile_url, company_url |
| Job listings | `gd_lpfll7v5hcqtkxl6l` | `url` (url) | `discovery_input` (object) | keyword, url |
| Company info | `gd_l1vikfnt1wgvvqz95w` | `url` (url) | none | none |

### Amazon

| Scraper | dataset_id | Required | Optional | Discovery |
|---|---|---|---|---|
| Products | `gd_l7q7dkf244hwjntr0` | `url` (url) | `asin` (text), `origin_url` (url), `zipcode` (text), `language` (text), `all_variations` (boolean) | keyword, category_url, best_sellers_url, upc |
| Reviews | `gd_le8e811kzy4ggddlq` | `url` (url) | `reviews_to_not_include` (array), `max_reviews` (number), `variation_specific` (boolean) | none |

### Reddit

| Scraper | dataset_id | Required | Optional | Discovery |
|---|---|---|---|---|
| Posts | `gd_lvz8ah06191smkebj4` | `url` (url) | none | subreddit_url, keyword, author_url |
| Comments | `gd_lvzdpsdlw09j6t702` | `url` (url) | `days_back` (number), `load_all_replies` (boolean), `comment_limit` (number), `sort_by` (text) | none |

### Other retail and listings

| Scraper | dataset_id | Required | Optional | Discovery |
|---|---|---|---|---|
| Walmart - products | `gd_l95fol7l1ru6rlo116` | `url` (url) | `all_variations` (boolean), `zipcode` (text), `store_id` (number) | category_url, keyword, sku |
| Free People - products | `gd_mm1zqyo61zzvsb9ux` | `url` (url) | `all_variations` (boolean) | sitemap |
| Zillow - property listings | `gd_lfqkr8wm13ixtbd8f5` | `url` (url) | none | url, input_filters |
| Google Maps - reviews | `gd_luzfs1dn2oa0teb81` | `url` (url) | `days_limit` (number), `sort_by` (text) | none |
| X - posts | `gd_lwxkxvnf1cynvib9co` | `url` (url) | `country` (text) | profile_url |
| X - profiles | `gd_lwxmeb2u1cniijd7t4` | `url` (url) | `max_number_of_posts` (number) | user_name |


<!-- end generated: the maintainers' table tool (not in this repo); do not edit by hand -->

**The name trap lives in the Facebook table.** "Facebook - Posts by post URL" (`gd_lyclm1571iy3mv57zw`) is a fourth Facebook scraper: one post's data from its direct link. It is not "Pages posts by profile URL". Use the ids above, never guess from names.

When a row's object (posts, profiles, comments) does not match the ask, search the live catalogue instead of forcing the listed row.

Optional inputs go on the CLI as one `--<field> <value>` flag each, named exactly as in the table, for example `--max_reviews 50` on Amazon reviews.

The real output field names rarely match the words the user used: "follower count" is `followers` on TikTok profiles and "industry" is `industries` on LinkedIn companies. Read them with `bdata pipelines info <gd_ id> <method>`.

## How to call a scraper

**With the CLI.** Any scraper in the catalogue runs by its `dataset_id` and method. The CLI triggers the job, polls it, and prints the records.

```
bdata pipelines run gd_l1vikfnt1wgvvqz95w collect_by_url https://www.linkedin.com/company/stripe
```

**Without the CLI.** Three REST calls, each with the header `Authorization: Bearer $BRIGHTDATA_API_KEY`. A trigger returns an id, not data.

```
POST https://api.brightdata.com/datasets/v3/trigger?dataset_id=gd_lkaxegm826bjpoo9m5
     Content-Type: application/json
     {"input":[{"url":"https://www.facebook.com/nasa","num_of_posts":10}]}
     returns {"snapshot_id":"sd_..."}

GET  https://api.brightdata.com/datasets/v3/progress/sd_...                 poll until status is ready
GET  https://api.brightdata.com/datasets/v3/snapshot/sd_...?format=json     the records (NDJSON without format)
```

The body is `{"input":[...]}`, one object per input. One URL can still return many billed records, so cap them with the scraper's own count field (`num_of_posts` above).

What to do with the `snapshot_id`: see [snapshots-and-jobs.md](snapshots-and-jobs.md).
