# Interactive terminal UI

At an interactive terminal, `perplexity` (or `perplexity computer`) opens the terminal UI. Type a prompt and press Enter; Computer starts a session, shows its steps as it works, and shows its answer when it's done. Type `?` on an empty prompt for shortcuts, or `/help` for commands.

In scripts, pipes, or with `--json` or `--non-interactive`, bare `perplexity` prints its help instead. Use [`perplexity computer exec`](../automation/headless-exec.md) to run a session from a script.

## Welcome screen

The terminal UI opens on a welcome screen: "Welcome to Perplexity - Computer in your terminal". If you aren't signed in, it says "Not signed in · run /login to sign in"; see [Sign in from the terminal UI](../getting-started/authentication.md#sign-in-from-the-terminal-ui).

The first-run guide suggests a few commands to start with:

| Command | What it's for |
|---|---|
| `/config` | Theme, look, and other settings |
| `/status` | Account, device, and session |
| `/devices` | Switch between this device, Cloud, and other connected devices |
| `/help keys` | Every key and shortcut |

Press `?` or Esc to close it.

## Screen modes

| Mode | What it does | How to choose it |
|---|---|---|
| `auto` | Full screen where it works well, inline elsewhere | Default |
| Full screen | Takes over the window, with panes and a pager | `--alt-screen`, or `tui.screen = "full"` |
| Inline | Prints into your normal scrollback | `--no-alt-screen`, or `tui.screen = "inline"` |
| Plain | Line-based output with no screen drawing, for screen readers, Emacs buffers, and simple terminals | `--plain`, `PERPLEXITY_CLI_PLAIN`, or `TERM=dumb` |

In plain mode, approvals ask `Allow? [y/N]` and questions list numbered options. Plain mode doesn't read prompts from piped input; use [`perplexity computer exec`](../automation/headless-exec.md) for scripts.

In full screen, terminals at least 96 columns wide show side panes: the session list on the left, and the session's progress, files, sources, plugins, and agents on the right. `/focus` moves focus to a pane. Ctrl-\ shows or hides them, and `tui.panes = false` turns them off.

## Essential keys and prefixes

- Enter sends a prompt. Shift-Enter, Alt-Enter, Ctrl-J, or `\` then Enter inserts a newline.
- Esc stops a running turn; Esc twice on an idle session edits an earlier prompt in a fork. Ctrl-O shows more detail for the newest steps, Ctrl-T opens the transcript pager, Ctrl-W on an empty prompt switches panes, and Ctrl-C twice quits without stopping the session.
- Start a prompt with `/` for commands and skills, `@` to include a text file from the session's folder (up to 256 KiB; use `/attach` in Cloud), or `!` to run a shell command. `//` and `!!` send a literal `/` or `!`.

For every command, shortcut, and prefix, see [Slash commands and shortcuts](../reference/slash-commands-and-shortcuts.md).

## Run shell commands with `!`

A line that starts with `!` runs as a shell command instead of going to Computer, and its output appears in a pane:

```text
!npm test -- --grep checkout
/include
Why is this failing?
```

- The line runs on the session's device. In a Cloud session, `!` isn't supported; use `!here` to run on this device.
- `/include` inserts the last command's output into your prompt.
- Lines run in a non-interactive shell, so aliases and `.zshrc` don't apply.
- Tab completes file and command names from the device the line runs on.

For an interactive shell on a connected device, use `/terminal`. Ctrl-] moves keys between the shell and the prompt, Ctrl-Q from the prompt fills the screen with the shell, and Alt-T opens another tab.

## Output presets

Choose how much work the transcript shows with `/config output`, which previews a sample turn. `/verbose N` (or `--verbose=N` at launch) changes step detail for this run. See [Output presets](../reference/configuration.md#output-presets).

## Dictation

`/dictate` (older name `/voice`), or Ctrl-Space, types what you say into the prompt. Nothing is sent until you submit it.

- Press the same key or Enter to stop, or Esc to cancel.
- Dictation stops after five minutes of silence. One recording can run up to 30 minutes, with a warning a minute before.
- Over SSH, use a dictation app on the device you're typing from.
- On macOS, Ctrl-Space also switches input sources. Turn that off in System Settings, or set `tui.voice_key` to `alt-v` or `f5`.

Dictation isn't a call. `/call` talks with Computer about the open session by voice. Use `/call mute`, `/call unmute`, and `/call end` during a call. `/call` appears only where this platform can place voice calls.

## Images

Full screen shows images inline in Kitty, Ghostty, WezTerm, recent iTerm2, and terminals with Sixel support. Elsewhere, and in inline mode, images appear as link cards. In tmux, turn on passthrough:

```text
set -g allow-passthrough on
```

GNU screen, mosh, and tmux without passthrough show text only.

## Next steps

- [Use cases](use-cases.md)
- [Managed GPU](../harness/gpu.md)
- [Slash commands and shortcuts](../reference/slash-commands-and-shortcuts.md)
- [Configuration](../reference/configuration.md)
