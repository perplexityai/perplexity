# Hooks and compatibility

What from a Claude Code or Codex setup works in Perplexity Computer. To move your setup over, see [Migrate from Claude Code and Codex](../getting-started/migrate-from-claude-and-codex.md).

## Hooks

Hooks aren't supported. Computer has no user-configurable lifecycle events, and doesn't read `hooks.json`, hook settings, plugin hooks, or `hooks` in skill frontmatter.

| You used a hook to… | Do this instead |
|---|---|
| Run formatters or linters after edits | Say so in `AGENTS.md`, and enforce it with a Git pre-commit hook or a required CI check |
| Block dangerous commands | Computer doesn't support command-blocking hooks. To keep commands off your devices, run the session in [Cloud](../harness/cloud-vs-device.md) |
| Block pushes to protected branches | Branch protection on your Git host |
| Add context at the start | `AGENTS.md` or a skill |
| Get notified when a turn ends | The `tui.notifications` setting, or a script around [`exec`](../automation/headless-exec.md) |
| Record session steps | [`exec --json`](../automation/headless-exec.md#event-stream), which streams step events |

Git hooks in your repository (lefthook, husky, pre-commit) are ordinary Git behavior and still run when Computer commits on a connected device.

## Instructions, skills, and plugins

| Item | Status | Details |
|---|---|---|
| `AGENTS.md` and `AGENTS.override.md`, repository root down to the session's folder | Device only | [Instruction files](instruction-files.md) |
| `~/.codex/AGENTS.md`, `~/.claude/CLAUDE.md`, `~/.perplexity/AGENTS.md` | Device only | [Instruction files](instruction-files.md) |
| `CLAUDE.md` in a repository, `CLAUDE.local.md`, `.cursorrules`, `.github/copilot-instructions.md` | Not supported | [Files that are not read](instruction-files.md#files-that-are-not-read) |
| `@file` imports in instruction files | Not supported | Read as plain text |
| Personal, Project, and organization skills | Supported | [Skills](skills.md) |
| `.agents/skills/` in a repository | Device only | [Skills](skills.md#where-skills-come-from) |
| `.claude/skills/`, `~/.claude/commands/`, Codex prompts | After import | [Import skills](skills.md#import-skills-from-claude-code-and-codex) |
| Repository skill settings such as `allowed-tools`, `model`, and `disable-model-invocation` | Not supported | [Frontmatter](skills.md#frontmatter-that-is-used) |
| Perplexity plugins | Supported | [Plugins](plugins.md) |
| Codex repository marketplace (`.agents/plugins/marketplace.json`) | Device only | [Codex-style repository plugins](plugins.md#codex-style-repository-plugins) |
| Claude Code plugin skills | After import | [Bring plugins from Claude Code](plugins.md#bring-plugins-from-claude-code) |
| Claude Code plugin commands, subagents, hooks, `.mcp.json` | Not supported | [Bring plugins from Claude Code](plugins.md#bring-plugins-from-claude-code) |

## MCP servers

| Item | Status | Details |
|---|---|---|
| Remote MCP over HTTPS (Streamable HTTP or SSE) | Supported | [Add a custom MCP connector](connectors-and-mcp.md#add-a-custom-mcp-connector) |
| Remote servers in `~/.claude.json` or Codex `mcp_servers` | After import | [Import MCP servers](connectors-and-mcp.md#import-mcp-servers-from-claude-code-and-codex) |
| Servers that need custom headers | Not supported | API keys are sent as a bearer token only |
| Local stdio MCP servers | Not supported | [Options for a local MCP server](connectors-and-mcp.md#options-for-a-local-mcp-server) |

## Settings, memory, and workflow

| Item | Status | Details |
|---|---|---|
| Claude Code permissions, Codex sandbox and approval settings | Not supported | Computer asks in the conversation. See [Approvals](../security/privacy-and-enterprise.md#approvals). |
| Subagent definitions (`agents/*.md`) | Not supported | Computer starts its own agents |
| Memory files | Not supported | `import` lists them but doesn't import them |
| Chat history | After import | `import` turns recent chats into sessions you can resume |
| `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `PERPLEXITY_API_KEY` | Not used for sign-in | The CLI uses your Perplexity sign-in. |
| `!` shell lines, `--add-dir`, `--worktree`, Git scopes in `/diff` | Device only | [Cloud vs. connected device](../harness/cloud-vs-device.md#comparison) |
| Headless runs (`claude -p`, `codex exec`) | Supported | [`perplexity computer exec`](../automation/headless-exec.md) |
