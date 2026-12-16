# Automations, `/goal`, and `/ship`

Automations start work on a schedule. Goals keep a session working until something happens, such as CI passing or a review being addressed. To group sessions in a Project or hand work to a Teammate, see [Projects](../harness/sessions.md#projects) and [Teammates](../harness/sessions.md#teammates).

## Create an automation

An automation runs a prompt on a schedule. Its runs use Computer credits.

```sh
perplexity computer automations create \
  --name "Morning triage" \
  --prompt "Summarize new issues labeled bug in our tracker and suggest owners." \
  --schedule "weekdays 9:00"
```

| Flag | Description |
|---|---|
| `--name NAME` | Required |
| `--schedule SCHEDULE` | Required. Quote it. |
| `--prompt TEXT` or `--from-file PATH` | One is required. `--from-file -` reads the prompt from standard input. |
| `--timezone ZONE` | IANA zone the schedule runs in, such as `America/New_York`. Defaults to this device's zone. |
| `--project PROJECT` | Run it in this Project |
| `--one-session` | Follow up one session every run instead of starting a new session each time |

`create`, `edit`, and `delete` ask for confirmation. Pass `-y` when the CLI can't prompt, including when you use `--from-file -`.

| Schedule | Runs |
|---|---|
| `"hourly"` | Every hour |
| `"hours 3"` | Every 3 hours |
| `"daily 9:00"` | Every day at 9:00 |
| `"weekdays 5:30pm"` | Monday through Friday at 5:30 PM |
| `"weekly mon wed 9:00"` | On the listed days at 9:00 |
| `"monthly 15 9:00"` | On the 15th of each month at 9:00 |
| `"once 2026-12-24 18:00"` | Once, at that date and time |

## Manage automations

In a session, `/automations` shows your automations with their runs and credits, and lets you run, pause, edit, or delete one. From the shell:

| To | Command |
|---|---|
| List automations | `perplexity computer automations list` |
| Show one and its recent runs | `perplexity computer automations show AUTOMATION` |
| Run it now | `perplexity computer automations run AUTOMATION` |
| Pause or resume it | `perplexity computer automations pause AUTOMATION` (or `resume`) |
| Delete it and its sessions | `perplexity computer automations delete AUTOMATION` |

`AUTOMATION` is an automation ID or name.

`edit` changes only what you pass: `--name`, `--prompt` or `--from-file`, `--schedule`, `--timezone`, or `--project`. `--timezone` alone keeps the schedule and moves it to the new zone, and `--no-project` takes the automation out of its Project, which pauses it.

```sh
perplexity computer automations edit "Morning triage" --schedule "daily 8:30"
perplexity computer automations edit "Morning triage" --timezone Europe/London
```

## Follow through with `/goal` and `/ship`

| Command | What it does |
|---|---|
| `/goal OBJECTIVE` | Keeps working on the objective until it's done. It runs in the current session, or in a Teammate you pick or create. |
| `/ship [--draft] [--base BRANCH] [note]` | A goal that asks Computer to commit, push, open or update the pull request, and watch checks and review. It doesn't merge or enable auto-merge unless your note asks. |

To run prompts from cron or CI on your own schedule instead, use [`perplexity computer exec`](../automation/headless-exec.md).
