# Plugins

A plugin bundles skills, and optionally remote MCP servers, into one unit that you install and turn on or off together. Use one when several skills belong together, or when a skill needs a connector.

| Kind | Where it lives | Available in |
|---|---|---|
| Perplexity plugin | Installed in your account | Cloud and connected devices |
| Codex-style repository plugin | Listed in a repository's `.agents/plugins/marketplace.json` | Connected devices only |

To see which plugins the open session loaded, run `/plugins` in a session.

## Perplexity plugin format

A Perplexity plugin is a folder or archive with a `plugin.json` manifest. The format is the Perplexity upload profile of the [Agent Plugins 1.0.0 specification](https://agent-plugins.org/specification).

```text
release-tools/
├── plugin.json
├── mcp.json            # optional
└── skills/
    ├── release-notes/
    │   └── SKILL.md
    └── changelog/
        └── SKILL.md
```

```json
{
  "name": "release-tools",
  "description": "Skills for writing release notes and changelog entries."
}
```

| `plugin.json` field | Required | Notes |
|---|---|---|
| `name` | Yes | 1 to 64 lowercase letters, digits, and hyphens, with no leading, trailing, or double hyphen. Unique in its scope. `user`, `org`, `project`, `global`, `space`, and `builtin` are reserved. |
| `description` | No | What the plugin is for, up to 1,024 characters |
| `author`, `homepage`, `repository`, `license`, `keywords` | No | Ignored |
| `mcpServers` | No | Ignored. Declare MCP servers in `mcp.json`. |

The manifest can sit at the package root or at `.claude-plugin/plugin.json` or `.codex-plugin/plugin.json`. The package needs a readable manifest and at least one skill or supported connector.

Each skill is a folder `skills/<name>/SKILL.md`, written like any other [skill](skills.md). A plugin's skills are named `<plugin>:<skill>`, such as `release-tools:release-notes`.

### `mcp.json`

`mcp.json` declares remote MCP servers that the plugin's skills use. They appear among your connectors, and servers that need sign-in are connected like any other [connector](connectors-and-mcp.md).

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "tracker": {
      "type": "streamable-http",
      "url": "https://mcp.example.com/mcp"
    }
  }
}
```

Each server needs `type` `streamable-http` or `sse` and an absolute `https://` URL. A plugin can declare up to 15 servers. Local (stdio) servers, servers with `headers`, and URLs with `${...}` placeholders are skipped. Never put credentials or API keys in a plugin package.

### Package limits

A package can have up to 5,000 files and 100 skills. A ZIP upload and its uncompressed contents must each fit within 20 MiB.

## Codex-style repository plugins

On a connected device, Computer also reads a Codex-format plugin marketplace committed to the repository:

- `.agents/plugins/marketplace.json` at the repository root lists the plugins. A `marketplace.json` in a subfolder isn't read.
- Only plugins with a `local` source inside the repository contribute their `skills/*` folders.
- Enablement follows Codex: a plugin's `enabled` setting in the repository's `.codex/config.toml` overrides `~/.codex/config.toml`. With no setting, only `INSTALLED_BY_DEFAULT` plugins load.

Their skills are named `<plugin>:<skill>` and behave like other [repository skills](skills.md#where-skills-come-from).

## Bring plugins from Claude Code

`perplexity computer import --only skills` imports the skills of your installed Claude Code plugins as personal skills; importing again after the plugin updates replaces them. Commands, subagents, hooks, and the plugin's `.mcp.json` don't carry over: rewrite commands as skills, and add MCP servers as a [custom connector](connectors-and-mcp.md#add-a-custom-mcp-connector). See [Import skills](skills.md#import-skills-from-claude-code-and-codex).
