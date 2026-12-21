# Quickstart

You need a Perplexity Pro, Max, or Enterprise account with [access to the Perplexity CLI](authentication.md#account-access), and a computer running a [supported version](install-and-update.md#supported-platforms) of macOS, Linux, or Windows.

## Install

On macOS and Linux:

```sh
curl -fsSL https://releases.perplexity.ai/install.sh | sh
```

On Windows, in PowerShell:

```powershell
irm https://releases.perplexity.ai/install.ps1 | iex
```

Open a new terminal so it picks up the updated `PATH`.

Check the install:

```sh
perplexity --version
```

If the command isn't found, run the `export PATH=…` line the installer printed, or see [PATH setup](install-and-update.md#path-setup) (on Windows, [PATH on Windows](install-and-update.md#path-on-windows)).

## Open the terminal UI and sign in

Start the CLI in a project folder:

```sh
cd ~/src/my-app
perplexity
```

At an interactive terminal, bare `perplexity` always opens the terminal UI (the same as `perplexity computer`), whether or not you're signed in. The welcome screen reads "Welcome to Perplexity - Computer in your terminal". If you aren't signed in yet, it says "Not signed in · run /login to sign in".

Type `/login`. It offers two choices:

| Choice | What it does |
|---|---|
| **Full account login** | Signs in to your Perplexity account so you can use the CLI in this terminal. It also connects this device. |
| **Just connect this device** | Lets Perplexity control this device (from the web, the desktop app, or another terminal), then exits. |

Pick **Full account login**. The CLI opens your browser so you can approve the sign-in. Over SSH, it prints a link and a one-time code to use on another device instead. If you cancel in the browser or press Ctrl-C, you're back in the terminal UI. See [Authentication](authentication.md) for the other ways to sign in.

You can also sign in from the shell before opening the UI:

```sh
perplexity login
```

## Check your access

In the terminal UI, run `/status` to see your account, device, and session, or `/doctor` to check this device's setup. From another shell, run:

```sh
perplexity account status
perplexity computer status
```

`account status` shows the Perplexity account you're signed in to, its plan or organization, and whether it has Computer and Teammates access. `computer status` shows the account Computer uses and where a new session would run, with its model and [Project](../harness/sessions.md#projects). If a command fails with "Perplexity CLI access is not enabled for this account." (exit status 6, `not_enabled`), see [Account access](authentication.md#account-access).

If anything looks wrong, run `perplexity doctor`. It checks this device's setup and prints a report. The report omits tokens and keys and shortens emails and the home directory, but it can still show device names and paths. Review it and remove private details before posting publicly. See [Troubleshooting](../troubleshooting/troubleshooting.md).

## Run an interactive session

In the terminal UI, the agent's shell and file tools work in the folder you started in. The greeting lists any instruction files on the `Using instructions:` line.

Type a prompt and press Enter:

```text
Explain how this project is structured and where the entry point is.
```

While the agent works, press Esc to stop the turn, or Ctrl-O to expand the newest step. Type `/diff` to review changes and `/help` to list commands. Press Ctrl-C twice to quit. An active turn keeps running, and you can reopen the session on the web.

If you start in your home folder or the root folder, the CLI asks before trusting it. See [Home and root folders](../harness/devices.md#home-and-root-folders).

## Run a headless session

`exec` runs one turn without the UI, prints the answer, and exits:

```sh
perplexity computer exec "List the TODO comments in this repository, grouped by file"
```

The CLI prints a `Session:` line with the session's link to standard error. Pass it to `--resume` to follow up:

```sh
perplexity computer exec --resume SESSION_LINK "Draft an issue for the top three"
```

For scripts and CI, add `--json` for NDJSON events and `--on-interaction deny` to decline approvals and connector sign-ins instead of stopping for them:

```sh
perplexity computer exec --json --on-interaction deny "Summarize the last 20 commits"
```

See [Headless exec](../automation/headless-exec.md) for events and exit codes.

## Next steps

- [Interactive terminal UI](../workflows/interactive-tui.md): layout, keys, and shell lines.
- [Devices](../harness/devices.md): connect a device so Computer can use it from the web or another terminal.
- [Cloud vs. connected device](../harness/cloud-vs-device.md): when to run in Perplexity Cloud.
- [Sessions](../harness/sessions.md): resume, fork, side chats, and incognito.
- [Migrate from Claude Code and Codex](migrate-from-claude-and-codex.md): import your chats, skills, and MCP servers.
