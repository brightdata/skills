# Bright Data Node.js SDK

Answers the question "how do I call Bright Data from Node.js code the user keeps?"

## Contents

- [The package](#the-package)
- [The client](#the-client)
- [The key](#the-key)
- [Core methods](#core-methods)
- [A runnable example](#a-runnable-example)
- [Scraper Studio](#scraper-studio)
- [Gotchas](#gotchas)

## The package

`@brightdata/sdk` on npm. Requires Node 20 or newer. Source at github.com/brightdata/sdk-js. Docs at https://docs.brightdata.com/api-reference/SDK-JS.

```bash
npm install @brightdata/sdk
```

It ships ESM and CommonJS builds plus TypeScript declarations, so `import` and `require` both work. It is a backend package with no browser build.

## The client

The exported class name is lowercase.

```javascript
import { bdclient } from '@brightdata/sdk';
const client = new bdclient();
```

Close the client with `await client.close()`. The client also implements `Symbol.asyncDispose`, so `await using client = new bdclient()` closes it when the scope ends. A client left open prints a `[brightdata-sdk] ... Transport(s) were not closed` warning when the process exits.

## The key

Credentials belong to `agent-onboarding`. See its `references/auth.md` for paths and refused calls. The constructor argument is `apiKey`. Leave it out and let the environment supply the key. Resolution order:

1. the `apiKey` option
2. `BRIGHTDATA_API_TOKEN`, then `BRIGHTDATA_API_KEY`
3. the credentials stored by the Bright Data CLI at login
4. otherwise an `AuthenticationError`

**Option names are camelCase.** The options schema accepts `apiKey`, `webUnlockerZone`, `serpZone`, `logLevel`, `verbose`, `structuredLogging`, `autoCreateZones`, `rateLimit`, `ratePeriod`, `timeout`, `browserUsername`, `browserPassword`, `browserHost` and `browserPort`. The package's own doc comment shows snake_case names such as `api_token` and `log_level`; do not use them, because an unknown key is dropped without a warning.

Other environment variables the client reads: `BRIGHTDATA_WEB_UNLOCKER_ZONE`, `BRIGHTDATA_SERP_ZONE`, `BRIGHTDATA_BROWSERAPI_USERNAME`, `BRIGHTDATA_BROWSERAPI_PASSWORD` and `BRIGHTDATA_VERBOSE`.

## Core methods

```typescript
scrapeUrl(url: string,   opts?: ScrapeJSONOptions): Promise<SingleJSONResponse>
scrapeUrl(url: string,   opts?: ScrapeOptions):     Promise<SingleRawResponse>
scrapeUrl(url: string[], opts?: ScrapeJSONOptions): Promise<BatchJSONResponse>
scrapeUrl(url: string[], opts?: ScrapeOptions):     Promise<BatchRawResponse>
search.google(query, options?)   // also .bing and .yandex
```

No `format` means raw, and raw resolves to a plain string. `format: 'json'` resolves to `{ status_code, headers, body }`. Pass an array of URLs or queries and the result is an array whose entries are either the value or a `BRDError`, so check each entry.

In TypeScript a bare `scrapeUrl(url)` with no options is typed as `SingleJSONResponse` even though the call returns a string at run time, so pass at least `{ format: 'raw' }` when the inferred type has to be right. `search.google(query)` does not have this problem.

`dataFormat` accepts `'html'`, `'markdown'`, `'md'` and `'screenshot'`. Other options are `country`, `method` and `zone`.

Search takes those plus `numResults` (1 to 100, default 10), `language` (a 2 to 5 character code) and `start` (result offset, default 0).

`client.scrape` is a per platform router, separate from `scrapeUrl`. It carries `amazon`, `linkedin`, `instagram`, `facebook`, `tiktok`, `youtube`, `reddit`, `pinterest`, `perplexity`, `digikey`, `chatGPT` and `snapshot`. Watch the capitals on `chatGPT`.

`discover(query, opts?)` polls until the result is ready. `discoverTrigger(query, opts?)` returns a `DiscoverJob` instead, which you drive with `job.wait({ timeout })` and then `job.fetch()`. Also on the client: `crawler`, `datasets`, `browser`, `saveResults()` and `listZones()`.

## A runnable example

```javascript
// Fetch a page and a SERP. The key comes from the environment or the Bright Data CLI login, never from source.
import { bdclient } from '@brightdata/sdk';

const client = new bdclient();

try {
  // No format means raw mode, and raw mode resolves to a plain string.
  const html = await client.scrapeUrl('https://example.com', { country: 'us' });
  console.log(html.length);

  const markdown = await client.scrapeUrl('https://example.com', {
    dataFormat: 'markdown',
  });
  console.log(markdown.slice(0, 200));

  const serp = await client.search.google('bright data node sdk', { format: 'json' });
  console.log(serp.status_code, serp.body.slice(0, 200));
} finally {
  await client.close();
}
```

Top level `await` needs ESM, so use a `.mjs` file or set `"type": "module"`. In CommonJS use `const { bdclient } = require('@brightdata/sdk')` and wrap the body in an async function.

## Scraper Studio

`client.scraperStudio` triggers custom scrapers built in Scraper Studio and fetches their results:

```typescript
run(collector: string, options: { input, timeout?, pollInterval? }): Promise<RunResult[]>
trigger(collector: string, input: Record<string, unknown>): Promise<ScraperStudioJob>
status(jobId: string): Promise<JobStatus>
fetch(responseId: string): Promise<unknown[]>
```

`collector` is a collector id such as `'c_abc123'`. For `run`, `input` is one object or an array of them, `timeout` defaults to 500000 ms and `pollInterval` to 10000 ms.

## Gotchas

- Zones default to `sdk_unlocker` and `sdk_serp`, and `autoCreateZones` defaults to true, so the first `scrapeUrl` or `search` call that uses a zone checks for it and creates it when missing; constructing the client does not. To use the account's own zones instead: `new bdclient({ autoCreateZones: false, webUnlockerZone: '<unlocker zone>', serpZone: '<serp zone>' })`, with the names from `bdata zones --json`.
- A batch call resolves rather than rejects on partial failure. Entries can be `BRDError`.
