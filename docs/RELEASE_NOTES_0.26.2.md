# Mugi 0.26.2 — Public Beta

This release unlocks **true parallel subagent execution**, adds **one-time
per-Mac model auto-calibration** with a live progress dialog so Mugi
automatically tunes concurrency and prefix caching for each model and Mac, and
hardens the local `mlx-serve` engine with **strict loopback authentication**
and stricter model-ID enforcement.

**Requirements:** Apple Silicon (M-series) Mac required — Intel Macs are not
supported · macOS 26.2 or later.

## What's new

### Parallel Subagents & Per-Mac Auto-Calibration

- **Parallel foreground subagents** — unlocked foreground batch slots in the
  subagent runner and capacity authority (default concurrency raised to 6), so
  delegated multi-part tasks run concurrently across your engine's available
  slots instead of queuing one at a time.
- **One-time per-(model, Mac) auto-calibration** — when a model hasn't been
  calibrated on your Mac yet, Mugi runs a quick staircase benchmark (testing
  slot width, throughput speedup, memory pressure, and KV-cache slope) behind a
  determinate progress dialog, saves the result for future launches, and
  switches **Model slots** to **Automatic** so the measured settings take effect
  immediately.
- **Clearer Settings → Models controls** — replaced the hidden 0-step Model
  slots stepper with an **Automatic / 1–4** menu picker matching Memory
  compression, alongside the saved calibration summary and a one-click
  **Re-calibrate** button.
- **Calibrated prefix-cache memory** — when `[mlx].prefix_cache_mem` is left on
  automatic/`off`, launch resolution now applies the calibrated memory budget
  for your Mac while still honoring explicit overrides.

### Local `mlx-serve` Hardening & Tuning (`26.12.6`)

- **Strict loopback API-key auth (`--api-key-file` + `--api-key-strict`)** —
  Mugi generates a mode-`0600` secret at `~/.mugi/mlx/api.key` and requires
  Bearer authentication for every local inference route on port `8452` (while
  keeping `/health` open and never leaking the local key to External, Exo,
  oMLX, or LM Studio endpoints).
- **Strict model IDs (`--strict-model-ids`)** — unknown model IDs now return
  `404` instead of silently routing to a fallback model; all internal callers
  resolve concrete served model IDs cleanly, and knowledge ingest no longer
  loads unloaded catalog models into RAM on empty replies.
- **Engine isolation & cleaner shutdowns** — added `--no-plugins`,
  `--tokenize-cache-entries 32`, `--ssm-checkpoint-max 32`, and
  `--shutdown-persist-secs 8` (aligned with Mugi's `SIGTERM` wait budget so
  SSD prefix-cache slices flush cleanly on quit), plus an automated CLI-flag
  audit ledger and gate for future `mlx-serve` updates.
- **VLM OCR fix** — fixed an `AttributeError` when resolving the default VLM
  OCR endpoint without explicit overrides.

## After you update

- Restart Mugi if Sparkle asks you to.
- On first launch with an uncalibrated model, Mugi will run a brief one-time
  calibration dialog (~15 seconds) and save the best slot settings for your Mac.

Feedback welcome via GitHub issues.
