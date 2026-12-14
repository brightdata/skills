---
name: brightdata-cli
description: Runs Bright Data jobs from a terminal with the bdata CLI, the published npm package @brightdata/cli. Use when the agent itself needs to run a Bright Data job from a shell right now, when it is building or testing a scraper, when a quick one-off check of a page, a search, a zone or a bill is enough, or when the user names bdata, brightdata, or the Bright Data CLI. Not for deterministic code that repeats the same job on a schedule, which belongs to brightdata-sdk. Not for an AI app that picks its tools at run time, which belongs to brightdata-mcp. Not for a first-time install or a login that will not go through, which belongs to agent-onboarding.
---

# Bright Data CLI

`bdata` runs a Bright Data job straight from a shell. Reach for it when the agent does the work itself, right now.

## Is this the right skill

| The job | Skill |
|---|---|
| Setup, building or testing a scraper, a quick one-off check, run it now from a shell | this skill |
| The same job repeated on a schedule, inside app code | `brightdata-sdk` |
| An AI app that chooses its own tool at run time | `brightdata-mcp` |
| First-time setup only: nothing installed yet, or login will not go through | `agent-onboarding` |

## Before the first command

Install and login belong to `agent-onboarding`. One free call proves the key is accepted:

```
bdata zones --json
```

## When a command says a zone is not found

## Pick the command

| Want | Start with |
|---|---|
| A page as markdown or HTML | `bdata pipelines run gd_m6gjtfmeh43we6cqc collect_by_url <url>` |
| Search results from Google, Bing or Yandex | `bdata search "<query>"` |
| Records from a site a pre-built scraper covers (Amazon, LinkedIn, TikTok, ...) | `bdata pipelines search "<site>"`, then `info`, then `run` |
| Results ranked against a stated intent | `bdata discover "<query>"` |
| A scraper for a site no pre-built scraper covers | `bdata scraper create`, then `run` |
| To click through a page step by step | `bdata browser open <url>` |
| Balance and spend | `bdata budget` |
| Skills or MCP wired into this repo | `npx -y skills add brightdata/skills -y`; for MCP, `bdata add mcp --agent <agent>` with `--project` or `--global` (details in [references/commands.md](references/commands.md#wire-up-a-repo)) |

Flags are in `bdata <command> --help`. What the help text leaves out (pipelines, zones, output) is in [references/commands.md](references/commands.md).

## Rules

- Pass `--json --pretty` whenever the output gets parsed. For billing use bare `bdata budget --json`. File output with `-o` is covered in [references/commands.md](references/commands.md#output).
- Never print the API key.
- There is no schedule command.
