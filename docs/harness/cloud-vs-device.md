# Cloud vs. connected device

Every session has a device, where the agent's tools (shell commands, file reads and writes, local services) run. The agent itself always runs in Perplexity's cloud.

| Device | What it is | How to choose it |
|---|---|---|
| This device | The computer running the CLI | Default (`defaults.device = "here"`) |
| Another connected device | A computer you've connected with `perplexity connect` | `--device NAME` or `/devices NAME` |
| Cloud | A remote environment managed by Perplexity | `--device cloud`, `/devices cloud`, or `defaults.device = "cloud"` |

To connect, manage, and switch devices, see [Devices](devices.md).

## Which one to use

| If you want to | Use |
|---|---|
| Work on a local checkout with your own tools, sign-ins, and services | This device |
| Use a more powerful or always-on computer, or data you can't move | Another connected device |
| Do research, analysis, or document work that doesn't need your files | Cloud |
| Keep commands off your own devices entirely, or under your organization's network policy | Cloud |
| Use `AGENTS.md`, repository skills, or Git diffs | A device |
| Start a session in a new Git worktree | This device with `--worktree`, or a connected device with `/worktree` |

## Comparison

| Area | Cloud | Connected device |
|---|---|---|
| Where commands run | In Perplexity Cloud | On the device, as the OS user who ran `perplexity connect` |
| File access | Files in the Cloud environment | Anything that user can access. `-C` sets the starting folder but doesn't restrict access |
| Local services (databases, Docker, dev servers) | Only services started in the Cloud environment | The device's services, within that user's permissions |
| Shell | bash | The device's default shell |
| Network | Your organization's Cloud network policy applies | The device's own network and your organization's endpoint controls |
| CLIs and their sign-ins | Connected services install and authenticate CLIs in Cloud | The device's own CLIs and sign-ins |
| Saved credentials | [Supported](../extend/credentials.md#how-secrets-are-protected) | [Supported](../extend/credentials.md#where-credentials-apply) |
| Instruction files and repository skills | Not loaded | Loaded from the session's folder. See [Instruction files](../extend/instruction-files.md) |
| Personal, Project, and organization skills | Available | Available |
| Remote connectors | Available | Available |
| Local (stdio) MCP servers | Not supported | Not supported |
| Extra folders (`--add-dir`) | Not available | Up to 10, except on desktop-app devices |
| Worktrees | Not available | `--worktree` on this device only. `/worktree` on this device and connected macOS and Linux devices |
| Git scopes in `/diff` | Not available | Available |
| `!` shell lines | Not supported. Use `!here` to run on this device | Run on the session's device |
| `@file` references | Use `/attach` instead | Text files in the session's folder on its device |
| `/terminal` | Not supported | A shell on the device |
| Background processes | Killed when their command exits, unless detached | Same |
| [Managed GPU](gpu.md) | Available to eligible accounts, once you turn it on | Not available |

To keep a background process running after its command ends on a device or in Cloud, start it in its own process group:

```sh
(set -m; npm run dev > dev.log 2>&1 &)
```

## What a switch carries, and what it doesn't

| Carried over | Not carried over |
|---|---|
| The conversation and session history | Files. Each device has its own filesystem |
| Your skills, connectors, and Project | Running processes, such as dev servers |
| | Loaded skills and plugins |
| | Instruction files and repository skills from the old folder |

## Move files between devices

Ask Computer to copy a file, for example "copy `/srv/app/dist/report.pdf` from build-server to this device". It copies one file at a time, up to 4 GiB. Paths on a device must be absolute, and the device must be online.

## Next steps

- [Devices](devices.md)
- [Sessions](sessions.md)
- [Privacy, security, and Enterprise](../security/privacy-and-enterprise.md)
