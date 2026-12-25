# Perplexity CLI

Perplexity Computer in your terminal.

<p align="center">
  <img src="docs/assets/perplexity-cli-demo.gif" alt="Perplexity CLI: Computer fixes an off-by-one retry bug and runs the tests" width="760">
</p>

The Perplexity CLI (`perplexity`) starts, follows, and steers Perplexity Computer sessions from a terminal, a script, or CI. The agent runs in Perplexity's cloud. You choose where its shell and file tools run: on the device you're typing on, on another device you've connected, or in Perplexity Cloud.

This repository holds the CLI's documentation and issue tracker. It doesn't contain the CLI's source code.

> [!NOTE]
> **Holiday promo (through January 2, 2027, 11:59 PM PT):** Perplexity is offering 100,000 bonus credits for the Perplexity CLI and desktop apps ([announcement](https://x.com/AravSrinivas/status/2136138812992725162)). Existing customers can check [Usage and credits](https://www.perplexity.ai/account/usage) (under **Free usage > Perplexity for Engineering**) to confirm they have the credits.

## Install

The CLI runs on macOS (Apple silicon and Intel), Linux (x86_64 and ARM64), and Windows (x86_64 and ARM64). You need a Perplexity Pro, Max, or Enterprise account with access to Computer.

macOS and Linux:

```sh
curl -fsSL https://releases.perplexity.ai/install.sh | sh
```

Windows, in PowerShell:

```powershell
irm https://releases.perplexity.ai/install.ps1 | iex
```

If `~/.local/bin` isn't on your `PATH`, the macOS and Linux installer adds it to your shell's startup file (pass `--no-modify-path` or set `PERPLEXITY_NO_MODIFY_PATH=1` to skip that), and the Windows installer adds the CLI to your user `PATH`. Open a new terminal, then run `perplexity --version`. While a device connection runs in the background, the CLI checks for a new release about once an hour and installs it; turn that off with `perplexity update --auto-update off`. See [Install and update](docs/getting-started/install-and-update.md) for supported platforms, Windows notes, PATH setup, updates, and removal.

## Quickstart

```sh
# Open the terminal UI in your project folder
cd ~/src/my-app
perplexity
```

The first time, the welcome screen says you're not signed in. Type `/login` and choose **Full account login** to sign in to your Perplexity account and connect this device. Then type a prompt to start a session.

To sign in from the shell and run a one-shot prompt:

```sh
# Sign in to your Perplexity account and this device
perplexity login

# Check your account and what it may do
perplexity account status

# Run one session without the UI and print the answer
perplexity computer exec "Summarize what this repository does and how to run its tests"
```

If something isn't working, run `perplexity doctor`. It checks this device's setup and prints a report. The report omits tokens and keys and shortens emails and the home directory, but it can still show device names and paths. Review it and remove private details before posting publicly.

See the full [Quickstart](docs/getting-started/quickstart.md).

## Connect devices with `perplexity connect`

You can also use the CLI just to connect a device — a laptop, workstation, build server, or VM — to your Perplexity account without keeping a terminal UI open.

`perplexity connect` starts a background connection that stays running after you close the terminal and adds the device to your Perplexity device list. Because your device list is shared across the Perplexity ecosystem, once a device is connected you can use it from anywhere you run Perplexity Computer: the Perplexity desktop app, Perplexity on the web (`perplexity.ai/computer`), or the terminal on this or any other device.

```sh
# Sign in and connect this device in the background
perplexity login
perplexity connect --name build-server -C /srv/app

# Check status or stop the connection later
perplexity device status
perplexity device disconnect
```

Computer's agent still runs in Perplexity's cloud while its shell and file tools execute on your connected device in the folder you choose. Pick a connected device when starting a session in the desktop app, on the web, or from the terminal (`perplexity computer --device build-server`), or switch an active session between devices and Cloud with `/devices`. Control how Computer switches to each device with `perplexity device edit --switch-mode automatic|ask|never` or in Settings > Devices.

See [Devices](docs/harness/devices.md) for all connection flags and management commands, and [Cloud vs. connected device](docs/harness/cloud-vs-device.md) for what runs where.

## Which CLI do I need?

Perplexity has two command-line tools. Pick the one that matches how you sign in and pay.

| | Perplexity CLI | Search API CLI |
|---|---|---|
| Command | `perplexity` | `pplx` |
| What it does | Runs Perplexity Computer sessions: coding, research, automations, connected devices | Returns Search API results and page snippets as JSON |
| Sign-in | Your Perplexity account (`perplexity login`) | An API key (`PERPLEXITY_API_KEY` or `pplx auth login`) |
| Billing | Computer credits on your Perplexity account | API credits on your API organization |
| Docs | This repository | [Search API CLI docs](https://docs.perplexity.ai/docs/cli/overview) and [perplexityai/perplexity-cli](https://github.com/perplexityai/perplexity-cli) |

You can install both. They don't share credentials or credits.

## Documentation map

Get started:

- [Overview](docs/getting-started/overview.md): what the CLI does and how it fits with Perplexity on the web and desktop
- [Quickstart](docs/getting-started/quickstart.md): install, sign in, and run your first interactive and headless sessions
- [Install and update](docs/getting-started/install-and-update.md): platforms, PATH, `perplexity update`, and removal
- [Authentication](docs/getting-started/authentication.md): sign-in and sign-out, headless sign-in, profiles, and account access
- [Migrate from Claude Code and Codex](docs/getting-started/migrate-from-claude-and-codex.md): concept mapping and `perplexity computer import`

Use the CLI:

- [Interactive terminal UI](docs/workflows/interactive-tui.md): layout, keys, `!` shell lines, and dictation
- [Use cases](docs/workflows/use-cases.md): end-to-end workflows with real commands

How Computer works:

- [How the harness works](docs/harness/how-it-works.md): what happens during a turn and what loads into context
- [Cloud vs. connected device](docs/harness/cloud-vs-device.md): where tools run and what changes between the two
- [Devices](docs/harness/devices.md): `perplexity connect`, `perplexity device`, `/devices`, and switch modes
- [Sessions](docs/harness/sessions.md): resume, fork, side chats, incognito, Projects, Teammates, and files
- [Managed GPU](docs/harness/gpu.md): turn on the GPU for Cloud sessions and set its spend cap

Customize and extend:

- [Extension overview](docs/extend/overview.md): which mechanism to use when
- [Instruction files](docs/extend/instruction-files.md): `AGENTS.md` and user-level instruction files
- [Skills](docs/extend/skills.md): skill sources, ranking, and repository skills
- [Plugins](docs/extend/plugins.md): plugin packages and what they contain
- [Connectors and MCP](docs/extend/connectors-and-mcp.md): built-in connectors and custom remote MCP servers
- [Credentials](docs/extend/credentials.md): API credentials Computer can use in sessions
- [Hooks and compatibility](docs/extend/hooks-and-compatibility.md): Claude Code and Codex compatibility, and alternatives to hooks
- [Automations](docs/extend/automations.md): scheduled automations, `/goal`, and `/ship`

Automate and integrate:

- [Headless `exec`](docs/automation/headless-exec.md): scripts, CI, NDJSON output, and exit codes

Reference:

- [CLI commands](docs/reference/cli-commands.md): commands, flags, exit status, and error codes
- [Slash commands and shortcuts](docs/reference/slash-commands-and-shortcuts.md): everything you can type or press in a session
- [Configuration](docs/reference/configuration.md): `config.toml` keys, environment variables, and precedence
- [Glossary](docs/reference/glossary.md): terms used across these docs

Security and help:

- [Privacy, security, and Enterprise](docs/security/privacy-and-enterprise.md): data handling, usage telemetry, incognito, network policy, organization controls, and billing
- [Troubleshooting](docs/troubleshooting/troubleshooting.md): symptoms and fixes

For AI agents and tools, an index of these docs is in [llms.txt](llms.txt).

## Get help

- Bugs and feature requests: open an issue in this repository. Include a minimal reproduction, the output of `perplexity --version`, and your OS. A `perplexity doctor` report helps most; it omits tokens and keys, but review it and remove device names, paths, and other private details first. Issues are public, so don't post raw `--debug` output, tokens or sign-in codes, personal data, private URLs or paths, or session links. Include only a short log excerpt you've reviewed.
- Security vulnerabilities: don't open a public issue. Follow [SECURITY.md](SECURITY.md).
- Account, billing, and plan questions, or problems that need logs or session links: contact Perplexity Support through the [Perplexity Help Center](https://www.perplexity.ai/help-center).

## License

The documentation, examples, and other files in this repository are licensed under the [Apache License 2.0](LICENSE). The Perplexity CLI software, released binaries, and Perplexity services are proprietary and governed by Perplexity's [Terms of Service](https://www.perplexity.ai/hub/legal/terms-of-service) (or your applicable enterprise agreement), not the Apache License 2.0.
