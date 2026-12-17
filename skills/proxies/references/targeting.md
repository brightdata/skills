# Bright Data proxies - username options, headers and session rules

Answers the question "which suffix gives me this location, this session behavior or this exact IP, and does my network honor it".

The base username is `brd-customer-<CUSTOMER_ID>-zone-<ZONE>`. Each option adds `-<name>-<value>` to it. Options are part of the username, never query-string parameters on the proxy URL.

## IP types

| Type | Datacenter | ISP | Residential | Billed | Pick when |
|---|---|---|---|---|---|
| Shared pool, rotating | ~40,000 IPs | ~10,000 IPs | IPv4, IPv6, or IPv4+IPv6 ("Mega Pool") | Per GB | Many requests, any IP will do |
| Shared fixed IPs ("shared unlimited") | Yes | Yes | - | Per IP | A fixed set of IPs; sharing it with others is fine |
| Dedicated | Yes | Yes | Dedicated gIPs | Per IP on Datacenter and ISP | You want an IP reputation you control, or fixed IPs a partner can allowlist |

- **Dedicated Residential IPs are exclusive only toward the domains listed in the zone.** Requests to any other domain leave through Bright Data's datacenter-hosted proxies.
- **Changing the country** of a fixed-IP zone replaces its IPs and is charged as a refresh.

## Location

| Username | Header | Networks | Rules | Example suffix |
|---|---|---|---|---|
| `-country-<cc>` | `brd-exit-country` | All | Two-letter ISO code, lowercase. `eu` means one randomly chosen EU member country | `-country-de` |
| `-state-<code>` | `brd-exit-state` | Residential | Country is required. US uses two-letter codes; other countries use their own codes | `-country-us-state-ny`, `-country-gb-state-eng`, `-country-jp-state-47` |
| `-city-<name>` | `brd-exit-city` | Residential | Country is required. No spaces | `-country-us-city-sanfrancisco` |
| `-zip-<nnnnn>` | `brd-exit-zipcode` | Residential | US only, 5 digits | `-country-us-city-memphis-zip-38103` |
| `-asn-<n>` | `brd-exit-asn` | Residential | ASN number | `-asn-56386` |
| `-os-<os>` | None | Residential | `windows`, `macos` or `android` | `-os-windows` |

- **Precedence:** a `brd-exit-*` header beats the matching username option, and the username option beats the zone's default countries. Headers help when the username is fixed in config. On HTTPS targets they must go on the proxy (CONNECT) request (`curl --proxy-header`), which many HTTP libraries cannot set, so use the username form by default.
- **Datacenter and ISP honor country only.** Any other location option is rejected with `407 Request parameters '...' do not match zone permissions`, not ignored.
- **Fixed-IP zones** (Datacenter/ISP shared unlimited or dedicated): `-country-` picks only among the zone's allocated IPs. A country with no allocated IP returns `400 client_10062 No IPs in selected country`. Shared pay-per-GB pools draw from the whole pool.
- **Residential without a country** exits anywhere in the world. Set `-country-` unless the user wants global spread.
- **Mega Pool (`plan.dualip: 1`):** each request may get an IPv4 or an IPv6 peer, and IPv6 peers ignore `-zip-`, `-asn-` and `-os-`. ZIP, ASN and OS targeting are reliable only on an IPv4-only Residential zone.
- **Zone defaults:** a shared zone can be limited to default countries in the Control Panel. When no peer exists in that country, the request fails instead of falling back to another country.
- **One zone per geography:** for Residential, the docs advise a separate zone for each location you target.

## Sessions and rotation

| Username | Effect |
|---|---|
| None | Shared pools give each request a random IP. At a high request rate, IPs can repeat |
| `-session-<id>` | Every request with the same ID uses the same IP. A new ID gets a new IP. The ID is letters and digits only: a `-` in the ID returns `407 client_10001`. The documented prefix `glob_` is also allowed. Check stickiness with the `x-brd-ip` response header |
| `-session-<id>-const` | Holds the same peer. When that peer is gone, the request returns `502` instead of quietly moving to another IP. Works only together with `-session-` |
| `-session-glob_<id>` | Global session: ignores the client's source IP, so several client machines can share one session |
| `-ip-<a.b.c.d>` | Pins the request to one IP allocated to the zone. Zones with allocated IPs only. List them with `GET /zone/ips?zone=<ZONE>` (Datacenter/ISP) or in the zone's Overview tab |
| `-gip-<name>` | Pins the request to one gIP (a group of 6 to 90 IPs with the same attributes). Dedicated Residential only. List gIPs with `GET /zone/route_vips?zone=<ZONE>` |

**A session loses its IP when:**
- It sits idle past the network's limit: Datacenter 1 minute, Residential 5 minutes, ISP 7 minutes. To keep it longer, send a small request (for example `/favicon.ico`) more often than that.
- Any other username option differs between two requests.
- The calling machine's region changes between AMER, EMEA and APAC (unless the ID uses `glob_`).
- The peer goes offline. Residential peers are real devices: the first request gets `502 No peers available`, and the next one gets a new peer with the same session ID.

**Rotation patterns:**
- **Fresh IP per request:** no session, or a new random ID per request.
- **One IP per logical user or task:** create the ID once per task, reuse it for every request in the task, and drop it when the task ends.
- **Cycling through a fixed-IP zone:** a different session ID per request walks through the allocated IPs. `-ip-` gives exact control.
- A 429 that names an IP means that one IP is overloaded. Spread the load over more IPs instead of retrying the same one.

## Routing and DNS

| Username | Effect |
|---|---|
| `-dns-remote` | Resolves DNS near the peer (on a Bright Data server in the peer's country, or on the peer itself). Use it when the target's CDN routes by location. Slower |
| `-dns-local` | Resolves DNS on the super proxy |
| `-c_tag-<value>` | Echoed back in the `x-brd-c_tag` response header. Use it to match responses to requests at scale |
| `-direct` | Sends the request from the super proxy instead of a peer. Rarely needed |
| `-route_err-block` | Fails the request instead of letting Bright Data send it from the super proxy (a "super-proxy bypass") |
| `-route_err-pass_dyn` | Allows that fallback |

A super-proxy bypass is marked in the response headers: `x-brd-ip: superproxy bypass` (older docs show `x-luminati-ip`). With `-route_err-block`, the request fails with `502 client_10120` instead. A bypass happens when:
- the target is a search engine on Residential;
- the target is a bare IP address rather than a domain;
- the target is a mail domain;
- the target is a third-party IP checker.

## Target ports and protocols

- HTTP and HTTPS on ports 80 and 443 work on every network. SOCKS5 runs on gateway port `22228`, on every network.
- Datacenter and ISP: every target port above 1024.
- Residential: 80 and 443, plus 8080, 8443, 5678, 1962, 2000, 4443, 4433, 4430, 4444 and 1969. Any other port needs a compliance request.
- SMTP and mail sending are blocked.
- HTTP/3 is offered to selected customers only.

## IPv6 (Residential only)

- Zone types: IPv6 only, or IPv4+IPv6 ("Mega Pool"). Same host, port and credentials as IPv4. Charged at the IPv4 rate.
- On IPv6 peers, `gip`, `asn`, `zip`, `ip` and `os` are ignored, not rejected. This includes the IPv6 half of a Mega Pool zone.
- When a target publishes no IPv6 address, the request fails over to IPv4 by default. With failover off, it returns 502 `target_40011`.
- The client still connects to the gateway over IPv4.
