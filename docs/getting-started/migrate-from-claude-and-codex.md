# Migrate from Claude Code and Codex

`perplexity computer import` brings your Claude Code and Codex chats, skills, and remote MCP servers to Perplexity Computer.

## Key difference

The agent runs in Perplexity's cloud, while its tools run on this device by default, on another connected device (`--device NAME`), or in Cloud (`--device cloud`). See [Cloud vs. connected device](../harness/cloud-vs-device.md).

## Concept mapping

For the other tools' exact syntax, see the [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference) and [Codex CLI reference](https://developers.openai.com/codex/cli/reference).

| Concept | Claude Code | Codex CLI | Perplexity CLI |
|---|---|---|---|
| Interactive session | `claude` | `codex` | `perplexity` or `perplexity computer` |
| One session from a script | `claude -p` | `codex exec` | `perplexity computer exec` |
| Structured output for programs | `claude -p --output-format stream-json` | `codex exec --json` | `perplexity computer exec --json` (NDJSON events) |
| Repository instructions | `CLAUDE.md` | `AGENTS.md` | `AGENTS.md` (or `AGENTS.override.md`), from the repository root down to the session's folder |
| User-level instructions | `~/.claude/CLAUDE.md` | `~/.codex/AGENTS.md` | `~/.perplexity/AGENTS.md`, plus `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md` |
| Skills | `~/.claude/skills/`, `.claude/skills/` | `~/.codex/skills/`, `.agents/skills/` | Personal, Project, and organization skills in your account; `.agents/skills/` in the repository |
| Custom slash commands | `commands/` folders | Legacy prompts in `~/.codex/prompts/` | Imported as personal skills; run as `/user:<name>` |
| MCP servers | `.mcp.json`, `~/.claude.json` | `mcp_servers` in `~/.codex/config.toml` | Connectors: built-in connectors and custom remote HTTPS MCP servers |
| Plugins | Claude Code plugins | Codex plugins | Perplexity plugins (skills and remote MCP servers) |
| Hooks | Hook events | Hooks | Not supported |
| Subagent definitions | `agents/*.md` | Custom agents | Not supported; Computer starts its own agents |
| Settings | `settings.json` | `~/.codex/config.toml` | `perplexity computer config` |
| Permissions | Permission rules and modes | Sandbox and approval modes | Approval cards and `exec --on-interaction` |
| Resume and branch | Resume, fork | Resume, fork | `--resume`, `--fork`, `--side` |
| Git worktrees | Worktrees | Worktrees | `--worktree[=NAME]` on this device, or `/worktree` in a session |
| Cloud execution | Cloud sessions | Codex Cloud | `--device cloud` or `/devices cloud` |
| Long-running goals | `/goal` | `/goal` | `/goal`, and `/ship` for commit, push, and pull request |
| Scheduled work | Scheduled tasks | Scheduled tasks | `perplexity computer automations` |
| Memory | Auto memory | Memories | Perplexity memory on your account; off with `--incognito` |

## Import with `perplexity computer import`

`import` reads Claude Code and Codex data on this device and shows a checklist of what to bring over:

```sh
# From a checkout: list importable items from both tools
perplexity computer import

# Only Claude Code skills and slash commands
perplexity computer import claude --only skills

# Show what would be imported, without changing anything
perplexity computer import --dry-run
```

In a session, `/import claude` or `/import codex` brings a chat from this checkout into a session.

| Item | Becomes |
|---|---|
| Chats from `~/.claude/projects` and `~/.codex/sessions` | A new session per chat, with a Markdown transcript attached. The CLI redacts detected credentials before uploading. Continue it with `perplexity computer --resume SESSION` |
| Skills and commands from `~/.claude`, and Codex skills and prompts | Personal skills on your account |
| Skills from Claude Code plugins you installed | Personal skills. The rest of each plugin isn't imported |
| Remote MCP servers from `~/.claude.json`, `.mcp.json`, and `~/.codex/config.toml` | A personal plugin that declares each server, listed among your connectors. Import tells you if a server needs a sign-in |
| Skills, commands, and remote MCP servers from this checkout | Listed, but imported only with `--from-checkout` |

Running `import` again skips unchanged chats and adds new turns to chats you already imported.

Common flags include `--only chats|skills|mcp`, `--from-checkout`, `--all` (chats from every folder), `--since AGE`, `--dry-run`, and `-y`. See [`perplexity computer import`](../reference/cli-commands.md#perplexity-computer-import) for every flag.

Skills that look like they hold a credential, or are too large, stay on this device, and so do MCP servers that send headers or a bearer token. Import tells you which items it skipped and why. See [Import skills](../extend/skills.md#import-skills-from-claude-code-and-codex) for naming.

Import reads `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_PLUGIN_CACHE_DIR`, and `CODEX_HOME`. Instructions and memory aren't imported.

## Read in place on a device

On a device, Computer reads `AGENTS.md` files and your `~/.codex`, `~/.claude`, and `~/.perplexity` instruction files in place, plus repository skills in `.agents/skills/`. Check the `Using instructions:` line when a session starts. See [Instruction files](../extend/instruction-files.md).

## Needs changes

| Item | What to do |
|---|---|
| Repository `CLAUDE.md` | Move the content to `AGENTS.md` and, if needed, symlink `CLAUDE.md` to `AGENTS.md`. See [Files that are not read](../extend/instruction-files.md#files-that-are-not-read) |
| Instructions under `CLAUDE_CONFIG_DIR` or `CODEX_HOME` | Copy them to `~/.perplexity/AGENTS.md` |
| `@path` imports in `CLAUDE.md` | Not expanded. Paste the referenced content into the file |
| `$ARGUMENTS`, `$1`, `` !`cmd` ``, and `@path` in commands | Not expanded. Rewrite them as plain instructions, such as "Use the file path the user gives you" |
| Skill frontmatter other than `name` and `description`, such as `allowed-tools` or `model` | Not enforced. Put hard rules in the skill body |
| Manual-only skills and prompts | Computer loads skills on its own. Make the description say when to use it |
| MCP servers that need a bearer token | Create a custom connector with `perplexity computer connectors create NAME --url https://... --auth api-key`. Custom header names aren't supported. See [Connectors and MCP](../extend/connectors-and-mcp.md) |
| Instructions and repository skills in Cloud sessions | Not loaded in Cloud. Run the session on a device, or turn the guidance into an account skill |

## Not supported

For hooks, subagents, settings, local MCP servers, and other items that don't carry over, see [Hooks and compatibility](../extend/hooks-and-compatibility.md).

## Check the migration

1. Run `perplexity computer skills` to list your account skills. Repository skills aren't listed there.
2. Run `perplexity computer connectors list` to list your connectors.
3. Start a session in your repository and check the `Using instructions:` line.
4. In the session, type `/plugins` to see the plugins loaded for the session.

## Next steps

- [Extend Perplexity Computer](../extend/overview.md)
- [How the harness works](../harness/how-it-works.md)
- [Use cases](../workflows/use-cases.md)
