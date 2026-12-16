# Skills

A skill is a folder with a `SKILL.md` file that teaches Perplexity Computer one job, such as writing release notes your way or running your deploy checklist. Computer sees each skill's name and description, and uses the full skill when it's relevant or when you call it by name.

## Use skills

| Action | How |
|---|---|
| List the skills you can use | `perplexity computer skills` |
| Start a session with a skill | `perplexity computer --skill NAME -p "…"` |
| Call a skill in a session | Type `/` and pick it, or type its name, such as `/user:release-notes` |
| Let Computer choose | Describe the job |

A skill you add applies from your next message, not to a turn that's already running.

## Where skills come from

| Source | How you add it | Available in | Name |
|---|---|---|---|
| Built-in | Provided by Perplexity | Cloud and connected devices | `skill:<name>` |
| Personal | Create it in Perplexity Computer, or [import it](#import-skills-from-claude-code-and-codex) | Cloud and connected devices | `user:<name>` |
| Project | Share it in a Project | Cloud and connected devices | `project:<name>` |
| Organization | Shared by your organization | Cloud and connected devices | `org:<name>` |
| Repository | Commit `.agents/skills/<name>/SKILL.md` | Connected devices only | `<name>` |
| Repository plugin | Commit a Codex-format [plugin marketplace](plugins.md#codex-style-repository-plugins) | Connected devices only | `<plugin>:<skill>` |

Repository skills are read from the session's folder up to the repository root. The agent can use them, but they don't appear in `/` or `perplexity computer skills`.

When two skills from different sources share a name, the first source in this order wins: built-in, account (personal, Project, organization), repository (including repository plugins), then skills from the Perplexity Skills marketplace.

## Pick up a new or edited skill

| Skill | How |
|---|---|
| Account skill | Run `/reload` |
| Repository skill | Start a new session with `/new`, or change the session's folder or device |

## Write a repository skill

```text
my-repo/
└── .agents/
    └── skills/
        └── release-notes/
            └── SKILL.md
```

```markdown
---
name: release-notes
description: Write release notes from merged pull requests. Use when asked for release notes or a changelog entry.
---

# Release notes

1. List pull requests merged since the last tag with `git log --merges <tag>..HEAD`.
2. Group them under Added, Changed, Fixed.
3. Write one plain sentence per change. Link each pull request.
```

### Frontmatter that is used

For a repository skill, Computer reads `name` and `description`. `name` falls back to the folder name. The agent reads `description` to decide when to use the skill, so say what it does and when to use it.

Other keys are ignored, including `disable-model-invocation`, `allowed-tools`, `model`, and `hooks`. Text such as `$ARGUMENTS`, `$1`, `` !`command` ``, or `@path` in the body is read literally, not expanded.

## Import skills from Claude Code and Codex

`perplexity computer import --only skills` uploads your existing skills and commands as personal skills:

```sh
perplexity computer import --only skills --dry-run   # see what would be imported
perplexity computer import --only skills             # pick from a checklist
perplexity computer import claude --only skills -y   # import all Claude Code skills without asking
```

| Agent | Read from |
|---|---|
| Claude Code | `skills/` and `commands/` under `~/.claude`, and skills from Claude Code plugins you installed |
| Codex | `~/.agents/skills`, `~/.codex/skills`, and `~/.codex/prompts/*.md` |
| The current checkout, only with `--from-checkout` | `.claude/skills`, `.claude/commands`, `.agents/skills`, `.codex/skills` |

Import honors `CLAUDE_CONFIG_DIR`, `CLAUDE_CODE_PLUGIN_CACHE_DIR`, and `CODEX_HOME`. A checkout's skills need `--from-checkout` because any repository you clone can carry them.

Each item keeps its own name, made lowercase with single hyphens if needed. A Claude Code command in a subfolder becomes `<folder>-<command>` (`git/ship.md` becomes `git-ship`), and a Codex prompt drops its `prompts:` prefix.

- A name you already use is left alone, and the list suggests a free name.
- Run the import again after editing a source skill to replace its Perplexity copy, unless you've changed that copy in Perplexity Computer since.
- `--check-similar` also sends each new skill's text so the list can name similar skills you already have.

Computer doesn't read `.claude/skills` in a repository. Import those skills, or move them to `.agents/skills`. See [`perplexity computer import`](../reference/cli-commands.md#perplexity-computer-import) for every flag.
