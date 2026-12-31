# Billing API

The host is `https://api.brightdata.com`. To use the key without printing it, read `references/auth.md` of the `agent-onboarding` skill.

## Cost

```
curl -s -X POST https://api.brightdata.com/costs/export/json -H "Authorization: Bearer $BRIGHTDATA_API_KEY" -H "Content-Type: application/json" -d '{"from":"2026-11-01","to":"2026-12-01","dimension":"products"}'
```

| To see the cost by | `dimension` |
|---|---|
| Product, and the cost of all usage | `products` |
| Zone | `zones` |
| Ready scraper (`dataset_id`) | `web_apis` |
| One run of a ready scraper (`snapshot_id`) | `ws_api_snaps` |
| Scraper Studio scraper | `collectors` |
| Website. Not for proxies that you pay by IP. For the sum of all usage, use `products` | `domains` |

The answer has the cost for each day and each name of that `dimension`, in US dollars.

## Balance

`bdata budget --json` prints US dollars. Without the CLI, use `GET /customer/balance`. `balance` is the money left, and `pending_costs` is the cost so far for the next invoice.

## Free credits

`GET /trials/free_tier` returns `is_enabled`, `included_credits`, `used_credits` and `left_credits`. They renew on the first of each month, but not for a suspended account or a pre-commit plan. Unused credits are lost. How many credits each product uses: https://docs.brightdata.com/general/account/billing-and-pricing/free-tier.md

## Prices

In `GET /pricing_plans`, the Fetch API and ready scrapers are `data_api`. `req`, `record` and `page_load` are prices for 1,000. If the list does not have the mode of a company or people search, take the public price of that mode. Without a mode, the search uses `instant`.

## Traffic

`GET /domains/req?from=2026-11-01&to=2026-12-01` returns requests, and `GET /domains/bw` with the same dates returns bytes. For one zone, add `&zones=<name>`.

Both count only traffic through the zones of the account. The Fetch API, ready scrapers, Scraper Studio, and searches for companies and people are not in the answer: always tell the user.

The answer has zone, then day, then host name. It is long: save it to a file and add it up with a script. `{}` means no traffic through the zones, or a zone that this call does not support.
