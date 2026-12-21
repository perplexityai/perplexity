# Perplexity CLI overview

The Perplexity CLI (`perplexity`) brings Perplexity Computer to your terminal. It runs on macOS, Linux, and Windows, and works with Perplexity Pro, Max, and Enterprise accounts that have access to Computer. Use it to work with Computer in a terminal UI, run sessions from scripts and CI, let Computer's tools work on your own devices, and manage the Projects, skills, connectors, and automations you use on the web.

## What the CLI does

Computer's agent runs in Perplexity's cloud, the same harness that serves Computer on the web. The CLI is a client. It:

- Signs in to your Perplexity account and registers this device.
- Starts sessions, sends your prompts, and streams the agent's steps, diffs, and answers.
- Shows the agent's questions and approval requests and sends back your answers.
- Runs the agent's shell and file tools on this device.

Closing the terminal doesn't cancel an active turn. Reopen the session on the web or from a CLI signed in to the same account with `perplexity computer --resume SESSION`.

## Where tools run

The agent's shell and file tools run on this device by default (`defaults.device = "here"`). Use `--device NAME` to run them on another connected device or `--device cloud` to run them in Perplexity Cloud. To use Cloud by default, set `defaults.device = "cloud"` in [`config.toml`](../reference/configuration.md). In a session, `/devices` moves the session. See [Cloud vs. connected device](../harness/cloud-vs-device.md) and [Devices](../harness/devices.md).

## How you talk to the agent

| Mode | Command | Use it for |
|---|---|---|
| Terminal UI | `perplexity` or `perplexity computer` | Day-to-day work: conversations, reviewing diffs, approving steps |
| Line-based | `perplexity computer --plain` | Screen readers, Emacs shell buffers, logging a session to a file |
| Headless | `perplexity computer exec "<prompt>"` | Scripts, CI jobs, and one-shot questions |

All three drive the same kind of session. You can resume a session started with `exec` in the terminal UI, and the reverse.

## How it fits with the web and desktop app

- You can resume CLI sessions on the web and web sessions in the CLI. (The web calls a session a task.) `/web` prints the session link; `perplexity computer session open SESSION` opens it.
- Account features are shared. Projects, skills, plugins, connectors, credentials, automations, memory, and Teammates are the same ones you see on the web.
- Credits are shared. CLI sessions use Computer credits. Check usage with `/usage` or `perplexity computer usage`.
- Device switch settings live on the web, in Settings > Devices. See [Device switch modes](../harness/devices.md#device-switch-modes).

The Perplexity CLI isn't the Search API CLI (`pplx`). See [Which CLI do I need?](../../README.md#which-cli-do-i-need).

## Next steps

- [Quickstart](quickstart.md): install, sign in, and run your first session.
- [How the harness works](../harness/how-it-works.md): what happens during a turn and what loads into context.
- [Migrate from Claude Code and Codex](migrate-from-claude-and-codex.md): map what you already use.
