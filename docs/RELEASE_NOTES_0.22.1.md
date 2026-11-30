# Mugi 0.22.1 — Public Beta

This release brings **book-expert reading and pausable local OCR** to the
Knowledge Library, **hardened Mesh networking with multi-file transfers and
isolated job workspaces**, and **whole-app Look cohesion** across the remaining
panes and Settings manual.

**Requirements:** Apple Silicon (M-series) Mac required — Intel Macs are not
supported · macOS 26.2 or later.

## What's new

### Bookshelf expert, pausable OCR & Knowledge Library

- **Book-expert agent** — Mugi now understands your Knowledge Bookshelf, reads
  book outlines and specific pages directly, and focuses retrieval inside a
  single book when you ask about a title.
- **Uncapped, pausable streaming PDF OCR** — scanned books and long PDFs stream
  page-by-page without the previous pause hang, backed by a local **VLM OCR**
  engine alongside upgraded macOS **Vision** (`RecognizeDocumentsRequest`). Pick
  **Auto**, **Local VLM**, or **macOS Vision** in **Settings → Knowledge**.
- **Clean OCR transcript export & original retrieval** — export any scanned
  document's clean transcript directly to **Markdown (`.md`)**, **Word
  (`.docx`)**, or **plain text (`.txt`)**, or open the original source file from
  the Knowledge Library.
- **Semantic graph & ingest progress** — clearer live ingest progress and
  semantic connections across indexed documents.

### Mesh networking, job workspaces & file transfer polish

- **Phase 1 hardening & Phase 2 job workspaces** — safer peer auth, transport
  checks, and isolated per-job workspaces for delegated Mesh work.
- **Accurate online status across LAN & Tailscale** — paired peers now show
  online whether discovered on the local network or connected over an active
  encrypted/Tailscale session, with one-click **Disconnect** in **Settings →
  Mesh**.
- **Inline peer approvals & batch file transfer** — approve or deny pending
  peer requests directly inside Mesh Activity, and add or remove multiple files
  in a single Look-styled transfer batch.

### Whole-app Look cohesion & documentation sync

- **Final Look holdouts unified** — Kanban, Lock screen, Results, and Mesh
  Activity/Transfer views now inherit the active Look's surface, ink, and
  accent tokens.
- **Manual & website synced** — documentation and the website reflect the
  14-pane Settings layout, Bookshelf/OCR workflows, and updated third-party
  acknowledgements.

## After you update

- Sparkle updates replace `Mugi.app` in `/Applications`; conversations, Vault,
  Knowledge, and personal memory stay untouched.
- Try choosing your preferred OCR engine under **Settings → Knowledge**, then
  drop a scanned PDF into Knowledge Library and export a clean `.md` or `.docx`
  transcript.
- Everything in the [0.22.0 notes](RELEASE_NOTES_0.22.0.md) still applies
  (Curated Looks, Activity Animations & Animation Packs, Scratch Computer,
  Quick Panel, Today, and Vault).

## Known limitations

- **Apple Silicon required** — Intel Macs are not supported.
- **macOS 26.2 or later** is required.
- Mesh networking remains opt-in and off by default in **Settings → Mesh**.

Feedback welcome via GitHub issues.
