# Credentials

Credentials let Perplexity Computer call HTTPS APIs that have no connector, using your API key or token. You can also store secret environment variables, such as `NPM_TOKEN`, and, if enabled for your account, secret files such as a kubeconfig. Manage credentials with `perplexity computer credentials`, or `/credentials` in a session.

| You need | Use |
|---|---|
| A service with a built-in or MCP connector | A [connector](connectors-and-mcp.md) |
| An HTTPS API that takes a key, token, custom header, query parameter, or basic auth | `credentials add --host` |
| A secret environment variable for a Project's or organization's sessions | `credentials add-env` |
| A secret config file, up to 64 KiB | `credentials add-file` |
| GitHub (`github.com`, `githubusercontent.com`, `ghcr.io`, and their subdomains) | The GitHub connector. The CLI refuses credentials for these hosts. |

Credentials are for API requests, not for SSH keys or signing in to a website ([Using custom API credentials in Computer](https://www.perplexity.ai/help-center/en/articles/20260716-using-custom-api-credentials-in-computer)).

## Add an API credential

The secret is read from a hidden prompt, or from standard input when piped. It's never accepted as an argument.

```sh
# Bearer token (the default)
perplexity computer credentials add --host api.example.com

# In a header, as a query parameter, or as the basic-auth password for a username
perplexity computer credentials add --host api.example.com --header X-Api-Key
perplexity computer credentials add --host api.example.com --query-param api_key
perplexity computer credentials add --host api.example.com --username deploy-bot

# From a secret manager, into a Project's vault
my-secret-tool get example-key | perplexity computer credentials add --host api.example.com --project "Payments service"
```

`--host` takes a host name with an optional port, such as `api.example.com:8443`. Pass at most one of `--header`, `--query-param`, or `--username`.

## Add a secret environment variable or file

```sh
# Prompts for the value, or reads it from standard input
perplexity computer credentials add-env NPM_TOKEN --project PROJECT

# Stores the file's contents
perplexity computer credentials add-file ~/.kube/config --name "Staging cluster"
```

`add-env` adds the variable or replaces it. It needs `--project` or `--organization`. The name uses capital letters, digits, and underscores, and can't start with a digit. A secret file must be non-empty text.

## Manage credentials

| To | Command |
|---|---|
| List your credentials (add `--project PROJECT` to include a Project's) | `perplexity computer credentials list` |
| Show one credential's details | `perplexity computer credentials show CREDENTIAL` |
| Ask before each use, or use without asking | `perplexity computer credentials edit CREDENTIAL --approval ask` (or `always`) |
| Replace the secret, or a file's contents | `perplexity computer credentials rotate CREDENTIAL` (add `--from-file PATH` for a file) |
| Revoke a credential | `perplexity computer credentials revoke CREDENTIAL` |

`CREDENTIAL` is a credential ID, handle, or name. Add `--project PROJECT` to find a Project's credential.

New personal and Project API credentials are set to always allow. Use `--approval ask` for credentials that can change production systems or spend money. Secret files always ask before use, and environment variables follow their vault's policy.

## Vaults

| Vault | Who can use it | Who can add to it | Flag |
|---|---|---|---|
| Personal | You, outside Projects | You | None (not for `add-env`) |
| Project | Members of the Project | At least a writer on the Project | `--project PROJECT` |
| Organization | Members of the organization | Organization admins | `--organization` |

## Where credentials apply

Cloud sessions can use your credentials. On a connected device, commands use the device's own logins; Computer uses a saved credential only when a session needs it. See [Cloud vs. connected device](../harness/cloud-vs-device.md).

## How secrets are protected

- `credentials show` and `credentials list` return metadata, not secret values.
- API credentials are injected into outgoing requests through a proxy, so the agent never sees the raw secret unless the API echoes it back in a response.
- If you suspect a leak, run `rotate`, then revoke the old key at the provider.
- Never put secrets in prompts, instruction files, skills, or plugin packages.
