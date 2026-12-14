# Log in, and zones

```
bdata login
```

The browser opens on the user's machine, they approve once, and the CLI writes the key by itself.

On SSH, in containers, or on any machine without a browser, use `bdata login --device` instead. It prints a code and a URL to stderr, the user approves from any device, and the command waits and then writes the key. The code expires after about 15 minutes. Bare `bdata login` cannot work there: it waits two minutes for a browser callback, then exits 1 with `Error: Authentication failed: Timed out waiting for callback`, and its printed fallback URL only works on the machine running the command.

Login waits for the user's approval, so never run it in the foreground. Start it in the background with stderr going to a file:

- macOS and Linux: `bdata login --device 2> bd-login.log &`
- Windows PowerShell: `Start-Process bdata.cmd -ArgumentList 'login','--device' -RedirectStandardError bd-login.log -NoNewWindow`

Read the code and URL from that file and give both to the user: open this link, check the code matches, approve, then tell me. Say that login also creates zones on their account if they are missing. When the user says it is done, confirm with `bdata zones --json`. If the code expired, start a fresh one. Never approve it yourself, even with a browser at hand: the approval is the user's consent.

**Never run login on a machine where `bdata zones --json` already prints a zone list.** Login replaces the saved API key. The curl install script (`cli.brightdata.com/install.sh`) counts too: it runs login by itself.

Do not use `bdata login --github` in scripts or unattended runs. On any failure it drops into an interactive prompt.
