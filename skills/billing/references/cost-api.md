# The Bright Data balance and cost endpoints

Which endpoint holds each number, and what its response looks like.

Everything here is a free read. None of these calls starts a job or spends anything. Base host is `https://api.brightdata.com` and every call carries the header `Authorization: Bearer <key>`.

## GET /customer/balance

No parameters. Returns 200 with a flat object of dollar amounts:

```json
{"balance": 0, "credit": 0, "prepayment": 0, "pending_costs": 0}
```

Read `pending_costs` for money owed. Code that reads `pending_balance`, as `bdata budget balance` does, gets undefined and shows $0.00.

A missing or invalid key returns **401 with a short plain-text body**, such as `Invalid credentials` for a bad key or `User authentication is required` when the header is missing. The body is `text/html`, not JSON, so parsing it as JSON will fail. Branch on the status code.

## GET /zone/cost

| Parameter | Required | Notes |
|---|---|---|
| `zone` | yes | Zone name. Omitting it returns **400**. A name that does not exist returns **422**. |
| `from` | no | Inclusive start, `YYYY-MM-DD`. |
| `to` | no | **Exclusive** end, `YYYY-MM-DD`. |

Called with only a zone, the response is one object keyed by the account's customer id, holding six relative buckets:

```json
{"<customer_id>": {
  "back_m0": {"cost": 0, "range": {"from": "Aug-2026", "to": "Sep-2026"}},
  "back_m1": {"cost": 0, "range": {"from": "Jul-2026", "to": "Aug-2026"}},
  "back_m2": {"cost": 0, "bw": 0, "range": {"from": "Jun-2026", "to": "Jul-2026"},
              "reqs_serp": 0, "reqs_unblocker": 0},
  "back_d0": {"cost": 0, "range": {"from": "26-Aug-2026", "to": "27-Aug-2026"}},
  "back_d1": {"cost": 0, "range": {"from": "25-Aug-2026", "to": "26-Aug-2026"}},
  "back_d2": {"cost": 0, "range": {"from": "24-Aug-2026", "to": "25-Aug-2026"}}
}}
```

How to read the buckets:

- `back_m0`, `back_m1` and `back_m2` are this month and the two before it. `back_d0`, `back_d1` and `back_d2` are today and the two days before, and they sit inside `back_m0`, so never add the two sets together. Only `cost` and `range` are on every bucket, and the traffic fields appear only on buckets that saw traffic.
- Supplying both `from` and `to` **replaces all six buckets with a single bucket named `custom`**, which is the reliable way to ask for a period. A **500** here means the dates could not be read.

## POST /costs/export/json and POST /costs/export/csv

Both take the same JSON body. `dimension`, `from` and `to` are all required, and omitting one returns **400**.

| Field | Required | Notes |
|---|---|---|
| `dimension` | yes | One of the values listed below. |
| `from` | yes | Inclusive start, `YYYY-MM-DD`, UTC. |
| `to` | yes | **Exclusive** end, `YYYY-MM-DD`, UTC. |
| `filters` | no | Optional object in Bright Data's internal charges notation. Most callers send `{}` and scope with `dimension` instead. Documented example is `{"props": {"product": {"whitelist": ["dc", "unblocker"]}}}`. |

Send an invalid dimension and the 400 error prints the accepted values: `types, products, zones, datasets, web_apis, collectors, dca_jobs, snapshots, ws_api_snaps, domains, dca_jobs_dynamic`.

Which dimension answers which question:

| Billing question | Dimension |
|---|---|
| Product comparison, or the broad cross-check | `products` |
| Charge type (requests vs records vs bandwidth) | `types` |
| One zone, or zone-backed products side by side | `zones` |
| A marketplace dataset purchase | `datasets` or `snapshots` |
| Web Scraper API by `dataset_id` | `web_apis` |
| One Web Scraper API snapshot | `ws_api_snaps` |
| A Scraper Studio collector rollup | `collectors` |
| One Scraper Studio job | `dca_jobs` |
| A target website across products | `domains` |

Do not explain one specific job's charge with `collectors`: it is a per-collector rollup and can carry charges no single job accounts for.

**How to tell an empty answer from a wrong question.** When a dimension comes back `{}`, do not report zero yet. Ask again for the same window with `dimension` set to `products`, which is the broad one. If `products` shows spend and the narrow dimension is still empty, the spend is attributed under a different dimension, so change the question rather than reporting no charges. If both come back empty for that window, there was no spend in it.

### Calling it

```bash
curl -s -X POST https://api.brightdata.com/costs/export/json \
  -H "Authorization: Bearer $BRIGHTDATA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"from":"2026-08-01","to":"2026-09-01","dimension":"products"}'
```

`to` is exclusive, so a whole month is the 1st of that month to the 1st of the next, and the body above asks for all of August 2026. **For month to date, set `from` to the 1st of this month and `to` to the 1st of next month.** Never put today's date in `to`, because that drops today.

### The JSON response

Keyed by day, each day mapping a resource key to billed dollars for that day. **A `total` key sits alongside the dates** with the sum for the whole range, so iterating the keys as dates will count everything twice.

```json
{
  "2026-06-11": {"unblocker": 0, "data_api": 0},
  "2026-06-12": {"unblocker": 0},
  "total":      {"unblocker": 0, "data_api": 0, "dataset_api": 0}
}
```

Resource keys are internal names that depend on the dimension, for example `unblocker`, `data_api` and `dataset_api` for `products`, and `reqs_serp`, `reqs_unblocker` and `records` for `types`. Days with no spend are absent, and a range with no spend returns `{}`.

**The `zones` dimension mixes plain zone names with synthetic keys.** Zone-backed spend appears under the real zone name (`cli_unlocker`), and those names can be passed to `/zone/cost`. Most other keys are synthetic per-dataset keys carrying a prefix, such as `v__ds_api_`, `v__cli_ds_api_`, `v__mcp_ds_api_` and `v__dca_ds_api_`, followed by a dataset identifier, plus `v__dca_<collector>` keys that carry a Scraper Studio collector name. The prefix decides the product line: `v__dca_ds_api_*` bills as `dataset_api`, plain `v__dca_<collector>` keys bill as `ide`, which is Scraper Studio, and `v__ds_api_*` and `v__cli_ds_api_*` bill as `data_api`. Match on the prefix when you group these, and never pass a synthetic key to `/zone/cost`, which wants a real zone name.

### The CSV response

`Content-Type: text/csv`. The header row is `Day,Id,Value` and each row is one day, one resource, one amount, with `Id` carrying a display name such as `Web Unlocker API` rather than the internal key the JSON uses. Prefer the JSON variant.

The export is rate limited to 1,000 requests a minute and 5,000 an hour.

## Supporting reads

**GET /zone/get_active_zones** takes no parameters and returns an array of `{name, type}`, with types such as `unblocker`, `serp` and `browser_api`. This is how you get the zone names that `/zone/cost` needs. **GET /zone/get_all_zones** returns an array of `{name, type, status}`, where `status` is `active` or `deleted`.

**GET /zone?zone=<name>** returns `created`, `password`, `ips`, `plan` and `perm`. The `plan` object carries `product`, the product behind the zone (such as `dc` for a datacenter proxy zone), and `type`. **The `password` field holds the zone's real credentials in plain text, so never echo this response raw into a chat, a log, or a report.** Pull the one field you need and drop the rest.

**GET /domains/req** and **GET /domains/bw** break usage down per target website. `from` and `to` are required, and omitting them returns **400**. The response nests zone, then day as an ISO timestamp, then domain, mapping to a request count or bytes. Synthetic `v__` keys from the zones dimension appear here too as pseudo-zones. This is the read for "which site ate the budget", and it reports usage, never dollars.

**GET /datasets/v3/snapshots?dataset_id=<id>** lists one scraper's snapshots (`dataset_id` is required), each carrying `dataset_size`, the number of records delivered. One input URL can produce many records, so this is the count that explains a per-record charge. Pair it with the cost export's `ws_api_snaps` dimension for the dollars.

**GET /customer/bw** and **GET /zone/bw** return bandwidth and request counts rather than money. The response is keyed by customer id, then a wrapper object whose `data` key holds the per-zone objects (aggregates sit under `sums`), then by zone, then by metric, with names such as `bw_sum`, `bw_dn`, `bw_up`, `reqs_unblocker_billable` and `reqs_serp_billable`. They accept both `YYYY-MM-DD` and full ISO timestamps.

**GET /status** returns **200** with `status`, `customer`, `can_make_requests`, `auth_fail_reason` and `ip`. Read `status` for the account state. A `can_make_requests` of `false` with an `auth_fail_reason` such as `zone_not_found` is not proof that the account is blocked.

## The docs pages behind these endpoints

| Topic | Page |
|---|---|
| Balance | [Get total balance](https://docs.brightdata.com/api-reference/account-management-api/Get_total_balance_through_API) |
| Cost export | [Export cost breakdown](https://docs.brightdata.com/api-reference/account-management-api/Export_cost_breakdown) |
| Zone cost and bandwidth | [Zone cost and bandwidth stats](https://docs.brightdata.com/api-reference/account-management-api/Get_the_total_cost_and_bandwidth_stats_for_a_Zone) |
| Per-domain consumption | [Domain consumption](https://docs.brightdata.com/api-reference/account-management-api/domain-consumption) |
| Zone list | [Get all zones](https://docs.brightdata.com/api-reference/account-management-api/get-all-zones) |
| Zone info | [Get zone info](https://docs.brightdata.com/api-reference/account-management-api/Get_Zone_info) |
| Account status | [Get account status](https://docs.brightdata.com/api-reference/account-management-api/Get_account_status) |
| The account's own plan prices | [Get pricing plans](https://docs.brightdata.com/api-reference/account-management-api/Get_pricing_plans) |
| Free tier credits | [Get free tier credits](https://docs.brightdata.com/api-reference/account-management-api/Get_free_tier_credits) |
| Snapshots | [Get snapshots](https://docs.brightdata.com/api-reference/scrapers/management-apis/get-snapshots) |

Billing concepts:

| Topic | Page |
|---|---|
| Free tier | [Free tier](https://docs.brightdata.com/general/account/billing-and-pricing/free-tier) |
| Costs Explorer | [Costs Explorer](https://docs.brightdata.com/general/account/billing-and-pricing/costs-explorer) |
| Billing FAQs | [Billing and pricing FAQs](https://docs.brightdata.com/general/account/billing-and-pricing/faqs) |
| Users and key permissions | [Users management](https://docs.brightdata.com/general/account/users-management) |

Outside the docs: [public pricing](https://brightdata.com/pricing), and Billing Overview in the control panel at [brightdata.com/cp/billing/overview](https://brightdata.com/cp/billing/overview).
