# CLI command reference

Common commands and flags of the Perplexity CLI. For every flag, run `perplexity <command> --help`.

## Command tree

```text
perplexity [GLOBAL OPTIONS] [COMMAND]
├── login
├── logout
├── account        status
├── connect                     (same as: device connect)
├── device
│   ├── connect | status | list | detect | setup | edit | disconnect | restore | forget | reset | enroll
├── update
├── doctor
└── computer
    ├── exec
    ├── usage | models | skills | status
    ├── gpu            status | enable | cap
    ├── projects       list | create | auto | files
    ├── automations    list | show | run | pause | resume | delete | create | edit
    ├── credentials    list | show | revoke | edit | add | add-env | add-file | rotate
    ├── connectors     list | status | connect | reconnect | disconnect | create | edit | delete | project | pin | instructions
    ├── session        list | show | open | access | stop | pending | archive | unarchive | pin | unpin |
    │                  delete | rename | side-chats | export | assets | prs | diff | usage
    ├── artifacts      list | search | open | save
    ├── import
    └── config         set | get | unset | list | path | example
```

## Global options

Global options work before or after the command.

| Flag | Description |
|---|---|
| `--json` | JSON output on stdout, for scripts. Implies `--non-interactive` (except for `login --device-auth`). |
| `--non-interactive` | Never prompt or open a browser. A command that would need to ask exits 5. |
| `--debug` | Copy diagnostic logs to stderr. In a session, they stay in the log file. |
| `-h, --help` | Show help |

`perplexity --version` (`-V`) prints the version. `perplexity --licenses` prints the path of the third-party notices file.

On a network that blocks `www.perplexity.ai`, see [Authentication](../getting-started/authentication.md#networks-that-block-wwwperplexityai).

### Confirmations

A command that asks before acting takes `-y` (`--yes`). When it can't ask (with `--json`, `--non-interactive`, or no terminal), it refuses without `-y` (exit 5). One exception: for compatibility, `device reset --json` without `--non-interactive` resets without asking, so always pass `--yes` explicitly in scripts. Commands that take `-y` include `session stop`, `session archive`, `session delete`, `device reset`, `automations create`, `edit`, and `delete`, `connectors disconnect` and `delete`, `credentials revoke`, `import`, `computer gpu cap`, and `computer exec --gpu`. `computer gpu enable` also asks, but takes only `--yes`. Both `computer gpu enable` and `computer gpu cap` refuse in CI or from a coding agent even with `--yes`.

## `perplexity`

With no command at an interactive terminal, `perplexity` starts Perplexity Computer, the same as `perplexity computer`, whether or not you're signed in; if you aren't, the welcome screen tells you to run `/login`. In a script, a pipe, or with `--json` or `--non-interactive`, it prints the help instead. Session options also work without the `computer` word, such as `perplexity --resume last` or `perplexity -p "fix the build"`.

## `perplexity login`

Signs in to your Perplexity account and this device. Over SSH and in remote development environments, it prints a link so you can approve the sign-in from another device. If you're already signed in, it says so and exits. To switch accounts, run `perplexity logout` first.

| Flag | Description |
|---|---|
| `--status` | Print this device's sign-in state as JSON. See [Check your sign-in](../getting-started/authentication.md#check-your-sign-in). |
| `--no-browser` | Print the sign-in link instead of opening a browser |
| `--browser` | Use a browser even over SSH |
| `--device-auth` (`--remote`) | Approve the sign-in from another device |
| `--account-only` | Sign in to the account without signing in this device |
| `--device-only` | Sign in this device only |
| `--email EMAIL` | Sign in with this email (implies `--account-only`) |
| `--email-code` | Sign in with a one-time code sent by email (implies `--account-only`) |
| `--force` | Sign this device in again, replacing the saved credential. It doesn't switch accounts. |
| `--expect-email EMAIL` | Require the signed-in account to have this email |
| `--device-id ID` | Sign in this saved device connection instead of the default |

If the account doesn't have CLI access, sign-in stops with "Perplexity CLI access is not enabled for this account." and exit status 6 (`not_enabled`). See [Account access](../getting-started/authentication.md#account-access).

### Sign-in events for programs

A program that drives sign-in for a person can run `perplexity login --device-auth --events --expect-email EMAIL`. `--with-account` also signs in the Perplexity account. Each line on stdout is a JSON object with an `event` field:

| Event | Fields |
|---|---|
| `authorization_required` | `url`, `expires_at` (Unix seconds), `phase`, and `match_code` for the account sign-in |
| `verifying` | An approval code was read from stdin |
| `succeeded` | `email`, `connection_stopped` |
| `failed` | `code`, `error`, `recovery` |

`phase` is `account` for the account sign-in. A sign-in can send a second `authorization_required` with a different `phase` for connecting this device; show each one. Without `--expect-email`, the program writes the approval code to stdin. Don't log or store sign-in links or codes.

## `perplexity logout`

Signs out of your account and this device. Signing out of this device stops and forgets its connection, as `device forget` does.

| Flag | Description |
|---|---|
| `--account-only` | Sign out of the account only; this device stays connected |
| `--device-only` | Sign out of this device only; your account stays signed in |
| `--device-id ID` | Sign out this saved device connection instead of the default |

In a session, `/logout` asks which to sign out of: the account only, this device only, or both. It asks only when both are signed in, and confirms before it acts. See [Sign out](../getting-started/authentication.md#sign-out).

## `perplexity account status`

Shows the signed-in Perplexity account, its plan or organization, and whether it has Computer and Teammates access. `--json` prints it as an object.

## `perplexity doctor`

Checks this device's setup and prints a report: the release, both sign-ins, the device connection, `config.toml`, this folder's instruction files, the terminal, and whether Perplexity answers. It changes none of them. The report omits tokens and keys and shortens emails and the home directory, but it can still show device names and paths. Review it and remove private details before posting publicly. It exits 1 when a check fails. In a session, use `/doctor`, or `/doctor print` to put the report in the scrollback. See [Troubleshooting](../troubleshooting/troubleshooting.md).

## Status commands

| To check | Run |
|---|---|
| The account and what it may do | `perplexity account status` |
| The account, Computer access, and new-session defaults | `perplexity computer status` |
| This device's whole setup, as a shareable report | `perplexity doctor` |
| This device's connection | `perplexity device status` |
| This device's saved sign-in | `perplexity login --status` |
| Credit balance | `perplexity computer usage` |
| Managed GPU state, spend, and spend cap | `perplexity computer gpu status` |

## `perplexity device`

Manages this device's connection to Perplexity Computer. `perplexity connect` and a bare `perplexity device` both run `device connect`. See [Devices](../harness/devices.md).

| Subcommand | Description |
|---|---|
| `connect` | Connect this device in the background |
| `status` | Show the connection's status |
| `list` | List saved and running connections |
| `detect [--test] [HOST...]` | List the SSH hosts in your SSH config, or check the ones you name. `--test` also tries to reach each one. |
| `setup HOST...` | Install the CLI on SSH hosts and connect them. See [Set up SSH hosts](../harness/devices.md#set-up-ssh-hosts). |
| `edit [ID] [--name NAME] [--switch-mode MODE]` | Change a device's display name, or when Computer may switch a session to it: `automatic`, `ask`, or `never` (only when you pick it) |
| `disconnect [--force]` | Stop a connection, keeping its sign-in. `--force` interrupts running work. |
| `restore` | Restart a saved connection, unless you disconnected it |
| `forget` | Stop and forget a connection and its sign-in, so it can connect to a different account |
| `reset [-y]` | Stop all connections, interrupting running work, forget every saved connection in this profile, and sign the CLI out of your Perplexity account. It asks first; `-y` skips the question (see [Confirmations](#confirmations) for the `--json` exception). The Perplexity desktop app isn't affected. |
| `enroll` | Connect this device with a single-use enrollment token read from standard input. See [Enroll a device](../harness/devices.md#enroll-a-device-with-a-token). |

`--id ID` picks a saved connection other than the default, for every subcommand except `list`, `detect`, `setup`, `enroll`, and `reset`.

### `perplexity device setup`

| Flag | Description |
|---|---|
| `--name NAME` | Display name, with one host only |
| `--install-only` | Install the CLI without connecting |
| `--no-connect` | Install and sign in, but don't start the connection |
| `--upgrade` | Install the newest release even if a host already has the CLI |
| `--concurrency N` | Hosts to set up at once. Default 4, up to 16. |
| `--events` | Print progress as JSON lines |

### `perplexity device connect`

| Flag | Description |
|---|---|
| `--name NAME` | Display name. Defaults to the host name. |
| `-C, --cwd DIR` | The folder sessions start in. Defaults to the current folder. It doesn't restrict file access. |
| `--expose-port PORT` | Expose a local model service port. Repeatable, up to 16. `--port-auth-file PORT=PATH` gives its bearer key. `--no-expose-ports` clears saved exposed ports. |
| `--ports-only[=true\|false]` | Allow only exposed ports, not commands, files, or tools |
| `--no-events[=true\|false]` | Don't send connection diagnostics |

The `[=true|false]` forms need the `=`.

## `perplexity update`

Installs the newest release, then moves this installation's running device connections to it. Busy connections are skipped.

| Flag | Description |
|---|---|
| `--check` | Report installed and available versions without installing. Exits 0 either way. |
| `--no-restart` | Install without restarting device connections |
| `--force` | Also restart busy connections, interrupting their work |
| `--auto-update on\|off` | Turn hourly automatic updates on (the default) or off for this installation. Can't be combined with the other flags. |

`update` verifies the release's signature and checksum before installing. See [Install and update](../getting-started/install-and-update.md#update) and [Automatic updates](../getting-started/install-and-update.md#automatic-updates).

## `perplexity computer`

Starts an interactive session. It needs a terminal on stdin; for scripts, use [`exec`](#perplexity-computer-exec). See [Interactive terminal UI](../workflows/interactive-tui.md).

| Flag | Description |
|---|---|
| `-p, --prompt TEXT` | Start with this prompt |
| `--attach FILE` | Attach a file to the first prompt. Repeatable. |
| `--device DEVICE` | Pick `here`, `cloud`, or a device name or ID. See [`defaults.device`](configuration.md#defaults). |
| `-C, --cwd DIR` | Folder the session works in. Defaults to the current folder. |
| `--add-dir DIR` | Another folder the session can access. Repeatable, up to 10. Connected devices only, and not remote Windows devices. |
| `--worktree[=NAME]` | Start the new session in a Git worktree on this device, on branch `worktree/NAME`: an existing one by name, or a new one |
| `--allow-home` | Start in a home or root folder without asking to trust it. Also required with `-C` when targeting a remote Windows device. |
| `--resume [SESSION]` | Resume a session by ID, link, or `last`. Without a value, pick from a list. |
| `--fork SESSION` | Start a new session from a copy of SESSION's history |
| `--side SESSION` | Ask in a new side chat of SESSION |
| `--skill NAME` | Use this skill for the first message |
| `--model MODEL` / `--effort LEVEL` | Model or mode, and reasoning effort, for a new session. List them with `perplexity computer models --efforts`. |
| `--incognito` | No memory, and the session is deleted after a day |
| `--project PROJECT` / `--no-project` | File a new session in this Project, or in none |
| `--plain` | Use the line-based interface |
| `--alt-screen` / `--no-alt-screen` | Draw on the alternate screen, or inline in scrollback |
| `--verbose[=0-4]` | Show steps and their output, from 0 (off) to 4 (everything). Bare `--verbose` is 1. |

`--resume` keeps the session's device, Project, and model. `--side` keeps the device but accepts `--model`. `--incognito` can't be combined with `--fork` or `--side`; those inherit incognito from their source.

With `--device` naming another device, `-C` and `--add-dir` take absolute folders on that device; see [Devices](../harness/devices.md).

### `perplexity computer exec`

```text
perplexity computer exec [OPTIONS] [PROMPT | -]
```

Runs one prompt without the terminal UI and prints the answer. It takes the session options above except `-p`, `--plain`, and the screen options. See [Headless `exec`](../automation/headless-exec.md).

### Account and catalog

| Command | Description |
|---|---|
| `perplexity computer status` | The account, Computer access, and new-session defaults |
| `perplexity computer usage` | Credit balance |
| `perplexity computer models [--efforts]` | Models and modes for new sessions, and each one's reasoning efforts |
| `perplexity computer skills` | The skills you can use. See [Skills](../extend/skills.md). |

### `perplexity computer gpu`

Manages the GPU that Cloud sessions can use. See [Managed GPU](../harness/gpu.md).

| Command | Description |
|---|---|
| `gpu status` | Whether a new Cloud session can use the GPU, with its state, your credits, spend cap, active runs, and time limit |
| `gpu enable --cap USD` | Turn the GPU on and set its spend cap. If it's already on, only the cap changes. Asks first unless you pass `--yes`. |
| `gpu cap USD` | Replace the spend cap. Asks first unless you pass `-y` or `--yes`. |

USD is a whole number of US dollars from 1 to 5000. `gpu enable` and `gpu cap` don't run in CI, from a coding agent, or as a command Computer runs. All three take `--json`.

### `perplexity computer projects`

| Subcommand | Description |
|---|---|
| `list` | List Projects |
| `create TITLE` | Create a Project |
| `auto on\|off` | Turn automatic Project filing on or off for this checkout (default `on`) |
| `files PROJECT [--search TEXT] [--limit N]` | List a Project's top folder, or search its file paths |

### `perplexity computer automations`

See [Automations](../extend/automations.md).

| Subcommand | Description |
|---|---|
| `list` | List automations |
| `show AUTOMATION` | Show an automation and its recent runs |
| `run AUTOMATION` | Run an automation now |
| `pause AUTOMATION` / `resume AUTOMATION` | Pause or resume an automation |
| `delete AUTOMATION [-y]` | Delete an automation and its sessions |
| `create --name NAME (--prompt TEXT \| --from-file PATH) --schedule SCHEDULE` | Create a scheduled automation. Also takes `--timezone`, `--project`, and `--one-session`. |
| `edit AUTOMATION [OPTIONS]` | Change only the options given. `--no-project` removes the automation from its Project and pauses it. |

### `perplexity computer credentials`

See [Credentials](../extend/credentials.md). Commands take `--project PROJECT` to use a Project's vault, and `add*` commands take `--organization` for the organization's vault (admins only).

| Subcommand | Description |
|---|---|
| `list` | List credentials |
| `show CREDENTIAL` | Show a credential's details |
| `revoke CREDENTIAL [-y]` | Revoke a credential |
| `edit CREDENTIAL --approval ask\|always` | Choose whether Computer asks before each use |
| `add --host HOST [--header HEADER \| --query-param PARAM \| --username USER]` | Add an API credential for a host. It's sent as a bearer token unless you choose another form. |
| `add-env NAME (--project PROJECT \| --organization)` | Add or replace an environment variable for a Project's or the organization's sessions |
| `add-file PATH` | Add a secret file for sessions, up to 64 KiB |
| `rotate CREDENTIAL [--from-file PATH]` | Replace a credential's secret |

Secrets are read from a hidden prompt, or from stdin when piped.

### `perplexity computer connectors`

See [Connectors and MCP](../extend/connectors-and-mcp.md).

| Subcommand | Description |
|---|---|
| `list` | List connected connectors |
| `status CONNECTOR` | Show a connector's status and accounts |
| `connect CONNECTOR` / `reconnect CONNECTOR` | Connect a connector, add an account, or sign in again |
| `disconnect CONNECTOR [--account ACCOUNT \| --all] [-y]` | Disconnect an account |
| `create NAME --url URL [--auth oauth\|api-key\|none]` | Add a custom remote MCP connector. The URL must be `https://`. |
| `edit CONNECTOR [--name NAME] [--description TEXT]` | Edit a custom connector |
| `delete CONNECTOR [-y]` | Delete a custom connector |
| `project CONNECTOR --project PROJECT` | Show a connector's settings in a Project |
| `pin CONNECTOR --project PROJECT (--account ACCOUNT \| --default)` | Choose the account a Project uses |
| `instructions CONNECTOR --project PROJECT (--from-file PATH \| --clear)` | Set or clear a connector's instructions in a Project |

### `perplexity computer session`

Alias: `perplexity computer sessions`. SESSION is a session ID, a session link, or `last` (this folder's latest session). `SESSION...` takes several. Older command names still work; see [Older names](glossary.md#older-names).

| Subcommand | Description |
|---|---|
| `list` | List sessions |
| `show SESSION` | Show a session |
| `open SESSION [--no-browser]` | Open a session in the browser, or print its link |
| `access SESSION [--open]` | Show who can open a session's link |
| `stop SESSION [-y]` | Stop a session's running turn |
| `pending SESSION` | Show what a session is waiting on |
| `archive SESSION... [-y]` / `unarchive SESSION...` | Archive or unarchive sessions |
| `pin SESSION...` / `unpin SESSION...` | Pin or unpin sessions |
| `delete SESSION... [-y]` | Delete sessions permanently |
| `rename SESSION --title TEXT` | Rename a session |
| `side-chats SESSION` | List a session's side chats |
| `export SESSION [-o PATH]` | Export a session's transcript as Markdown. Without `-o`, write to stdout. |
| `assets list SESSION` / `assets save SESSION [FILE...] [--to DIR]` | List or save a session's files |
| `prs SESSION` / `diff SESSION` / `usage SESSION` | A session's pull requests, changes, or credit usage |

Common `session list` flags: `--project PROJECT`, `--no-project`, `--prefer-here` (this folder's recent sessions first), `--teammate NAME` (a Teammate's chat and its newest workers), `--search TEXT`, `--archived`, `--all`, `--limit N` (up to 50), and `--cursor CURSOR` for the next page. Incognito sessions are left out unless you pass `--incognito` (only incognito sessions) or `--include-incognito`; both list only the ones this device started or opened.

### `perplexity computer artifacts`

Find and save files from your library and Projects.

| Subcommand | Description |
|---|---|
| `list` | List files, newest first |
| `search QUERY` | Search files by name or content |
| `open ARTIFACT` | Check that you can open a file and print its web link |
| `save ARTIFACT... [--to DIR]` | Save files to this device (default: the `[assets] folder` setting, else Downloads) |

ARTIFACT is a file ID or a `/computer/a/` link. `list` and `search` take `--project`, `--type` (such as `PDF_FILE`), and `--limit`.

### `perplexity computer import`

```text
perplexity computer import [claude] [codex] [OPTIONS]
```

Imports Claude Code and Codex chats, skills, commands, and remote MCP servers. Each imported chat becomes a new session with a copy of its transcript, after the CLI redacts detected secrets. See [Migrate from Claude Code and Codex](../getting-started/migrate-from-claude-and-codex.md).

| Flag | Description |
|---|---|
| `claude`, `codex` | Agents to import from. Default: both. |
| `--only KIND` | `chats`, `skills`, `instructions`, `mcp`, or `memory`. Repeatable. Instructions and memory are listed, not imported. |
| `--since AGE\|DATE` | Chats changed within AGE (`12h`, `30d`), since DATE, or `all`. Default `30d`. |
| `--only-here` / `--all` / `--dir DIR` | Chats from this checkout (the default inside one), every folder, or DIR |
| `--search TEXT` | Chats whose title or prompts contain TEXT |
| `--session ID` | Import this chat by session ID or file. Repeatable. |
| `--limit N` | Maximum chats to list. Default `50`, up to `1000`. |
| `--device DEVICE` | Where to run chats whose folder is missing: `here`, `cloud`, or a device |
| `--from-checkout` | Also import this checkout's skills, commands, and MCP servers |
| `--check-similar` | Send each new skill's text to list similar skills you already have |
| `--dry-run` | Show what would be imported |
| `-y` | Don't ask. Without `--limit` or `--session`, it refuses more than 5 chats. |

### `perplexity computer config`

Reads or changes `config.toml`. See [Configuration](configuration.md).

| Subcommand | Description |
|---|---|
| `set KEY VALUE` | Set a value |
| `get KEY` / `unset KEY` | Print a setting, or restore its default |
| `list [--all]` | List saved settings. `--all` lists every setting with its value and default. |
| `path` | Print the config file path |
| `example [--keymap]` | Print an example `config.toml` with the defaults. `--keymap` prints only the keyboard shortcut sections. |

## Exit status and errors

The exit status follows from the error's `code`, so scripts can branch on either.

| Status | Meaning | Codes |
|---|---|---|
| 0 | Success | |
| 1 | Any other failure | Every code not listed below, such as `status_unavailable`, `runtime_failed`, `connect_timed_out`, `login_failed`, `credential_save_failed`, and `connect_failed` |
| 2 | Bad flags or arguments, an unknown session or setting | `invalid_arguments`, `invalid_request`, `unknown_key` |
| 3 | Sign-in required | `sign_in_required` |
| 4 | The sign-in, login code, or enrollment token was rejected | `credentials_rejected`, `invalid_code`, `login_denied`, `login_expired`, `enrollment_rejected` |
| 5 | Input or confirmation needed but the CLI can't ask | `interaction_required`, `confirmation_required` |
| 6 | Perplexity CLI access is not enabled for this account | `not_enabled` |
| 7 | Temporarily unavailable. Retry later. | `auth_unavailable`, `rate_limited`, `service_unavailable`, `privacy_unread`, `release_unavailable` |
| 8 | This CLI version is no longer served. Run `perplexity update`; retrying won't help. | `update_required` |
| 9 | Out of Computer credits, or blocked by a spending limit or billing setup. Only billing on the web clears it. | `credits_exhausted` |
| 124 | The `computer exec --timeout` limit expired | |
| 129, 130, 131, 143 | Interrupted by SIGHUP, SIGINT (Ctrl-C), SIGQUIT, or SIGTERM | |

With `--json`, a failure is one object on stdout: `{"error":"…","code":"…"}`, plus `"recovery"` when present. `computer exec --json` reports it as an NDJSON `error` event, and `login --events` as a `failed` event.

- For most commands, `recovery` is `sign_in` (exit 3 or 4) or `retry` (exit 7). `login` and `device` commands set it per error code and also use `start_fresh` and `none`.
- Match on the status or `code`, not the `error` text.

`connect_timed_out` means the connector sign-in wasn't seen in time. Run `perplexity computer connectors status CONNECTOR`; a sign-in finished later still connects it.

## Related pages

- [Slash commands and shortcuts](slash-commands-and-shortcuts.md)
- [Configuration](configuration.md)
- [Glossary](glossary.md)
