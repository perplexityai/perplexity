# Managed GPU

Computer can run GPU jobs from a Cloud session on a GPU that Perplexity manages. You turn it on once for your account and set a spend cap. The web and the CLI's `/gpu` card call it "Extended compute".

GPU jobs use your Computer credits. The GPU works only with sessions in Perplexity Cloud, not on a connected device.

## Before you start

- The GPU needs a Max subscription and isn't available for every account.
- Turning it on, or starting a session with it, needs a minimum credit balance. `perplexity computer gpu status` shows the minimum and your balance.
- You can't use it while you have your own Modal connection, even a disconnected one. Remove that connection on the web first.

## Check your account

```sh
perplexity computer gpu status
```

This shows the GPU's state, whether a new Cloud session can use it (and why not, if it can't), your credits, your spend cap and spend this billing period, active GPU runs, and the time limit for a run. It changes nothing.

| State | Meaning |
|---|---|
| `not activated` | You haven't turned the GPU on |
| `being set up` | Setup is still running. Try again in a few minutes. |
| `active` | The GPU is on |
| `disabled` or `ended` | The GPU is off for now. It can turn back on with the next task that needs it, if your plan, credits, and spend cap allow. |

With `--json`, `eligible` says whether a new Cloud session can use the GPU, and `blocker` names the reason when it can't.

## Turn it on

From the shell, give a spend cap in whole US dollars, from 1 to 5000:

```sh
perplexity computer gpu enable --cap 50
```

`--cap` is required; there's no default. The command checks your account, shows what to know about spending, and asks before it changes anything. In a script or with `--json`, it can't ask, so it needs `--yes`.

In the terminal UI, run `/gpu`. The card starts at your saved cap, or at $200 if you haven't set one:

1. Press Left or Right (or `-` or `+`) to change the cap by $5, or type an amount in whole dollars.
2. Choose **Enable GPU with this cap**, then confirm. Until you change the amount, **Cancel** is highlighted.

Both ways save the cap first, then turn the GPU on. The first time can take a minute. If turning it on fails, the new cap stays saved; run `perplexity computer gpu status` before you try again.

If the GPU is already on, `gpu enable` and `/gpu` change only the cap.

## Change the spend cap

```sh
perplexity computer gpu cap 100
```

This shows the current and new caps and asks before changing anything, then prints the new cap and your spend so far. In a script or with `--json`, pass `-y` or `--yes`. You can also use `/gpu`, where you choose **Save cap** and confirm.

The cap is the most GPU jobs may spend each billing period:

- Spend updates hourly, so running jobs can go past the cap before it stops them.
- The cap is shared with the web. Whichever is saved last applies.
- When you reach the cap, raise it or wait for the next billing period.

Once the GPU is on, `/usage` and the Usage pane show its spend against the cap. The time limit for a run can be changed only on the web.

### Commands only a person can run

`gpu enable` and `gpu cap` refuse to run in CI, from a coding agent, or as a command Computer runs, even with `--yes`. Run them yourself in a terminal, or use Computer's settings on the web. `gpu status` works anywhere you're signed in.

## Start a session with the GPU

```sh
perplexity computer exec --device cloud --gpu "Fine-tune a small text classifier on a public dataset and report its accuracy"
```

`--gpu` works only when `exec` starts a new Cloud session. Pass `--device cloud` unless Cloud is already your [default device](../reference/configuration.md#defaults). `--no-gpu` is the default, and the two can't be combined.

`--gpu` asks before starting the session. In a script, with `--json`, or with `--non-interactive`, pass `-y` or `--yes` to start without asking.

The CLI stops before sending your prompt if:

- the session would run on this or another connected device
- you also pass `--resume`, `--fork`, or `--side`
- `--skill` picks Deep Research
- your account can't use the GPU right now, for example because the GPU is off, the spend cap is reached, or you don't have enough credits

In the terminal UI, a Cloud session that was started with the GPU shows `GPU` in the status bar.

## When Computer asks to add a GPU

During a session, Computer can ask to add a GPU. In the terminal UI, the request appears as a card, with declining highlighted.

If you choose to add the GPU, the CLI checks your account first:

- If you can use the GPU, the request is approved.
- If the GPU is off, the `/gpu` card opens so you can set a cap and turn it on. The CLI then checks again and approves the request.
- If you can't use it, the card says why and the request stays open.

Nothing is approved if you close setup or open something else before the check finishes. Choose to add the GPU again to continue. Closing the card while the GPU is turning on doesn't cancel that, so the GPU may be on even though the request isn't approved.

You can't approve the request in plain mode or with `exec`:

- In plain mode, approve or decline it on the web.
- `exec` treats it like any other approval; see [When the session needs input](../automation/headless-exec.md#when-the-session-needs-input).

### If you're out of credits or budget

| The card says | What to do |
|---|---|
| You're out of credits or usage budget | Check billing on the web, or ask an administrator if you're in an organization |
| Your organization is out of credits | Ask an administrator who manages its credits to add more, or add them on the web if you manage them |
| You've reached your seat spending limit | Ask your organization's administrator to raise it |

## GPU jobs keep running

Stopping a turn, ending an `exec` run, or quitting the CLI doesn't stop a GPU job that's already running, and the job keeps using credits. The CLI has no command to stop one. To see how many GPU runs are active, use `perplexity computer gpu status`.

## Related pages

- [Add a GPU in Perplexity Computer](https://www.perplexity.ai/help-center/en/articles/2026122201-add-a-gpu-in-perplexity-computer)
- [Cloud vs. connected device](cloud-vs-device.md)
- [Headless `exec`](../automation/headless-exec.md)
- [CLI command reference](../reference/cli-commands.md#perplexity-computer-gpu)
- [Billing](../security/privacy-and-enterprise.md#billing)
