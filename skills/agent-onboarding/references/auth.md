# The API key, and what a refused call means

## Where the key lives

`bdata login` writes `credentials.json` in the CLI's config directory:

| OS | credentials.json |
|---|---|
| Windows | `%USERPROFILE%\AppData\Roaming\brightdata-cli\credentials.json` |
| macOS | `~/Library/Application Support/brightdata-cli/credentials.json` |
| Linux | `~/.config/brightdata-cli/credentials.json` |

The file holds `{"api_key": "..."}`. Read it in code, never print it.

Resolution order when a command runs:

1. `--api-key` flag on the command
2. `BRIGHTDATA_API_KEY` environment variable
3. `credentials.json`

For CI and containers, use the environment variable. Set it from a secrets store, and do not echo it into logs or commit it to a file.

## A key from registration

When the agent created the account itself ([register.md](register.md)), the key is `credential.token` in the response of `POST https://brightdata.com/users/auth/agent_registration/claim/complete`. Pass it to the CLI from the program that holds it: as `BRIGHTDATA_API_KEY` in the environment of the commands it runs, or, to keep it for later sessions, by writing `{"api_key": "<token>"}` into the same `credentials.json` (UTF-8 without BOM; create the folder if it is missing, and on macOS and Linux use mode 600, as `bdata login` does). Never put it on a command line: brightdata.com/auth.md forbids `credential.token` in command-line arguments. Never print it or paste it into chat.

This key is not a full account key. It can read the balance and use the zones registration created (`agent_serp`, `agent_unlocker`, `agent_browser_api`). It cannot administer the account, manage payment methods or invoices, or reach the proxy networks.

The CLI does not know these zones. `bdata scrape` takes `--zone`, then `BRIGHTDATA_UNLOCKER_ZONE`, then the `default_zone_unlocker` setting, which is empty until `bdata login` sets it. `bdata browser` takes `--zone`, then `BRIGHTDATA_BROWSER_ZONE`, then `cli_browser`. Point the CLI at the real zones before the first call: `bdata config set default_zone_unlocker agent_unlocker`, and pass `--zone agent_browser_api` to `bdata browser`.

Every error from the three registration endpoints is `{"error": "<code>", "error_description": "<next step>"}`:

| Code | Status | Do |
|---|---|---|
| `email_not_accepted` | 400 | Disposable, aliased, or invalid address. Ask for the user's real mailbox and retry |
| `browser_signup_required` | 403 | Do not retry. Tell the user to sign up in the Control Panel with the same address |
| `registration_denied` | 403 | Refused. Do not retry. The user logs in with an existing account (`bdata login`) |
| `fraud_check_unavailable` | 503 | Wait the `Retry-After` seconds, retry the same request, double the wait each time, three attempts in all |
| `registration_disabled` | 503 | Registration is temporarily off. The user logs in with an existing account (`bdata login`) |
| `rate_limited` | 429 | Back off and retry later |
| `invalid_request` | 400 | Malformed body. Fix it and retry |
| `otp_invalid` | 400 | The code did not match. Ask the user to re-read it, exactly as shown |
| `otp_expired` | 400 | Request a fresh code through `/claim` |
| `invalid_claim_token` | 400 | The registration is unknown, expired, or used up (5 wrong codes or 3 resends). Restart registration at most once |
| `claim_expired` | 400 | The registration is over 24 hours old. Restart registration |
| `claim_processing` | 409 | Wait the `Retry-After` seconds, then retry the exact same request |

A person can later finish standard signup (password, GitHub, or Google) with the same email and take full control of the same account. That creates no duplicate and does not invalidate the key the agent received.

## An OAuth session is not a key

An MCP client connected to `mcp.brightdata.com` through OAuth holds an access token with the scope `mcp`, sent as a bearer header on MCP requests. It does not log the CLI in: on such a machine `bdata zones --json` still answers `Error: No API key found.`. Use an API key for the CLI, the SDKs and `api.brightdata.com`. The OAuth flow is in the `brightdata-mcp` skill, references/setup.md, Auth.

## Reading the key in code

After `bdata login`, `BRIGHTDATA_API_KEY` is **unset, and that is normal**. Login writes the key into `credentials.json` and nowhere else. Do not run `bdata login` again because of it, and do not ask the user for a key.

To check whether a key is there, run `bdata zones --json`. Never `cat`, `echo`, `jq` or `grep` the credentials file or the key variable: whatever a command prints lands in the conversation and its logs.

To use the key in your own REST call, read it inside the program that makes the call, or put it straight into a shell variable.

PowerShell, with the Windows path:

```
$key = node -e "console.log(JSON.parse(require('fs').readFileSync(require('path').join(require('os').homedir(),'AppData','Roaming','brightdata-cli','credentials.json'),'utf8')).api_key)"
```

bash, with the Linux path (on macOS swap in the path from the table above):

```
KEY=$(node -e "console.log(JSON.parse(require('fs').readFileSync(require('os').homedir()+'/.config/brightdata-cli/credentials.json','utf8')).api_key)")
```

Running the inner `node -e` on its own prints the key, so never run it bare.

## REST without the CLI

```
curl -H "Authorization: Bearer $BRIGHTDATA_API_KEY" https://api.brightdata.com/zone/get_active_zones
```

A valid key returns the zone list. This is the endpoint `bdata zones` calls.

`$BRIGHTDATA_API_KEY` is bash syntax. In PowerShell the variable is `$env:BRIGHTDATA_API_KEY`, and curl is `curl.exe`. In cmd it is `%BRIGHTDATA_API_KEY%`. The bash form in PowerShell expands to nothing, and the request comes back 401 `Auth method is not supported` even though the machine is logged in.

## Refused calls

| Response | Meaning | Action |
|---|---|---|
| `Error: No API key found.` | This machine is not logged in | `bdata login` (`--device` on headless), or set `BRIGHTDATA_API_KEY` |
| 401 on api.brightdata.com | Key invalid or missing | Log in again, or re-set `BRIGHTDATA_API_KEY` |
| 407 with `client_10040` | KYC required for this proxy product | Send the user to brightdata.com/cp/kyc and do not retry until approved |
| `kyc_required` on POST /zone | Creating a Residential zone needs KYC | Same KYC page |
| `business_account_required` on POST /zone | A personal-email account cannot get a Residential zone | A person contacts Bright Data from a corporate email. The error body's `alternatives` lists ISP and Web Unlocker plans to use instead |

## What needs KYC, what does not

- **Residential proxies:** KYC required.
- **Scraping APIs (Web Scraper API, Scraper Studio, SERP, Web Unlocker, Browser API):** no KYC.
- **Exceptions:** through Web Unlocker, paths disallowed by the target's robots.txt (`ub_bad_endpoint_robots`), government sites (`policy_20051`) and targets the compliance policy does not permit (`policy_20050`) need KYC. Browser API without KYC only opens pages the target's robots.txt allows (`brob`). Typing passwords through Browser API is blocked by default, and an exception needs KYC plus a request to compliance.

Never ask the user about KYC up front. Send the user to the KYC page only when a call is actually refused for that reason.
