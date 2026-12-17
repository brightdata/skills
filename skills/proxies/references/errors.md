# Bright Data proxies - reading proxy errors

Answers the question "the request failed, so is it Bright Data, the client or the target, and what is the one change that fixes it".

## Step 1 - who answered

Run the failing request once with `curl -v` (or `-i`). HTTP clients often hide CONNECT-stage headers: Python raises `ProxyError` with no headers at all.

- **A Bright Data header is present** (`x-brd-err-code`, `x-brd-err-msg`, `x-brd-error`, or `Proxy-Status: brd.superproxy.io; ...`): Bright Data refused or failed the request. Look up the code below. `Proxy-Status` (RFC 9209) is replacing the `x-brd-*` headers during 2026, so generated code should read both.
- **No Bright Data header:** the target answered. Go to Step 3.

Redact the `--proxy-user` value and any echoed proxy URL before showing output to anyone.

## Step 2 - the Bright Data codes that matter

| HTTP | Code | Meaning | Fix | Retry? |
|---|---|---|---|---|
| 407 | `client_10000` | Wrong zone password or wrong customer ID (the message says which) | Read them again with `GET /status` and `GET /zone/passwords` | No |
| 407 | `client_10001` | Malformed credentials, or credentials missing | Username must be `brd-customer-<id>-zone-<zone>`, with options starting with `-`. A `-` inside a session ID causes this too | No |
| 407 | (no code) `Request parameters '...' do not match zone permissions` | A location option the zone does not allow, for example `-city-` on Datacenter or ISP | Remove the option, or use a Residential zone | No |
| 400 | `client_10062` | `No IPs in selected country`: a fixed-IP zone holds no IP in the requested country | Drop `-country-`, or use a country the zone has IPs in (`GET /zone/ips?zone=<ZONE>`) | No |
| 407 | `client_10002` | Zone not found, disabled or deleted | `GET /zone/get_active_zones` | No |
| 407 | `client_10010` | No credentials were sent | The client dropped the proxy auth (common with Chrome flags; see connect.md, Selenium) | No |
| 407 | `client_10020` | Account suspended | The user must fix billing in the Control Panel | No |
| 407 | `client_10030` | The caller's IP is not on the zone's allowed list | Add the IP to the zone's Allowed IPs, or clear the list | No |
| 407 | `client_10040` | KYC required | Residential without approval. Use ISP, Datacenter or the `fetch` skill until KYC passes | No |
| 402 | `policy_20130`, `policy_20140` | Legacy no-KYC Residential mode refused the HTTP method or a robots.txt path | KYC, or another network | No |
| 403 | `policy_20000` | `Access denied`: the site's category is blocked by policy | Do not work around it | No |
| 403 | `policy_20050`, `policy_20051` | The target needs special permission (government sites, among others) | Contact Bright Data. KYC may be required | No |
| 403 | `policy_20110` | `Forbidden serp domain`: Google, Bing or YouTube through Datacenter or ISP | Use the `search` skill | No |
| 502 | `client_10120` | `Block direct route`: `-route_err-block` stopped a super-proxy bypass | Expected for search engines, bare IPs and mail domains. Use the right product instead | No |
| 403 | (message) "...blacklist or whitelist settings..." | The zone's allowed or blocked domain list excludes the target | Fix the zone's domain lists | No |
| 429 | `client_10110` | Rate limit on the account. Unfunded accounts are capped at 1,000 requests a minute | Slow down, or add funds | After backoff |
| 429 | (per-IP message) | One proxy IP is overloaded | Rotate across more IPs or sessions | With a new session |
| 502 | `target_40011` | IPv6 proxy, but the target has no IPv6 address | Use an IPv4 zone, or turn IPv4 failover on | No |
| 502 | `No peers available` / `Failed to establish connection with peer` | The pinned peer is gone (`-const`, `-ip-`, or a Residential device went offline) | Drop `-const`, pick another IP, or use a new session | Once, with a new session |
| 502 | `Residential Failed (bad_endpoint)` | The path is disallowed by robots.txt, or is outside the approved KYC use case | Avoid the path, or update the KYC use case | No |

Every other code is in the [full catalog](https://docs.brightdata.com/proxy-networks/errorCatalog.md). Codes are grouped by layer: `client_*` is credentials or account, `policy_*` is a compliance block, `target_*` is the destination.

## Step 3 - the target blocked you (no Bright Data header)

Work down this list and stop at the first change that helps:
1. **Match geography:** set `-country-` to the target's country. City is more precise than state, and state more than country (Residential only).
2. **Look like a browser:** send realistic `User-Agent` and `Accept-Language` headers, keep cookies across a flow, and pace requests with jitter.
3. **Get the session right:** use one sticky `-session-` per user-like flow. For single-URL scraping, rotate often.
4. **Move up a network:** Datacenter, then ISP, then Residential (Residential needs KYC).
5. **Hand it off:** the `fetch` skill (Web Unlocker) handles fingerprints, CAPTCHAs and retries, and the user pays only for successful requests. Offer it; do not switch the user's stack without asking.

Do not loop retries on a 403 or 429 from the target. Three fresh IPs that all fail means one of the changes above is needed.

## TLS and certificate errors

The symptoms: `CERTIFICATE_VERIFY_FAILED`, `self-signed certificate in certificate chain`, `unable to get local issuer certificate`, `ERR_CERT_AUTHORITY_INVALID`.

- **On Residential:** the account is not KYC-verified, so HTTPS is intercepted. KYC-verified accounts need no certificate. Fix the access (KYC, or use ISP or Datacenter); do not turn off verification by default.
- **On Datacenter or ISP:** the proxy uses normal public certificates. The cause is local: a corporate TLS-inspecting proxy, a wrong system clock, or an outdated CA store.
- **Native Web Unlocker or SERP access, or a legacy setup that loads a Bright Data CA:** use `brightdata_root_ca_44445.crt` from `https://brightdata.com/static/brightdata_proxy_ca.zip`, with port `44445`. Certificates for ports `22225` and `33335` (including `brightdata_root_ca_33335.crt` and any file bundled before July 2026) expired on September 25, 2026. A TLS error on those ports means the expired certificate is in play. Move to 44445 with the new file. Load the file in code (`verify=`, `--cacert`, `NODE_EXTRA_CA_CERTS`). Install it in the system store only for tools that cannot load a file.
- **Windows curl** errors `CRYPT_E_REVOCATION_OFFLINE` or `CERT_TRUST_REVOCATION_STATUS_UNKNOWN` on 44445: add `--ssl-revoke-best-effort`.
- Turning off verification (`-k`, `verify=False`, `rejectUnauthorized: false`) is acceptable only for a throwaway test the user asks for. Never put it in code that ships.

## Connection-level failures

- **Connection refused or timeout to the gateway:** a firewall is blocking outbound port 44445 or 22228, or the code still uses an old port. Test with `curl -v --connect-timeout 5 https://brd.superproxy.io:44445`.
- **`Could not resolve proxy: brd.superproxy.io`:** the client is connecting over IPv6. Force IPv4.
- **`Client disconnect` in Bright Data logs:** the client timed out or cancelled first. Raise the client timeout before blaming the proxy.
- **Wrong location reported:** check with `https://geo.brdtest.com/mygeo.json`, not a third-party checker. If `x-brd-ip` reads `superproxy bypass`, the request never left through a peer. On Residential without `-country-`, any country is normal. If ZIP or ASN is ignored, the exit was an IPv6 peer from a Mega Pool zone (`ip_version: 6` in the geo response). If a CDN serves the wrong region, add `-dns-remote`.
