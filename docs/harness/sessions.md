# Sessions

A session is one conversation with Computer plus everything it did: turns, steps, side chats, outputs, pull requests, and credits. Sessions live on Perplexity's servers, so they keep running when you close the terminal, and you can return to them from any device or the web. (The web calls a session a task, and its links look like `https://www.perplexity.ai/computer/tasks/<id>`.) One run of the CLI can open many sessions.

Older command names from earlier releases, including `/resume`, still work; see [Older names](../reference/glossary.md#older-names).

## Start, leave, and resume

| To | In a session | From the command line |
|---|---|---|
| Start a new session | `/new` | `perplexity computer`, or `perplexity computer -p "PROMPT"` |
| Leave; the session keeps running | `/quit` | |
| Switch to or resume a session | `/sessions`, or `/sessions <link>` | `perplexity computer --resume [SESSION]` |
| Go back to the previous session | `/sessions -` | |
| List sessions | `/sessions` | `perplexity computer session list` |
| Rename, pin, archive, or delete this session | `/edit rename`, `pin`, `archive`, `delete` (or `/rename`) | `perplexity computer session rename SESSION --title TEXT` |

`SESSION` is a session ID, a session link, or `last` for this folder's most recent session on this device. With no value, `--resume` opens a picker.

```sh
perplexity computer --resume last
perplexity computer exec --resume last "Now add tests for that change"
```

## Fork a session

A fork is a new session that starts from a copy of another session's conversation, so you can try a different approach without losing the first. The original doesn't change.

| To | In a session | From the command line |
|---|---|---|
| Fork from the last finished turn | `/fork` | `perplexity computer --fork SESSION` |
| Fork and send a prompt | `/fork <prompt>` | `perplexity computer --fork SESSION -p "PROMPT"` |
| Fork after turn N | `/fork N` | |
| Edit an earlier prompt in a fork | Esc twice on an idle session | |

`--fork` can't be combined with `--resume`.

## Side chats

A side chat asks a quick question about a session, such as "what did you change in `auth.ts`?", without adding to the session's conversation. It works while a long turn keeps running.

| To | In a session | From the command line |
|---|---|---|
| Ask in a side chat | `/side <question>` (alias `/btw`) | `perplexity computer --side SESSION -p "QUESTION"` |
| Go back to the main session | `/side back` or Ctrl-C | |
| List a session's side chats | `/side` | `perplexity computer session side-chats SESSION` |

## Incognito sessions

```sh
perplexity computer --incognito
perplexity computer exec --incognito "Review this contract clause for unusual terms"
```

Before a session's first prompt, `/incognito on` makes each new session incognito until `/incognito off`. An incognito session has no memory and is deleted after a day. Follow-ups stay incognito without the flag. To keep the work, run `/incognito` in an open incognito session to continue it in a new regular session. For everything incognito changes, see [Incognito sessions](../security/privacy-and-enterprise.md#incognito-sessions).

## Manage sessions

From the shell, `perplexity computer session` lists, shows, opens, exports, stops, renames, pins, archives, or deletes sessions, and shows what they're waiting on, their outputs, pull requests, diffs, usage, and access. `session list --prefer-here` lists this folder's recent sessions first. Session statuses are `pending`, `running`, `blocked`, `sleeping`, `completed`, `cancelled`, `exhausted`, and `failed`. See [`perplexity computer session`](../reference/cli-commands.md#perplexity-computer-session).

In the terminal UI, `/needs` shows what needs you: this session's open question or approval, or the next session waiting on you.

## Projects

A Project groups related sessions, files, and instructions in your Perplexity account.

| To | In a session | From the command line |
|---|---|---|
| Start a session in a Project | `/projects` and pick one | `perplexity computer --project PROJECT` |
| Start a session outside any Project | | `perplexity computer --no-project` |
| Set a default Project | `/config project` | `perplexity computer config set defaults.project PROJECT` |
| List Projects | `/projects` | `perplexity computer projects list` |
| Create a Project | `/projects new <title>` | `perplexity computer projects create TITLE` |
| List or find a Project's files | | `perplexity computer projects files PROJECT [--search TEXT]` |
| List a Project's sessions | | `perplexity computer session list --project PROJECT` |
| Find a Project's files in your library | | `perplexity computer artifacts list --project PROJECT` |

`PROJECT` is a Project ID or title.

### Repository Projects

By default, new sessions you start in a GitHub checkout go to your own private Project named after the repository (`owner/name`), with the repository attached.

| To | Run |
|---|---|
| Turn it off for this checkout | `/projects auto off` or `perplexity computer projects auto off` |
| Turn it off everywhere | `perplexity computer config set projects.auto_repo false` |

`--project`, `--no-project`, a `/projects` choice, and a default Project all take precedence.

## Teammates

Teammates are long-running agents that work for you, each with its own chat and workers.

| To | Use |
|---|---|
| Browse your Teammates | `/teammates` |
| Create a Teammate | `/teammates new NAME` |
| Start from a template | `/teammates templates` |
| See archived Teammates | `/teammates archived` |
| Switch to a Teammate's sessions | `/sessions teammates` |
| List a Teammate's chat and newest workers | `perplexity computer session list --teammate NAME` |
| Hand a goal to a Teammate | `/goal`, then pick or create the Teammate. See [`/goal`](../extend/automations.md#follow-through-with-goal-and-ship) |

## Outputs and artifacts

Outputs are the files a session produced, such as reports, spreadsheets, and images. In the terminal UI, `/outputs` previews this session's outputs and saves them on this device; from the shell, use `perplexity computer session assets list SESSION` and `session assets save SESSION`. Across all your sessions and Projects, the same files are artifacts in your library: list, search, open, and download them with [`perplexity computer artifacts`](../reference/cli-commands.md#perplexity-computer-artifacts).

To download each turn's files automatically, set `assets.save` to `auto`. Files go to `assets.folder`, or Downloads if it isn't set. For one `exec` run, use `--save-assets[=DIR]` or `--no-save-assets`.

```sh
perplexity computer config set assets.save auto
```

## Attachments

Attach files by dragging them onto the terminal, pasting a path on its own, pasting an image with Ctrl-V, or using `/attach`. `--attach FILE` (repeatable) does the same for `perplexity computer` and `exec`.

| What you attach | What happens |
|---|---|
| Images up to 25 MiB | Uploaded right away |
| Documents, text, and source files up to 25 MiB, for a session in Cloud or on another device | Uploaded when you send the prompt |
| Other files, and non-image files for a session on this device | Inserted as a path. A session on this device reads the file directly |
| A path that may hold credentials | Kept as text and not uploaded |

For larger files, use `/attach`: with no argument it lists files in this folder, and Space selects several. It takes up to 50 MiB per file and 200 MiB per batch. Backspace on an empty prompt removes the newest attachment.

Type `@` to pick a text file from the session's folder on its device and include its contents, up to 256 KiB. For a Cloud session or a remote connected Windows device, use `/attach` instead (`@` works directly when running locally on Windows).

## Worktrees

`--worktree` starts a new session in a Git worktree of the current repository, on branch `worktree/<name>` from your `HEAD`, so the session's changes stay out of your checkout.

```sh
perplexity computer --worktree                  # new worktree with a generated name
perplexity computer --worktree=fix-login        # new, or reopen the one named fix-login
```

- Use `=` with a name: `--worktree "fix tests"` treats the text as the prompt. Names use letters, digits, `.`, `_`, and `-`.
- The repository needs at least one commit.
- `--worktree` works on this device only, and can't be combined with `--resume` or `--side`.
- Worktrees stay after the session ends. Find one with `git worktree list` and remove it with `git worktree remove PATH`.

In a session, `/worktree` (alias `/wt`) moves the current session into a worktree on its device: this device, or a connected macOS or Linux device, but not Cloud. `/worktree <name>` creates or reuses one, and Esc cancels the checkout. Alone, it lists the repository's worktrees to switch to, or creates one with a generated name. The session runs there from your next prompt.

## Next steps

- [Extend Perplexity Computer](../extend/overview.md)
- [Headless exec](../automation/headless-exec.md)
- [Privacy, security, and Enterprise](../security/privacy-and-enterprise.md)
