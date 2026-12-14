# MCP, CLI, SDK, or REST

Four situations, one interface each:

| The situation | Interface |
|---|---|
| The agent does the work itself, right now: setup, building and testing scrapers, quick one-off checks | CLI |
| Deterministic code, the same job repeated, or the user wants their own API or service on top of Bright Data | SDK |
| An AI app that decides at run time | MCP |
| Nothing can be installed and Node.js is absent (otherwise `npx -y @brightdata/cli <command>` carries the CLI) | REST directly |

Moving between interfaces can change which zone serves a call: by default search runs on an Unlocker zone in the CLI after `bdata login`, and on a SERP zone in the Local MCP (`mcp_serp`) and the Python SDK (`sdk_serp`).

## Where the detail lives

- `brightdata-cli` skill owns the command surface and the flags.
- `brightdata-sdk` skill owns both SDKs, Python and Node.js.
- `brightdata-mcp` skill owns the server, its groups, and its tools.
- [auth.md](auth.md) owns the credential order and the REST auth header.
