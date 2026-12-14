# Choosing the right MCP tool

Answers the question: the agent has a job and a screen full of Bright Data
tools. Which one should it call?

## Contents

- The default
- Routing table
- Why raw HTML is last
- The tool inventory
- Tools with a prerequisite
- Limits worth knowing

## The default

Records from a site you can name go to a pre-built scraper:
`search_scrapers`, then `get_scraper_details`, then `run_scraper`.

Page content goes to `web_fetch`.

Raw HTML, `web_fetch` with `format: "html"`, is the last resort.

## Routing table

| The job | Tool | Why |
|---|---|---|
| An Amazon listing, a LinkedIn profile, a TikTok post, any named site | `search_scrapers` → `get_scraper_details` → `run_scraper` | Pre-built scrapers. Parsed fields, stable schema, no selector to break |
| Companies or people by description or criteria | `business_search` | One call, ranked LinkedIn records, no URL needed |
| LinkedIn records by exact field filters | `list_dataset_fields` → `search_dataset` | Exact filters on raw fields. Also the fallback when `business_search` is not enabled for the account |
| Stored records from any other Marketplace dataset, by exact field filters (Local only) | `list_marketplace_datasets` → `list_dataset_fields` → `query_dataset` → `collect_dataset` | Stored records, not a live scrape. Each record is billed |
| The readable content of an arbitrary page | `web_fetch` | Returns the page as markdown by default |
| Several arbitrary pages at once | `scrape_batch` | One call, results per URL |
| What is on the web about X | `search_engine` | Bing by default, or Google. Returns JSON results |
| Several searches at once | `search_engine_batch` | One call, results per query |
| A page that needs JavaScript, clicking, typing, or scrolling | `scraping_browser_*` | Real remote browser with an ARIA snapshot. `web_fetch` does not render JavaScript |
| The markup itself, or the schema.org data in it | `web_fetch` with `format: "html"` or `format: "ld_json"` | Only when the markup is the thing you need |
| What ChatGPT answers to a prompt | `chatgpt_ai_insights` | For GEO and LLM visibility checks |
| A question about Bright Data itself, which product or plan fits | `ask_brightdata_assistant` | Answers questions about Bright Data products instead of fetching a page. Not a scraping tool |

## Why raw HTML is last

`web_fetch` is excellent at getting a page open and bad at handing you
records. Reaching for it first on a known site means the agent burns context on
a wall of markup, then parses a layout the site changes without notice. A
pre-built scraper for that site already returns the fields. Use
`format: "html"` only when the markup is the answer: a meta tag, an embedded
script payload. For schema.org data ask for `format: "ld_json"` instead.

## The tool inventory

With no `groups` or `tools` filter, every tool is on. The list below is
what Remote (the hosted service at `mcp.brightdata.com`) and Local (the
self-hosted `@brightdata/mcp` package) carry; a tool marked with one variant
exists only there. The client's own tool list is the final word.

**Search and pages.** `search_engine`, `search_engine_batch`, `web_fetch`,
`scrape_batch`, and `session_stats` (Remote only).

**Pre-built scrapers.** `search_scrapers`, `get_scraper_details`,
`run_scraper`, `get_scraper_progress`, `get_scraper_results`,
`refresh_scrapers`. One flow covers every site in the catalog, so there is no
tool per site.

**Business and datasets.** `business_search`, `list_dataset_fields`,
`search_dataset`, and on Local only `list_marketplace_datasets`,
`query_dataset`, `collect_dataset`.

**AI answers.** `chatgpt_ai_insights`.

**Assistant.** `ask_brightdata_assistant`.

**Browser.** `scraping_browser_` plus `navigate`, `go_back`, `go_forward`,
`snapshot`, `click_ref`, `hover_ref`, `type_ref`, `fill_form`,
`screenshot`, `get_text`, `get_html`, `scroll`, `scroll_to_ref`,
`wait_for_ref`, `network_requests`.

Retired names, for anyone fixing an old prompt or config: `scrape_as_markdown`
is now `web_fetch`; `scrape_as_html` is `web_fetch` with
`format: "html"`; `extract` and `perplexity_ai_insights` are gone with no
replacement tool. There are no `web_data_*` tools either: the pre-built
scrapers replaced them. An old config that still names one in `tools=` or
`TOOLS` is accepted: it turns on the scraper tools instead, except
`web_data_chatgpt_ai_insights`, which turns on `chatgpt_ai_insights`.

## Tools with a prerequisite

`run_scraper` needs a `dataset_id` and a method from `search_scrapers`, and an
input shaped like the `sample_input` that `get_scraper_details` returns. Never
guess a `dataset_id` or a field name. Call `search_scrapers` once per site and
reuse the `dataset_id`.

`search_dataset` needs valid field names. Call `list_dataset_fields` first.
It accepts only the LinkedIn dataset ids named in its description.

`query_dataset` needs a `dataset_id` from `list_marketplace_datasets` and
field names from `list_dataset_fields`. Most datasets start a job: it returns
a `snapshot_id` at once, and `collect_dataset` gets the records. If
`collect_dataset` returns status `pending`, call it again. A job can take from
a minute to over an hour, so when it is still running after a few calls, give
the user the `snapshot_id` instead of waiting.

`business_search` needs an account it is enabled for. An account without it
gets `Business Search not enabled`; use `search_dataset` there.

`scraping_browser_click_ref`, `hover_ref`, `type_ref`, and `wait_for_ref`
take a ref from `scraping_browser_snapshot`, so snapshot first, and snapshot
again after the page changes.

## Limits worth knowing

`scrape_batch` and `search_engine_batch` take at most 5 URLs or queries per
call on both variants.

`web_fetch` cuts a page at 40,000 characters and times out after 45 seconds.
To read the rest of a cut page at no extra cost, call it again with the
`snapshot_id` and `start` values from the result's `next` field.

`run_scraper` waits up to 45 seconds. If the run is still going it returns a
`snapshot_id` with status `running`: poll `get_scraper_progress`, then call
`get_scraper_results`. `collect_by_url` returns one record per input,
`discover_by_*` methods return up to `limit_per_input` records per input
(default 10), and every record is billed. Records with an `error` field explain
inputs that failed.

`search_dataset` and `business_search` return at most 10 records per call.
`business_search` bills every call.
