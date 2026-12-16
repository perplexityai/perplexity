# Extend Perplexity Computer

Shape how Computer works with instruction files, skills, plugins, connectors, credentials, and automations. Hooks and local stdio MCP servers aren't supported; see [Hooks and compatibility](hooks-and-compatibility.md) for alternatives.

## Choose a mechanism

| Your goal | Use | Where it applies |
|---|---|---|
| Give Computer standing rules for a repository or for all your work | [Instruction files](instruction-files.md) (`AGENTS.md`) | Sessions on a connected device |
| Package a workflow that Computer uses when relevant, or that you call by name | [Skills](skills.md) | Account skills: Cloud and connected devices. Repository skills: connected devices. |
| Ship several skills, optionally with remote MCP servers, as one unit | [Plugins](plugins.md) | Cloud and connected devices |
| Let Computer read from and act in another service, such as GitHub, Linear, or your own MCP server | [Connectors](connectors-and-mcp.md) | Any session |
| Let sessions call an HTTPS API with your key, or use a secret environment variable or file | [Credentials](credentials.md) | Cloud and connected devices |
| Run a prompt on a schedule, or keep a session going until CI and review are clean | [Automations, `/goal`, and `/ship`](automations.md) | A goal runs in the current session or a Teammate. |
| Group related sessions and files, or hand work to a long-running agent | [Projects and Teammates](../harness/sessions.md) | Cloud and connected devices |

Keep instruction files short: Computer adds them to the session's context. For skills, Computer sees a description and reads the full skill when it uses it.

## Guidance, not enforcement

Instruction files and skills are guidance. Enforce required rules with a required CI check, branch protection, or your organization's policies. See [Privacy, security, and Enterprise](../security/privacy-and-enterprise.md) for the controls that are enforced.
