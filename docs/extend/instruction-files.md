# Instruction files

Instruction files are Markdown files of standing rules that Perplexity Computer adds to every session in a folder: repository conventions, commands to run before committing, things to avoid. Computer reads the same `AGENTS.md` files that Codex and other coding agents read, plus your personal files from Codex, Claude Code, and Perplexity.

They are read only when the session runs on a connected device. To give Cloud sessions the same know-how, package it as an account [skill](skills.md).

## Which files are read

In each folder, Computer reads `AGENTS.override.md` if it exists, otherwise `AGENTS.md`. Your personal files come first, then the repository's.

| Order | Location | File read |
|---|---|---|
| 1 | `~/.codex/` | `AGENTS.override.md`, else `AGENTS.md` |
| 2 | `~/.claude/` | `CLAUDE.md` |
| 3 | `~/.perplexity/` | `AGENTS.override.md`, else `AGENTS.md` |
| 4 | Repository root (the nearest folder at or above the session's folder that contains `.git`) | `AGENTS.override.md`, else `AGENTS.md` |
| 5 to n | Each folder below the root, down to and including the session's folder | `AGENTS.override.md`, else `AGENTS.md` |

Outside a Git repository, Computer reads your personal files and checks only the session's folder for repository instructions.

For example, a session started in `~/src/app/services/api`, in the repository `~/src/app`, reads `~/src/app/AGENTS.md`, then `~/src/app/services/AGENTS.md`, then `~/src/app/services/api/AGENTS.md`, skipping any that don't exist.

Your personal files and the repository's files each have a size budget. When a set doesn't fit, later files are truncated or dropped. Empty files are skipped, and `@file` import lines are read as plain text, not expanded.

## Files that are not read

| File | Do this instead |
|---|---|
| `CLAUDE.md` in a repository | Put the rules in `AGENTS.md`. If you keep both, make `AGENTS.md` a regular file and `CLAUDE.md` a symlink to it; the CLI skips symlinked repository `AGENTS.md` files. |
| `CLAUDE.local.md` | Put personal rules in `~/.perplexity/AGENTS.md` |
| `.cursorrules`, `.cursor/rules`, `.github/copilot-instructions.md` | Move the rules into `AGENTS.md` |
| `AGENTS.md` in folders below the session's folder | Start the session in that folder (`-C path/to/folder`), or move the rule up |
| Files under a custom `CLAUDE_CONFIG_DIR` or `CODEX_HOME` | Copy the file to `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, or `~/.perplexity/AGENTS.md` |

## Pick up edits

Instruction files are read once per session for each folder and device, so edits don't reach a running session. Start a new session with `/new`, or change the session's folder or device. `/reload` doesn't re-read instruction files.

## Check what was loaded

When a session starts in a folder on this device, the greeting shows a `Using instructions:` line listing the files the CLI found. If a file you expected is missing, see [Why wasn't my `AGENTS.md` or skill loaded?](../troubleshooting/troubleshooting.md#why-wasnt-my-agentsmd-or-skill-loaded)

## Write good instruction files

- State commands exactly: "Run `make test` before committing" beats "make sure tests pass."
- Say why a rule exists when it isn't obvious.
- Put repository-wide rules in the root, and rules for one service in that service's folder.
- Keep personal preferences (tone, commit style) in `~/.perplexity/AGENTS.md`, not in a shared file.
- Keep files short. They cost context on every session, and long ones get truncated.
