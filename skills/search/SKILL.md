---
name: search
description: 'Use when the task starts from a search query instead of a known URL: Google, Bing, Yandex or another search engine results, vertical result pages such as news, images, shopping, travel or maps, AI Mode, SERP API, "top 100 results", keyword rank tracking, or what ChatGPT, Gemini, Perplexity, Google AI Mode or another answer engine answers about a brand. Not one known page (use fetch), not records from a known place like Google Maps reviews or LinkedIn profiles (use scrape), not cost or credits (use billing), not auth failures (use agent-onboarding).'
---

# Bright Data - Search

Everything that starts from a search query: Google, Bing and the other engines, the Google verticals, and the answer engines. **The user never has to name a product.** Pick one, do the work, and state the choice in one line the user can override.

A query that **returns a results list** is this skill. Pulling records **from a known place**, like Google Maps reviews or a LinkedIn profile, is `scrape`. One known URL is `fetch`.

A SERP page asked for as raw HTML with no URL is still this skill: use the REST path in [references/serp.md](references/serp.md) with `brd_json` left off the search URL, because the CLI always asks for parsed results on Google.

## The fork - now versus volume

| The ask | Path | What it is |
|---|---|---|
| No volume word. **The default.** | **SERP API** | Parsed JSON in one synchronous call. About 10 results per request. |
| "top 5", "the first 3", any number under ten | **SERP API** | The same call, then truncate the list. |
| "Top 100", "all the results", a rank report past page one | **Web Scraper API - top 100 Google results** | A dataset job: trigger, poll, download. Not instant. One request for 100 results, against ten SERP requests for the same depth. |
| "daily", "weekly", "track this keyword" | **SERP or the top-100 job, on a timer the agent writes** | Depth picks the product: top ten is SERP, a full rank report is the top-100 job. |

Parsing exists for Google and Bing only. On the CLI, Google always comes back parsed, `--engine bing` returns the raw page unless you add `--json` or `--pretty`, and Yandex always comes back raw. Details in [references/serp.md](references/serp.md#engines).

A single agentic query can also run through the MCP server's `search_engine` tool, which returns parsed organic results for Google and Bing. The `brightdata-mcp` skill covers that surface.

## Example - the fast path

The ask: *"what does Google show in the US for best crm for startups?"* It starts from a query and has no volume word, so:

```
bdata search "best crm for startups" --country us --pretty
```

If it fails with a zone not found error, a stale `default_zone_serp` is in the way: pass `--zone` with an unlocker zone from `bdata zones --json`, and fix the config as [references/serp.md](references/serp.md) describes.

Then state the choice:

> Live Google results through SERP API. Say `top 100` for the deeper set, which runs as a job and takes longer.

## Answer engines belong here

What ChatGPT, Gemini or Google AI Mode answer about a brand is still a query in and an answer out. Each is its own pre-built scraper, so each runs as a dataset job, the same shape as the top-100 path. The Perplexity scraper is currently unavailable. Ids and inputs are in [references/answer-engines.md](references/answer-engines.md).

## Read next

- [references/serp.md](references/serp.md) before the first SERP call, when a zone error blocks the call, or when the same query has to repeat on a timer.
- [references/google-scrapers.md](references/google-scrapers.md) when the ask wants the top 100, Shopping, Maps, Hotels, Flights or the Images scraper.
- [references/answer-engines.md](references/answer-engines.md) when the query targets ChatGPT, Gemini or Google AI Mode.
- The `scrape` skill's `references/web-scraper-api.md` for the general trigger, poll, download mechanics.
- The `agent-onboarding` skill for a missing key, 401, 407, or an account with no zone at all. The `billing` skill for cost and credits.

## Red flags - stop if you catch yourself doing one of these

- Promising 100 results at SERP speed, or calling the top-100 job instant
- Reaching for the top-100 job when the user never asked for volume
- Sending a results-list ask to `scrape`, or handling a records-from-a-known-place ask here
- Switching product because the job repeats. Depth picks the product, "daily" is only the scheduler
- Guessing a `dataset_id` instead of looking it up with `bdata pipelines search`
