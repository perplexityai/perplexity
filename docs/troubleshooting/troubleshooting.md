# Troubleshooting

For exit statuses and error codes, see [Exit status and errors](../reference/cli-commands.md#exit-status-and-errors).

## Start with `perplexity doctor`

Run `perplexity doctor` first. It checks the release, your account and device sign-ins, the device connection, `config.toml`, this folder's instruction files, the terminal, and whether Perplexity answers, and it changes none of them. It exits 1 when a check fails. In a session, run `/doctor`, or `/doctor print` to put the report in the scrollback.

The report omits tokens and keys and shortens emails and the home directory, but it can still show device names and paths. Review it and remove private details before posting publicly. Then paste it into a [bug report](https://github.com/perplexityai/perplexity/issues/new?template=bug_report.yml) or `/feedback`.

## Gather more details

- Add `--debug` to a command such as `perplexity login` to see diagnostic steps and timings on standard error.
- Find diagnostic logs under `~/.perplexity/computer/logs/` (or under your `PPLX_HOME` profile). Review excerpts before you share them.
- Run `perplexity account status` to see the signed-in account and what it may do, `perplexity computer status` to see the account Computer uses, `perplexity device status` to check the default connection, or `perplexity device list` to see all saved connections.
- Run `perplexity --version` and `perplexity update --check` to see versions.
- Run `perplexity computer config list --all` to see each setting and any environment variable that overrides it.
- To report a problem, type `/feedback` in a session, or see [Get help](../../README.md#get-help).

## Install and update

| Symptom | Fix |
|---|---|
| `perplexity: command not found` right after installing | Open a new terminal, or run the `export PATH=…` line the installer printed. The installer adds `~/.local/bin` to your shell's startup file only at an interactive terminal, without `--no-modify-path`, `PERPLEXITY_NO_MODIFY_PATH`, `CI`, or `PERPLEXITY_BIN_DIR`, and for shells it knows. Otherwise add it yourself. See [PATH setup](../getting-started/install-and-update.md#path-setup) |
| `perplexity` isn't recognized on Windows | Open a new PowerShell window. If the installer said "Did not change your user PATH", run `& "$env:LOCALAPPDATA\perplexity\cli\current\perplexity.exe"` directly or add that folder to your user `PATH`. See [PATH on Windows](../getting-started/install-and-update.md#path-on-windows) |
| You don't want the installer to edit your shell startup file | Pass `--no-modify-path` or set `PERPLEXITY_NO_MODIFY_PATH=1`. To undo an earlier change, delete the block marked `# Added by the Perplexity CLI installer`. See [PATH setup](../getting-started/install-and-update.md#path-setup) |
| "release signature verification failed" or "bundle checksum mismatch" | The download didn't match Perplexity's signed release, and nothing was installed. Retry on a network you trust; if a proxy rewrites downloads, allow `releases.perplexity.ai` through unchanged |
| "downloaded dotslash.exe\|rg.exe\|perplexity.exe failed its version check; …" | Check that you're on Windows 10 version 1809 or later (or Windows 11), and check whether endpoint security or app controls blocked the executable. Then rerun `install.ps1` |
| The installer says a tool is missing | Install it and rerun. See [Install and update](../getting-started/install-and-update.md) |
| The installer refuses to replace `perplexity` | Another installation owns that command. Remove it, or set `PERPLEXITY_BIN_DIR` to another folder |
| The installer won't install an older version | Set `PERPLEXITY_ALLOW_DOWNGRADE=1` |
| An older version keeps running | Another `perplexity` comes first on your `PATH`. Find it with `command -v perplexity`, or `Get-Command perplexity -All` on Windows |
| `perplexity update` exits nonzero after installing | Some connections were busy. Run it again later, or use `perplexity update --force` to interrupt their work |
| `update_required`, exit 8 | This version is no longer served. Run `perplexity update`; retrying won't help |
| Commands print `Perplexity … is available: run "perplexity update".` | Your version is older than the oldest recommended release, or was withdrawn. Run `perplexity update` |
| The CLI updated itself | Automatic updates are on by default while a device connection runs. Turn them off with `perplexity update --auto-update off`. See [Automatic updates](../getting-started/install-and-update.md#automatic-updates) |
| `release_unavailable`, exit 7 | The release server couldn't be reached. Check your network, allow HTTPS to `releases.perplexity.ai` through any proxy or firewall, and retry |
| `perplexity update` says no valid standalone installation was found | This copy wasn't installed by the official installer (for example, a manually moved binary or a custom build). Remove it and reinstall with the [official installer](../getting-started/install-and-update.md) |
| You want to remove the CLI | See [Uninstall](../getting-started/install-and-update.md#uninstall) |

## Sign-in and access

| Symptom | Fix |
|---|---|
| `not_enabled`, exit 6 | "Perplexity CLI access is not enabled for this account." Check with your admin that Computer and the Computer role permission are on for you. See [Account access](../getting-started/authentication.md#account-access) |
| `credits_exhausted`, exit 9 | You're out of Computer credits, or a spending limit or billing setup blocks the request. Check billing on the web; retrying won't help |
| Bare `perplexity` prints the help instead of opening Computer | It opens Computer only at an interactive terminal. In a script or a pipe, or with `--json` or `--non-interactive`, it prints the help |
| You canceled sign-in | Canceling in the browser or pressing Ctrl-C returns to the terminal UI. Run `/login` to try again |
| `sign_in_required`, exit 3 | Run `perplexity login` |
| `credentials_rejected`, exit 4 | Run `perplexity login --force` |
| `enrollment_rejected`, exit 4 | The enrollment token was rejected. Ask for a new one; each token works only once |
| Sign-in fails on a corporate network | If your network blocks `www.perplexity.ai`, see [Networks that block www.perplexity.ai](../getting-started/authentication.md#networks-that-block-wwwperplexityai) |
| No browser opens | Over SSH this is expected; open the printed link on another device. Locally, run `perplexity login --no-browser` and open the link yourself |
| "Already signed in", but you want another account | Run `perplexity logout`, then `perplexity login` |
| An API key doesn't work | The Perplexity CLI signs in with your Perplexity account. API keys are for the Search API CLI. See [Which CLI do I need?](../../README.md#which-cli-do-i-need) |

For other sign-in errors, see [Sign-in errors](../getting-started/authentication.md#sign-in-errors).

## Devices

| Symptom | Fix |
|---|---|
| Computer can't reach this device | Run `perplexity device status`, then `perplexity connect`. See [Devices](../harness/devices.md) |
| The device went offline after you signed in again | Signing in stopped the connection. Run `perplexity connect` |
| `perplexity device disconnect` refuses | Work is running. Wait for it, or use `--force` to interrupt it |
| The device is signed in to the wrong account | Run `perplexity logout`, sign in to the right account with `perplexity login`, then run `perplexity connect` |
| Computer won't switch to a device | Check the device's switch mode with `perplexity device status` (add `--id ID` for another connection) or in Settings > Devices on the web. Change it with `perplexity device edit --switch-mode automatic`, `ask`, or `never`, or switch yourself with `/devices`. See [Device switch modes](../harness/devices.md#device-switch-modes) |
| Files are missing after switching devices | Switching doesn't move files or processes. Commit and push, or ask Computer to copy the files |
| `-C` or `--add-dir` is refused for another device | Use absolute paths on that device. On a remote Windows device, pass `--allow-home` with `-C` (`--add-dir` isn't supported). See [Folders on another device](../harness/devices.md#folders-on-another-device) |
| A Cloud session can't reach an internal service | Cloud sessions use your organization's Cloud network policy. Run the session on a device that can reach the service |
| `--worktree` is refused | `--worktree` works only for a new session on this device. In a session, `/worktree` also works on connected macOS and Linux devices |
| "Start in your home folder?" ignores your keys | The card answers only Enter. Pick an option with `↑`/`↓` or `1`–`4`, then press Enter. See [Home and root folders](../harness/devices.md#home-and-root-folders) |

## Why wasn't my AGENTS.md or skill loaded?

Check the `Using instructions:` line when the session starts. It lists the instruction files found for the session's folder. Instruction files and repository skills are read once per session, so start a new session with `/new` after you edit them.

| Symptom | Fix |
|---|---|
| No `AGENTS.md` is read in a Cloud session | Run on a device, or use an account skill |
| A repository `CLAUDE.md` is ignored | Computer reads `AGENTS.md` in a repository. Move the content there; `CLAUDE.md` can be a symlink to it |
| A symlinked repository `AGENTS.md` isn't listed in `Using instructions:` | Make `AGENTS.md` a regular file and point `CLAUDE.md` at it |
| An `AGENTS.md` in a subfolder is ignored | Only folders from the repository root down to the session's folder are read. Start the session in that subfolder with `-C` |
| `AGENTS.md` is ignored next to an `AGENTS.override.md` | The override replaces `AGENTS.md` in that folder. Merge them |
| The end of a long instruction file is missing | Instruction files share a size budget, and later files are truncated. Shorten them |
| A repository skill isn't used | Put it at `.agents/skills/<name>/SKILL.md` and start a new session. Repository skills don't appear in `/` or `perplexity computer skills` |
| A skill comes from a different source than expected | Another skill with the same name ranks higher. See [Skills](../extend/skills.md#where-skills-come-from) |

See [Instruction files](../extend/instruction-files.md) and [Skills](../extend/skills.md).

## Attachments and file limits

| Symptom | Fix |
|---|---|
| `@file` doesn't offer a file | `@file` offers text files in this folder up to 256 KiB. Use `/attach` for larger or binary files, and in Cloud sessions |
| A pasted path stays as text | On this device, Computer reads non-image files directly, so their paths stay as text. Use `/attach` to upload one |
| A pasted or dropped file isn't attached | Use `/attach` |
| `/attach` refuses a file | Uploads must be at least 10 bytes and at most 50 MiB, with at most 200 MiB per batch. Split large files or attach fewer files at once |
| Ctrl-V doesn't attach an image | Paste or drag the image's file path instead |

## Terminal and display

| Symptom | Fix |
|---|---|
| `perplexity computer` refuses to start with piped input | Use `perplexity computer exec`. Redirecting output alone works and selects plain mode. See [Headless exec](../automation/headless-exec.md) |
| The line-based interface appears instead of full screen | Remove what turned plain mode on: `--plain`, `PERPLEXITY_CLI_PLAIN`, `tui.plain`, `TERM=dumb`, an Emacs shell buffer, or output that isn't a terminal |
| The dictation key does nothing | If another shortcut uses Ctrl-Space, set `tui.voice_key` to `alt-v` or `f5` |
| `/call` isn't available | `/call` needs an account with access to calls. Use `/dictate` to type by voice instead |
| Colors look wrong under tmux | Add `set -as terminal-features ',xterm-256color:RGB'` to `~/.tmux.conf` |
| Images don't draw inside tmux | Add `set -g allow-passthrough on` to `~/.tmux.conf` |
| Images show as link cards | Use full screen in a terminal with Kitty, iTerm2, or Sixel graphics, and check that `tui.graphics` isn't `off` |
| Box lines are misaligned | Set `tui.ambiguous_width` to `narrow` or `wide` |
| Copy doesn't reach the clipboard | In tmux, add `set -g set-clipboard on`. Check that `tui.clipboard` isn't `false` |
| The screen is garbled | Press Ctrl-L to redraw. If it keeps happening, try `/config screen inline` or `--plain` |
| No notification when a turn ends | Set `tui.notifications` to `bell`, `osc9`, or `osc99` |
| Shell aliases don't work in `!` lines | `!` lines run in a non-interactive shell, which skips `.zshrc` and similar files. Use the full command |
| `!` is refused in a Cloud session | Use `!here <command>` (or press Alt-Enter on a `!` line) to run it on this device |

See [Interactive terminal UI](../workflows/interactive-tui.md) and [Configuration](../reference/configuration.md).

## Headless runs

| Symptom | Fix |
|---|---|
| `exec` exits 5 | The session needs input. Use `--on-interaction deny` to decline approvals and connector sign-ins. For a question, answer it with `--resume` or on the web |
| `exec` exits 124 | `--timeout` passed. Check whether the session is still running before you retry, then raise `--timeout` or split the work |
| `exec` exits 2 | Check the error text. For invalid or conflicting flags, run `perplexity computer exec --help` |

See [Headless exec](../automation/headless-exec.md).
