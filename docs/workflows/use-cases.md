# Use cases

| Workflow | Where tools run | Main commands |
|---|---|---|
| [Explore a codebase](#explore-a-codebase) | This device | `perplexity computer`, `/files` |
| [Build a feature and open a PR](#build-a-feature-and-open-a-pr) | This device | `--worktree`, `/diff`, `/ship` |
| [Debug with your local shell](#debug-with-your-local-shell-and-another-device) | This device and another device | `!`, `/terminal`, `/devices` |
| [Review pull requests in CI](#review-pull-requests-in-ci) | A runner | `perplexity computer exec --json` |
| [Monitor on a schedule](#monitor-on-a-schedule) | Your Perplexity account | `perplexity computer automations` |
| [Hand off work between devices](#hand-off-work-between-devices) | Several devices | `perplexity connect`, `--resume`, `/devices` |
| [Research with Projects and connectors](#research-with-projects-and-connectors) | Cloud | `--project`, `connectors` |
| [Handle sensitive one-off work](#handle-sensitive-one-off-work) | Any | `--incognito` |
| [Bring over a Claude Code or Codex chat](#bring-over-a-claude-code-or-codex-chat) | This device | `perplexity computer import` |

## Explore a codebase

Start in the repository so Computer can read your `AGENTS.md`, repository skills, and checkout files.

```sh
cd ~/src/payments-service
perplexity computer
```

The `Using instructions:` line at the top shows which instruction files loaded. Then ask:

```text
Give me a map of this service: entry points, the main modules, how a payment
request flows from the HTTP handler to the database, and where retries happen.
```

- `/files` lists the session's changed files. Press `m` to show all files, and `a` to add the selected one to your prompt.
- `@src/retry.ts explain the backoff math here` asks about one file.
- `/side what does the Ledger class own?` asks a quick question without adding to the session's conversation.

## Build a feature and open a PR

Start in a worktree so the session's changes stay out of your checkout:

```sh
perplexity computer --worktree=rate-limit-headers \
  -p "Add RateLimit-* response headers to the public API, with tests."
```

While it works:

- Ctrl-O shows more detail for the newest steps and diffs. `/verbose 1` adds commands, output, errors, and diff lines to the transcript.
- `/diff` shows the session's changes, and `/diff branch` the Git diff of the branch.
- Type a follow-up any time to steer the work, such as "use the existing middleware instead of a new one".

When you're happy with it:

```text
/ship --draft
```

`/ship --draft` asks Computer to commit, push, open a draft pull request, and follow up on checks and review. Use `/prs` to see the pull request with its checks and review threads. See [`/ship`](../extend/automations.md#follow-through-with-goal-and-ship).

After the branch merges, find the worktree with `git worktree list` and remove it with `git worktree remove PATH`.

## Debug with your local shell and another device

Run quick commands yourself and let Computer see the results:

```text
!npm test -- --grep checkout
/include
Why is this failing? The test passed yesterday.
```

`/include` inserts the last command's output into your prompt. For an interactive shell, open `/terminal`.

If the bug only reproduces on a QA server you've connected with `perplexity connect --name qa-1`, move the session there:

```text
/devices qa-1
Reproduce the checkout failure against the QA database and identify which
configuration settings the test depends on. Don't print any secret values.
```

Files don't move with the session. To bring one along, ask Computer, for example "copy `/home/you/src/app/.env.example` from this device to `/srv/app/.env.example` on qa-1". When you're done, `/devices here` brings the session back.

## Review pull requests in CI

On a self-hosted runner signed in with a dedicated [`PPLX_HOME` profile](../getting-started/authentication.md#separate-profiles-with-pplx_home), stream NDJSON events to a file and write the review as Markdown for posting:

```sh
PPLX_HOME=/opt/ci/perplexity-profile perplexity computer exec --json \
  --no-project --on-interaction deny --timeout 15m \
  --output-last-message review.md \
  "Review the changes on this branch against origin/main for bugs, missing tests, and risky migrations. Don't modify files." \
  > events.ndjson
```

See [Headless `exec`](../automation/headless-exec.md#use-it-in-ci) for a complete GitHub Actions workflow, exit statuses, and event fields.

## Monitor on a schedule

Automations run a prompt on a schedule from your Perplexity account, without your terminal open.

```sh
perplexity computer automations create \
  --name "Dependency advisories" \
  --prompt "Check for new security advisories affecting the npm packages in github.com/acme/web's package.json. Summarize anything rated high or critical, with links." \
  --schedule "weekdays 9:00" \
  --timezone America/New_York \
  -y
```

Manage it later with `perplexity computer automations list|run|pause|edit`, or `/automations` in a session. See [Automations](../extend/automations.md) for schedule formats and flags.

## Hand off work between devices

Connect each device once:

```sh
# On your workstation
perplexity login
perplexity connect --name workstation -C ~/src/app

# On your laptop
perplexity login
perplexity connect --name laptop
```

Start a long job on the workstation from your laptop:

```sh
perplexity computer --device workstation -C /home/you/src/app \
  -p "Run the full integration suite and fix any flaky test you can prove is flaky."
```

Use `/web` to get the session link before closing the laptop. The session keeps running, with its tools on the workstation. Later, from any device signed in to the same account, pass the session link or ID:

```sh
perplexity computer --resume SESSION
```

Or find it in your session history on the web. To pull a result back to the laptop, ask "copy `/home/you/src/app/reports/flaky.md` to this device", or run `perplexity computer session assets save SESSION` for files the session produced.

## Research with Projects and connectors

Put related research in a Project so its files and earlier sessions stay together. This example connects Google Drive first:

```sh
perplexity computer connectors connect google_drive
perplexity computer projects create "Q1 vendor evaluation"
perplexity computer --device cloud --project "Q1 vendor evaluation"
```

Then ask across them:

```text
Compare the three vendor proposals in my Drive "Vendor RFP" folder on price,
SLA, and data residency. Put the comparison in a spreadsheet.
```

Save the spreadsheet with `/outputs`, or later with `perplexity computer artifacts list --project "Q1 vendor evaluation"` and `perplexity computer artifacts save ARTIFACT`. See [Connectors and MCP](../extend/connectors-and-mcp.md).

## Handle sensitive one-off work

For a session that shouldn't influence memory or stay in your history, use incognito:

```sh
perplexity computer --incognito --device cloud
```

Incognito doesn't change where commands run. See [Incognito sessions](../security/privacy-and-enterprise.md#incognito-sessions).

## Bring over a Claude Code or Codex chat

Continue a conversation you started in another tool:

```sh
cd ~/src/app
perplexity computer import --only chats --dry-run   # see what would come over
perplexity computer import --only chats
perplexity computer --resume SESSION
```

Each chat becomes a session with its transcript attached, and Computer replies with where things were left. See [Migrate from Claude Code and Codex](../getting-started/migrate-from-claude-and-codex.md).

## Next steps

- [How the harness works](../harness/how-it-works.md)
- [Extend Perplexity Computer](../extend/overview.md)
- [Headless exec](../automation/headless-exec.md)
