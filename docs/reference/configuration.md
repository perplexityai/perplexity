# Configuration

The Perplexity CLI reads its settings from command-line flags, environment variables, and one TOML file, in that order of precedence.

## Config file

| Item | Location |
|---|---|
| Default | `~/.perplexity/computer/config.toml` (on Windows, `%USERPROFILE%\.perplexity\computer\config.toml`) |
| With `PPLX_HOME` set | `$PPLX_HOME/.perplexity/computer/config.toml` |
| With `PERPLEXITY_CLI_CONFIG` set | The file that variable names |

- `PPLX_HOME` must be an absolute path. It replaces your home folder for all CLI state, so it gives you a separate sign-in, history, and settings.
- `PERPLEXITY_CLI_CONFIG` changes only the config file path.
- `perplexity computer config path` prints the path in use.

A slash command such as `/model <name>` or `/verbose 2` changes this run only. Changes made through `/config` or `/theme` are saved to `config.toml`.

Unknown keys and invalid values print a warning and keep the default, except that an invalid `defaults.device` or `shared_host` falls back to `cloud` or `true`. If the file isn't valid TOML or has a newer `version`, the CLI warns and uses the defaults, but new sessions run in Cloud and nothing is kept on this device until you fix it.

## Read and change settings

```sh
perplexity computer config set tui.screen inline
perplexity computer config get tui.screen
perplexity computer config unset tui.screen
perplexity computer config list          # saved settings
perplexity computer config list --all    # every setting, its values, default, and any override
perplexity computer config example       # an example config.toml with the defaults
```

`config set` reads VALUE as TOML when it's valid (`true`, `40`, `"quoted"`) and as text otherwise.

In a session, `/config` opens grouped menus, `/config <key>` jumps to one setting, and `/config setup` walks you through theme, look, and output preset with previews.

```toml
version = 1

[defaults]
device = "cloud"
timezone = "America/New_York"
verbose = 1

[assets]
save = "auto"
folder = "~/Downloads/computer"

[tui]
screen = "inline"
theme = "perplexity-dark"
notifications = "bell"

[presets]
1 = "Summarize the diff"
```

## Output presets

`/config output <preset>` sets several output settings at once.

| Preset | Shows | Steps kept | Diffs | Step detail |
|---|---|---|---|---|
| `computer` (default) | Updates with their step counts, diffs as one row | Last 3 | Head | 0 |
| `focus` | The newest step only, diffs as one row | Last 1 | Head | 0 |
| `review` | Every update and edit's lines; other steps folded | Last 3 | Lines | 0 |
| `timeline` | Every update and step, edits drawn inline | All | Lines | 0 |
| `terminal` | Every step, inline edits, and each command's output tail | All | Lines | 1 |
| `debug` | Every step's full command, output, and notes | All | Lines | 4 |

## Settings

Keys are written as `section.key`. In `config.toml`, put the key under its section header, such as `screen = "full"` under `[tui]`. `shared_host` and `version` go at the top of the file, before any section.

### `[binding]`

| Key | Values | Default | Description |
|---|---|---|---|
| `binding.allow_home` | true or false | false | Let a session use your home or root folder as its working folder without prompting. |

### `[defaults]`

| Key | Values | Default | Description |
|---|---|---|---|
| `defaults.model` | a model or mode name, as /model lists it | the account's default | The model or mode new sessions start on. /config model saves it. |
| `defaults.effort` | an effort level, as /effort lists it | the model's own default | The effort new sessions start on. /config effort saves it. |
| `defaults.verbose` | a step detail level from 0 to 4 | 0 | The step detail sessions start on; /verbose changes it for one run. |
| `defaults.project` | a Project ID or exact title | none, or the checkout's repository Project | The Project new sessions are filed in. |
| `defaults.timezone` | an IANA time zone, such as `America/New_York` | the system's zone, else `UTC` | The zone Computer schedules in and writes dates in. `TZ`, when it names an IANA zone, overrides it. Set it when the system's zone isn't yours, as on a cloud server kept on UTC. Other values, such as `local` or a POSIX rule, are rejected. |
| `defaults.device` | `here` or `cloud` | `here` | Where new sessions run when you pass no `--device`, `-C`, or `--add-dir`: this device or Perplexity Cloud. Older releases wrote `defaults.target` or `binding.default`; the CLI still reads them. |
| `defaults.extended_context` | true or false | true | Ask for extended context on new Computer sessions, so long sessions keep more history before it's summarized. false leaves it to your account setting. |

### `[projects]`

| Key | Values | Default | Description |
|---|---|---|---|
| `projects.auto_repo` | true or false | true | File a checkout's new sessions in its repository's Project. |

### `[transcripts]`

| Key | Values | Default | Description |
|---|---|---|---|
| `transcripts.save` | true or false | true, or false with shared_host | Keep each session's transcript as JSON lines on this device. |
| `transcripts.full` | true or false | false | Read each kept transcript back to the session's first turn in the background, not just the turns on screen. |

### `[assets]`

| Key | Values | Default | Description |
|---|---|---|---|
| `assets.save` | ask or auto | ask | ask leaves files for /outputs to save; auto saves them as each turn ends, in exec too. |
| `assets.folder` | a folder; ~/ is your home folder | this device's Downloads folder | Where the session's files are saved. |

### `[tui]`

| Key | Values | Default | Description |
|---|---|---|---|
| `tui.plain` | true or false | false | Use line-based plain mode instead of the terminal UI. |
| `tui.reduced_motion` | true or false | false | Draw without animation. |
| `tui.mouse` | auto, wheel or off | auto | auto: full screen takes clicks, drags, and the wheel. wheel: the terminal keeps its own selection; the wheel scrolls. off: no mouse. |
| `tui.graphics` | auto or off | auto | auto: draw images and media previews in full screen where the terminal supports it. off: text-only cards and links. |
| `tui.attachment_previews` | true or false | true | Show preview cards for staged attachments in full screen, instead of the one-line Attached: bar. |
| `tui.hyperlinks` | true or false | true where the terminal supports it | false turns clickable links off. |
| `tui.clipboard` | true or false | true where the terminal supports it | false stops copying to the system clipboard. |
| `tui.copy_on_select` | true or false | true | Copy text selected with the mouse in full screen when you release the button. |
| `tui.code_wrap` | true or false | false | Wrap long code lines in full screen instead of cutting them at the edge. Alt-W toggles it. |
| `tui.shift_release_switches` | true or false | false | Releasing Shift in the Shift-Tab session switcher opens the chosen session, without Enter. |
| `tui.fullscreen_exit` | summary or transcript | summary | What quitting full screen leaves in the shell: how to resume the session, or the conversation too. |
| `tui.opener` | true, book or false | true | The animated opening screen. book unfolds and turns the mark without the ripple; false starts at the prompt with the header alone. |
| `tui.theme` | perplexity, terminal, perplexity-dark, perplexity-light or a palette /theme lists | perplexity | The colors sessions start with; /theme and /config save it. |
| `tui.theme_background` | theme or terminal | theme | theme: in full screen, a theme with its own background paints the whole screen. terminal: every theme is drawn on the terminal's own background. |
| `tui.screen` | inline, full or auto | auto | Draw in the terminal's scrollback, full screen, or full screen where it works well. |
| `tui.composer` | bottom or follow | bottom | Inline, keep the composer at the bottom of the screen, or right under the conversation. |
| `tui.progress` | timeline or minimal | timeline | Show the agent's notes and progress messages as it works, or only its steps and answer. |
| `tui.steps` | last-1, last-3, last-5 or all | last-3 | How many finished steps of a turn stay by the composer. |
| `tui.diffs` | head or lines | head | How a diff shows at step detail 0: head is one row with the file and counts; lines also draws the changed lines. |
| `tui.left_opens_tasks` | true or false | true | false makes Left on an empty prompt move the cursor, not open the session switcher. |
| `tui.panes` | true or false | true | true gives full screen a session list and agents' desks beside the transcript. |
| `tui.wide_margin` | off, 1, 2, 4, 10%, 20% or 30% | 1 | The gutter on each side of the full-screen chat, in columns or a share of its width. Ignored in inline mode. |
| `tui.task_list` | 10, 20 or 50 | 20 | How many sessions each session-list group shows, and each Load more adds. |
| `tui.task_list_width` | 24 to 80 | 40 | The session list's columns; < and > in the list change it. |
| `tui.task_list_wrap` | true or false | true | false cuts session-list titles to one row; w in the list toggles it. |
| `tui.task_list_order` | recent or stable | recent | stable keeps listed sessions in place as they update, new ones above; o in the list toggles it. |
| `tui.workers` | count, names, states or off | count | How the status bar shows the open chat's active workers. |
| `tui.status_bar` | default, compact, minimal, or a list of items | default | What the status bar shows. Run `perplexity computer config list --all` for the items a list can name. |
| `tui.task_line` | true or false | true | false hides the Session: row with the open session's title, ID, and pull request. |
| `tui.ambiguous_width` | auto, narrow or wide | auto | How wide the terminal draws ambiguous characters such as the middle dot and box-drawing lines; auto measures it at start, and wide draws the CLI's own lines and dots in ASCII. |
| `tui.voice_key` | ctrl-space, alt-v, f5 or off | ctrl-space | The key that starts and stops voice dictation; /dictate works with any. |
| `tui.voice_language` | auto or a language code | auto | The language dictation listens for; auto detects it. |
| `tui.call_voice` | gravo, kyrin, nuvix, rylth, solva, syla, torma or velox | kyrin | The voice /call answers in, from the next call. |
| `tui.history` | true or false | true, or false with shared_host | Keep prompts for Up and Ctrl-R. |
| `tui.title` | task, folder, branch, device, or off | task | What the terminal's tab and window title shows: the session's name, the folder's name, the Git branch, the device, or nothing (off stops setting the title). |
| `tui.notifications` | auto, off, bell, osc9 or osc99 | auto, or off with shared_host | How the terminal alerts you; auto picks a desktop notification where the terminal shows one, else the bell. |
| `tui.notifications_when` | unfocused or always | unfocused | Alert only while you're in another window or tab, or always. |
| `tui.notifications_for` | all or attention | all | Alert for every event, or only for approvals, questions, and anything else that needs you. |

### Look and colors

The `[tui]` chrome keys (`tui.style`, `tui.borders`, `tui.bubbles`, `tui.time_position`, `tui.gradients`, `tui.badges`, and others) and the `[tui.colors]` keys change how the interface looks. `/config setup` and the UI style menu in `/config` set the main ones with previews. Run `perplexity computer config list --all` for every key and its values.

### `[presets]`

`presets.1` through `presets.9` hold reusable prompts for `/presets`.

### `[updates]`

| Key | Values | Default | Description |
|---|---|---|---|
| `updates.check` | true or false | true | false stops checking for a newer release at launch, and the update notices other commands print. |

Hourly automatic updates are a setting of the installation, not of `config.toml`. Turn them on or off with `perplexity update --auto-update on|off`. See [Automatic updates](../getting-started/install-and-update.md#automatic-updates).

### `[telemetry]`

| Key | Values | Default | Description |
|---|---|---|---|
| `telemetry.enabled` | true or false | true | When false, a signed-in run sends no usage events. Events name which features and commands are used and which errors are shown, never what you typed or named. `DO_NOT_TRACK`, `PERPLEXITY_CLI_DISABLE=telemetry`, `--incognito`, and an organization's always-incognito policy also turn them off. See [Usage telemetry](../security/privacy-and-enterprise.md#usage-telemetry). |
| `telemetry.import_outcomes` | true or false | false | When true, `perplexity computer import` sends each item's kind, source, outcome, and reason code, with nothing named, unless `telemetry.enabled` is false. |

### Top-level keys

| Key | Values | Default | Description |
|---|---|---|---|
| `shared_host` | true, false or auto | auto, which is false for now | On a shared device, notifications, prompt history, and local transcript saving default to off. |
| `version` | 1 | 1 | The file format. |

### `[verbose.N]`

`verbose.N.command_lines` and `verbose.N.output_lines` set how many lines of a command and its output /verbose N draws; 0 means no limit. Defaults:

| N | `command_lines` | `output_lines` |
|---|---|---|
| 1 | 3 | 10 |
| 2 | 10 | 40 |
| 3 | 40 | 200 |
| 4 | no limit | no limit |

## Environment variables

### Setting overrides

| Variable | Overrides | Values |
|---|---|---|
| `PERPLEXITY_CLI_PLAIN` | `tui.plain` | Any non-empty value other than `0` turns on plain mode |
| `PERPLEXITY_CLI_SCREEN` | `tui.screen` | `inline`, `full`, `auto` |
| `PERPLEXITY_CLI_REDUCED_MOTION` | `tui.reduced_motion` | Set to turn off animation |
| `PERPLEXITY_CLI_AMBIGUOUS_WIDTH` | `tui.ambiguous_width` | `auto`, `narrow`, `wide` |
| `PERPLEXITY_THEME` | `tui.theme` | `dark`, `light`, `perplexity-dark`, `perplexity-light` |
| `PERPLEXITY_CLI_NOTIFICATIONS` | `tui.notifications` | `off`, `bell`, `osc9`, `osc99`. Any other value means `auto`. |
| `PERPLEXITY_CLI_HYPERLINKS` | `tui.hyperlinks` | `0` or `1` |
| `TZ` | `defaults.timezone` | An IANA time zone |
| `DO_NOT_TRACK` | `telemetry.enabled`, `telemetry.import_outcomes` | Any value other than empty or `0` turns usage events off |

### Paths, sign-in, and logs

| Variable | Effect |
|---|---|
| `PPLX_HOME` | Absolute folder that holds `.perplexity`, in place of your home folder |
| `PERPLEXITY_CLI_CONFIG` | Path of the config file |
| `PERPLEXITY_CLI_CREDENTIAL_STORE` | `file` or `keychain`. See [What the CLI stores on your device](../security/privacy-and-enterprise.md#what-the-cli-stores-on-your-device). |
| `PERPLEXITY_CLI_LOG` | Log filter for the log files |
| `PERPLEXITY_CLI_DEBUG=1` | Same as [`--debug`](cli-commands.md#global-options) |
| `PERPLEXITY_BIN_DIR`, `PERPLEXITY_NO_MODIFY_PATH`, `PERPLEXITY_ALLOW_DOWNGRADE` | Installer options. See [Install and update](../getting-started/install-and-update.md#installer-options) |

### Terminal and display

| Variable | Effect |
|---|---|
| `NO_COLOR` | Non-empty turns off color |
| `FORCE_COLOR`, `CLICOLOR_FORCE` | Force color. `FORCE_COLOR=0` or `false` turns it off, `2` means 256 colors, `3` means 24-bit color. |
| `COLORTERM=truecolor` or `24bit` | Tells the CLI the terminal supports 24-bit color |
| `TERM=dumb` | Plain mode and no color |
| `PERPLEXITY_CLI_CLIPBOARD` | How the CLI copies: `native`, `tmux`, or `osc52` |
| `VISUAL`, then `EDITOR` | The editor Ctrl-G opens. Default `vi`. |
| `BROWSER` | The browser the CLI opens links in |
| `LANGUAGE`, `LC_ALL`, `LC_MESSAGES`, `LANG` | The CLI's language and the language sent to Computer with each session. When the first set of `LC_ALL`, `LC_MESSAGES`, and `LANG` names a language, `LANGUAGE`'s entries come first, then that locale's language. Default `en-US` |
| `PERPLEXITY_PANE_ID` | Identifies the terminal pane, so `--resume last` picks this pane's session. Common terminals and multiplexers are detected without it. |

### Set for commands Computer runs

| Variable | Value |
|---|---|
| `PERPLEXITY_TASK_ID` | The session's ID, so scripts and nested CLI runs know which session they belong to |
| `PERPLEXITY_TASK_URL` | The session's web link |

The Perplexity CLI doesn't use `PERPLEXITY_API_KEY`; it belongs to the [Search API CLI (`pplx`)](../../README.md#which-cli-do-i-need). Local `!` commands inherit it from your shell, so unset it there if they shouldn't see it.

### Turn features off

`PERPLEXITY_CLI_DISABLE` takes a comma-separated list of names, such as `PERPLEXITY_CLI_DISABLE=mouse,osc52,update-check`.

| Name | Turns off |
|---|---|
| `automations` | Automations features |
| `model-menu` | The model menu |
| `mouse` | Mouse modes |
| `graphics` | Inline images (same as `tui.graphics = "off"`) |
| `osc52` | Copying to the clipboard through the terminal (same as `tui.clipboard = false`) |
| `osc8` | Clickable links |
| `osc9` | Notification escape sequences (OSC 9 and OSC 99) |
| `opener` | The animated opening screen |
| `title` | Setting the terminal window title |
| `update-check` | The release check at launch, update notices, and hourly automatic updates |
| `telemetry` | Usage events (same as `telemetry.enabled = false`) |
| `projects` | Projects features, including automatic Project filing |
| `browser` | Opening a browser from the terminal UI |

## Other files

| Path | Contents |
|---|---|
| `~/.perplexity/computer/logs/` | Logs: `code-<pid>.log` for `perplexity computer` and `cli-<pid>.log` for other commands. The newest 10 of each are kept for up to two weeks. |

The background device connection keeps its own log; `perplexity device status` prints its path. With `PPLX_HOME` set, paths start at `$PPLX_HOME` instead of `~`. See [Privacy, security, and Enterprise](../security/privacy-and-enterprise.md#what-the-cli-stores-on-your-device) for transcripts and other local data.

At the default log level, logs include step names, timings, and error reasons but not sign-in tokens, codes, cookies, prompts, or answers. Review logs before sharing them.

## Related pages

- [CLI command reference](cli-commands.md#perplexity-computer-config)
- [Slash commands and shortcuts](slash-commands-and-shortcuts.md)
- [Privacy, security, and Enterprise](../security/privacy-and-enterprise.md)
