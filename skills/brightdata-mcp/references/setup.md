# Setting up Bright Data MCP

Answers the question: how do I connect an MCP client to Bright Data?

## Pick a variant

Remote (the hosted service at `mcp.brightdata.com`) needs no install and no
Node. Pick it for end users, for clients that only accept a URL, and for
machines you do not control.

Local (the self-hosted `@brightdata/mcp` package) runs on the user's machine
over stdio. Pick it for the settings the Remote URL does not expose, such as
`RATE_LIMIT` or `BASE_TIMEOUT`.

## Client config

Use the block for the variant you picked, not both. Never a real key in the
file. Show the user the block and where it goes, and let them add it. Do not
edit their MCP config yourself.

Remote:

```json
{
  "mcpServers": {
    "brightdata-remote": {
      "type": "http",
      "url": "https://mcp.brightdata.com/mcp?token=<YOUR_API_KEY>"
    }
  }
}
```

Local:

```json
{
  "mcpServers": {
    "brightdata-local": {
      "command": "npx",
      "args": ["@brightdata/mcp"],
      "env": { "API_TOKEN": "<YOUR_API_KEY>" }
    }
  }
}
```

The field names around the URL belong to the client, not to Bright Data, so
check the client's own docs for its config shape.

## Auth

Remote takes either of two credentials.

- `?token=<YOUR_API_KEY>` on the URL. For server-side agents, CI jobs and
  scripts you control end to end.
- OAuth, an `Authorization: Bearer <access_token>` header. For desktop
  assistants and any app run by someone who is not the account owner. The user
  signs in through a browser and no key is pasted anywhere. A client that
  implements the MCP authorization spec connects this way with no setup.

Writing your own OAuth client: a `POST /mcp` with no token answers `401` with
a `WWW-Authenticate` header that names the server's metadata URL. Read every
endpoint, scope and setting from that metadata instead of hardcoding them.

Local requires `API_TOKEN` in the environment. Without it the server exits
before opening any connection, so a missing token looks like a dead server, not
a tool error. Getting a key is `agent-onboarding` territory.

## Local settings

Local reads optional settings from environment variables, such as `RATE_LIMIT`
and `BASE_TIMEOUT`. The package README lists them with their defaults:
`npm view @brightdata/mcp readme`.
