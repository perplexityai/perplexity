# Slash commands and shortcuts

In the terminal UI (`perplexity` or `perplexity computer`), type `/` at the prompt to open the command palette, or run `/help <command>` for details on one command. For a tour of the interface, see [Interactive terminal UI](../workflows/interactive-tui.md).

Skills also appear as slash commands, named by scope: `/skill:<name>`, `/user:<name>`, `/project:<name>`, and `/org:<name>`. See [Skills](../extend/skills.md).

There's no `/shell` or `/compact`. Use the `!` prefix or `/terminal`, and `/new` or `/fork`, instead. Long sessions are compacted automatically; see [Compaction](../harness/how-it-works.md#compaction).

Some commands appear only where they can work: `/teammates` when your account allows Teammates, `/call` where this platform can place voice calls, and `/goal` and `/ship` when Perplexity offers goals to your account. A command that isn't offered still parses and says why it does nothing.

## Sessions

| Command | Aliases | Description |
|---|---|---|
| `/new` | | Start a new session with the next prompt |
| `/clear` | | Same as `/new`, and also clear the screen and the terminal's scrollback |
| `/sessions` | `/session` | Your sessions: open the list beside the chat, or give a link to switch to one. `/sessions -` returns to the previous session. `/sessions teammates` lists your Teammates' sessions. |
| `/resume` | | Older name for `/sessions`: opens the session picker, or give a link to switch to one. `/resume -` returns to the previous session. |
| `/edit` | | Edit this session: `/edit archive`, `unarchive`, `pin`, `unpin`, `rename`, or `delete` (after a y/N) |
| `/rename` | | Rename this session (same as `/edit rename`) |
| `/fork` | | Fork after a loaded turn. `/fork N` counts turns oldest first; `last` or `-1` is the newest, `-2` one earlier. Other text is sent as the fork's prompt. |
| `/side` | | Ask in a new side chat. Alone, lists this session's side chats. `/side back` returns to the main session. |
| `/focus` | | Focus the first visible side pane, or choose one: `/focus sessions`, `/focus right`, or `/focus chat` |
| `/goal` | | Keep working on an objective until it's done; asks where first, here or in a Teammate |
| `/ship` | | Commit, push, and open a pull request, then see CI and review through. Doesn't merge or enable auto-merge unless your note asks. |
| `/stop` | | Stop the running turn |
| `/quit` | `/exit` | Leave. A running session keeps going on the web. |

## Model, workspace, and devices

| Command | Aliases | Description |
|---|---|---|
| `/model` | | The model and speed for new sessions. `/model <name>` picks one. |
| `/effort` | | How hard new sessions work: a mode, or the model's own effort. `/effort <level>` picks one. |
| `/devices` | `/device` | Where the session's tools run: `/devices here`, `/devices cloud`, a device name, or `/devices back` (where the session ran before Computer moved it). See [Devices](../harness/devices.md#switch-devices-in-a-session). |
| `/add-dir` | | Let the session use another folder on this device. Alone, it lists the session's folders and browses for one to add. |
| `/worktree` | `/wt` | Create or switch Git worktrees on this or a connected device: `/worktree <name>` creates or reuses one, and alone it lists them. Not in Cloud. See [Worktrees](../harness/sessions.md#worktrees). |
| `/projects` | `/project` | The Project new sessions go to. `/projects <text>` filters; `/projects new <title>` creates one. `/projects auto off` or `/projects auto on` sets automatic filing for this repository. |
| `/terminal` | | Open a shell on the session's device under the transcript. Sub-verbs: `side`, `bottom`, `layout`, `new`, `next`, `name`, `close`, or a tab number. |
| `/attach` | | Upload a file from this device with the next prompt |
| `/include` | | Insert the last `!` command's output into your prompt to edit or send |

## Output, review, and export

| Command | Aliases | Description |
|---|---|---|
| `/transcript` | | Page through this session in full |
| `/find` | | Search this session's transcript. `/find <text>` jumps straight to it. |
| `/earlier` | | Print the open session's earlier turns here, a page at a time |
| `/diff` | | Show this session's reported changes, or its folder's Git diff. `/diff <scope>` opens on one scope: `session`, `turn`, `unstaged`, `staged`, `commit`, or `branch`. Git scopes need this device or a connected macOS or Linux device, not Cloud. |
| `/files` | | Browse the session's folder's changed files (`m` toggles all files, `a` mentions `@path`). `/files <name>` filters. |
| `/prs` | | Review this session's pull requests, with checks and review threads |
| `/links` | `/link` | Open a saved chat or agent linked in this transcript. `/links <text>` filters. |
| `/plan` | | Show this session's plan in the pager. `/plan print` puts it in the scrollback. |
| `/sources` | `/source` | Web, memory, and file sources cited in this session. Enter opens a note or link. |
| `/copy` | | Pick what to copy: `N` or `-N` counts answers newest first (`last` = `-1` = `1`), `code [N]`, `prompt`, `output`, `all`, or text to filter |
| `/quote` | | Quote an answer in your prompt. `N` or `-N` counts newest first (`last` = `-1` = `1`). |
| `/presets` | `/preset` | Manage numbered prompt presets 1 to 9: insert, write, edit, delete. `/presets 1` inserts preset 1; `/presets save 1 [prompt]` saves one; `/presets delete <1-9>` clears one. |
| `/outputs` | `/assets` | This session's outputs: preview them, or save them on this device. `/outputs N [PATH]` saves one, `/outputs all` saves every one. Never replaces a file without asking. |
| `/export` | | Save this session as Markdown to a path. Asks before replacing a file. |
| `/import` | | Move a Claude Code or Codex chat from this checkout into a session: `/import claude` or `/import codex` |
| `/verbose` | | Show what steps run and print for this run: `/verbose on`, `off`, or a level `0` to `4` |
| `/incognito` | | Before a session's first prompt, toggle incognito for new sessions (`/incognito on` or `off`). On an open incognito session, continue it in a new regular session. |

Verbose levels:

| Level | Shows |
|---|---|
| 0 | Step titles only. Ctrl-O or a click opens a step's detail. |
| 1 | Commands, output, and errors. Diffs follow `tui.diffs`. |
| 2 | Level 1, plus notes, searches, and to-dos |
| 3 | Level 2, plus sources |
| 4 | Everything, at the maximum line counts |

## Agents, tools, and connectors

| Command | Aliases | Description |
|---|---|---|
| `/teammates` | `/teammate` | Your Teammates: open one's chat or workers. `/teammates new <name>` creates one, `/teammates templates` starts from a template, `/teammates archived` lists archived ones. |
| `/automations` | `/automation` | Your automations: runs, credits, run now, pause, edit, delete. `/automations new` creates one. |
| `/connectors` | `/connector` | Your connected connectors and their accounts. Enter opens one on the web. `/connectors <text>` filters. |
| `/plugins` | `/plugin` | Plugins loaded in this session. Enter opens one on the web or copies its link. |
| `/credentials` | `/secrets` | The credentials Computer uses in your sessions. Never shows a value. |
| `/dictate` | `/voice` | Dictate into the composer by voice. Run it again or press Enter to stop, Esc to cancel. You still send the prompt yourself. `/call` talks with Computer instead. |
| `/call` | | Talk with Computer about this session by voice. `/call mute`, `/call unmute`, `/call end`. |
| `/needs` | `/pending` | What needs you: reopen this session's question or approval, or jump to the next session waiting on you |
| `/queue` | | Queue a prompt to run after this turn, or edit the queue |

## Account, status, and settings

| Command | Aliases | Description |
|---|---|---|
| `/login` | | Sign in or connect this device. See [Sign in from the terminal UI](../getting-started/authentication.md#sign-in-from-the-terminal-ui). |
| `/logout` | | Sign out of your account, this device, or both. See [Sign out](../getting-started/authentication.md#sign-out). |
| `/status` | | Account, device, and session. `/status print` puts it in the scrollback. |
| `/doctor` | | Check this device's setup: release, sign-ins, connection, `config.toml`, terminal, and network. `/doctor print` puts the report in the scrollback. |
| `/usage` | | The credits this session has used and your account's balance, plus GPU spend once the [managed GPU](../harness/gpu.md) is on. `/usage print` puts them in the scrollback. |
| `/gpu` | | Turn on the managed GPU or change its spend cap. See [Managed GPU](../harness/gpu.md). |
| `/messages` | `/message` | Past bubble replies, hints, notices, and warnings from this run. `/messages <text>` filters. |
| `/warnings` | `/warning` | Warnings, errors, and connection notices from this run. `/warnings <text>` filters. |
| `/config` | `/settings` | Settings saved in `config.toml`: opening screen, theme, screen mode, steps, step detail, shortcuts, model, effort, and more. See [Configuration](configuration.md). |
| `/keymap` | `/keybinds` | View, rebind, unbind, or reset keyboard shortcuts and custom command bindings saved in `config.toml` |
| `/theme` | | `perplexity` (the default), `dark`, `light`, `terminal`, `ansi`, or a named palette. Saved for later runs. |
| `/web` | | The session's link on the web |
| `/access` | | Who can open the session's link. `/access print` puts it in the scrollback; `/access open` opens its sharing settings. |
| `/update` | | Install the newest release, then reload on this session |
| `/reload` | | Start again on this session, with the CLI, config, and skills as they are now. Instruction files and repository skills load once per session; use `/new` to pick up edits. |
| `/feedback` | | Send a bug report, feature request, or feedback to Perplexity |
| `/help` | `/?` | Keys, commands, and setup. `/help essentials`, `keys`, `commands`, `setup`, or `print`; `/help <command>` for one command. |

## Older names

Some commands also answer to older names, or names other terminal agents use, such as `/btw` for `/side`, `/cost` for `/usage`, `/mcp` for `/connectors`, `/agents` for `/teammates`, and `/target` for `/devices`. These still work but don't appear in `/help` or the palette. For the full list, including the older session command names, see [Older names](glossary.md#older-names).

## Keyboard shortcuts

Press `?` on an empty prompt to open the shortcuts menu. On macOS, Alt is Option. To change a shortcut, use `/keymap`.

### Essentials

| Key | Action |
|---|---|
| Enter | Send the prompt, or run the selected command |
| Shift-Enter, Alt-Enter, or Ctrl-J | Insert a newline (depends on your terminal). Typing `\` then Enter also works. |
| Esc | Stop the running turn, or close an overlay |
| Ctrl-O | Expand or collapse the newest step |
| Ctrl-T | Open the transcript pager |
| Shift-Tab on an empty prompt | Open the session list. Left arrow does the same when `tui.left_opens_tasks` is on. |
| `?` on an empty prompt | Open the shortcuts menu |
| Ctrl-\\ | Toggle the session list and right panes (full screen, 96 columns or wider), or the working-agents strip |
| Ctrl-C twice | Quit. The session keeps going on the web. |
| Esc Esc at an empty prompt on an idle session | Edit an earlier prompt in a fork |
| Ctrl-Z twice | Suspend to the shell. Resume with `fg`. |

### Editing the prompt

| Key | Action |
|---|---|
| Ctrl-C | Clear the prompt. Twice quits. In a side chat, Ctrl-C or Ctrl-D returns to the main session. |
| Up, Down, Ctrl-R | Prompt history |
| Ctrl-G | Edit the prompt in your external editor (`$VISUAL` or `$EDITOR`) |
| Ctrl-W | With text, delete a word. On an empty prompt, cycle panes. |
| Ctrl-_ or Ctrl-/ (Cmd-Z) | Undo |
| Ctrl-Shift-Z or Alt-_ (Alt-/, Cmd-Shift-Z) | Redo |
| Ctrl-X | Expand a collapsed paste |
| Ctrl-V | Attach an image from the clipboard. Dragging or pasting an image path also attaches it. |
| Backspace on an empty prompt | Remove the newest attachment |
| Ctrl-L | Redraw the screen |
| Ctrl-S | Run a note's offered shortcut |
| Ctrl-Space | Start or stop dictation. Change it to `alt-v`, `f5`, or off with `tui.voice_key` or `/config voice`. |

### Reading output

| Key | Action |
|---|---|
| Ctrl-T, then `[` / `]` | Move between turns in the transcript pager |
| Ctrl-T, then `s` | Print the transcript to the scrollback |
| `/`, `n`, `N` | Search in a pager |
| Alt-M | Open the image and media gallery |
| Alt-W | Toggle code wrapping |
| `c` / `C` | Copy a code block / copy the page |
| `q` or Esc | Close an overlay |

### Navigation and panes

| Key | Action |
|---|---|
| Esc or Ctrl-P | Move between a question or approval card and the prompt |
| Tab / Shift-Tab | Cycle options, `/config` groups, and `/help` tabs |
| Delete in `/sessions` | Delete the selected session, after confirming |
| Right or Tab in `/projects` | List the selected Project's sessions |
| Tab in panes | Switch right-pane modes. `w` toggles wrap. |
| Session list: `<` / `>`, `w`, `o` | Change width, toggle wrap, toggle order |
| Shift-click | Select or paste text. Middle or right click pastes. |

### Terminal panel (`/terminal`)

| Key | Action |
|---|---|
| Ctrl-] | Switch focus to the terminal |
| Ctrl-Q (from the prompt) | Make the terminal fill the screen |
| Ctrl-6 | Tuck the terminal away |
| Alt-L | Move the terminal beside the transcript |
| Alt-T | Open another terminal tab |
| Alt-1 to Alt-9 | Show terminal tab N |

## Prompt syntax

| Prefix | What it does | Notes |
|---|---|---|
| `/command` | Run a slash command or skill | `//text` sends text that starts with `/` |
| `@file` | Pick a text file in this folder to include in the prompt | Text files up to 256 KiB. In Cloud, use `/attach` to upload instead. Paths that look like credentials stay as plain text. |
| `!command` | Run a shell command on the session's device | Tab completes. `/include` inserts the output into your prompt. `!!` sends a literal `!`. |
| `!here command` | Run the command on this device | Use this in Cloud, where bare `!` isn't supported |

Attachment limits are covered in [Attachments](../harness/sessions.md#attachments).

## Related pages

- [CLI command reference](cli-commands.md)
- [Configuration](configuration.md)
- [Interactive terminal UI](../workflows/interactive-tui.md)
