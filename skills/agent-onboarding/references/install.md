# Install the CLI and the skills

## Install

```
npm install -g @brightdata/cli
```

It needs Node.js 20 or later. On Windows, if `npm` is missing, install Node.js LTS first (nodejs.org or `winget install OpenJS.NodeJS.LTS`), then retry.

If `bdata` is still not recognized after install, npm's global directory is not on PATH. Fix it for this session. In PowerShell:

```
$env:PATH += ";$(npm.cmd config get prefix)"
```

In cmd:

```
for /f "delims=" %p in ('npm config get prefix') do set PATH=%PATH%;%p
```

Both lines last only for the session. To make it permanent, the user adds the path `npm config get prefix` prints to their user PATH in the Windows environment variable settings. Do not use `setx` for this: it truncates PATH at 1024 characters.

If `npm install -g` is blocked on the machine, `npx -y @brightdata/cli <command>` runs the same CLI on demand. Use it wherever a command says `bdata`.

Use `bdata login`, not `bdata init`: `init` is an interactive wizard.

## Add the skills

```
npx -y skills add brightdata/skills -y
```

Run it from the project root: it installs into the current project. Keep both `-y` flags: the first lets npx fetch the installer, the second skips its prompts. In Windows PowerShell, where the execution policy can block `npx.ps1`, call `npx.cmd` instead of `npx`. The installer needs git on PATH. If `git --version` fails, install git first (Windows: `winget install --id Git.Git -e`; macOS: `xcode-select --install`; Linux: the distribution's package manager, for example `sudo apt install git`).
