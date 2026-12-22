---
name: proxies
description: 'Use when the user''s own code or tool must send traffic through Bright Data proxy IPs: adding Datacenter, ISP or Residential proxies to requests, httpx, aiohttp, Scrapy, fetch, axios, Playwright, Puppeteer, Selenium or any tool that takes host:port:user:pass, picking a network or IP type, geo-targeting, sticky sessions or rotation, or a proxy error (407, 403, 502, x-brd-err-code, KYC required). Also for brd.superproxy.io or a brd-customer- username. Not one page as markdown or HTML (use fetch), not a search query (use search), not records from a known site (use scrape), not a cloud browser (use browser).'
---

# Bright Data - Proxies

The user keeps their own client: the headers, cookies, retries and parsing stay theirs. This skill picks the network, reads real credentials from the account, wires them in, and proves the setup with one request to `geo.brdtest.com`.

## The boundaries

| The ask | Where it goes |
|---|---|
| Their own HTTP client, scraper, browser or tool on Bright Data IPs | Stay here |
| Page content, whatever it takes | `fetch`. It handles blocks, CAPTCHAs and retries, and is billed per successful request |
| A search query, or anything on google.com, bing.com or youtube.com | `search`. Datacenter and ISP refuse these hosts (`403 policy_20110`), and Residential sends them from the super proxy instead of a peer |
| Records from a known site | `scrape` |
| A browser that still gets blocked | `browser` |

A user with working proxy code stays here. Offer `fetch` only after the triage in [references/errors.md](references/errors.md) has failed.

## The one question

**Which network - Datacenter, ISP or Residential?**

| Network | The IPs | Pick when | Targeting | Who can use it |
|---|---|---|---|---|
| Datacenter | Server IPs. Fastest and cheapest | The target has no serious bot defense, or volume is high | Country | Business email and a payment method |
| ISP | Static IPs registered to ISPs, hosted on servers: residential trust at server speed | Datacenter gets blocked, a long flow needs one IP, ad verification, QA | Country | Business email and a payment method |
| Residential | Real opted-in devices, 400M+ IPs a month in 195 countries | ISP still gets blocked, or the job needs a state, city, ZIP, ASN or OS | Country, state, city, ZIP, ASN, OS | KYC-approved companies only |

Ask it once when the request leaves it open, then act.

- **When unsure,** start with Datacenter, then move to ISP. Move up a network only after a block that persists.
- **Never default to Residential** on an account without KYC. Approval is a human review the agent cannot do: about 48 hours, a company email and a registration document, and no personal projects.
- **Account management is out.** Managing social media or e-commerce accounts is not a supported use case on any network, so set nothing up for it.

Each network comes as a shared pool (billed per GB, a random IP per request) or as fixed shared or dedicated IPs (billed per IP). How each behaves is in [references/targeting.md](references/targeting.md#ip-types).

## The zone

Find the proxy zone by type, not by name:

```
bdata zones --json
```

| `type` | Network |
|---|---|
| `dc` | Datacenter |
| `res_static` | ISP |
| `res_rotating` | Residential |

- `serp`, `unblocker` and `browser_api` are not proxy zones. For any other type, read its plan as [references/connect.md](references/connect.md#which-zone) shows.
- More than one match: name them and let the user pick.
- No match: do not create one unless the user asks. Proxy zones bill per GB or per IP from the start, creating one needs the Admin or Ops role, and a Residential zone fails with `kyc_required` until approval. Tell the user which network and IP type to add under **My proxies → Add** in the Control Panel.

## What goes in the client

```
http://brd-customer-<CUSTOMER_ID>-zone-<ZONE>[-<option>-<value>...]:<PASSWORD>@brd.superproxy.io:44445
```

- **Credentials:** the agent fills the pieces itself, with free reads and the key the user already has (`BRIGHTDATA_API_KEY`, else the CLI login):
  - `GET /status` gives `customer`.
  - `GET /zone/passwords?zone=<ZONE>` gives `passwords[0]`, the zone password (not the API key).
  - No key at all: hand off to `agent-onboarding`. Never ask for a key or password in chat.
- **Port:** `44445` serves both HTTP and HTTPS targets. SOCKS5 is `socks5h://brd.superproxy.io:22228`.
- **Legacy:** ports `22225` and `33335`, and the host `zproxy.lum-superproxy.io`, are legacy. Their certificates expired on September 25, 2026. Use 44445 in new code.
- **Options** go in the username:
  - `-country-us` works on every network.
  - `-session-<id>` holds one IP. The ID is letters and digits only.
  - City, state, ZIP, ASN and OS work on Residential only.
  - Residential with no country exits anywhere in the world.
  - The full rules are in [references/targeting.md](references/targeting.md).

Prove the setup before writing any loop, with the credentials in environment variables:

```bash
curl -sS --proxy brd.superproxy.io:44445 --proxy-user "$BRD_PROXY_USER:$BRD_PROXY_PASS" https://geo.brdtest.com/mygeo.json
```

The country in the response must match the targeting. The `x-brd-ip` response header names the exit: compare it across requests to see whether a session holds.

## Residential access

- **KYC is required:** every Residential type (shared, IPv6, Mega Pool, dedicated) needs approval. Zones on accounts without KYC were shut off in November 2026.
- **Scope:** approval covers the approved use case only. Other domains return `Access denied`, and paths that robots.txt disallows return `Residential Failed (bad_endpoint)`.
- **Certificates:** KYC-verified accounts need no CA certificate, so a TLS error on Residential is an access problem, not a reason to turn off verification.

## Read next

- **Read [references/connect.md](references/connect.md) before writing client code** - where the credentials live, then requests, httpx, aiohttp, Scrapy, undici, axios, Playwright, Puppeteer, Selenium, SOCKS5 and agent browsers.
- **Read [references/targeting.md](references/targeting.md) when the ask names a location, a session, a fixed IP, an IP type, DNS or IPv6** - every username option, and which networks honor it.
- **Read [references/errors.md](references/errors.md) the moment a request fails** - who answered, the codes, the retry rule, and TLS.
- **Other skills:** `agent-onboarding` for a missing key, `billing` for cost.

## Red flags - stop if you catch yourself doing one of these

- Printing, logging, or committing the zone password, or a proxy URL or proxy error that carries it
- Running `bdata zones info <zone>` in a terminal: it prints the zone password
- Writing port `22225` or `33335`, `zproxy.lum-superproxy.io`, or an old certificate file into new code
- Shipping `verify=False`, `-k` or `NODE_TLS_REJECT_UNAUTHORIZED=0` as the fix for a TLS error
- Testing a proxy against Google, Bing, YouTube or a third-party IP checker
- Recommending Residential to an account without KYC, or offering a certificate as a way around it
- Setting up proxies to log into, or manage, social media or e-commerce accounts
- Retrying a 407, 402 or `policy_*` error
