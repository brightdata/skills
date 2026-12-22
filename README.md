<p align="center">
  <img src="https://brightdata.com/wp-content/themes/brightdata/assets/images/favicon.png" alt="Bright Data" width="80" height="80">
</p>

<h1 align="center">Bright Data Skills</h1>

<p align="center">
  <strong>Teach any coding agent to get web data: scrape, fetch, search, browse, and watch the bill</strong>
</p>

<p align="center">
  <a href="https://brightdata.com"><img src="https://img.shields.io/badge/Powered%20by-Bright%20Data-3D7FFC?style=for-the-badge" alt="Powered by Bright Data"></a>
  <a href="#license"><img src="https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge" alt="MIT License"></a>
  <a href="#the-skills"><img src="https://img.shields.io/badge/Skills-10-9D97F4?style=for-the-badge" alt="10 Skills"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> •
  <a href="#the-skills">Skills</a> •
  <a href="#agent-onboarding">Agent Onboarding</a> •
  <a href="#scrape">Scrape</a> •
  <a href="#datasets">Datasets</a> •
  <a href="#fetch">Fetch</a> •
  <a href="#search">Search</a> •
  <a href="#browser">Browser</a> •
  <a href="#proxies">Proxies</a> •
  <a href="#billing">Billing</a> •
  <a href="#the-interface-guides">CLI, MCP, SDK</a>
</p>

---

## Overview

A skill is a folder with a SKILL.md and, where needed, reference files and scripts. Any agent that reads SKILL.md files can use these: Claude Code, Codex, Cursor, and others. Nothing here is tied to one agent.

With the skills installed, an agent can:

- **Scrape any site for structured data** with ready scrapers, or build a new scraper in Scraper Studio when none fits
- **Find a ready dataset** when the data is already collected, and hand the purchase to a person instead of scraping it
- **Fetch a blocked page** through the Fetch API as markdown or HTML
- **Search Google and other engines** and get structured JSON, including the AI answer engines
- **Drive a cloud browser** with the user's own Playwright, Puppeteer, or Selenium code
- **Put proxy IPs under the user's own client**: pick Datacenter, ISP or Residential, wire in the credentials, and read proxy errors
- **Check balance and costs** before and after every job
- **Pick the right surface** for the task: CLI for the terminal, MCP for agents that decide at run time, SDK for code the user keeps

## Quick Start

Add the skills to your project, for any coding agent (needs Node.js and git):

```
npx -y skills add brightdata/skills -y
```

For one skill, add `--skill <name>`, for example `--skill scrape`. In Windows PowerShell, use `npx.cmd` if scripts are blocked. No Node? Clone this repo and copy the folders under `skills/` into the folder where your agent reads skills (many agents use `.agents/skills`).

Then start with `agent-onboarding`: it installs the Bright Data CLI (needs Node.js 20 or later) and logs in once. The user approves in a browser, on this machine or any other device, and the key never touches the chat. Without Node it falls back to the REST API with `BRIGHTDATA_API_KEY`.

## The Skills

| Skill | What it does |
|-------|-------------|
| [`agent-onboarding`](skills/agent-onboarding/SKILL.md) | Start here. Installs the CLI and the skills, logs in once, and routes every ask to the right skill |
| [`scrape`](skills/scrape/SKILL.md) | Structured data from any site: ready scrapers, Scraper Studio, and scripts that look scrapers up in the catalogue |
| [`fetch`](skills/fetch/SKILL.md) | One or more URLs in, each page out as markdown or HTML |
| [`search`](skills/search/SKILL.md) | Anything that starts from a query: SERP API, Google verticals, the top-100 job, answer engines |
| [`browser`](skills/browser/SKILL.md) | Point Playwright, Puppeteer, or Selenium code at the cloud browser |
| [`proxies`](skills/proxies/SKILL.md) | Run the user's own HTTP client, scraper or browser on Datacenter, ISP or Residential proxy IPs |
| [`billing`](skills/billing/SKILL.md) | Balance, charges, and what a job will cost |
| [`brightdata-cli`](skills/brightdata-cli/SKILL.md) | The bdata command line |
| [`brightdata-mcp`](skills/brightdata-mcp/SKILL.md) | The MCP server, for agents that decide at run time |
| [`brightdata-sdk`](skills/brightdata-sdk/SKILL.md) | The Python and Node.js SDKs, for code the user keeps |

## Agent Onboarding

The entry point. It installs everything, handles the one-time login without ever pasting a key into chat, registers an account by email when the user has none, fixes the common Windows and PATH problems, and routes the task to the right skill. The others assume it ran once.

## Scrape

Structured data from any site. The skill checks what already exists before spending anything: a bundled top-25 table costs zero calls, and one free call searches the live scraper catalogue. When a ready scraper fits, it runs it. When none fits, Scraper Studio builds one from a plain-language prompt, heals it when the site changes, and runs single URLs synchronously or whole URL lists as one batch.

## Fetch

One or more URLs in, each page out through the Fetch API: markdown for reading, HTML for parsing.

## Search

Anything that starts from a query. SERP API for structured results (web, news, images and shopping tabs), the Google verticals with a scraper of their own (Maps, Shopping, Flights, Hotels, Images), the top-100 job for deep rank tracking in one request, and the AI answer engines (ChatGPT, Perplexity, Gemini, Google AI Mode) with their verified dataset ids.

## Browser

For the user's own browser automation code. The skill hands Playwright, Puppeteer, or Selenium the right connect string for the cloud browser, which does the unblocking, and explains the errors that only show up in cloud sessions.

## Proxies

For the user's own HTTP client, scraper or browser on Bright Data IPs. The skill picks the network (Datacenter, ISP or Residential), reads the zone credentials from the account, wires them into requests, httpx, aiohttp, Scrapy, undici, axios, Playwright, Puppeteer or Selenium, and proves the setup with one request to `geo.brdtest.com`. When a request fails, it reads the Bright Data error code and names the one change that fixes it.

## Billing

Balance, charges by product and by zone, and what a job will cost before it runs. REST first; the reference marks which facts were checked against the live cost APIs.

## The Interface Guides

Three thin skills answer "which door do I use": [`brightdata-cli`](skills/brightdata-cli/SKILL.md) for one-off checks typed at a shell, [`brightdata-mcp`](skills/brightdata-mcp/SKILL.md) for AI apps that pick tools at run time, and [`brightdata-sdk`](skills/brightdata-sdk/SKILL.md) for code the user keeps and schedules.

## Data Handling

The skills send requests (URLs, search queries and scraper inputs) to Bright Data services: `api.brightdata.com`, `mcp.brightdata.com` and, for browser sessions and proxy traffic, `brd.superproxy.io`. See the [Bright Data privacy policy](https://brightdata.com/privacy).

## License

MIT
