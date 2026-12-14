# Register an account without a browser

`bdata login` needs an existing account. When the user has none, the agent can register one from the user's email address and a one-time code that arrives in their mailbox. Ask first: registering accepts the Bright Data License Agreement and Acceptable Use Policy on behalf of the user, so the user says yes before the first call. The address must be their real mailbox: disposable and aliased addresses are refused with `email_not_accepted`.

Ask in the same breath whether that address already has a Bright Data account. If it does, registration is the wrong path, because no code is ever sent to an address that already has an account: run `bdata login` instead.

Three calls, all `POST` with a JSON body, no key needed:

1. `https://brightdata.com/users/auth/agent_registration/auth` with `{"type":"identity_assertion","assertion_type":"verified_email","assertion":"<email>","client":"<agent name>"}`. `client` is optional, for example `claude-code`. The response carries `claim_token`, `otp_expires_at` and `claim_token_expires_at`, and the code goes to the mailbox.
2. Ask the user for the 6-character code (letters and digits, case matters) and send `https://brightdata.com/users/auth/agent_registration/claim/complete` with `{"claim_token":"...","otp":"..."}`. The response holds `credential.token`, the account's API key, plus `zones` (one per product, each `success` or `failed`) and `entitlements` (`monthly_credits`, `trial_credit_usd`, `trial_days`). Retrying after success returns the same result and creates no second account.
3. Code expired or lost: `https://brightdata.com/users/auth/agent_registration/claim` with `{"claim_token":"..."}` sends a fresh code and invalidates the old one. Up to 3 resends, at least 60 seconds apart.

**When no code arrives, stop.** An address that already has an account gets the same response with `state: pending`, and its mailbox receives a notice about the existing account instead of a code. An address excluded by the rollout allow-list gets the same response too. Ask the user to check spam, then ask whether they already have a Bright Data account. If they do, run `bdata login`. Do not call the first endpoint again for that address: while the registration is pending it returns the same `claim_token`, not a fresh code.

Hand the key to the CLI without showing it, as described in [auth.md](auth.md), "A key from registration". Then run `bdata zones --json` as after any login. If it answers `Status: 401`, the key is rejected: do not register again, the person logs in the normal way. `Error: No API key found.` means the hand-off failed, not the key: pass `BRIGHTDATA_API_KEY` to the check, or rewrite `credentials.json` as UTF-8 without BOM. The error codes and the action for each are in [auth.md](auth.md).
