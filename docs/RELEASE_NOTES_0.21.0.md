# Mugi 0.21.0 — Public Beta

This release introduces **per-chat sandboxing** (**Scratch Computer** & **Test Mac** with a 4-stop Trust Ladder), **automatic multi-step task splits**, a major **Quick Panel** upgrade (active document/window sensing, screen capture, inline approvals, and voice), three switchable visual interfaces (**Modern**, **Flat**, and **Neu**), the new **Today** daily room and **Vault** writing canvas, a rebuilt **Knowledge Library**, a cleaner **14-pane Settings** window, and an updated local **MLX vision model** lineup.

**Requirements:** Apple Silicon (M-series) Mac required — Intel Macs are not supported · macOS 26.2 or later.

## What's new

### Sandboxing — Scratch Computer, Test Mac & Trust Ladder

- **Scratch Computer (per chat)** — risky work like installing packages, cloning and running repositories, testing scripts, or running build/test checks happens inside an isolated Linux container in its own lightweight Apple Virtualization micro-VM. Inside the scratch computer the agent works freely with no approval interruptions; **nothing leaves without an explicit approval card** (never auto-cached, and exported files are quarantined). Inspect activity, reset, or delete the machine anytime from the **Scratch** chip and right-hand inspector — and permanently deleting a chat destroys its sandbox automatically.
- **Test Mac** — a clean macOS virtual machine cloned from a golden image for safely inspecting downloads and trying apps in isolation.
- **4-stop Trust Ladder** — choose your real-Mac comfort level per profile in **Settings → Privacy & Control**: **Ask me first**, **Scratch computer first** (recommended default), **Trusted helper**, or **Full trust** (Touch ID required).

### Automatic multi-step task splits

- **Automatic task splitting & `/plan`** — complex, multi-step requests automatically split into a dependency-aware plan of focused steps executed on the board (or trigger it explicitly with `/plan <goal>`). Simple questions, single-step asks, and direct tool actions stay in fast normal chat.
- **Verified step handoffs** — each step passes its structured output forward to dependent steps (including multi-branch fan-in synthesis), and code/test checks run automatically inside the conversation's scratch computer rather than on your Mac.
- **Live control** — follow progress in the Work panel and stop or retry a running plan anytime.

### Major Quick Panel upgrade

- **Opt-in active context sensing** — Quick Panel notices the active document, browser tab, or Mail message you were just in and offers a one-click ambient chip to attach it. Nothing is read unless you click to attach it, and you can exclude specific apps in **Settings → General**.
- **Window & screen capture, Finder Services & Dock drop** — capture your active window or full screen (`⇧⌥S`) directly into Quick Panel, drop files onto Mugi's Dock icon, send files via macOS Finder Services, or paste and drop images and files straight into the multiline composer.
- **Inline approvals & document writeback** — approve or deny pending actions right inside Quick Panel's inline approval strip (or directly from actionable macOS Notification Center alerts), with explicit writeback and a **Versions** undo popover when editing bound documents.
- **Voice dictation & audio memos** — dictate directly or record `.m4a` voice memos inside Quick Panel alongside streaming replies and one-click Vault capture (`⌘↩`).

### Three visual interfaces — Modern, Flat, and Neu

Pick your look in **Settings → General → Appearance → Interface** without changing how anything works:

- **Modern** — floating glass panels and classic macOS chrome.
- **Flat** — warm paper, crisp hairlines, and editorial ink.
- **Neu** — sculpted soft-UI modules with tactile relief, arcs, and dials.

All three support Light and Dark appearances and honor macOS Reduce Motion.

### Today room & upgraded Vault canvas

- **Today** (`⌃⌘1`) brings together your Morning Edition brief, an integrated **Day | Week** calendar (click any event to discuss it with Mugi in the companion pane), an encrypted daily diary, and **Voice Ramble** for spoken capture.
- **Vault** (`⌃⌘3`) now opens as a focused Markdown canvas with an inline formatting bar, resizable inline images, voice memos, projects, and a note-focused chat pane beside your draft.
- The mode rail follows one consistent top-to-bottom order across the sidebar and Window menu: **Today** (`⌃⌘1`), **Chat** (`⌃⌘2`), **Vault** (`⌃⌘3`), **Voice** (`⌃⌘4`), **Results** (`⌃⌘5`), and **Knowledge** (`⌃⌘6`).

### Knowledge Library overhaul

- **Fast-first two-stage ingest** — new folders become searchable and readable in seconds while background summaries, synthesis notes, entities, and cross-document links finish without blocking you.
- **Highlights, bookmarks & selection actions** — read in **Reading** or **PDF** view, highlight passages and jump back to them from the inspector, or select text to **Ask Mugi** or **Quote to Vault / Today**.
- **Inline document insights** — view per-document contradictions, connections, and entities right inside the Knowledge inspector with direct jump-to-passage links.

### Cleaner Settings & updated MLX vision models

- **Settings reorganized into 14 task-oriented panes** across four groups (**Essentials**, **Privacy & Control**, **Work & Extensions**, **Connections & Support**) with sidebar search across every setting.
- **Updated recommended Apple Silicon vision + native-tool models** on `mlx-serve 26.11.4`, sized by unified memory: **Gemma 4 E2B QAT (8-bit)** (≤ 15 GB), **MiMo V2.6 Distill Qwen 9B (4-bit)** (16–23 GB), **Inkling 2 Mini (8-bit)** (24–32 GB), and **Qwen 3.8 27B (4-bit / 8-bit)** (33–48 GB / > 48 GB).

### Native document editing & everyday polish

- Native Word track-changes support alongside staged Excel, PowerPoint, PDF, `.rtfd`, `.doc`/`.odt`, `.plist`, and `.csv`/`.tsv` edits with one-click approval and version history restore.
- Cleaner **Diagnostics** (normal SPA/docs web extraction no longer triggers false degradation alerts) and quieter background iMessage outage logging.
- Smoother first-run setup, offline bootstrap resilience, and sequenced permission prompts.

## After you update

- Sparkle updates replace `Mugi.app` in `/Applications` automatically; your conversations, Vault notes, Knowledge libraries, and personal memory stay untouched.
- Review your **Trust level** under **Settings → Privacy & Control** (defaults to **Scratch computer first**) and try the new interfaces anytime under **Settings → General → Appearance → Interface**.
- If you want to try the updated recommended MLX vision models, open **Settings → Models** to download the tier sized for your Mac's unified memory.

## Known limitations

- **Apple Silicon required** — Intel Macs are not supported.
- **macOS 26.2 or later** is required.
- Stage 2 Knowledge enrichment (summaries, synthesis, and cross-document links) uses your local model in the background and can be paused or resumed anytime from the Library bar.

Feedback welcome via GitHub issues.
