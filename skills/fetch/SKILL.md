---
name: fetch
description: 'Returns the content of one or more known URLs as markdown or HTML through the Bright Data Fetch API. Use when the user wants a page read: "get me this page", read this article, this page as markdown, save the HTML, or page text for a RAG index or model context. Also when a plain fetch of a URL came back blocked: a 403, a CAPTCHA, a bot wall, or an empty body. Not records from a site (use scrape), and not a search query with no URL (use search).'
---

# Fetch

One or more URLs in, each page out.

**Bright Data MCP connected:** call `web_fetch` with the URL. For several URLs, call `scrape_batch`.

**No MCP:** run

```
bdata pipelines run gd_m6gjtfmeh43we6cqc collect_by_url <url> [<url> ...]
```

Each result has the page as `markdown` and `page_html`, plus `html2text` (plain text only) and `page_title`.

**Auth error or CLI missing:** see the `agent-onboarding` skill.
