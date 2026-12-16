# Glossary

Terms used in these docs, and older names the CLI still accepts.

## Terms

| Term | Meaning |
|---|---|
| Perplexity CLI | The `perplexity` command. It signs in with your Perplexity account, connects devices, and runs Perplexity Computer from a terminal. |
| Search API CLI (`pplx`) | A separate tool for the Perplexity Search API, with its own API-key sign-in and billing. See [Which CLI do I need?](../../README.md#which-cli-do-i-need), the [Search API CLI docs](https://docs.perplexity.ai/docs/cli/overview), and [github.com/perplexityai/perplexity-cli](https://github.com/perplexityai/perplexity-cli). |
| Perplexity Computer | Perplexity's agent that does work with tools: files, shell commands, browsing, connectors, and more. The CLI starts it with `perplexity` or `perplexity computer`. |
| Session | One Computer conversation with its turns, side chats, and outputs: what you start, resume, rename, and archive. Each session has an ID and a web link (the web calls it a task). `/sessions` (alias `/session`) lists them, `/edit` manages the current one, and `/rename` renames it directly (`/tasks`, `/task`, and `/resume` are older names). From the shell, use `perplexity computer session`. Commands that take `SESSION` accept an ID, a link, or `last`. See [Sessions](../harness/sessions.md). |
| Task | The work a prompt asks for. On the web, a session is called a task. |
| Run | One launch of the CLI. A setting that applies "this run" is gone when the CLI exits; a saved setting is written to `config.toml`. |
| Turn | One prompt and the work Computer does to answer it |
| Side chat | A separate conversation that starts from this session's context and shares its workspace (`/side`, `--side`). `/side back` returns to the main conversation. |
| Fork | A new session that starts from a copy of another session's history (`/fork`, `--fork`) |
| Agent | A helper inside one session that the session starts to do part of its work. It lives and ends with the session. |
| Worker | A Teammate's background run. `/teammates` lists Teammates and their workers. Workers keep going after the CLI exits. |
| Device | A computer a session can run on: this one, a connected one, or Cloud. `/devices` lists and switches them. |
| Cloud | Perplexity's remote environment for running a session's tools. Choose it with `--device cloud` or `/devices cloud`. See [Cloud vs. connected device](../harness/cloud-vs-device.md). |
| Connected device | A computer you connected with `perplexity connect`, so Computer can run commands, read and write files, and use tools there. See [Devices](../harness/devices.md). |
| This device (`here`) | The computer running the CLI, and where new sessions run by default. See [Choose a device for a session](../harness/devices.md#choose-a-device-for-a-session). |
| Device connection | The background process that keeps a connected device available to Computer |
| Working folder | The folder a session starts in on a device, set with `-C/--cwd`. It is the starting point, not a limit on file access. |
| Additional folder | A folder added with `--add-dir` or `/add-dir`, up to 10 per session, on a connected device |
| Worktree | A Git worktree the CLI creates for a session with `--worktree` or `/worktree`, so the session's changes stay on their own branch |
| Project | A Perplexity workspace that groups sessions, files, instructions, connectors, and credentials. New sessions can be filed in one with `--project` or automatically by repository. |
| Teammate | A long-running Computer agent with its own chat and workers. See [Teammates](../harness/sessions.md#teammates). |
| Automation | A prompt Computer runs on a schedule (`perplexity computer automations`). See [Automations](../extend/automations.md). |
| Skill | Packaged instructions Computer can load for a kind of work. See [Skills](../extend/skills.md). |
| Plugin | A bundle of skills and remote MCP servers. See [Plugins](../extend/plugins.md). |
| Connector | A connection to an outside service (GitHub, Google Drive, a custom remote MCP server) that Computer can use in sessions. See [Connectors and MCP](../extend/connectors-and-mcp.md). |
| MCP | Model Context Protocol, the open protocol connectors use to give Computer tools. The CLI supports remote MCP servers as connectors. |
| Credential | A secret (an API key, environment variable, or file) Computer can use in sessions without showing its value. See [Credentials](../extend/credentials.md). |
| Vault | Where credentials are kept: yours, a Project's, or your organization's |
| Instruction file | `AGENTS.md` and related files Computer reads on a connected device for repository guidance. See [Instruction files](../extend/instruction-files.md). |
| Outputs | The deliverables of one session: files, pages, and images. Preview or save them with `/outputs` or `perplexity computer session assets save`. |
| Library | The collection of outputs across all your sessions. It's on the web; from the CLI, list it with `perplexity computer artifacts`. |
| Changes | Edits to files in the working tree. Review them in `/diff` and browse them in `/files`. |
| Plan | The session's checklist of what it intends to do (`/plan`) |
| Needs you | Questions and approvals waiting for you. `/needs` reopens them or jumps to the next session waiting on you. |
| Approval | A request for your permission before Computer takes an action, shown as a card in the interface |
| Dictation | Speech turned into prompt text (`/dictate`, Ctrl-Space). You still send the prompt yourself. Not the same as a call. |
| Call | A live two-way voice conversation with the session (`/call`) |
| Presets | Three different things: prompt presets (numbered saved prompts 1 to 9, `/presets`), style presets (a look for the whole UI, `/config style`), and detail presets (how much of each step and diff shows, `/config output`) |
| Incognito | A session mode with no memory, deleted a day after it starts (`--incognito`, `/incognito`). See [Privacy, security, and Enterprise](../security/privacy-and-enterprise.md#incognito-sessions). |
| Effort | How hard a new session works: a mode or the model's own reasoning effort (`--effort`, `/effort`) |
| Credits | The unit Computer usage is billed in, on your Perplexity account. Check with `perplexity computer usage` or `/usage`. |
| Headless mode | Running a session without the terminal UI, with `perplexity computer exec`. See [Headless exec](../automation/headless-exec.md). |
| Plain mode | The line-based interface (`--plain`), used automatically in dumb terminals and Emacs shell buffers |
| Full screen / inline | The two ways the terminal UI draws: on the alternate screen, or in the terminal's scrollback (`tui.screen`) |

## Older names

The CLI still accepts these names. New docs and scripts should use the current name.

| Older name | Current name |
|---|---|
| `perplexity code` | `perplexity computer` |
| `perplexity computer task`, `perplexity computer tasks`, `perplexity task`, `perplexity tasks` | `perplexity computer session` (`perplexity computer sessions` also works) |
| `perplexity config` | `perplexity computer config` |
| `/tasks` | `/sessions` |
| `/task` | `/edit` |
| `/resume` | `/sessions` |
| `/assets` | `/outputs` |
| `/pending` | `/needs` |
| `/voice` | `/dictate` |
| `/btw` | `/side` |
| `/cost` | `/usage` |
| `/mcp` | `/connectors` |
| `/agents` | `/teammates` |
| `/target`, `/targets` | `/devices` |
| `/secrets` | `/credentials` |
| `/settings` | `/config` |
| `--one-task` (`automations create`) | `--one-session` |
| `perplexity device rename` | `perplexity device edit --name` |
| `perplexity device switch-mode MODE` | `perplexity device edit --switch-mode MODE` |
| `--target` | `--device` |
| `--cloud` | `--device cloud` |
| `--workspace`, `-w` | `-C`, `--cwd` |
| `defaults.target`, `binding.default` (config keys) | `defaults.device` |
| `~/.perplexity/code` (state folder) | `~/.perplexity/computer`, moved automatically |

## Related pages

- [CLI command reference](cli-commands.md)
- [Overview](../getting-started/overview.md)
