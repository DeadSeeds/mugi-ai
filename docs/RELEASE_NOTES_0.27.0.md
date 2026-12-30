# Mugi 0.27.0 — Public Beta

This release is a major **reliability, security, and daily-driver polish**
milestone — incorporating a three-pass security and architecture audit across
every runtime perimeter, **59 end-to-end fixes** uncovered across ten rounds of
live beta testing, Telegram integration directly in Settings, and faster, more
predictable file, document, Durable Goal, and Kanban workflows.

**Requirements:** Apple Silicon (M-series) Mac required — Intel Macs are not
supported · macOS 26.2 or later.

## What's new

### Daily-Driver Reliability & Document Workflows

- **Unified attachment and workspace path handling** — `view_image`,
  clipboard image tools, screenshots, scanned PDF OCR, and archive
  compress/extract now all resolve `att_N` chat attachments, workspace-relative
  paths, and `~`/absolute paths consistently through one canonical resolver.
- **Better Mac-wide file discovery** — `mac(action="spotlight")` is now ranked
  alongside `search_filesystem` when finding files, documents, and spreadsheets
  by name across your Mac, with clearer scope reporting from workspace searches.
- **Office, PDF, and Python sandbox fixes** — fixed multipart attachment
  injection (`ATTACHMENTS`) in `run_python_code`, top-level argument forwarding
  for text merge/split, scanned PDF OCR handling, and `knowledge` graph
  subgraph parameter aliasing.

### Durable Goals, Kanban & Background Autonomy

- **Faster Goal cold-start & Human-in-the-Loop wakes** — fixed Durable Goal
  round-0 scheduling and foreground `instruct` wake transitions so paused goals
  resume promptly when you reply and clear stale terminal reasons on completion.
- **Kanban & Goal state-transition hardening** — fixed project capture
  invocation, stale tool hints, and background delivery edge cases, backed by a
  new `(GoalStatus × Event)` state-transition matrix test suite.
- **Telegram in Settings** — configure and manage the Telegram bridge directly
  inside Mugi Settings alongside your other channels.

### Security & Perimeter Hardening

- **Three-pass perimeter audit** — hardened HTTP authentication and lock
  middleware, shell/AppleScript/path guards, Seatbelt and sandbox helper
  isolation (including DNS sinkholing in quarantine Test Mac runs), MCP &
  extension boundaries, encrypted SQLite/Vault/Keychain backup custody, and
  mesh/webhook/bridge validation.
- **Automated contract & security gates** — added CI capability-contract linting
  to block direct `@tool` object calls, retired standalone tool hints, and raw
  path-resolution stragglers before they can ship.

## After you update

- Restart Mugi if Sparkle prompts you to finish installing the update.

Feedback welcome via GitHub issues.
