---
name: scrape
description: 'Use when the user wants to scrape or extract structured data from any site: profiles, posts, products, reviews, prices, followers, job or property listings. Also for building a scraper, crawling a site for data, discovery by keyword or category, asks that say "data fields" or "recurring", or that name a dataset_id, snapshot_id, Web Scraper API, or Scraper Studio. Not the page itself (use fetch), not a search query (use search), not cost or credits (use billing).'
---

# Bright Data - Scrape

Run the gates below to pick the product yourself - never ask the user which. State the pick in one line, and one word from the user overrides it.

## The gates - run in order, first yes wins

| Check | If yes |
|---|---|
| **The marketplace check - already collected.** All three at once: a huge generic corpus, needed once, and a few months old is fine. Anything less falls through to gate 1. | Tell the user that Bright Data may already sell this as a ready dataset, and point them to brightdata.com/cp/datasets/browse. A person buys it, never the agent. |
| **Gate 1 - library.** A ready scraper already returns these fields. Popular platforms resolve from the bundled top-25 table with zero API calls, and an unlisted site goes to the live catalogue. The input is not always a URL: methods also take usernames, hashtags, keywords, locations and more. | **Web Scraper API.** |
| **Gate 2 - build it.** No ready scraper covers these fields, and any one of these: many pages share one layout, the job will run again, or the data only appears after browser actions (typing, scrolling, waiting, CAPTCHA) and the user has no Playwright, Puppeteer or Selenium setup. | **Scraper Studio.** |
| **Fall-through.** One-time job, no ready scraper, and the pages share no layout. | Back to `fetch` (Web Unlocker), and the user owns the parser. |

Many pages means many URLs. One page holding many items is still one page, and with no ready scraper and no recurrence it falls through to fetch.

**Gate 1 in practice.** Open [references/web-scraper-api.md](references/web-scraper-api.md) and check its top-25 table first. When nothing matches, search the live catalogue: `bdata pipelines search "<site or data type>"` finds the scraper, `bdata pipelines info <gd_ id>` lists its methods, and `bdata pipelines info <gd_ id> <method>` prints that method's input and output fields. These are free reads that trigger no job. Look up an id the user handed over the same way before triggering it. Then run it: `bdata pipelines run <dataset_id> <method> "<url>"`. Add `--async` to get the snapshot id back at once, then `bdata pipelines status <snapshot_id> --wait` and `bdata pipelines results <snapshot_id>`. One URL can return many records (a profile's posts, a product's reviews), each one billed. `--limit-per-input <n>` caps records on `discover_by_*` methods only, so check the record count of the first run. For a daily run the agent writes a cron job or a GitHub Actions workflow in the user's project.

**When the user has no URLs.** Many ready scrapers take a discovery input instead: a keyword, a category URL, a best-sellers URL, a location. Read the scraper's methods with `bdata pipelines info <gd_ id>` before assuming it needs a URL. Sites with no ready scraper go to Scraper Studio.

**Gate 2 in practice.** Scraper Studio has a built-in scheduler (hourly, daily, weekly, or custom). A broken scraper is fixed with a prompt, and the fix waits for approval (`scraper heal` and `scraper approve` in the CLI). It also handles multi-page jobs, and it does the browser work for you. For an urgent ask on a collector that already exists, `bdata scraper run <collector_id> <url> --sync` returns data in one call, single URL only, server-side cap of 25 to 50 seconds. If it times out it prints a `response_id`: poll `GET /dca/get_result?response_id=` with it rather than re-running, which starts a second run. For many URLs at once drop `--sync`: `--urls a,b,c` or `--input-file urls.txt` sends one batch through `/dca/trigger`.

## The boundaries

Instagram is a ready scraper like any other: `bdata pipelines search instagram` lists its scrapers and ids. Pages themselves belong to `fetch`: markdown, HTML, a screenshot, "for my RAG", or an explicit hurry word ("now", "quick", "ASAP") on a one-off pull. A single URL is not a hurry word, and a live chat is not a hurry word. Anything starting from a search query belongs to `search`. A user who already drives a browser with Playwright, Puppeteer, Selenium or a computer-use model belongs to the `browser` skill. A user with no such setup stays here, and Studio does the browser work.

## The two override words

- **fields** (or "records") - forces structured data fields. Run gate 1, then gate 2.
- **recurring** - puts the job on a schedule. It does not skip the gates. With a ready scraper the product stays Web Scraper API and the agent writes the cron. With no ready scraper, "runs again" is what sends the job to Studio.

## Web Scraper API is asynchronous by default

Trigger, poll, download. A synchronous `POST /datasets/v3/scrape` exists for a single input, but past one minute it also hands back a `snapshot_id`, so never promise an instant answer. `bdata pipelines run` does the polling, so the command looks synchronous, but the job underneath still takes its time.

## Example - one TikTok profile

The ask: *"get me the follower count and bio for tiktok.com/@nasa"*

1. Fields, not the page. Stay in this skill.
2. One specific input, not a generic corpus. No Marketplace.
3. The top-25 table has TikTok profiles (`gd_l1villgoiiidt09ci`). Gate 1 wins. One URL still gets the library check.

```
bdata pipelines run gd_l1villgoiiidt09ci collect_by_url https://www.tiktok.com/@nasa
```

Then state the choice in one line while the job runs:

> Using the maintained TikTok profiles scraper. It runs as a job, so this is not instant. Say `recurring` to put it on a schedule.

When the records come back, check they describe the entity the user meant before reporting them.

## Read next

- **Before the first Web Scraper API call:** [references/web-scraper-api.md](references/web-scraper-api.md) - the top-25 table with each scraper's discovery doors, the Facebook name trap, and the REST calls.
- **When gate 2 fires and you are about to build a scraper:** [references/scraper-studio.md](references/scraper-studio.md) - the four CLI commands, the create-then-run split, and the approval gate on a heal.
- **When every gate has said no and the data job has to fetch raw pages itself:** [references/web-unlocker.md](references/web-unlocker.md) - the one-POST request shape, the four refusal codes, and the signal that means go back to gate 2.
- **The moment a trigger hands back an id instead of data:** [references/snapshots-and-jobs.md](references/snapshots-and-jobs.md) - which endpoints match which id, and the delivery settings the agent never configures.
- **When a call is refused for auth, KYC or a missing zone:** the `agent-onboarding` skill.

## Red flags - stop if you catch yourself doing one of these

- Skipping the library check because there is only one URL
- Hardcoding a guessed dataset_id instead of using the table or a live search
- Reaching for Web Unlocker while a ready scraper covers the fields
