# Bright Data proxies - wiring the proxy into the client

Answers the question "how do I put a Bright Data proxy under the client the user already has, with real credentials, so the first request works".

Every client needs the same three pieces: `<CUSTOMER_ID>`, `<ZONE>` and the zone `<PASSWORD>`. The proxy is always `brd.superproxy.io:44445` (SOCKS5: `22228`).

## Which zone

Every call sends `Authorization: Bearer <key>` to `https://api.brightdata.com`. None of them sends proxy traffic or costs anything.

| Piece | Read | Take |
|---|---|---|
| `<CUSTOMER_ID>` | `GET /status` | `customer` |
| `<ZONE>` | `GET /zone/get_active_zones` (same as `bdata zones --json`) | `name` of an entry whose `type` is `dc` (Datacenter), `res_static` (ISP) or `res_rotating` (Residential) |
| `<PASSWORD>` | `GET /zone/passwords?zone=<ZONE>` | `passwords[0]` |

For a zone whose `type` is not in that list (dedicated Residential, for example), read `GET /zone?zone=<name>`:
- `plan.type`: `resident` is Residential; `static` is Datacenter, or ISP when `plan.pool_ip_type` is `static_res`.
- `plan.ips_type` (`shared` or `dedicated`) with `plan.ips` (the IP count) means a fixed-IP zone. There, `-country-` can only pick among the IPs the zone holds.
- `plan.dualip: 1` on Residential means the IPv4+IPv6 Mega Pool, where IPv6 peers ignore ZIP, ASN and OS targeting.

## Two designs - default to A

| | A. Credentials in a secret | B. Looked up at run time |
|---|---|---|
| The script reads | `BRD_PROXY_USER` and `BRD_PROXY_PASS` (names are the project's choice; no Bright Data tool reads them) | `BRIGHTDATA_API_KEY`, then `GET /status` and `GET /zone/passwords` |
| Exposed to the script | The zone password only | The account API key |
| Pick when | Servers, CI, containers, scrapers that run unattended. Most proxy code | Developer laptops already logged in, where zones or passwords change often |

In A, the agent fills the secret itself from the reads, piping the value straight into the secrets store without printing it. A local `.env` is the last resort: it must be git-ignored and readable only by the user, and the user must be told the password is on disk in plaintext.

Build the username from the base plus options, and percent-encode the password when it goes into a URL.

## Python - requests

```python
import os, secrets, requests
from urllib.parse import quote

BASE_USER = os.environ["BRD_PROXY_USER"]          # brd-customer-<id>-zone-<zone>
PASSWORD = quote(os.environ["BRD_PROXY_PASS"], safe="")
GATEWAY = "brd.superproxy.io:44445"

def proxies(country=None, session=None):
    user = BASE_USER
    if country:
        user += f"-country-{country}"
    if session:
        user += f"-session-{session}"
    url = f"http://{user}:{PASSWORD}@{GATEWAY}"
    return {"http": url, "https": url}

r = requests.get("https://geo.brdtest.com/mygeo.json",
                 proxies=proxies(country="us"), timeout=30)
print(r.json())

# Sticky: one ID per task, reused for every request in it
sid = secrets.token_hex(8)                         # hex = letters and digits only
s = requests.Session()
s.proxies = proxies(country="us", session=sid)
```

Design B, the run-time lookup (Python 3.9+):

```python
def proxy_creds(zone: str) -> tuple[str, str]:
    h = {"Authorization": f"Bearer {os.environ['BRIGHTDATA_API_KEY']}"}
    api = "https://api.brightdata.com"
    customer = requests.get(f"{api}/status", headers=h, timeout=15).json()["customer"]
    pw = requests.get(f"{api}/zone/passwords", params={"zone": zone},
                      headers=h, timeout=15).json()["passwords"][0]
    return f"brd-customer-{customer}-zone-{zone}", pw
```

## Python - httpx

```python
import httpx
url = f"http://{BASE_USER}-country-us:{PASSWORD}@brd.superproxy.io:44445"
with httpx.Client(proxy=url, timeout=30) as c:          # httpx >= 0.26 takes proxy=
    print(c.get("https://geo.brdtest.com/mygeo.json").json())
# async: httpx.AsyncClient(proxy=url)
```

## Python - aiohttp

Put the credentials in the proxy URL. `BasicAuth` and `proxy_auth=` are deprecated as of aiohttp 3.14.

```python
import aiohttp
url = f"http://{BASE_USER}-country-us:{PASSWORD}@brd.superproxy.io:44445"
async with aiohttp.ClientSession(timeout=aiohttp.ClientTimeout(total=30)) as s:
    async with s.get("https://geo.brdtest.com/mygeo.json", proxy=url) as r:
        print(await r.json())
```

## Python - Scrapy

Set the proxy per request. The built-in `HttpProxyMiddleware` reads the credentials from the URL:

```python
yield scrapy.Request(url, meta={"proxy": f"http://{user}:{PASSWORD}@brd.superproxy.io:44445"})
```

Give each request its own `user` (for example, a new `-session-` per request) to control rotation.

## Node - fetch with undici

```js
import { fetch, ProxyAgent } from 'undici';

const user = `${process.env.BRD_PROXY_USER}-country-us`;
const pass = encodeURIComponent(process.env.BRD_PROXY_PASS);
const dispatcher = new ProxyAgent(`http://${user}:${pass}@brd.superproxy.io:44445`);

const res = await fetch('https://geo.brdtest.com/mygeo.json', { dispatcher });
console.log(await res.json());
```

## Node - axios

```js
import axios from 'axios';
import { HttpsProxyAgent } from 'https-proxy-agent';

const agent = new HttpsProxyAgent(`http://${user}:${pass}@brd.superproxy.io:44445`);
const { data } = await axios.get('https://geo.brdtest.com/mygeo.json', {
  httpAgent: agent, httpsAgent: agent, proxy: false,   // proxy:false stops axios's own proxy handling
});
```

## Playwright

```js
const browser = await chromium.launch({
  proxy: { server: 'http://brd.superproxy.io:44445',
           username: `${process.env.BRD_PROXY_USER}-country-us`,
           password: process.env.BRD_PROXY_PASS },
});
```

For a separate IP per task, pass `proxy` to `browser.newContext()` with a different `-session-` in each username. Python uses the same keys.

## Puppeteer

```js
const browser = await puppeteer.launch({ args: ['--proxy-server=http://brd.superproxy.io:44445'] });
const page = await browser.newPage();
await page.authenticate({ username: `${process.env.BRD_PROXY_USER}-country-us`,
                          password: process.env.BRD_PROXY_PASS });
```

## Selenium, and tools that accept only IP:PORT

Chrome's `--proxy-server` flag takes no credentials. Run Bright Data Proxy Manager (open source, [quickstart](https://docs.brightdata.com/products/proxy-manager/quickstart.md)) on the machine. It exposes a local port without authentication that forwards to the zone. Point `--proxy-server` (or the tool's IP:PORT field) at that port. If the user already loads Chrome with a proxy-auth extension, keep it and change only the host, port and credentials.

## Generic clients

Most CLIs and SDKs (curl, wget, pip, git, Go's `net/http`, Java with system properties) read the standard variables:

```bash
export HTTPS_PROXY="http://$BRD_PROXY_USER:$BRD_PROXY_PASS_URLENCODED@brd.superproxy.io:44445"
export HTTP_PROXY="$HTTPS_PROXY"
```

Exclude `api.brightdata.com` with `NO_PROXY` when the same process also calls the Bright Data API.

## SOCKS5

Use `socks5h://` so DNS resolves on the proxy side, not locally:

```bash
curl -x "socks5h://brd.superproxy.io:22228" --proxy-user "$BRD_PROXY_USER:$BRD_PROXY_PASS" https://geo.brdtest.com/mygeo.json
```

Python requests needs `pip install "requests[socks]"`, then `proxies={"https": "socks5h://user:pass@brd.superproxy.io:22228"}`.

## Agent browsers (Browserbase, Kernel, Steel, Browser Use)

These products take an external proxy in their session settings. Use an ISP zone with country targeting. Each vendor's exact fields are in [ISP proxies for agent browsers](https://docs.brightdata.com/products/isp/agent-browsers.md). Use a new session ID per agent task, and only on sites that allow automated agents.

## Rotation and retries

```python
import secrets, requests

RETRY_STATUSES = {403, 429, 502, 503}

def get_with_rotation(url, country=None, max_tries=3):
    for _ in range(max_tries):
        sid = secrets.token_hex(8)
        try:
            r = requests.get(url, proxies=proxies(country, sid), timeout=30)
        except requests.exceptions.ProxyError:
            continue                                     # refused at CONNECT; new session once more, then diagnose
        code = r.headers.get("x-brd-err-code", "")
        if code.startswith(("client_", "policy_")):
            raise RuntimeError(f"Bright Data refused: {code}")   # 407/402/policy: retrying will not help
        if r.status_code not in RETRY_STATUSES:
            return r
    raise RuntimeError("blocked after 3 fresh IPs: change headers, rate or network")
```

- Keep retries bounded. A target block that survives 3 fresh IPs is a signal to change something (headers, rate, network, or the `fetch` skill), not to retry harder.
- Set a timeout on every request. Residential is slower than Datacenter and ISP.
- Concurrency: Bright Data sets no global rate limit, but an unfunded account is capped at 1,000 requests per minute, and one IP that is overloaded returns 429. Spread the load across sessions.
