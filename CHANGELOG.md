# Changelog

Release notes for the Perplexity CLI will be collected in this file.

To see the version you have and the newest available, run:

```sh
perplexity update --check
```

`perplexity update` installs the newest release. In the terminal UI, `/update` does the same and then reloads the session.

## 2026-12-25

- Added [Managed GPU](docs/harness/gpu.md) support for Cloud sessions, including `perplexity computer gpu status`, `enable`, and `cap`, the interactive `/gpu` card and GPU approval flow, and `perplexity computer exec --gpu`.

## 2026-12-22

- Added native Windows support (`x86_64` and `ARM64`) via PowerShell (`irm https://releases.perplexity.ai/install.ps1 | iex`), including the interactive terminal UI, `perplexity computer exec`, `perplexity connect` with web terminals, Windows Credential Manager support, and automatic updates.
