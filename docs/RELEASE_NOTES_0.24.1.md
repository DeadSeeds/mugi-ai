# Mugi 0.24.1 — Public Beta

This release hands walk-away Goals to **Chief of Staff**, adds a Today weather
band, and makes plugins, Connected Tools, and Knowledge search easier to keep
working on your Mac.

**Requirements:** Apple Silicon (M-series) Mac required — Intel Macs are not
supported · macOS 26.2 or later.

## What's new

### Goals live with Chief of Staff

- **`/goal`** still starts a walk-away objective. Mugi hands it to **Chief of
  Staff** and shows a **Handed off** banner in chat, with **Open in Agents**.
- **Agents** (mode rail, **⌃⌘7**) is where those goals stay visible while they
  run, including after you leave the original conversation.

### Today weather

- Today’s brief now includes an hourly weather band: a temperature curve,
  precipitation shading, and the day’s shape beside your calendar.

### Plugins and Connected Tools

- Plugins can declare where they came from, their Python/CLI dependencies, and
  secret fields. Passphrases and private results open in a native sheet — they
  are not typed into chat or saved in the transcript.
- After a plugin validates, chat can show an **Approve** card so you can enable
  it without opening Settings. **Check for update…** appears when a plugin
  records an upstream source.
- **Settings → Extensions → Connected Tools** can **Check Updates** for `npx`
  servers, apply **Update to …**, and **Re-approve all** changed tool pins for
  a server.

### Knowledge, memory, and chat

- Knowledge ingest keeps heading structure, then reranks locally so answers
  land on the right passage. Multi-hop questions can follow links across
  documents.
- Personal memory can recall a fact you already said even when you later
  phrase it differently.
- The Workflow Skills wand menu is gone from the input bar. Start a skill with
  **`/plan --skill <name>`** or **Settings → Extensions → Workflow Skills →
  Run in Chat**.

## Fixes

- Saying **start that** on a follow-up you parked now starts that card, even
  when chat names the card and a status instead of the Start action.
- Asking someone else to skim a file now hands that look off, instead of
  reading the file in the same chat.

## After you update

- Restart Mugi if Sparkle asks you to.
- If a plugin or MCP tool asks you to re-approve after this update, review the
  sheet and approve only what you still trust.

## Known limitations

- A Goal still cannot share a conversation with Council mode.
- Weather on Today needs a location Mugi can already use for the Dashboard
  weather tile.

Feedback welcome via GitHub issues.
