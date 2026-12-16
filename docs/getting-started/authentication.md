# Authentication

Sign in to the Perplexity CLI with your Perplexity account, not an API key.

## Sign in from the terminal UI

At an interactive terminal, bare `perplexity` always opens the terminal UI, signed in or not. When you aren't signed in, the welcome screen says "Not signed in · run /login to sign in". Type `/login`. What it offers depends on what's already signed in:

| Signed in now | `/login` shows | Choices |
|---|---|---|
| Nothing | "Sign in to Perplexity" | **Full account login**: use Perplexity CLI in this terminal; also connects this device, then returns to the terminal UI. **Just connect this device**: allow this device to be controlled by Perplexity, then exit. |
| This device only (it has a saved sign-in) | "Sign in to Perplexity", with the note "This device already has a saved sign-in." | **Full account login**: keeps this device's existing connection and returns to the terminal UI. **Just connect this device**: re-link this device to be controlled by Perplexity, then exit. |
| Your account only | "Connect this device" | **Connect this device**: allow this device to be controlled by Perplexity, then start the session again in the terminal UI. If that would drop something, as `/reload` would, it warns first; choose it again to go ahead. |
| Your account and this device | "Already signed in as … Run /logout to sign out." | None |

If you cancel in the browser, press Ctrl-C, or leave the email empty, you're back in the terminal UI. Problems that sign-in can't get past, such as an account without access (exit status 6), a CLI that needs an update (exit status 8), or a network failure, still exit.

To sign in to your account without connecting this device, run `perplexity login --account-only` from the shell.

## Sign in from the shell

```sh
perplexity login
```

The CLI opens your browser so you can approve the sign-in, signs in to your account, and registers this device so Computer's tools can run on it. If you're already signed in, `login` does nothing.

| Flag | Effect |
|---|---|
| `--no-browser` | Print the sign-in link instead of opening a browser |
| `--browser` | Use a browser on this device, even over SSH |
| `--device-auth` | Approve the sign-in from another device |
| `--email EMAIL` | Account email to sign in with. Implies `--account-only` |
| `--email-code` | Sign in to your account with a one-time code sent by email. Implies `--account-only` |
| `--expect-email EMAIL` | Require the signed-in account to have this email |
| `--force` | Replace this device's saved sign-in, even when already signed in. To switch accounts, run `perplexity logout` first |
| `--account-only`, `--device-only` | Sign in only your account, or only this device |
| `--device-id ID` | Sign in a saved device connection other than the default |
| `--status` | Print this device's sign-in status as JSON. See [Check your sign-in](#check-your-sign-in) |

See [`perplexity login`](../reference/cli-commands.md#perplexity-login) for all flags.

## Sign in on headless and SSH devices

Over SSH and in remote development environments, `perplexity login` signs in with a one-time code unless you pass `--browser`: it prints a sign-in link instead of opening a browser. Open it on any device with a browser and approve the sign-in. To use this flow anywhere, run `perplexity login --device-auth` (`--remote` also works).

If the terminal doesn't continue after you approve, paste the code your browser shows, or the full callback URL, into the terminal.

If the CLI asks for `Email for this device:`, enter the address you'll sign in with. Pass `--expect-email EMAIL` to skip this prompt. See [Sign-in events for programs](../reference/cli-commands.md#sign-in-events-for-programs) for scripted sign-in.

If signing in stops this device's connection, run `perplexity connect` to start it again.

## Networks that block www.perplexity.ai

If your network blocks `www.perplexity.ai` and your organization uses `enterprise.perplexity.ai`, pass `-e enterprise` when signing in, running Computer, or connecting a device:

```sh
perplexity -e enterprise login
perplexity -e enterprise computer
```

## Check your sign-in

To see the Perplexity account you're signed in to and what it may do, run:

```sh
perplexity account status
```

`perplexity computer status` shows the account Computer uses and where a new session would run. `perplexity doctor` checks both sign-ins, the device connection, and the rest of this device's setup in one report. See [Troubleshooting](../troubleshooting/troubleshooting.md).

`perplexity login --status` checks only this device's saved sign-in and prints one JSON object:

| Output | Exit status | Meaning |
|---|---|---|
| `{"state":"authenticated","email":"..."}` | `0` | This device's sign-in is saved and accepted |
| `{"state":"sign_in_required","code":"sign_in_required"}` | `3` | Run `perplexity login` |
| `{"state":"unavailable","code":"auth_unavailable"}` | `7` | The CLI couldn't verify this device's sign-in. Retry before signing in again |

To check whether a device connection is running, use `perplexity device status`.

## Sign out

```sh
perplexity logout
```

`logout` signs out of your account and this device. Signing out of the device stops and forgets its connection, as `perplexity device forget` does. Other connections and the desktop app aren't affected.

| Flag | Effect |
|---|---|
| `--account-only` | Sign out of your account only; this device stays connected |
| `--device-only` | Sign out of this device only; your account stays signed in |
| `--device-id ID` | Sign out a saved device connection other than the default |

Inside a session, `/logout` asks what to sign out of when both your account and this device are signed in:

| Choice | What it does | Confirmation |
|---|---|---|
| **Account only** | Sign out of Perplexity CLI here; this device stays connected | "Sign out? This device stays connected." |
| **This device only** | Disconnect this device from Perplexity; keep your account signed in | "Disconnect this device? Your account stays signed in." |
| **Account and this device** | Sign out of your account and disconnect this device | "Sign out of your account and this device?" |

If only one of them is signed in, `/logout` goes straight to its confirmation ("Sign out of your account?" or "Sign out this device?").

After you confirm, `/logout` closes the terminal UI, signs out as `perplexity logout` would, and prints what's still signed in, such as "This device stays connected." Run `perplexity` again to start a new session.

## Where sign-ins are stored

The CLI stores your account sign-in in a private file by default. See [What the CLI stores on your device](../security/privacy-and-enterprise.md#what-the-cli-stores-on-your-device) for the OS credential store option. Sign-in refuses plain HTTP.

## Separate profiles with `PPLX_HOME`

`PPLX_HOME` moves CLI data such as settings, sign-ins, and transcripts. Set it to an absolute path to keep two accounts apart on one device:

```sh
# Work profile
export PPLX_HOME="$HOME/profiles/work"
perplexity login

# Personal profile, in another terminal
export PPLX_HOME="$HOME/profiles/personal"
perplexity login
```

The same approach works for a dedicated profile on a self-hosted CI runner. Sign it in once over SSH with `perplexity login --device-auth`, and point the runner's jobs at the same `PPLX_HOME`. Approving needs a person, so sign in when you set up the runner, not in every job. See [Headless exec](../automation/headless-exec.md).

## Account access

Perplexity Computer and the Perplexity CLI are available with Perplexity Pro, Max, and Enterprise accounts. In an Enterprise organization, your admin's Computer settings decide whether you can use them.

`perplexity --help` always lists `computer`, and bare `perplexity` at an interactive terminal always opens the terminal UI. If your account can't use the Perplexity CLI:

- Signing in, starting a session, `exec`, and `perplexity computer status` fail with "Perplexity CLI access is not enabled for this account.", the error code `not_enabled`, and exit status `6`. Local commands such as `perplexity computer config` still work.
- With `--json`, commands print `{"error":"…","code":"not_enabled"}`. `perplexity computer exec --json` prints an NDJSON `error` event instead.

If you expect access, check which account you're using with `perplexity account status`. Your organization's Computer settings can block the CLI. For plan and enterprise questions, see the [Perplexity Help Center](https://www.perplexity.ai/help-center).

## Sign-in errors

JSON errors from `login` and device commands can include a `recovery` hint: `retry`, `sign_in`, `start_fresh`, or `none`.

| Code | Exit | What to do |
|---|---|---|
| `sign_in_required` | `3` | Run `perplexity login` |
| `credentials_rejected` | `4` | The saved sign-in expired or was revoked. Run `perplexity login --force` |
| `invalid_code`, `login_denied`, `login_expired` | `4` | The approval code was wrong, denied, or expired. Run `perplexity login` again |
| `enrollment_rejected` | `4` | The enrollment token for `perplexity device enroll` was rejected. Tokens are single-use, so get a new one |
| `interaction_required` | `5` | The sign-in needs a prompt, but `--json` or `--non-interactive` forbids it. Sign in once at a terminal, or add `--device-auth` |
| `not_enabled` | `6` | Perplexity CLI access is not enabled for this account. See [Account access](#account-access) |
| `auth_unavailable`, `rate_limited`, `service_unavailable` | `7` | Perplexity couldn't be reached. Retry later |
| `update_required` | `8` | This version is too old. Run `perplexity update`; retrying won't help |
| `login_failed`, `credential_save_failed` | `1` | Retry with `--debug` to see which step failed |

For every exit status, see [Exit status and errors](../reference/cli-commands.md#exit-status-and-errors).
