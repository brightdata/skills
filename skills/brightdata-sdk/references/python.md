# Bright Data Python SDK

Answers the question "how do I call Bright Data from Python code the user keeps?"

## Contents

- [The package](#the-package)
- [The client](#the-client)
- [The key](#the-key)
- [Core methods](#core-methods)
- [A runnable example](#a-runnable-example)
- [Scraper Studio](#scraper-studio)
- [Gotchas](#gotchas)

## The package

`brightdata-sdk` on PyPI, for Python 3.9 or newer. Source at github.com/brightdata/sdk-python. Docs at https://docs.brightdata.com/api-reference/SDK. The distribution name is `brightdata-sdk` but the import name is `brightdata`. Do not install `brightdata`: that is a different package.

```bash
pip install brightdata-sdk
```

## The client

Async is the primary client. A synchronous wrapper ships alongside it for scripts that have no event loop.

```python
from brightdata import BrightDataClient      # async
from brightdata import SyncBrightDataClient  # sync
```

Both are context managers and both must be entered (`async with BrightDataClient() as c:`, or `with SyncBrightDataClient() as c:`). A bare client fails: the flat methods such as `scrape_url` raise `RuntimeError: BrightDataClient not initialized`, and the platform scrapers such as `scrape.amazon.products` raise `RuntimeError: Engine must be used as async context manager`.

## The key

Credentials belong to `agent-onboarding`. See its `references/auth.md` for paths and refused calls. The constructor argument is `token`. Leave it out and let the environment supply the key. Resolution order:

1. the explicit `token=` argument
2. `BRIGHTDATA_API_TOKEN`, then `BRIGHTDATA_API_KEY`
3. the credentials stored by the Bright Data CLI at login

`python-dotenv` is a dependency of the package, and `load_dotenv()` runs when `brightdata` is imported. It searches for `.env` upward from the installed `brightdata` package folder, not from the working directory, so a project `.env` is found only when the virtualenv lives inside the project (for example `./.venv`). Otherwise call `load_dotenv()` in your own entry file before creating the client. Never pass a literal key in source.

## Core methods

```python
await client.scrape_url(url, zone=None, country="", response_format="raw",
                        method="GET", timeout=None, mode="sync",
                        poll_interval=2, poll_timeout=30)
await client.search.google(query, location=None, language="en", device="desktop",
                           num_results=10, zone=None, **kwargs)
await client.search.bing(...)    # same shape, no device argument
await client.search.yandex(...)  # no device argument, language defaults to "ru"
```

`url` and `query` each accept a single string or a list. `ScrapeResult` carries `.success`, `.status`, `.data`, `.cost` and `.error`. `SearchResult` carries `.success`, `.data`, `.cost`, `.error`, `.raw_html`, `.query`, `.total_found`, `.page` and `.results_per_page`, and it has no `.status`. Check `.success` before touching `.data` on either one.

Google and Bing parse into `.data`. Yandex has no parsed format: the result arrives in `.raw_html` with `.data` empty, so parse the HTML yourself.

Also present: `client.discover()` for AI web search, `client.crawler.trigger()` and `.download()`, `client.datasets.<name>`, `client.scrape.<platform>` for the per-platform scrapers, and `client.browser.get_connect_url()`.

Zones default to `sdk_unlocker` and `sdk_serp`, and with `auto_create_zones=True` (the default) the client creates them as soon as it opens, before the first request. To use the account's own zones instead: `BrightDataClient(auto_create_zones=False, web_unlocker_zone="<unlocker zone>", serp_zone="<serp zone>")`, with the names from `bdata zones --json`.

## A runnable example

```python
"""Fetch a page and a SERP. The key comes from the environment or the Bright Data CLI login, never from source."""

import asyncio

from brightdata import BrightDataClient


async def main() -> None:
    # `async with` is required. A bare client has no HTTP session yet.
    async with BrightDataClient() as client:
        page = await client.scrape_url("https://example.com", country="us")
        if not page.success:
            raise RuntimeError(f"scrape failed: {page.error}")
        print(page.status, len(page.data or ""))

        serp = await client.search.google("bright data python sdk", num_results=10)
        for row in serp.data or []:
            print(row)


if __name__ == "__main__":
    asyncio.run(main())
```

For a plain script with no event loop, swap in `SyncBrightDataClient`, drop every `await` and `asyncio`, and turn `async with` into `with`.

## Scraper Studio

`client.scraper_studio` has `run`, `trigger`, `status` and `fetch` for running custom collectors built in Scraper Studio:

```python
await client.scraper_studio.run(collector, input, timeout=180, poll_interval=10)
```

`collector` is a collector id such as `"c_abc123"`, and `input` is one dict or a list of dicts. A list is triggered one entry at a time and the records are concatenated. `timeout` and `poll_interval` are in seconds. `trigger()` returns a `ScraperStudioJob` for manual polling.

## Gotchas

- Requests time out after the client's `timeout`, 30 seconds by default. A slow page needs `BrightDataClient(timeout=120)`: set the timeout on the client, because the `timeout=` argument on `scrape_url` does not change the request timeout.
- `mode="async"` is for batches and background work, not speed: the package README says Web Unlocker async mode typically takes about 2 minutes, and recommends the default sync mode for a single URL.
- `scrape_url` defaults to `poll_timeout=30`, which is shorter than that. Pass `poll_timeout=180` or more whenever you use `mode="async"`.
- `.data` is `None` on failure, so guard it.
