# Headless runs with `perplexity computer exec`

`perplexity computer exec` runs one prompt without the terminal UI, prints the answer, and exits. Use it in scripts, cron jobs, and CI.

```sh
perplexity computer exec "Summarize the open TODOs in this repository"
```

## Sign in first

`exec` uses the saved sign-in and never prompts. Sign in once with `perplexity login`, or `perplexity login --device-auth` on a headless server or CI runner. To check from a script, run `perplexity computer status`. See [Authentication](../getting-started/authentication.md).

## Pass the prompt

| Input | Example |
|---|---|
| Argument | `perplexity computer exec "Fix the failing test in pkg/parser"` |
| Standard input | `perplexity computer exec < prompt.md` |
| Attached files | `perplexity computer exec --attach report.pdf --attach data.csv "Compare these"` |

## Choose where it runs

Use the same [devices and session folders](../harness/devices.md#choose-a-device-for-a-session) as in an interactive session. `exec` refuses your home or root folder unless you pass `--allow-home`; see [Home and root folders](../harness/devices.md#home-and-root-folders).

## Flags

| Flag | Description |
|---|---|
| `--json` | Stream NDJSON events on stdout. See [Event stream](#event-stream). |
| `--on-interaction fail\|deny` | What to do when the session asks for input. See [When the session needs input](#when-the-session-needs-input). Default `fail`. |
| `--timeout DURATION` | Stop the session after DURATION, such as `90s`, `10m`, or `1h30m` |
| `--output-last-message FILE` | Also write the final answer to FILE |
| `--attach FILE` | Attach a file to the prompt. Repeatable. |
| `--save-assets[=DIR]` | Save the turn's files to DIR, or to the `[assets] folder` setting. Note the `=`. |
| `--no-save-assets` | Don't save files, even with `assets.save = "auto"` |
| `--usage` | With `--json`, report credits in a `turn.usage` event |
| `--verbose[=0-4]` | Show step output on the terminal, or add step details to `--json` output. Bare `--verbose` is level 1. |
| `--events-file FILE` | Also write the session's raw stream to FILE, for debugging. See [Raw events file](#raw-events-file). |
| `--no-mark-viewed` | Leave the finished session unread |
| `--resume SESSION` | Send the prompt as a follow-up in an existing session, by ID, link, or `last` |
| `--fork SESSION` / `--side SESSION` | Start from a copy of SESSION's history, or ask in a side chat of SESSION |
| `--gpu` / `--no-gpu` | Start a new Cloud session with the [managed GPU](../harness/gpu.md#start-a-session-with-the-gpu), or without it (the default). `--gpu` needs `--device cloud` unless Cloud is your default device, and asks first unless you pass `-y` or `--yes`. |
| `--model`, `--effort`, `--skill`, `--project`, `--no-project`, `--incognito` | As for [`perplexity computer`](../reference/cli-commands.md#perplexity-computer) |

A resumed session keeps its model and incognito setting, so `--resume` doesn't take new-session options such as `--model` or `--device`.

## Output

Without `--json`:

- The final answer goes to stdout.
- A `Session: <link>` line with the session's link goes to stderr, along with warnings. Progress appears when stderr is a terminal.

```sh
answer=$(perplexity computer exec "One-line summary of CHANGELOG.md")
```

To follow up, pass the link or ID from the `Session:` line:

```sh
perplexity computer exec --resume "https://www.perplexity.ai/computer/tasks/00000000-0000-4000-8000-000000000001" "Now draft the release note"
```

## When the session needs input

Some sessions stop to ask for approval, a connector sign-in, or an answer. `--on-interaction` decides what `exec` does. Exit status 5 is `interaction_required`.

| The session asks for | `fail` (default) | `deny` |
|---|---|---|
| Approval, such as before a risky command, or a permission request | Exit 5 | Declined; the session continues |
| A connector sign-in | Exit 5 | Declined; the session continues |
| An answer to a question | Exit 5 | Exit 5 |
| A secret credential | Exit 5 | Exit 5 |
| A fix for a locked account | Exit 5 | Exit 5 |
| An action to finish on the web | Continues | Continues |

To answer a question that accepts a text reply, use `perplexity computer exec --resume SESSION "your answer"`. For a masked answer, pass the reply on standard input to `perplexity computer exec --resume SESSION -`, not as a command-line argument. Use the web or the interactive CLI for forms with several questions.

`exec` can't approve Computer's request to add a GPU. Approve it on the web or in the terminal UI, or start a new session with `--gpu`.

## Stop a run

| How | Exit status |
|---|---|
| `--timeout DURATION` passes | 124 |
| Ctrl-C (SIGINT) | 130. Press it again to stop waiting for the server. |
| SIGHUP, SIGQUIT, SIGTERM | 129, 131, 143 |

Stopping a run doesn't stop a GPU job that's already running. See [GPU jobs keep running](../harness/gpu.md#gpu-jobs-keep-running).

On a timeout or Ctrl-C, the CLI asks the server to stop the turn. With `--json`, a confirmed stop emits `turn.cancelled`. Without that event, check whether the session is still running before you retry.

## Use it in CI

### GitHub Actions on a self-hosted runner

Sign the runner in once with `perplexity login --device-auth` and give it the `perplexity` label. Run this workflow only against code you trust: the runner is signed in, and sessions on it can use its files and tools.

```yaml
name: Review with Perplexity Computer
on: workflow_dispatch
jobs:
  review:
    runs-on: [self-hosted, linux, perplexity]
    steps:
      - uses: actions/checkout@v4
      - name: Review with Perplexity Computer
        run: |
          perplexity computer exec --json --on-interaction deny --timeout 20m \
            --no-project --output-last-message review.md \
            "Review this checkout for correctness bugs and missing tests. Don't modify files." \
            > events.ndjson
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: perplexity-review
          path: |
            review.md
            events.ndjson
```

### Branch on the result

The exit status follows the error's `code`. The full table is in the [CLI command reference](../reference/cli-commands.md#exit-status-and-errors).

```sh
status=0
perplexity computer exec --json "Summarize the changes in this checkout" > events.ndjson || status=$?
case "$status" in
  0)   echo "done" ;;
  3|4) echo "sign in again on this runner: perplexity login --device-auth" ;;
  5)   echo "session needs input: $(jq -r 'select(.type == "session.started") | .web_url' events.ndjson)" ;;
  6)   echo "Perplexity CLI access is not enabled for this account" ;;
  7)   echo "temporarily unavailable; retry later" ;;
  8)   echo "update required: perplexity update" ;;
  9)   echo "out of credits or over a spending limit; check billing on the web" ;;
  124) echo "timed out" ;;
  *)   echo "failed" ;;
esac
```

### Don't rerun a prompt that already started

Once `session.started` has printed a `thread_id`, the session exists, and every later `error` event repeats its `thread_id` and `web_url`. Open `web_url` or run `perplexity computer --resume SESSION` instead of rerunning, which would send the prompt again.

### Tips

- Use [`--incognito`](../security/privacy-and-enterprise.md#incognito-sessions) for throwaway runs.
- Use `--timeout` so a stuck session can't hold a CI job.
- `exec` marks a finished session viewed. Pass `--no-mark-viewed` if a person should still see it as unread.

## Event stream

With `--json`, `exec` writes one JSON object per line to stdout. Every event has `schema_version` (currently `1`), `seq`, and `type`. Ignore fields you don't know.

| `type` | When | Fields |
|---|---|---|
| `session.started` | The session is created or resumed | See [below](#sessionstarted) |
| `turn.started` | The turn begins | `turn_key` |
| `turn.waited` | The turn is waiting on agents it started | `turn_key`, `status: "waiting_for_agents"` |
| `item.started`, `item.updated`, `item.completed` | A transcript item appears, changes, or finishes | `turn_key`, `item` (see [Item kinds](#item-kinds)) |
| `interaction.requested` | The session asks for input | `interaction_id`, `kind`, `title`, `options`, and for questions `detail` and `questions` |
| `interaction.resolved` | The request was settled | `interaction_id`, `resolution`, `by` |
| `turn.completed` | The turn finished | `turn_key`, `status: "completed"`, `privacy_state` |
| `turn.failed` | The turn failed | `turn_key`, `status` (`failed` or `exhausted`), `error` (`{code, message}` or `null`), `privacy_state` |
| `turn.cancelled` | The turn was stopped | `turn_key`, `by` (`exec` or `elsewhere`), `privacy_state` |
| `turn.awaiting_reply` | The answer asks a question; an `error` event with `interaction_required` follows | `turn_key` |
| `assets.saved` | Files were saved | `turn_key`, `folder`, `files` (`name`, `path`, `saved`, and `bytes` or `error`) |
| `turn.usage` | After a turn the run followed to its end, with `--usage` | See [below](#turnusage) |
| `error` | The run failed | `error`, `code`, and when present `recovery`, `thread_id`, `web_url` |

`item.id` stays the same across `item.started`, `item.updated`, and `item.completed`, and `item.completed` holds the final form. In `error`, `recovery` is `sign_in` or `retry` when present. Match on `code`, not the `error` text.

### `session.started`

```json
{"schema_version":1,"seq":1,"type":"session.started","thread_id":"00000000-0000-4000-8000-000000000001","web_url":"https://www.perplexity.ai/computer/tasks/00000000-0000-4000-8000-000000000001","resumed":false,"target":"here","target_name":null,"incognito":false,"working_directory":"/home/me/src/app"}
```

| Field | Description |
|---|---|
| `thread_id` | The session ID. Use it with `--resume`. |
| `web_url` | The session's page on the web |
| `resumed` | `true` when this run followed up an existing session |
| `target` | `cloud`, `here` (this device), or `machine` (another connected device). `null` for resumed sessions and side chats, which keep their existing placement. |
| `target_name` | The other device's name when `target` is `machine` |
| `incognito` | Whether this run requested incognito. The turn's end event has the server's `privacy_state`. |
| `working_directory` | The session's folder on the device. Omitted in Cloud or when placement is unknown. |
| `forked_from`, `side_chat_of` | The source session, with `--fork` or `--side` |

### `interaction.requested`

```json
{"schema_version":1,"seq":9,"type":"interaction.requested","interaction_id":"ia-1","kind":"approval","item_id":null,"title":"Remove generated build files?","options":[{"label":"Allow once","choice":"allow_once"},{"label":"Deny","choice":"deny"}]}
```

- `kind` is `approval`, `connector_sign_in`, `account_locked`, `questions`, or `external_action`.
- `options[].choice` is `approve`, `allow_once`, `allow_in_thread`, or `deny` for approvals, and empty for other kinds.
- `questions` is a list of `{prompt, options: [{label, description}], multiple, free_text, masked}`.
- In `interaction.resolved`, `by` is `exec` when this run settled it, or `elsewhere` (with `resolution: "settled"`) when it was settled on the web or in another client.

### `turn.usage`

```json
{"schema_version":1,"seq":31,"type":"turn.usage","turn_key":"t1","credits":42.5,"turn_credits":12.0,"estimated":true,"stable":true,"reads":3}
```

`credits` is the session's total so far, including its side chats and the Teammate sessions it started. `turn_credits` estimates this turn's share. `stable` is `false` when the total may still grow. If credits can't be read, `credits` and `turn_credits` are `null` and `error` says why. The event may be absent if the run is interrupted.

### Item kinds

Every item has `id` and `kind`.

| `kind` | Fields | Description |
|---|---|---|
| `user_message` | `text`, `attachments`, `created_at`?, `via`? | A prompt. `created_at` is the RFC 3339 time the server recorded it. `via: "call"` marks a prompt spoken in a `/call`. |
| `user_response` | `entries` (`question`, `answer`, `attachments`?), `created_at`? | Your answers to a form, approval, or sign-in card |
| `step` | `title`, `tool_name`, `status` | A tool call. `status` is `pending`, `running`, `waiting`, `parked`, `completed`, `failed`, `cancelled`, or `unknown`. |
| `note` | `markdown` | Text the agent wrote between steps, such as its plan |
| `update` | `markdown` | A progress message the agent sent while working |
| `answer_markdown` | `markdown` | The answer |
| `diff` | `path`, `lines`, `omitted`? | One file of an edit. Each line is `{kind: "context"\|"add"\|"delete", text, old_line?, new_line?}`. A long diff is cut short, and `omitted` counts the lines left out. |
| `subagent` | `title`, `url` | An agent the session started, with its own session link |
| `artifact` | `label`, `title`, `link`, `media`? | A file, image, document, app, or site the session made. Images can carry `media` with `width`, `height`, and `size_bytes` when known. |
| `sources` | `sources` | Web sources the answer cites: `{number, title, host, url}` |
| `notice` | `level` (`warn` or `error`), `code`, `message` | A warning or error shown in the transcript |

An `artifact`'s `link.to` is `asset` (with `asset_id` and optional `file_name`), `automation` (with `automation_id`), `external` (with `url`), `sign_in` (with `url`), or `task`.

### Read the stream with `jq`

```sh
# The final answer
jq -r 'select(.type=="item.completed" and .item.kind=="answer_markdown") | .item.markdown' events.ndjson

# Every finished step
jq -r 'select(.type=="item.completed" and .item.kind=="step") | "\(.item.status)\t\(.item.title)"' events.ndjson

# The session link
jq -r 'select(.type=="session.started") | .web_url' events.ndjson
```

## Raw events file

`--events-file FILE` also writes the session's raw stream, one JSON object per line. Its shape may change, so use it for debugging, not automation.

- The file is replaced, and only you can read it.
- Session access tokens and the query strings of signed links are written as `[redacted]`. The file can still contain private session content, so review it before sharing.
- FILE must be a regular file or a stream such as `/dev/stderr`, not a symlink.

## Errors specific to `exec`

| Code | Exit | What to do |
|---|---|---|
| `interaction_required` | 5 | The session is waiting for input. See [When the session needs input](#when-the-session-needs-input). |
| `status_unavailable` | 1 | The session was accepted, but its status couldn't be read. Don't rerun; inspect the session. |
| `privacy_unread` | 7 | The CLI couldn't tell whether the resumed session is incognito, so nothing was sent. Retry later. |
| `runtime_failed` | 1 | Any other failure, such as an attachment that didn't upload or an `--output-last-message` file that couldn't be written |

For every other code and exit status, see the [CLI command reference](../reference/cli-commands.md#exit-status-and-errors).

## Related pages

- [CLI command reference](../reference/cli-commands.md#perplexity-computer-exec)
- [Troubleshooting](../troubleshooting/troubleshooting.md)
