# Mugi 0.24.1.1 — Public Beta

A hotfix on **0.24.1** so Macs with more unified memory can download larger
local models, and so Mugi’s local engine can run them.

**Requirements:** Apple Silicon (M-series) Mac required — Intel Macs are not
supported · macOS 26.2 or later.

## What's new

- **Mistral 5 Nano** is available as an optional download on Macs with
  **96 GB or more** of unified memory (~57 GB).
- **DeepSeek V4.1 Flash 1214** is available as an optional download on Macs
  with **256 GB or more** (~423 GB) or **512 GB or more** (~477 GB, lossless).
- First-run still recommends **Qwen 4 35B-A3B** on 64 GB and larger Macs.
  The new packs appear under **Settings → Models → Engines** with their RAM
  labels; pick one only if your Mac has the memory for it.
- Local inference uses **mlx-serve 26.12.6**, which these models need.

## After you update

- Restart Mugi if Sparkle asks you to.
- If **Settings → Models** offers an mlx-serve update, install it before
  downloading Mistral 5 Nano or DeepSeek V4.1 Flash.

## Known limitations

- A Mac with less RAM than a model’s label can still see that model in the
  list. Downloading it will not make it fit.
- Everything in the [0.24.1 notes](RELEASE_NOTES_0.24.1.md) still applies.

Feedback welcome via GitHub issues.
