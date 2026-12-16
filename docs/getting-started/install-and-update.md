# Install and update

## Supported platforms

| OS | Architectures | Installer |
|---|---|---|
| macOS | Apple Silicon (arm64), Intel (x86_64) | `install.sh` |
| Linux | x86_64 (amd64), ARM64 (aarch64) | `install.sh` |

On an unsupported system, `install.sh` stops with "supported platforms: Linux amd64/arm64 and macOS amd64/arm64".

## Install on macOS and Linux

```sh
curl -fsSL https://releases.perplexity.ai/install.sh | sh
```

The installer needs `curl`, OpenSSL, `tar`, and standard POSIX tools (such as `uname`, `mktemp`, `awk`, `cmp`, `diff`, `chmod`, and `cat`), plus `gzip` where `tar` is GNU tar, as on most Linux systems. It doesn't need Bash or `sudo`.

The installer:

- Downloads the release for your platform and verifies its release signature (ECDSA P-256 with SHA-256, against a public key built into the installer) before it trusts the release. It then checks the download's size and SHA-256 checksum before activating it. If either check fails, it stops with "release signature verification failed" or "bundle checksum mismatch" and installs nothing.
- Keeps versions under `${XDG_DATA_HOME:-$HOME/.local/share}/perplexity/cli`.
- Creates the `perplexity` command in `~/.local/bin`.
- Adds `~/.local/bin` to your `PATH` in your shell's startup file, when it isn't there already. See [PATH setup](#path-setup).
- Warns you when another `perplexity` earlier on your `PATH` would run instead.

It doesn't sign you in or start a background service. It won't overwrite a `perplexity` command that another installation put in the same folder. It never prompts, so you can run it unattended in scripts and CI.

## Installer options

Set these environment variables when you run `install.sh`:

| Variable | Effect |
|---|---|
| `PERPLEXITY_NO_MODIFY_PATH=1` | Don't edit any shell startup file. Same as `--no-modify-path`. |
| `PERPLEXITY_BIN_DIR` | Absolute path of the folder for the `perplexity` command, instead of `~/.local/bin`. The installer then leaves your `PATH` to you. |
| `XDG_DATA_HOME` | Keeps versions under `$XDG_DATA_HOME/perplexity/cli`, instead of `~/.local/share/perplexity/cli` |
| `PERPLEXITY_ALLOW_DOWNGRADE=1` | Allow installing a version older than the one installed |

```sh
# Install without editing your shell startup file
curl -fsSL https://releases.perplexity.ai/install.sh | sh -s -- --no-modify-path

# Install the command into another folder
curl -fsSL https://releases.perplexity.ai/install.sh | PERPLEXITY_BIN_DIR="$HOME/bin" sh
```

`PERPLEXITY_NO_MODIFY_PATH` and `CI` count as set unless they're empty, `0`, or `false`.

`perplexity update` keeps using the folders the installer chose. If you used `PERPLEXITY_BIN_DIR` or `XDG_DATA_HOME`, set it again when you follow [Uninstall](#uninstall).

## PATH setup

When `~/.local/bin` isn't on your `PATH`, `install.sh` adds it for new terminals by appending a short block, marked `# Added by the Perplexity CLI installer`, to your shell's startup file:

| Shell | File |
|---|---|
| zsh | `~/.zshrc` (or `$ZDOTDIR/.zshrc`) |
| bash on Linux | `~/.bashrc` |
| bash on macOS | The first of `~/.bash_profile`, `~/.bash_login`, or `~/.profile` that exists, else `~/.bash_profile` |
| sh, dash, ash, ksh, mksh, or yash | `~/.profile` (log in again for it to apply) |
| fish | A new file, `~/.config/fish/conf.d/perplexity.fish`. It doesn't edit `config.fish`. |

The installer then prints "Added ~/.local/bin to your PATH in FILE for new terminals" and the command to run in the current terminal:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

In fish, run `set -gx PATH "$HOME/.local/bin" $PATH` instead. Running the installer again doesn't add a second block.

The installer leaves your startup files alone when:

- `~/.local/bin` is already on your `PATH`.
- You pass `--no-modify-path` or set `PERPLEXITY_NO_MODIFY_PATH=1`.
- `CI` is set, the installation is a managed one, or the installer isn't running at a terminal.
- You set `PERPLEXITY_BIN_DIR`.
- Your shell isn't one of those above, such as csh or nu.

In those cases it prints "Add ~/.local/bin to your PATH to run perplexity:" and the `export PATH=…` line. Add it to your shell's startup file yourself:

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc    # zsh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc   # bash
```

To undo the installer's change, delete the block marked `# Added by the Perplexity CLI installer`, or the `perplexity.fish` file.

Open a new terminal, then run `perplexity --version`. If an older version runs, another `perplexity` comes earlier on your `PATH`. Find it with `command -v perplexity`.

## Update

```sh
perplexity update
```

`update` installs the newest release, then moves this installation's idle device connections onto it. It verifies the installer and the release's signature and checksum before installing. Inside a session, `/update` does the same and reloads onto the same session.

| Command | Effect |
|---|---|
| `perplexity update --check` | Show the installed and available versions, and whether automatic updates are on, without installing |
| `perplexity update --no-restart` | Install, but leave device connections on the old version until you restart them |
| `perplexity update --force` | Install and restart connections now, interrupting work that's running |
| `perplexity update --auto-update on` or `off` | Turn automatic updates on or off for this installation |

If some connections couldn't be moved, `update` exits with a nonzero status. Run it again to retry them.

If a command fails with exit status 8 (`update_required`), this version is too old for the service. Run `perplexity update`; retrying the command without updating won't help.

### Automatic updates

Automatic updates are on by default. While a background device connection is running (see [`perplexity connect`](../harness/devices.md#connect-a-device)), it checks for a new release about once an hour. When one is out, it installs it and moves idle device connections onto it; busy connections keep running their work and move on a later check.

```sh
perplexity update --auto-update off   # turn hourly updates off
perplexity update --auto-update on    # turn them back on
```

The setting is saved with this installation. `perplexity update --check` and `perplexity doctor` show "Auto-update is on" or "Auto-update is off". Automatic updates don't run, even when on, when the installation is pinned to one release, when it came from a release source without automatic updates, or when `PERPLEXITY_CLI_DISABLE` includes `update-check`.

### Update notices

`perplexity computer` tells you when a newer release is available. When your version is older than the oldest release Perplexity still recommends, or has been withdrawn, other commands also print a notice on standard error:

```text
perplexity: Perplexity 2026.12.17 is available: run "perplexity update".
```

With `--json`, the notice is a JSON object with `"notice":"update_available"`. To turn the release check and these notices off:

```sh
perplexity computer config set updates.check false
```

The Perplexity desktop app updates itself. `perplexity update` doesn't change it.

## Uninstall

There's no `uninstall` command. To remove the CLI by hand:

1. Stop device connections, forget every saved connection, and sign the CLI out of your Perplexity account. This interrupts running work, so it asks first; add `--yes` to skip the question. The Perplexity desktop app isn't affected. If `perplexity account status` still shows you signed in (for example on a managed device, or with `PERPLEXITY_CLI_CREDENTIAL_STORE=keychain`), run `perplexity logout --account-only` to clear the saved sign-in, including from the OS credential store.

   ```sh
   perplexity device reset
   ```

2. Remove the installed versions. Remove the command link only if it points to this installation:

   ```sh
   cli="${XDG_DATA_HOME:-$HOME/.local/share}/perplexity/cli"
   link="${PERPLEXITY_BIN_DIR:-$HOME/.local/bin}/perplexity"
   [ "$(readlink "$link")" = "$cli/current/perplexity" ] && rm "$link"
   rm -rf "$cli"
   ```

   Then delete the block marked `# Added by the Perplexity CLI installer` from your shell's startup file, or `~/.config/fish/conf.d/perplexity.fish`.

3. Optional: delete local CLI data by removing `~/.perplexity` (or `$PPLX_HOME/.perplexity` for a separate profile). Back up anything you want to keep, including `AGENTS.md`, settings, and uncommitted work in worktrees.

Your sessions, Projects, skills, and other account data stay in your Perplexity account.
