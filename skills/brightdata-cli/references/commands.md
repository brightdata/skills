# The bdata command surface

Answers the question "which command does this job, and what does `--help` not tell me".

`bdata --help` and `bdata <command> --help` are the source of truth for flags. This file holds what the help text leaves out.

## Contents

- [Commands at a glance](#commands-at-a-glance)
- [Where the key comes from](#where-the-key-comes-from)
- [Structured records: pipelines](#structured-records-pipelines)
- [Zone resolution and the stale SERP zone](#zone-resolution-and-the-stale-serp-zone)
- [Output](#output)
- [Build and fix a scraper](#build-and-fix-a-scraper)
- [Drive a browser](#drive-a-browser)
- [Wire up a repo](#wire-up-a-repo)

## Commands at a glance

Two binaries, one tool: `bdata` and `brightdata`. The job commands are in the SKILL.md table. The rest:

| Job | Command |
|---|---|
| Sign in, sign out | `login` (`--device` on a machine with no browser), `logout` |
| Local settings | `config get <key>`, `config set <key> <value>` |

## Where the key comes from

The key order, the credential paths, a key from agent registration and what each refused call means are in the agent-onboarding skill's references/auth.md. Never print the key.

Running `login` again on a machine that already works replaces the stored key, so run `bdata zones --json` first and skip the login when it succeeds.

## Structured records: pipelines

Look a scraper up every time. Never guess a `dataset_id`, a method or a field name.

```
bdata pipelines search "amazon reviews"
bdata pipelines info <dataset_id> <method>
bdata pipelines run <dataset_id> <method> "<url>"
```

`info` without a method lists the methods. `run` takes URLs, one `--<field> <value>` flag per input field that `info` names, or `--input` with JSON. `discover_by_*` methods return up to `--limit-per-input` records per input (default 10), and every record is billed.

`run` waits for the result. With `--async` it prints a snapshot ID instead: check it with `bdata pipelines status <snapshot_id>` (`--wait` polls until done) and read it with `bdata pipelines results <snapshot_id>`. Waiting defaults to 600 seconds, or `BRIGHTDATA_POLLING_TIMEOUT`.

`discover` is an AI web search. It is unrelated to the `discover_by_*` methods of the scrapers.

## Zone resolution and the stale SERP zone

`scrape` uses `--zone`, then `BRIGHTDATA_UNLOCKER_ZONE`, then `default_zone_unlocker`.

`search` uses `--zone`, then `BRIGHTDATA_SERP_ZONE`, then `default_zone_serp`, and only when all three are empty falls back to the unlocker zone the way `scrape` finds it. `login` sets `default_zone_unlocker` to `cli_unlocker` when it is unset and never sets `default_zone_serp`, so on a fresh machine `search` runs on the unlocker zone.

What breaks it is a configured zone the account does not have. The CLI never checks these names against the account. Compare the configured names with the account's zones:

```
bdata config get default_zone_unlocker
bdata config get default_zone_serp
bdata zones --json
```

Read the text, not the exit code: `config get` on an unset key exits 1, and an unset `default_zone_serp` is healthy. A name `zones` does not list is the bug. Point the key at a zone of type `unblocker` from that output:

```
bdata config set default_zone_serp <unlocker-zone-name>
```

## Output

Pass `--json --pretty` whenever something parses the output. `budget balance`, `budget zones` and `budget zone` print text even with these flags (only bare `bdata budget --json` returns JSON), and `budget` has no `-o`. `-o <path>` writes a file; for structured results it picks the format from the extension (`.json`, `.md`, `.html` or `.csv`), while `scrape` writes the page in the format `-f` chose, so `-o page.html` without `-f html` saves markdown.

`scrape -f json` returns the response with its metadata (status, headers) and the page body, not parsed fields. For parsed fields, use `pipelines`.

`scrape --async` prints a Web Unlocker response ID. No `bdata` command reads that result, so use `scrape` without `--async`.

## Build and fix a scraper

For a site no pre-built scraper covers. Scraper Studio writes the scraper from a plain-language description, runs it, and repairs it when the page changes: `scraper create <url> "<description>"`, `scraper run <collector_id> <url>`, `scraper heal <collector_id> "<what broke>"`, `scraper approve <collector_id>`. `create` takes 5 to 10 minutes. Flags are in `bdata scraper <command> --help`.

## Drive a browser

A stateful session on Bright Data's cloud browser, one command at a time. `open <url>`, then `snapshot` to get element refs, then act on a ref with `click`, `type`, `fill`, `select` and the rest; `close` ends the session. `--session` names the session on every command. `--zone` (default `cli_browser`) and `--country` go on `open`. On `snapshot`, pass `--interactive` or `--compact` to keep only the interactive elements. Every subcommand is in `bdata browser --help`.

```
bdata browser open https://example.com --session shop
bdata browser snapshot --session shop --interactive
```

## Wire up a repo

The skills install command is in the SKILL.md table; add `--skill <name>` to install one skill. `bdata skill add` installs only the names built into the CLI release, so it can lag behind this repo.

`bdata add mcp --agent <claude-code,cursor,codex>` writes a `bright-data` server entry, with the API key in plain text, into that agent's config:

| Agent | `--global` | `--project` |
|---|---|---|
| Claude Code | `~/.claude.json` | `.mcp.json` |
| Cursor | `~/.cursor/mcp.json` | `.cursor/mcp.json` |
| Codex | `~/.codex/config.toml` | not supported |

Without a TTY, pass `--agent`, plus `--global` or `--project` for Claude Code or Cursor. Show the user what it will change before running it.
