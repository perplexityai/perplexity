# Connectors and MCP

Connectors let Perplexity Computer read from and act in other services, such as GitHub, Linear, Slack, or Google Drive. Use a built-in connector, or add your own remote MCP (Model Context Protocol) server as a custom connector. Manage both with `perplexity computer connectors`, or `/connectors` in a session.

Custom connectors must be remote servers reached over `https://`, using Streamable HTTP or SSE. Local stdio MCP servers aren't supported; see [Options for a local MCP server](#options-for-a-local-mcp-server).

## Manage connectors

| To | Command |
|---|---|
| List your connected connectors | `perplexity computer connectors list` |
| Show a connector's status and accounts | `perplexity computer connectors status CONNECTOR` |
| Connect a connector, or add another account | `perplexity computer connectors connect CONNECTOR` |
| Sign in to an account again | `perplexity computer connectors reconnect CONNECTOR` |
| Disconnect one account | `perplexity computer connectors disconnect CONNECTOR --account ACCOUNT` |
| Disconnect every account | `perplexity computer connectors disconnect CONNECTOR --all` |

`CONNECTOR` is a connector ID, or the name of a connected or custom connector. `ACCOUNT` is an account name or connection ID.

For browser sign-ins, `connect` and `reconnect` print a sign-in link and open it. Some connectors are set up on the web instead; the command gives you a link.

`disconnect` and `delete` ask before they act. Pass `-y` to skip the question, or when the CLI can't ask (with `--json` or without a terminal).

## Add a custom MCP connector

```sh
# OAuth (the default): create it, then connect it
perplexity computer connectors create "Issue tracker" --url https://mcp.example.com/mcp
perplexity computer connectors connect "Issue tracker"

# API key, read from a hidden prompt or piped on standard input
my-secret-tool get metrics-key | perplexity computer connectors create "Metrics" \
  --url https://mcp.example.com/mcp --auth api-key

# OAuth with your own client ID; the client secret is read from a hidden prompt
perplexity computer connectors create "Internal wiki" --url https://wiki.example.com/mcp \
  --client-id my-client-id --client-secret
perplexity computer connectors connect "Internal wiki"
```

| Flag | Description |
|---|---|
| `--url URL` | The server's `https://` URL. Required. |
| `--auth oauth\|api-key\|none` | Default `oauth`. With `api-key`, the key is sent as a bearer token. |
| `--transport streamable-http\|sse` | Default `streamable-http` |
| `--description TEXT` | What the model reads to decide when to use the connector. Defaults to the name. |
| `--client-id ID` | OAuth client ID. Without it, the connector uses dynamic client registration. |
| `--client-secret` | Prompt for the OAuth client secret. Needs `--client-id`. |
| `--icon PATH` | Icon image (PNG, JPEG, or SVG) |
| `--organization` | Share it with your organization. Admins only. |

API keys and client secrets are never accepted as command-line arguments.

In an organization, an administrator must turn on Allow members to add custom connectors before members can add their own ([Adding Custom Remote Connectors](https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors)).

Edit or delete a custom connector:

```sh
perplexity computer connectors edit "Metrics" --name "Metrics (prod)" --description "Query production dashboards"
perplexity computer connectors delete "Metrics" -y
```

## Connectors in Projects

Each Project can use a specific account for a connector, and carry instructions for it.

| To | Command |
|---|---|
| Show a connector's settings in a Project | `perplexity computer connectors project CONNECTOR --project PROJECT` |
| Use a specific account | `perplexity computer connectors pin CONNECTOR --project PROJECT --account ACCOUNT` |
| Go back to your default account | `perplexity computer connectors pin CONNECTOR --project PROJECT --default` |
| Set instructions (`-` reads standard input) | `perplexity computer connectors instructions CONNECTOR --project PROJECT --from-file PATH` |
| Remove the instructions | `perplexity computer connectors instructions CONNECTOR --project PROJECT --clear` |

## Import MCP servers from Claude Code and Codex

```sh
perplexity computer import --only mcp --dry-run
perplexity computer import --only mcp
```

| Source | Read from |
|---|---|
| Claude Code | `mcpServers` in `~/.claude.json` |
| Claude Code, current checkout | `.mcp.json`, only with `--from-checkout` and only for servers Claude Code approved for that checkout |
| Codex | `mcp_servers` in `~/.codex/config.toml` |

Only its name, transport, and address are uploaded. If it needs sign-in, connect it afterwards with `connectors connect`.

These servers aren't imported:

- Local (stdio) servers, and servers not reached over `https://`
- Servers that send headers or a bearer token
- Servers whose address contains a sign-in, a fragment, a variable, or a query parameter that looks like a credential or an ID

## Options for a local MCP server

| If your local server… | Try |
|---|---|
| Wraps a service that has a built-in connector | Use the built-in connector |
| Can run as a remote server | Host it behind `https://` and add it with `connectors create` |
| Calls an HTTPS API with a key | Add a [credential](credentials.md) for that API's host |
| Wraps a command-line tool | Run the session on a [connected device](../harness/devices.md), where Computer can run the tool directly |
