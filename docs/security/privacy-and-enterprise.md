# Privacy, security, and Enterprise

Choose Perplexity Cloud to run the agent's shell and file tools away from your computer. If you connect a device, those tools can use your files, programs, and network with the permissions of the OS user who connected it.

## Where commands run

`-C` sets the starting folder; it doesn't restrict which files a device command can reach. Your organization's [Cloud network firewall policy](https://www.perplexity.ai/help-center/en/articles/14092010-configuring-network-firewall-policy-for-computer) applies to commands running in Perplexity Cloud, not to commands running on your device. See [Cloud vs. connected device](../harness/cloud-vs-device.md) for the full comparison.

To limit what Computer can do on a device:

- To give Computer access to a service without letting it run commands or access files on the device, connect with `--ports-only` and `--expose-port`.
- Set when Computer may switch a session to the device with `perplexity device edit --switch-mode ask` or `never`, or under Settings > Devices on the web.
- Stop it with `perplexity device disconnect`, or remove its sign-in with `perplexity device forget`.
- The interactive CLI asks before starting a session in your home folder or filesystem root on this device.

See [Devices](../harness/devices.md) for each of these.

## Approvals

Computer asks before actions that need your permission, such as moving to a device set to Ask first, using a credential that requires approval, or signing in to a connector.

| Where | How approvals appear |
|---|---|
| Terminal UI | An approval card. Esc or Ctrl-P moves between it and the prompt |
| Plain mode | `Allow? [y/N]`. Multiple-choice questions list numbered options |
| `perplexity computer exec` | `--on-interaction fail` (default) stops with exit status `5`. `deny` declines approvals and connector sign-ins but can still stop for questions. See [Headless exec](../automation/headless-exec.md) |
| Waiting for you | `/needs` reopens this session's open question or approval, or jumps to the next session waiting on you. `perplexity computer session pending SESSION` shows what one is waiting on. You can also respond on the web |

## Incognito sessions

Start an incognito session with `perplexity computer --incognito`, `perplexity computer exec --incognito`, or `/incognito on` before a session's first prompt.

| Behavior | Detail |
|---|---|
| Memory | Not read or saved |
| Retention | The session is deleted after a day. Resuming it after that reports that it expired (exit status `2`) |
| Follow-ups | Stay incognito; `--resume` doesn't need the flag. To keep the work, run `/incognito` in the open session to continue it in a new regular session |
| Forks and side chats | `--fork` and `--side` refuse `--incognito`. A fork or side chat is incognito when its source is |
| Session lists | Hidden from `session list` and the `/sessions` picker. `session list --incognito` shows the ones this device started or opened |
| On this device | No local transcript or prompt history |
| `/goal` | Can't create GitHub or other event watches |
| Organization setting | If your organization turns on always-incognito, every session is incognito |

## What the CLI stores on your device

| Data | Where and how | Control |
|---|---|---|
| Account sign-in | A private file readable by programs running as you | `perplexity logout` |
| Session transcripts | Private local copies, used to show recent turns on resume | `transcripts.save = false` |
| Prompt history | Under `~/.perplexity` | `tui.history = false` |
| Diagnostic logs | Private logs under `~/.perplexity`, kept for up to two weeks. They leave out tokens and prompts. The CLI doesn't upload them | `PERPLEXITY_CLI_LOG` sets the level |
| Saved session outputs | `assets.folder` (default: Downloads) | `assets.save = "ask"` (default) or `"auto"` |
| Settings | `~/.perplexity/computer/config.toml` | [Configuration](../reference/configuration.md) |

For an OS credential store instead of the default account sign-in file, set `PERPLEXITY_CLI_CREDENTIAL_STORE=keychain`. The CLI uses Keychain on macOS, Secret Service on Linux, or Credential Manager on Windows. On macOS, sign in again after switching.

On a shared computer, set `shared_host = true`. Notifications, prompt history, and local transcript saving then default to off.

`perplexity computer import` redacts detected credentials from chats before uploading them. See [Migrate from Claude Code and Codex](../getting-started/migrate-from-claude-and-codex.md).

## Usage telemetry

When you're signed in, the CLI sends Perplexity a small set of usage events by default, so Perplexity can see which features and commands are used and which errors people hit. There are four events:

| Event | Sent when |
|---|---|
| `cli_session_start` | A CLI command, such as the terminal UI or `exec`, starts |
| `cli_session_end` | That command ends |
| `cli_tui_command` | You run a built-in slash command in the terminal UI. Only the command's name is sent, such as `add_dir`, never what you typed after it |
| `cli_error` | A command fails |

Each event carries only fixed names, counts, and on/off flags. Events never include your prompts or Computer's responses, file paths, repository or host names, command arguments, or error messages. Events are queued in memory and sent in the background; if sending fails, they're dropped, not saved to disk.

The CLI sends no usage events when any of these is true:

- You aren't signed in to your account, including runs signed in only with a token file and runs in CI.
- `telemetry.enabled = false` is set in `config.toml` (`perplexity computer config set telemetry.enabled false`).
- `DO_NOT_TRACK` is set to any value other than empty or `0`.
- `PERPLEXITY_CLI_DISABLE` includes `telemetry`.
- The session is incognito (`--incognito` or `/incognito`), or your organization makes every session incognito. Until the CLI has read your organization's policy, it sends nothing.

`perplexity computer import` can also report each imported item's kind, source, and outcome, with nothing named. That's off unless you set `telemetry.import_outcomes = true`.

## Credentials and connectors

- The CLI shows credential names and metadata, never values. See [Credentials](../extend/credentials.md).
- Commands on your device, including `!` lines, inherit `PERPLEXITY_API_KEY`. To hide it, unset it before starting the CLI and the device connection.

## Enterprise governance

CLI sessions are Computer sessions, so your organization's [Computer for Enterprise](https://www.perplexity.ai/help-center/en/articles/13901210-computer-for-enterprise) controls apply to them:

| Control | Where | Effect |
|---|---|---|
| Computer on or off | Organization settings > Computer | Turns Computer off for everyone in the organization on every platform |
| Computer role permission | Organization settings > Roles & Permissions | Decides which roles can use Computer |
| Network firewall policy | Organization Settings > Computer Configuration > Network Firewall Policy | Restricts outbound traffic for new sessions running in Cloud ([Configuring Network Firewall Policy](https://www.perplexity.ai/help-center/en/articles/14092010-configuring-network-firewall-policy-for-computer)) |
| Connectors | Organization settings > Connectors | Disable connectors or limit them to roles |
| Data retention | Organization retention settings | Computer follows them. Files stored only in a session's Cloud environment expire after 30 days of inactivity, or sooner |
| Audit logs | Organization audit logs | Where available, capture Computer activity, including session execution, connector usage, and credit consumption |
| Always incognito | Organization setting | Makes every session incognito |

Perplexity doesn't use organization data to train models. That includes Computer session inputs and outputs, connector data, and anything stored in the session's Cloud environment.

If Computer commands fail for your account, check with your admin that Computer and the Computer role permission are on for you, and see [Account access](../getting-started/authentication.md#account-access). If your network blocks `www.perplexity.ai`, see [Networks that block www.perplexity.ai](../getting-started/authentication.md#networks-that-block-wwwperplexityai).

## Billing

CLI sessions use Computer credits on your Perplexity account, the same as Computer on the web. They don't use Perplexity API credits.

| Check | Command |
|---|---|
| Account balance | `perplexity computer usage`, or `/usage` in a session |
| One session's usage | `perplexity computer session usage SESSION` |
| An automation's runs and credits | `/automations` |
| One `exec` run | `perplexity computer exec --json --usage "Your prompt"` (reports a `turn.usage` event after the turn) |
| [Managed GPU](../harness/gpu.md) spend and spend cap | `perplexity computer gpu status` |

For Enterprise organizations, each seat includes a monthly credit allocation, usage-based billing is off until an admin sets it up, and admins can set usage limits for groups or members ([Computer for Enterprise](https://www.perplexity.ai/help-center/en/articles/13901210-computer-for-enterprise)). For ways to spend fewer credits, see [How to reduce credit usage in Computer and Teammates](https://www.perplexity.ai/help-center/en/articles/2026120201-how-to-reduce-credit-usage-in-computer-and-teammates).

## Related pages

- [Cloud vs. connected device](../harness/cloud-vs-device.md)
- [Devices](../harness/devices.md)
- [Configuration](../reference/configuration.md)
- [Troubleshooting](../troubleshooting/troubleshooting.md)
