---
name: fetch
description: 'Use when the user wants one known URL returned as content: "get me this page", read this article, this page as markdown, save the raw HTML, screenshot this page, or page text for a RAG index or model context. Also when a plain fetch of a URL came back blocked or challenged instead of the real page: a 403 or another error status, a CAPTCHA, a bot wall, or an empty body. Wraps Bright Data Web Unlocker, so a blocked page still comes back. Not records or many pages of data from a site (use scrape), not a search query with no URL (use search), not driving a browser with your own Playwright, Puppeteer or Selenium code (use browser), not cost or credits (use billing), not auth or KYC failures (use agent-onboarding).'
---

# Bright Data - Fetch

One URL in, one page out, as markdown, HTML, or a screenshot. Nothing is parsed for you.

Every request is unblocked: IP rotation, browser fingerprints, cookies, CAPTCHA solving and automatic retries, from a country you choose. The CLI has no flag to force JavaScript rendering (a `-f screenshot` is still an image of the rendered page).

## The call

**CLI.** The command is `bdata scrape`, which runs Web Unlocker.

```
bdata scrape https://example.com/article
```

Markdown is the default. `bdata login` tries to create the `cli_unlocker` zone when the account lacks it and, when no default is set, stores it as the zone default, so a fresh login needs no `--zone`. An account set up another way carries its unlocker zone under another name (`agent_unlocker` from agent registration, `mcp_unlocker` from the MCP server): find it by the entry whose `"type"` is `"unblocker"` in `bdata zones --json`, and pass that name with `--zone <name>`, or `BRIGHTDATA_UNLOCKER_ZONE`, or `bdata config set default_zone_unlocker <name>`.

If `bdata` is not recognized, see the `agent-onboarding` skill's Install section.

**REST.** The same request, for any machine with no CLI.

```
POST https://api.brightdata.com/request
     Authorization: Bearer $BRIGHTDATA_API_KEY
     Content-Type: application/json

     {"zone":"cli_unlocker","url":"https://example.com/article",
      "format":"raw","data_format":"markdown"}
```

`cli_unlocker` is the name after `bdata login`. On any other account use the name of your `unblocker` zone, as above.

`format` is the envelope and `data_format` is the page. `"format":"raw"` returns the body itself, `"format":"json"` wraps it with status and headers.

For code the user keeps, the SDK wraps this same call in one line: `const html = await client.scrapeUrl('https://example.com/article')`. The `brightdata-sdk` skill owns that surface. The `scrape` skill's `references/web-unlocker.md` covers the KYC error codes. The full parameter list, including `render`, `country` and `method`, is in Bright Data's Web Unlocker API docs.

## Formats

| Want | CLI | REST body | Note |
|---|---|---|---|
| Markdown (default) | `-f markdown` | `"format":"raw","data_format":"markdown"` | For a model, an index, or a human |
| Raw HTML | `-f html` | `"format":"raw"`, no `data_format` | When the user's own code parses it |
| Screenshot | `-f screenshot` | `"format":"raw","data_format":"screenshot"` | Binary PNG. The CLI writes `screenshot.png` unless `-o <path>` says otherwise |
| Response metadata | `-f json` | `"format":"json"` | Status and headers around the body |

The other flags that exist: `--country <code>`, `--async`, `-o <path>`, `--json`, `--pretty`, `--timing`, and `--mobile`, which has no effect in the current CLI release.

## Example - one blocked article

The ask: *"my script gets a 403 on this URL, I just need the article text"*

1. One URL, and the page itself is the answer. Stay in this skill.
2. The 403 is the reason to be here, not a problem to route around. Unblocking is the product.
3. Text for a human or a model, so markdown, which is already the default.

```
bdata scrape https://www.example-news.com/2026/08/some-article
```

Then state the choice in one line the user can override with one word:

> Fetched the page with Web Unlocker as markdown. Say `fields` if you want the data fields pulled out instead, and I will use a maintained scraper.

## When a fetch is refused

Read the error first. A 403 from the target site is not on this list, because that is the ordinary case this skill exists to solve.

| The message contains | What it means |
|---|---|
| `No Web Unlocker zone specified.` | No zone resolved. Take the name of the `"type":"unblocker"` entry in `bdata zones --json` and pass it as `--zone`, or save it once with `bdata config set default_zone_unlocker <name>`. |
| a zone not found (`zone_not_found`) | The resolved zone does not exist on this account. Fix it the same way. |

Two other refusals belong to the `agent-onboarding` skill: a missing or dead key (`No API key found`, or 401), and a target that needs KYC on the account, such as a path the site's robots.txt disallows. Never send anyone to KYC before a call has actually been refused.

## Handoff boundaries

| The ask | Skill |
|---|---|
| Data fields, or many pages of one site | `scrape` |
| The same site fetched twice with a parser in between | `scrape`, because that is a scraper being written by hand |
| A query with no URL | `search` |
| Their own browser code, pointed at an unblocked browser | `browser` |

A fetch whose real purpose is pulling data fields out of the page is a scrape ask. Hand it over.

When a page needs JavaScript rendering, use the REST call with `"render":"true"`. Never reach for a browser or a proxy because a page returned 403. That is what this one call already handles.
