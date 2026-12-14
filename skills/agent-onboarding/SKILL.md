---
name: agent-onboarding
description: Installs the Bright Data CLI, logs in, and routes to the right Bright Data skill for the task. Use when Bright Data is not installed or not logged in, when there is no Bright Data account yet, or when the user asks to install Bright Data, log in, get started, or which skill fits their task.
---

# Bright Data setup

**Never ask the user to paste an API key into chat, and never print the key.**

## Check first

One free command tells you where the machine stands:

```
bdata zones --json
```

| Output | Meaning | Do |
|---|---|---|
| A JSON list of zones | Logged in, the key works | Setup is done. Pick the skill for the job from the table at the end |
| `Error: No API key found.` | Not logged in | Log in |
| `Status: 401` | The key is invalid or expired | See below, then log in |
| `bdata` is not recognized (Windows) or command not found | The CLI is missing | Install |

On a 401, look at whether `BRIGHTDATA_API_KEY` is set before logging in. The CLI uses that variable ahead of the saved login, so a stale value there fails even on a logged-in machine. Fix or unset it and run the check again.

The list also shows each zone's `type`. `fetch` needs a zone of type `unblocker`, `search` needs `unblocker` or `serp`, `browser` needs `browser_api`. Every other skill runs on the key alone. Zone names differ between accounts, so match by type, never by name. No zone of the needed type: [references/login.md](references/login.md).

## Install

```
npm install -g @brightdata/cli
```

It needs Node.js 20 or later. When a global install is blocked, `npx -y @brightdata/cli <command>` runs the same CLI with nothing installed. Windows PATH and PowerShell errors, and installing the skills: [references/install.md](references/install.md).

## Log in

```
bdata login
```

The browser opens, the user approves once, and the CLI saves the key. On SSH, in a container, or with no browser, use `bdata login --device`: it prints a code and a URL, and the user approves from any device.

- The user approves, never the agent.
- Login waits for that approval, so start it in the background. The commands are in [references/login.md](references/login.md).
- **Never run login when the check already prints a zone list.** It replaces the saved key.

## No account yet

Login needs an existing account. The agent can register one from the user's email and a one-time code. Ask the user first, then follow [references/register.md](references/register.md).

## CI and containers

Set `BRIGHTDATA_API_KEY` from a secrets store, without printing it. [references/auth.md](references/auth.md) has the key order and the REST header.

## A call is refused

[references/auth.md](references/auth.md) has the error table: 401, 407, and KYC.

## Pick the skill for the job

| The user wants | Skill |
|---|---|
| Data from a known site (Amazon, LinkedIn, ...) | `scrape` |
| One page as markdown, HTML or a screenshot | `fetch` |
| Anything that starts from a search query | `search` |
| Their own browser code on our cloud browser | `browser` |
| CLI commands and flags | `brightdata-cli` |
| Tools for an AI app that picks at run time | `brightdata-mcp` |
| Code that repeats the same job | `brightdata-sdk` |
| Balance, charges, or what a job will cost | `billing` |

Torn between CLI, SDK, MCP and REST: [references/interfaces.md](references/interfaces.md).
