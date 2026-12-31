---
name: billing
description: 'Answers questions about money on a Bright Data account: the balance, what was charged, the cost by product, zone, scraper or website, the free credits left, the prices of the account, and what a job will cost before it runs. Use also for "why did we pay so much" and "which website used the most traffic". It only reads. Not to run the job (use scrape, fetch, search or search-engine), not for a login or an API key that fails (use agent-onboarding).'
---

# Billing

Only read. Never pay, top up, buy, cancel, or change a plan, a payment method or a limit, also when the user asks for it. The user does that at https://brightdata.com/cp/billing, and for one zone at https://brightdata.com/cp/zones.

Never run a paid job to find out what it costs.

## Pick the read

| The question | Read |
|---|---|
| How much money is left, or the cost so far for the next invoice | `bdata budget --json` |
| The cost of all usage, or the cost by product, zone, scraper or website | API: `POST /costs/export/json` |
| Free credits left | API: `GET /trials/free_tier` |
| Requests or traffic by website | API: `GET /domains/req` or `GET /domains/bw` |
| The prices of this account | API: `GET /pricing_plans` |

Before an API call, read [references/cost-api.md](references/cost-api.md).

- The end date is the day after the last day. For all of November: `from` 2026-11-01, `to` 2026-12-01. The days are UTC days.
- Do not use `bdata budget zones` for the cost of all usage: it leaves out ready scrapers and Scraper Studio.
- `Your API key lacks the required permissions`: the key must have the Admin or Finance permission. An admin of the account sets it at https://brightdata.com/cp/setting/users. Do not log in again. The user finds the balance at https://brightdata.com/cp/billing, and the free credits at https://brightdata.com/cp/billing/overview.

## What a job will cost

1. Count this for the whole job:

| Product | What is counted |
|---|---|
| Fetch API, and the MCP tools `web_fetch` and `scrape_batch` | Each page delivered |
| Ready scrapers of the `scrape` skill | Each record delivered. Records that fail because of a wrong input count too |
| Scraper Studio | Each page load, also with an empty result. In the scraper code, each `navigate()`, `request()` and `load_more()` is one page load. A page that was blocked, or failed because of Bright Data, is free. Downloaded files are extra, by GB |
| Google, Bing and Yandex searches, and the MCP tools `search_engine` and `search_engine_batch` | Each successful request. If the zone has custom headers or cookies: each request |
| Company and people searches: `bdata search` and the MCP tool `search`, with the category `company` or `people` | Each search, also with an empty result. With the CLI, one search gives at most 100 results, or 10 in the mode `smart`. With the MCP tool: at most 10, or 5 with `view` `full` |
| Browser API | GB of traffic |
| Proxies | GB of traffic, IPs, or both. The user sees the plan of the zone at https://brightdata.com/cp/zones |

2. Take the price from `GET /pricing_plans`. If that is refused, does not have the product, or gives 0, take the public price, and say that it is the public price, and that you do not know if this account pays that price:

| Product | Public price |
|---|---|
| Fetch API and ready scrapers | `Scraper API` in `curl -s https://brightdata.com/pricing.md` |
| Google, Bing and Yandex searches | `SERP API` in the same file |
| Scraper Studio and Browser API | The same names in the same file |
| Company and people searches | `curl -s https://docs.brightdata.com/products/business-search/pricing.md` |
| Web pages with `bdata search` or the MCP tool `search` | `per 1,000 queries` in `curl -s -H "Accept: text/markdown" https://brightdata.com/products/search-api`. Each 10 results are one query. Count the most that it gives: 10 queries for `bdata search` without `--limit`, 1 for the MCP tool. Do not use the price of the account here |
| Proxies | Give no number. Send the user to https://brightdata.com/pricing |

No price found: say that you do not know it. Never give a price from memory.

3. Say that the result is an estimate, and where the price is from.
4. Free credits are used first, for the products on https://docs.brightdata.com/general/account/billing-and-pricing/free-tier.md. For web searches, the number of free queries is on https://brightdata.com/products/search-api. Do not add it to the free credits. When the credits are used up, jobs do not stop: they use the balance. With no money left, the account is suspended. If `regular.enabled` is `true` in `GET /billing/autorecharge`, a charge of the payment method starts when the balance drops below `regular.threshold`. Tell the user if the job needs more than the free credits left. The rest fits when it costs less than `balance` minus `pending_costs`. When it costs more than that and less than `balance`, say that you are not sure: the docs do not say if `pending_costs` is already taken off `balance`.
