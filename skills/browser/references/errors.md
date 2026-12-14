# Connect-time failures

Answers the question "the swap is written, the connect attempt was refused, so what is actually wrong".

## Auth refusals first

A 401, 403 or 407 at connect is authentication. It is not a driver bug and not a network fault, so rewriting the automation will never fix it. A 401 with no code means the URL carried no credentials. Otherwise the status line names the code, for example `407 Auth Failed (zone_not_found)`.

| Code | What the docs report | Which piece is wrong |
|---|---|---|
| `wrong_customer_name` | "Invalid username." | The `brd-customer-<CUSTOMER_ID>` segment |
| `zone_not_found` | "The specified zone does not exist or is not active." | The `-zone-<ZONE>` segment, or the zone exists but is not active |
| `wrong_password` | "Incorrect zone password." | The password after the colon. It is the zone's own password, not the account API key |
| `missing_credentials` | "Authentication credentials missing." | No `user:pass@` in the URL at all; check what the script passed |

If the driver shows only the status, read the raw connect error (redacted) before changing anything.

Connect errors can echo the full URL, password included. Mask the zone password in them before printing or logging (connect.md shows how).

## Check the cheap thing before touching the string

```
bdata zones --json
```

Free, read-only, no session started.

| What comes back | What it means |
|---|---|
| No entry with `"type":"browser_api"` at all | No active Browser API zone. This listing returns active zones only, so the zone was never created or is no longer active. See SKILL.md, The zone. |
| The zone in your string is listed, but its `type` is not `browser_api` | Wrong zone type. Use the name of the `browser_api` entry instead. |
| The zone in your string is listed with `"type":"browser_api"` | The zone is fine. The customer id or the password is wrong, or the credentials are missing from the URL. |

## The connect that never completed

`client_timeout` belongs here rather than with the session codes below. The docs define it as the connection from the client to the browser not being established within 30 seconds. Treat it as a connect failure: check the local network, and any proxy or firewall between the client and `brd.superproxy.io`.

## Failures that are not connect failures

Every code in the table below means the endpoint was right. Do not go back and edit the endpoint for any of these.

| Code | Meaning |
|---|---|
| `session_timeout` | The session hit the 60-minute limit. Split the work across sessions. |
| `network_inactivity_timeout` | Five minutes with no network activity. Disconnect when finished instead of idling. |
| `inactivity_timeout` | Five minutes with no CDP command. Same remedy. |
| `navigate_domains_limit` | A session is limited to one domain. Open a new session per domain. |
| `no_free_workers` | No browser was available, so no connection was established. Temporary: retry after some time. |
| `browser_disconnected`, `worker_disconnect`, `job_killed` | Infrastructure fault on the far side. Retry or open a new session. |

## The retry rule

| Situation | Retry |
|---|---|
| An auth code | Once, and only after fixing the piece the code named. |
| `no_free_workers`, `browser_disconnected`, `worker_disconnect`, `job_killed` | Yes, with a backoff. |
| `session_timeout`, `navigate_domains_limit` | No. Restructure the run instead. |

## Where else to look

Anything about the account rather than this connect, such as a 401 on `api.brightdata.com` or `Error: No API key found`, belongs to `agent-onboarding`: its `references/auth.md` holds the refused-call table.
