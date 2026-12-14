# Web Unlocker inside scrape - the fall-through

Answers the question "every gate said no, so how do I get records without a scraper".

## How you got here

Only one row of the gate table lands here: a one-time job, no ready scraper, and pages that share no layout. This is `fetch`'s engine borrowed for a records job, so the raw page comes back and the user owns the parser. A user who wants the page itself goes to `fetch` by name instead.

## The request

Two ways in, one engine underneath. Reach for the CLI first, because it needs no body.

**The CLI.**

```
bdata scrape <url> -f html -o <file>
```

`-f html` asks for the raw page and `-o` writes it to a file. The command is spelled `scrape`, but it is the `fetch` skill's engine, not this skill.

**The REST call.** One POST.

```
POST https://api.brightdata.com/request
     Authorization: Bearer $BRIGHTDATA_API_KEY
     Content-Type: application/json

     {"zone":"<unlocker zone>","url":"https://example.com/listing/1","format":"raw"}
```

| Field | Value |
|---|---|
| `zone` | The account's Web Unlocker zone name. List zones with `bdata zones`. |
| `url` | The page to unlock. |
| `format` | `raw` returns the page as a string. `json` returns structured data. |

For volume, async mode is an opt-in zone setting (Advanced settings, "Asynchronous requests"). Callbacks usually land within 5 minutes but can take up to 8 hours at peak, and responses are stored for 48 hours. Billing is per successful request, not per record.

## What it handles for you

| Handled | What the docs say |
|---|---|
| IP rotation | "Selects the most effective proxy network for the target site" |
| Fingerprinting | "Sets request headers and fingerprints to match real-user browser traffic" |
| CAPTCHA solving | Automatic. It can be turned off in the zone's configuration. |
| Retries | "Retries failed attempts with alternative configurations until the request succeeds" |
| JavaScript rendering | Add the `render` parameter to force a browser. |
| Cookies | Generated automatically. With the zone's "Custom headers & cookies" setting on, pre-approved cookies can be sent, and every request is then billed, failed ones included. |
| Geo targeting | Country targeting, plus `x-unblock-city` and `x-unblock-zipcode` on supported targets |

What it does not do is give you fields. There is no schema and no field list. Everything after the response body is the user's code.

## KYC

The Web Unlocker API works without KYC. Only four error codes refuse.

| Error code | HTTP | Meaning |
|---|---|---|
| `ub_bad_endpoint_robots` | 400 | The endpoint is disallowed by the target's own robots.txt and the account is in immediate access mode. Reddit is the common case. |
| `policy_20051` | 403 | The target is a government site and needs special permission. The match is not limited to `.gov` domains. |
| `policy_20000` | 403 | The target sits in a category Bright Data blocks. |
| `policy_20050` | 403 | The target is not permitted by Bright Data's compliance policy. |

All four route through KYC (brightdata.com/cp/kyc). With KYC already approved, `policy_20050` and `policy_20051` go to the account manager.

Read the error first. Send the user to brightdata.com/cp/kyc only after a call has actually been refused with one of these codes, never up front. Details in the `agent-onboarding` skill.

## The warning that matters most

If this path is being used more than once against the same layout, stop and go back to gate 2. Repeated Unlocker calls against one site means somebody is now maintaining a parser by hand, which is the job Scraper Studio exists to remove.

| Signal | What to do |
|---|---|
| Second run against the same site | Build it in Studio. See [scraper-studio.md](scraper-studio.md). |
| The user says "recurring" | Studio, because it has a scheduler. |
| Many URLs, one layout | Studio, even for a single run. |
| Many URLs, all different layouts, once | Stay here. This is the case the path is for. |

A ready scraper covering the fields always wins over this path, even when the ask is a single URL. Check the top-25 table in [web-scraper-api.md](web-scraper-api.md) first.
