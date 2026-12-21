# Devices

A device is a computer a session can run on: this one, a connected one, or Cloud. A connected device can be your laptop, a workstation, a build server, or a VM. The agent stays in Perplexity's cloud; the device runs its commands and file operations. For how a connected device compares with Perplexity Cloud, see [Cloud vs. connected device](cloud-vs-device.md).

## Connect a device

On the device you want to connect:

```sh
perplexity login
perplexity connect
```

`perplexity connect` (the same as `perplexity device connect`, or `perplexity device` with no subcommand) starts a background connection that keeps running after you close the terminal. Sessions you start anywhere, including the web, can use the device.

In the terminal UI, `/login` and its **Just connect this device** choice does the same: it signs this device in so Perplexity can control it, then exits. See [Authentication](../getting-started/authentication.md#sign-in-from-the-terminal-ui).

| Flag | Effect |
|---|---|
| `--name NAME` | Name shown in Computer (default: this device's name) |
| `-C DIR` | Folder sessions start in (default: the current folder) |
| `--ports-only` | Allow only exposed ports. Computer can't run commands or use files or tools on the device |
| `--expose-port PORT` | Let Computer reach a local model service on this port (repeatable, up to 16). Add `--port-auth-file PORT=PATH` for a bearer key; `--no-expose-ports` clears saved ports |
| `--no-events` | Don't send connection diagnostics |

```sh
perplexity connect --name build-server -C /srv/app
```

`perplexity connect` works on macOS, Linux, and Windows. You can open a web terminal for a connected device from a session on perplexity.ai.

## Manage connections

| Command | Effect |
|---|---|
| `perplexity device status` | Show connection status |
| `perplexity device list` | List saved and running connections on this device |
| `perplexity device edit --name NAME` | Rename a device (the older name still works; see [Older names](../reference/glossary.md#older-names)) |
| `perplexity device edit --switch-mode MODE` | Set whether Perplexity may switch sessions to the device: `automatic` (or `auto`), `ask`, or `never`. See [Device switch modes](#device-switch-modes) |
| `perplexity device disconnect` | Stop a connection and keep its sign-in. Add `--force` to interrupt running work |
| `perplexity device restore` | Restart a saved connection, unless you disconnected it on purpose |
| `perplexity device forget` | Stop a connection and remove it and its sign-in |
| `perplexity device reset` | Stop every connection, forget every saved connection in this profile, and sign the CLI out of your Perplexity account. This interrupts running work, so it asks first; `--yes` skips the question. With `--json` and without `--non-interactive` it resets without asking, so always pass `--yes` explicitly in scripts. The desktop app isn't affected |

Except for `list` and `reset`, these commands act on the default connection. Pass `--id ID` (from `perplexity device list`) to pick another one; `device edit` also takes the ID as its argument. Add `--json` for scripts.

If a command fails with `sign_in_required` (exit status `3`), run `perplexity login`. For other codes, see [Exit status and errors](../reference/cli-commands.md#exit-status-and-errors).

## Set up SSH hosts

From a device where you're signed in, you can install, sign in, and connect Perplexity on the hosts in your SSH configuration:

| Command | Effect |
|---|---|
| `perplexity device detect` | List the SSH hosts you've configured. Add `--test` to check SSH reachability and CLI status on each, or name `HOST`s to check only those |
| `perplexity device setup HOST...` | Install, sign in, and connect Perplexity on each host (SSH aliases or `user@host`) |

`device setup` options:

| Flag | Effect |
|---|---|
| `--install-only` | Install the CLI only; skip sign-in and connection |
| `--no-connect` | Install and sign in, but don't start the background connection |
| `--upgrade` | Reinstall or upgrade the CLI even if a compatible version is present |
| `--name NAME` | Name shown in Computer (one host only) |
| `--concurrency N` | Hosts to set up in parallel (default 4, up to 16) |
| `--events` | Stream NDJSON progress events on standard output |

On Windows SSH hosts, OpenSSH terminates background processes when the SSH session closes, so pass `--no-connect` (then run `perplexity connect` from a Windows terminal or RDP session) or `--install-only`.

## Enroll a device with a token

`perplexity device enroll` signs this device in with an enrollment token read from standard input. Enrollment tokens are for managed rollouts: your organization's admin issues them, so you don't create one yourself.

On macOS and Linux:

```sh
perplexity device enroll < enrollment-token.txt
```

On Windows, in PowerShell:

```powershell
Get-Content -LiteralPath .\enrollment-token.txt -Raw | perplexity device enroll
```

The token is single-use and is never accepted as an argument, so it doesn't end up in your shell history or process list. The enrollment names the connection, which then connects as `perplexity device connect` does; `perplexity device restore` brings it back after a reboot. A rejected token fails with `enrollment_rejected` (exit status `4`).

## Choose a device for a session

`--device` picks where a new session's tools run:

| Value | Device |
|---|---|
| `here` | This device (default) |
| `cloud` | Perplexity Cloud |
| A device name or ID | That connected device |

```sh
perplexity computer --device build-server -C /srv/app
perplexity computer exec --device cloud "Summarize the latest Kubernetes release notes"
perplexity computer config set defaults.device cloud    # change the default
```

If this device isn't connected when a session needs it, the CLI tells you to run `perplexity connect` here, or to use `/devices cloud` to run in Cloud.

## Session folders

| Option | Effect |
|---|---|
| `-C DIR` | The folder the session starts in |
| `--add-dir DIR` | An extra folder the session can work in. Repeatable, up to 10 |
| `--worktree[=NAME]` | Start in a new Git worktree. This device only; see [Worktrees](sessions.md#worktrees) |

### Folders on another device

When `--device` names another device, `-C` and `--add-dir` refer to folders on that device:

- Use absolute paths on that device. Paths with `.` or `..` segments are refused.
- A missing folder fails with exit status `2`.
- Without `-C`, the session starts in the folder that device last used.
- A Windows device takes `-C` but not `--add-dir`. The CLI can't check a Windows folder before the session starts, so pass `--allow-home` with an absolute path, for example `perplexity computer --device pc -C 'C:\src\app' --allow-home`. If the device has no saved folder, `-C` is required.

### Home and root folders

A session in your home folder or the filesystem root could read, change, and run anything there, so the terminal UI asks first with a card such as "Start in your home folder?":

| Choice | Effect |
|---|---|
| Trust it for this session | Start here for this run only |
| Always trust home and root folders | Start here, and save `binding.allow_home = true`, which lets sessions start in home and root folders on every device without asking |
| Run somewhere else… | Open the `/devices` picker to choose Cloud, another device, or another folder |
| Quit | Leave without starting (exit status `2`) |

The card answers only Enter. Move the highlight with `↑`/`↓` or `1`–`4`, then press Enter. Typed letters never pick an answer, so a prompt you were already typing can't answer the card by accident. Esc moves the highlight to Quit without choosing it, and Ctrl-C leaves at once (exit status `2`).

`exec` and other devices don't ask; they refuse such a folder with exit status `2`. Pass `--allow-home` or set `binding.allow_home = true` to allow it.

## Switch devices in a session

Type `/devices` to open the picker, or name the device:

| Command | Effect |
|---|---|
| `/devices NAME` or `/devices ID` | Move the session to that device |
| `/devices cloud` | Move the session to Cloud |
| `/devices here` | Move it back to this device |
| `/devices back` | Undo a move Computer made on its own |

Once the session has a prompt, the move applies on your next follow-up. Files and running processes don't move with it; see [What a switch carries](cloud-vs-device.md#what-a-switch-carries-and-what-it-doesnt).

## Device switch modes

Computer can also move a session on its own, when you ask ("run the tests on build-server") or the session needs a device. Each device's switch mode controls this. Change it on the web under Settings > Devices, or with `perplexity device edit --switch-mode automatic|ask|never`. The device the session already uses is always allowed.

| Mode | `--switch-mode` | What Computer does |
|---|---|---|
| Automatically | `automatic` (or `auto`) | Switches to the device when you ask or the session needs it |
| Ask first (default) | `ask` | Asks for approval first |
| Never | `never` | Never switches to the device on its own; it's used only when you pick it |

## When a device disconnects

If a device goes offline during a session, Computer reports it and stops; it doesn't move the session to Cloud. Run `perplexity connect` on the device again, or pick another device with `/devices`.

## Next steps

- [Sessions](sessions.md)
- [Extend Perplexity Computer](../extend/overview.md)
