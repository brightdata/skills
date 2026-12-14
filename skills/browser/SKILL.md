---
name: browser
description: 'Use when the user already has browser automation and wants it unblocked or run in the cloud: Playwright, Puppeteer, Selenium or another driver, a headless script that gets blocked, detected, or rate limited locally, or a computer-use AI that clicks by itself and needs somewhere to click. Also for asks that name CDP, connectOverCDP, browserWSEndpoint, a remote WebDriver, a websocket browser endpoint, or Browser API. Not for building the scraper for them (use scrape), not for one page as markdown, HTML, or a screenshot (use fetch), not for a search query (use search).'
---

# Bright Data - Browser

The user already wrote the automation. This skill changes the launch line so it runs on Bright Data's cloud browser instead of the local one, wires in the credentials that line needs, and runs it once to prove it connects. Their automation logic does not move.

## The one question

**Who does the clicking - your code, your AI model, or us?**

| Who clicks | Where it goes |
|---|---|
| Their code: Playwright, Puppeteer, or Selenium | Stay here. Point it at our cloud browser, nothing to rewrite. |
| Their computer-use model, the AI that clicks by itself | Stay here. Same swap, same endpoint. |
| The agent itself, step by step from a terminal | Stay here and drive `bdata browser`: `open`, `snapshot`, `click <ref>`, `type <ref>`, `close`, one command per action, no code to hold. Every subcommand is in `bdata browser --help`, and the `brightdata-cli` skill's `references/commands.md` has the session options. |
| Us | `scrape`. Scraper Studio does the clicking, and the user gets fields back instead of a driver to maintain. |

Ask it when the request names a framework, a technique, or an agent but leaves who drives the browser unstated. Ask it once, then act. A user holding working driver code never needs to hear about Scraper Studio.

## What the swap is

The local launch call becomes a remote connect call against a websocket:

```
wss://brd-customer-<CUSTOMER_ID>-zone-<ZONE>:<PASSWORD>@brd.superproxy.io:9222
```

Selenium is the one exception. It speaks WebDriver, not CDP, so it uses `https://` on port `9515` with the same credentials. Selectors, waits, navigation, screenshots and page logic all stay exactly as written.

The agent fills the three pieces itself, with free API reads and the key the user already has (`BRIGHTDATA_API_KEY`, else the CLI's stored login), never with placeholders left for the user. No key anywhere means the user is not set up: hand off to `agent-onboarding`, never ask for a key in chat.

## The zone

Find the Browser API zone by type, not by name, before writing the string:

```
bdata zones --json
```

Take the `name` of the entry whose `"type"` is `"browser_api"`, and use it wherever the connect string says `<ZONE>`. It is `cli_browser` after `bdata login`, `agent_browser_api` on an account made by agent registration, `mcp_browser` when the MCP server set the account up, and any name at all when a person created it by hand: read the type, then use whatever name it carries. This is one free read and it starts no session. If `bdata` is not recognized, see the `agent-onboarding` skill's Install section.

No entry of that type: create one, after the user agrees (it changes their account), with `POST https://api.brightdata.com/zone` and body `{"zone":{"name":"cli_browser","type":"browser_api"},"plan":{"type":"browser_api"}}`. `bdata browser open` creates one on demand too, but that starts a billable session, and it uses the name `cli_browser` unless given `--zone <name>` or `BRIGHTDATA_BROWSER_ZONE`, so on an account whose browser zone has another name, pass that name or it makes a second zone. Do not run `bdata login` on a machine that is already logged in: it replaces the stored key. Only a user with the Admin or Ops role can create zones; when the creation is refused, the person makes the zone in the Control Panel.

## Logging into sites

Typing passwords through Browser API is blocked by default. It needs KYC plus a compliance exception. Never promise a login flow before that is approved, and never retry into the block. What needs KYC and what does not is in the `agent-onboarding` skill's `references/auth.md`.

## Read next

- **Read [references/connect.md](references/connect.md) before writing the connect line** - where each of the three pieces comes from, the two designs (endpoint in a secret, or looked up at run time), and the Playwright edit end to end.
- **Read [references/errors.md](references/errors.md) the moment a connect attempt fails** - the auth codes, the session codes, and the retry rule.

## Red flags - stop if you catch yourself doing one of these

- Printing, logging, or committing the assembled endpoint, which carries the password, or printing a connect error without redacting it
- Running `bdata zones info <zone>` in a terminal: it prints the zone password
- Retrying a refused connect without reading which code came with it
