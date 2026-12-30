---
name: search
description: 'Searches the web, companies and people with Bright Data''s own web search index. Use when a task needs current facts, news or sources, or anything to check online, and when the user wants to find something and gives no URL: articles, guides, "find me ...", startups in a city, people with a job title. Not when the user names Google, Bing or Yandex, or asks what place a site has on Google (use search-engine), not a known URL (use fetch).'
---

# Search

| Find | Run |
|---|---|
| Web pages | `bdata search "<query>" --limit 10 --json` |
| Companies | `bdata search "<query>" --category company --limit 10 --json` |
| People, by job | `bdata search "<query>" --category people --limit 10 --json` |

Leave `$`, `"`, backticks and a first `-` out of the query. They change the question or break the command.

Filters, for web pages only:

| Only | Add |
|---|---|
| One site | `--domains docs.python.org`, the exact host. For two sites, run two searches |
| News, new pages | `--published-after 2026-12-01`, always a full date. It hides pages without a date |

- Web pages are in `organic`: `title`, `link`, `snippet`. Companies and people are in `documents`, each record in `data`.
- Rows are short and can be out of date. Read the pages with the `fetch` skill.
- For a current fact, search again with `--published-after`, and read those pages too.
- The same page can fill many rows. Keep one. If few pages are left, raise `--limit`.
- For the next 10 results, add `--offset 10`. Companies stop at 100.
- The results miss the answer: try the `search-engine` skill.
- `unknown option` means the CLI is old. Run `npm install -g @brightdata/cli@latest`.
- Auth error or CLI missing: use the `agent-onboarding` skill.
