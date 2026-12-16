# How the harness works

The harness is everything around the model: where it runs, what it reads, which tools it can call, and what happens between your prompt and its answer.

- The agent always runs in Perplexity's cloud. The CLI doesn't run a model locally.
- The CLI sends your prompts and replies and shows the turn as it happens.
- The agent's tools run on this device, on another connected device, or in Perplexity Cloud. See [Cloud vs. connected device](cloud-vs-device.md).
- A session lives on Perplexity's servers. Closing the terminal doesn't stop it, and you can return to it from any device or from the web.

```text
 Your terminal                 Perplexity cloud                 Device
 ┌──────────────┐  prompts     ┌─────────────────────┐  tools   ┌──────────────────────┐
 │ perplexity   │ ───────────► │ Agent (the model,   │ ───────► │ This device,         │
 │ computer     │ ◄─────────── │ session history,    │ ◄─────── │ another device,      │
 │ (renders,    │  steps,      │ skills, connectors, │  output  │ or Perplexity Cloud  │
 │  approvals)  │  answers     │ memory)             │          │                      │
 └──────────────┘              └─────────────────────┘          └──────────────────────┘
```

## Turn lifecycle

1. You send a prompt, with Enter in the terminal UI or with `perplexity computer exec` from a script. The first prompt creates a session; later prompts are follow-ups.
2. The harness builds context from the conversation, the session's device, instruction files, the skill catalog, your connectors, and attachments.
3. The agent works: it reads files, runs commands on the device, searches the web, calls connectors, loads skills, and can start agents. Each action appears as a step.
4. Approvals and questions appear as cards. In `exec`, `--on-interaction` decides what happens instead. See [Headless exec](../automation/headless-exec.md).
5. Computer writes its answer and any files it produced. With `assets.save = "auto"`, those files are saved to this device; otherwise use `/outputs`.

While a turn runs:

- You can keep sending prompts. Computer queues them (`/queue` lists them) and runs them after the turn.
- Esc stops the turn. The session stays open for follow-ups.

## What loads into context

| Item | When it loads | Cloud | Device |
|---|---|---|---|
| Device facts (folders, OS, architecture, shell) | At session start and after every device switch | Yes | Yes |
| Instruction files (`AGENTS.md`, `~/.claude/CLAUDE.md`, and others) | Once per session for each folder and device | No | Yes |
| Repository skills (`.agents/skills/`) | Once per session for each folder and device | No | Yes |
| Skill catalog (names and descriptions; full content loads on use) | At session start | Yes | Yes |
| Connectors and plugins | At session start | Yes | Yes |
| Memory | At session start, unless the session is incognito or memory is off | Yes | Yes |
| Attachments | When you send the prompt | Yes | Yes |
| `@file` references | When you send the prompt | No; use `/attach` | Text files on the session's device |
| Project context | At session start, for a session in a Project | Yes | Yes |

Edits to instruction files and `.agents/skills/` apply in a new session (`/new`) or after you change the folder or device. `/reload` doesn't reread them. See [Instruction files](../extend/instruction-files.md).

## Compaction

When a long session nears the model's context limit, the harness compacts it automatically: older history is summarized and recent turns are kept. There's no manual compact command.

## Harness guarantees vs. model decisions

| Always happens | Decided by the model |
|---|---|
| Instruction files load for a session on a device | Whether and how to follow an instruction |
| The harness supplies a skill catalog | Whether to load a skill from its description |
| `/<scope>:<name>` or `--skill NAME` loads that skill | How to apply it |
| A device set to Never isn't offered; Ask first needs approval | Whether to switch devices at all |
| Your organization's network policy applies to sessions running in Cloud | Which commands to run and which hosts to contact |
| `--incognito` turns memory off, and the session is deleted a day after it starts | What to remember in other sessions |

Invoke a skill explicitly when you need it loaded.

## Check what loaded

| To check | Use |
|---|---|
| Instruction files found | The `Using instructions:` line at the top of a session |
| Account, default device, model, effort, and Project | `/status` or `perplexity computer status` |
| The session's device | `/devices`; `perplexity device status` for connections |
| Plugins in the session | `/plugins` |
| Skills you can invoke | Type `/`, or run `perplexity computer skills`. Repository skills are available to the agent but not listed |
| Connectors | `/connectors` or `perplexity computer connectors list` |
| What the agent did | Ctrl-O shows more detail for the newest steps and diffs; Ctrl-T opens the transcript pager |
| Credits used | `/usage`, `perplexity computer session usage SESSION` (or `last`), or `perplexity computer usage` |

## Next steps

- [Cloud vs. connected device](cloud-vs-device.md)
- [Devices](devices.md)
- [Sessions](sessions.md)
- [Extend Perplexity Computer](../extend/overview.md)
