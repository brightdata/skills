# Answer engines - what ChatGPT, Gemini and Google AI Mode say

A prompt goes in and one written answer comes back with its citations. Each engine is its own pre-built scraper, so each runs as a Web Scraper API job. The trigger, poll, download mechanics live in the `scrape` skill's `references/web-scraper-api.md`.

## What exists

| Engine | dataset_id | `url` to send | Required | Optional |
|---|---|---|---|---|
| ChatGPT | `gd_m7aof0k82r803d5bjm` | `https://chatgpt.com/` | `url`, `prompt` | `country`, `index`, `require_sources`, `additional_prompt`, `web_search`, `geolocation` |
| Google AI Mode | `gd_mcswdt6z2elth3zqr2` | `https://google.com/aimode` | `url`, `prompt` | `index`, `country`, `hl` |
| Gemini | `gd_mbz66arm2mf9cu856y` | `https://gemini.google.com/` | `url`, `prompt` | `country`, `index` |

Each has one method, `collect_by_url`. The Perplexity and Grok scrapers are currently unavailable (docs.brightdata.com/products/scrapers/chatgpt/introduction); do not offer them.

Look an engine up for free with `bdata pipelines search "<engine name>"`, and read its inputs, outputs and an example input with `bdata pipelines info <gd_ id> collect_by_url`. Never guess an id from a name.

## ChatGPT inputs

| Input | Required | Meaning |
|---|---|---|
| `url` | yes | must be `https://chatgpt.com/` |
| `prompt` | yes | the question, up to 4,096 characters |
| `country` | no | country to search from |
| `index` | no | your own tracking id for the request |
| `require_sources` | no | `true` returns an error instead of the record when the answer has no sources |
| `additional_prompt` | no | a follow-up sent after the first answer |
| `web_search` | no | `true` (default) allows a live web search, `false` forbids it. Read `web_search_triggered` in the output to know whether one ran |

Gemini decides on its own whether to search the web.

Each engine ships in a limited set of countries. The lists are CSV files at github.com/brightdata/answer-engines-country-codes, one per engine.

## How to call one

```
POST https://api.brightdata.com/datasets/v3/trigger?dataset_id=<id>&include_errors=true
     Authorization: Bearer $BRIGHTDATA_API_KEY
     Content-Type: application/json
     [{"url":"https://chatgpt.com/","prompt":"what is the best crm for startups"}]
```

Then poll and download, as in `google-scrapers.md`. From the CLI:

```
bdata pipelines run <dataset_id> collect_by_url --url https://chatgpt.com/ --prompt "<question>"
```

Useful ChatGPT output fields: `answer_text`, `model`, `web_search_triggered`, `citations` (title, url and position), `search_sources` and `prompt_sent_at`.

The `@brightdata/sdk` JavaScript client has `client.scrape.chatGPT.search()`. It has no method for Gemini or Google AI Mode, so use REST or the CLI for those.

Tracking answers over time is the same pattern as rank tracking in `serp.md`: the agent writes the schedule.

## AI Overview is not AI Mode

On a plain SERP call the AI answer is the AI Overview block, not AI Mode. The top-100 job's `collapse_aio` input controls that block, see `google-scrapers.md`. For AI Mode itself, use its scraper.
