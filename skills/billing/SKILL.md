---
name: billing
description: 'Use when the question is about money on a Bright Data account: current balance, credit left, what was charged, spend or cost history, credits or free tier used, cost per zone, product or dataset, or what a job will cost before it runs. Read-only, and it never buys or changes anything. Not scraping or extraction (use scrape), not how to drive the CLI itself (use brightdata-cli), not a refused or failing call (use agent-onboarding).'
---

# Bright Data - Billing

Two questions come up: what has this account already spent, and what will this job cost? The first has an exact answer from the account's own numbers. The second is always an estimate, so say so.

## Read-only, no exceptions

Read the numbers, report them, stop. Never add or change a payment method, never top up a balance, never set auto-recharge, never change a plan, never buy a dataset, never cancel anything. Those actions belong to the person, not the agent, even when the user asks the agent to do them. Send them to brightdata.com/cp/billing/settings and let them click it themselves.

Never run a real job to find out what the account can do or what something costs. A Web Unlocker request, a scraper trigger and a browser session all spend money. Every read below is free and starts nothing.

## The reads

| The question | Command | Endpoint behind it |
|---|---|---|
| How much money is left | `bdata budget balance` | `GET /customer/balance` |
| What one zone cost | `bdata budget zone <name> --from <date> --to <date>` | `GET /zone?zone=<name>` and `GET /zone/cost?zone=<name>` |
| What all active zones cost | `bdata budget zones --from <date> --to <date>` | `GET /zone/get_active_zones`, then one `/zone/cost` per zone |
| What each product, zone, dataset or domain cost | no CLI command, call it directly | `POST /costs/export/json` |
| What scraping cost | no CLI command, call it directly | `POST /costs/export/json` with `dimension` `web_apis` for Web Scraper API, `collectors` for Scraper Studio |
| How many free credits are left | no CLI command, call it directly | `GET /trials/free_tier` |
| Which zones exist, including deleted ones | no CLI command, call it directly | `GET /zone/get_all_zones` |
| Which website ate the budget | no CLI command, call it directly | `GET /domains/req` and `GET /domains/bw`, dates required |
| How many records a snapshot delivered | no CLI command, call it directly | `GET /datasets/v3/snapshots?dataset_id=<id>`, read `dataset_size` |

Base host is `https://api.brightdata.com` and auth is the header `Authorization: Bearer <key>`. Where the key lives and how to use it in a REST call without printing it are in the `agent-onboarding` skill's auth reference. Never ask the user to paste a key into the conversation, and never print one: to check that a key exists, run `bdata zones --json`.

`/zone/cost` only sees zone-backed products such as Web Unlocker, SERP, Browser API and the proxy networks. Web Scraper API and Scraper Studio spend is keyed by dataset id and collector rather than by zone name, so it never appears there. Those go to the cost export.

## Which key can read this

API keys carry one of five permission levels: Admin, Finance, Ops, User and Limit. Billing data needs Finance or Admin, and Finance is the least-privileged one that works, so prefer it. Only account admins create keys, at brightdata.com/cp/setting/users. A 401 means the key is missing or wrong. A 403 means the key is real but under-privileged for billing, so name the missing access instead of retrying. A 404 means a wrong or expired snapshot id, while a wrong zone name answers 422.

## Using the budget commands well

Always pass `--from` and `--to` to `budget zone` and `budget zones`: without them the CLI adds up overlapping month and day buckets. For the pending charge, read `pending_costs` from `GET /customer/balance` directly, because `bdata budget balance` always prints it as $0.00. The `budget` commands ignore `--json` and `--pretty`, so call the endpoint when you need machine-readable output.

Before writing any parsing code, read `references/cost-api.md` for the field lists and response samples, including how the date parameters behave (`to` is exclusive on these endpoints).

## What a job will cost before it runs

No endpoint returns a quote, so never present one as if it came from the API. Build the estimate in three steps and label it an estimate.

1. **Find the billing unit for the product.** Web Unlocker and SERP bill per successful request, and failed requests are not charged, with one exception: enabling custom headers or cookies bills every request. Web Scraper API bills per delivered record, and records that fail because of incorrect inputs still bill. Scraper Studio bills per page load, with file downloads charged separately per GB. Browser API and the proxy networks bill per GB of traffic, and some proxy plans are a charge per IP instead.
2. **Count the units, not the inputs.** One input is not one record. Five listing URLs that each hold twenty products produce a hundred records. A batch of ten URLs is ten separate billable requests. Pagination pages, detail pages and extra navigations each count as page loads in Scraper Studio.
3. **Use the account's own rate, not the public price list.** For Web Unlocker and SERP you can compute the real rate: ask `/zone/cost` for a period with `from` and `to`, then divide the `custom` bucket's `cost` by its request count. When the bucket carries both `reqs_unblocker` and `reqs_serp`, divide by their sum, because the cost is one combined figure for the zone. For Web Scraper API the record count is a read (`GET /datasets/v3/snapshots?dataset_id=<id>`, `dataset_size`) and the dollars are in the cost export, per dataset under `web_apis` or per snapshot under `ws_api_snaps`. If the account has no past usage, read its own plan from `GET /pricing_plans` (Admin or Finance key; the plan with `is_current: true`, its `product_prices`, where `req` is per 1,000 requests). Only if that read is refused, open the public list at `brightdata.com/pricing` (for Web Scraper API, `brightdata.com/pricing/web-scraper`) and say it is the list price, not this account's rate. Never quote a price from memory, since prices change. In the reply, name the source you read.

## Free credits

New accounts get 5,000 free credits a month from one shared pool. They reset on the first of the month and unused credits are forfeited rather than carried over. Web Unlocker, SERP and Web Scraper API spend one credit per request or record, and Scraper Studio spends one per page load. The Browser API draws on the same pool at 5 credits per MB of traffic, so the full monthly allowance covers close to 1 GB of browser traffic. Accounts on custom pay-as-you-go plans and on pre-commit plans get no monthly free credits.

The proxy networks are not covered. New accounts instead get a one-time $2 trial credit for the proxy products, valid 7 days, and a further $5 for adding a payment method, valid 30 days.

**Free credits have their own read.** `GET /trials/free_tier` (Admin or Finance key) returns `is_enabled`, `included_credits`, `used_credits` and `left_credits`. `/customer/balance` does not count them: its `credit` field is dollars, not a credit count. Never read a money balance of zero as proof that the free credits are gone. They are separate pools.

## What an MCP tool call bills as

For "what did my agent's tool call cost". `search_engine` and `search_engine_batch` bill as one SERP API request per query, `web_fetch` and `scrape_batch` as one Fetch API request per URL, `run_scraper` as Web Scraper API records delivered, and `scraping_browser_*` as Browser API traffic.

## Read next

- **Before calling any of these endpoints:** [references/cost-api.md](references/cost-api.md) - exact paths, parameters, response shapes and the cost dimensions.
- **When a read is refused:** the `agent-onboarding` skill. A missing or invalid key gives 401 with a short plain-text body on these endpoints, and `No API key found` from the CLI. Both mean log in.

## Red flags

- Treating every key of a cost export as a date, so `total` gets added to the days
- Adding `back_m0` to `back_d0`, or assuming `bw` is present in every bucket
- Reporting an empty cost export as proof of no spend, without the `products` cross-check described in `references/cost-api.md`
- Asking the user which plan or zone they use when `/zone/get_all_zones` and `/pricing_plans` answer it
- Echoing a raw `/zone?zone=` response, which contains the zone password. `bdata budget zone <name>` prints only a summary without it; use it, or `/zone/cost`, for cost
