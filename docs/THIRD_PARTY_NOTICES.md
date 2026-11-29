# Mugi — Third-Party and Open Source Notices

**Last updated:** October 2026

Mugi (the proprietary macOS application and its bundled local backend) includes
or may download **third-party and open source software** ("Third-Party
Components"). Each component is licensed separately. This document lists the
major components and their licenses.

The Mugi application itself (original SwiftUI UI, orchestration, and
proprietary backend logic) is **not** open source and is governed by the
[End User License Agreement](EULA.md).

Full license texts for common licenses (MIT, Apache 2.0, BSD 3-Clause) are in
**OPEN_SOURCE_LICENSES.txt** in this bundle.

---

## 1. macOS application (shipped in the app bundle)

| Component | Use | License | Copyright / source |
|-----------|-----|---------|-------------------|
| [Sparkle](https://github.com/sparkle-project/Sparkle) | In-app software updates | MIT | Sparkle Project |
| [Phonon 31M — `xn-ptts`](https://github.com/gradium-ai/xn-ptts) | On-device neural speech synthesis (`PhononTTS` + prebuilt `PhononCore.xcframework`) | MIT OR Apache-2.0 | Gradium |
| [Phonon 31M English weights](https://huggingface.co/gradium/phonon-31m-en) | Core ML speech model, downloaded on first use into `~/.mugi/models/phonon-31m-en` (not bundled in the app) | Apache 2.0 | Gradium |
| [Smart Turn v3.2 (CoreML)](https://huggingface.co/aufklarer/Smart-Turn-v3.2-CoreML) | On-device end-of-turn detection for hands-free voice (bundled as `smart_turn.mlmodelc`) | BSD 2-Clause | Copyright (c) 2024-2025, Daily; weights from [pipecat-ai/smart-turn](https://github.com/pipecat-ai/smart-turn) |
| [Omarchy Agent Activity](https://github.com/angusforbes/omarchy-agent-activity-visualization) | Ported collector and dashboard behind the Agent Activity surface in the Activity pane | MIT | Copyright (c) 2026 Angus Forbes |

### Smart Turn v3.2 — BSD 2-Clause

The bundled `smart_turn.mlmodelc` is a CoreML export of `pipecat-ai/smart-turn-v3`
(revision `f766f81d3cfdf7737ac64aad813d91bbfd56bf93`). It runs entirely on this
Mac and receives only the last 8 seconds of microphone audio, held in memory.

```text
BSD 2-Clause License

Copyright (c) 2024-2025, Daily

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### Omarchy Agent Activity — MIT

The **Agent Activity** dashboard in Mugi's Activity pane is a port of Omarchy's
[Agent Activity](https://github.com/angusforbes/omarchy-agent-activity-visualization)
widget onto Mugi's own stores. Source was ported, not only the concept:

**Python — `mugi/storage/agent_activity_collect/`** (~4,008 lines) is a port of
the reference collector, `bin/odv.py` (1,813 lines).
`turns.py` carries its turn segmentation, the 10-minute `GAP_CAP` busy gap and
the 3-minute `YOU_CAP` cap on the person's reading/typing time; `terms.py` its
tf-idf rising/fading terms; `tagging.py` its theme/activity/topic rule engine;
`constants.py` its range table, frame steps, bucket counts and stop-word lists;
`geometry.py` its interval clipping, spreading, union and concurrency
arithmetic; `build.py` its `build_level` / `build` / `build_frames` snapshot and
frames payloads; `store.py` its `odv.db` cache schema; `privacy.py` its
fail-closed private data folder; and `config.py` / `cli.py` its configuration
keys and `run` / `check` / `reset` / `frames` commands. The Mugi-specific
adaptations in the same package are `sources.py` (readers for Mugi's stores),
`textsignals.py` (the same path/term/topic signals mined from readable text
because Mugi does not store the reference's tool arguments), and `collect.py`
(the ingest → tag → build orchestration, which keeps the reference's pipeline
order and refusals).

**Swift — `MugiApp/Mugi/Activity/Dashboard/`** ports the reference's rendering
layer. `AgentActivityCharts.swift` and `AgentActivityChartLayout.swift`
translate `charts.js` (655 lines — `heat`, `sankey`, `stream`, `topics`,
`terms`), keeping its geometry, label placement and z-order;
`AgentActivityDashboardView.swift` and `AgentActivityDashboardModel.swift`
carry `Panel.qml` (846 lines) — its ranges, time slider, frame playback and
frame-skipping contract — while `AgentActivitySnapshot.swift` decodes the
snapshot and frames payloads. The implementation is SwiftUI `Canvas` with Core
Graphics geometry, not Canvas 2D/QML, so text measurement, colour mixing and
path smoothing were rewritten for this API; the numbers that change what a
chart means were kept.

Written for Mugi rather than ported: the store adapters (including decryption of
`chats.db` through `chat_storage`, not a raw SQLite read, plus
`run_index.jsonl` and Kanban subagent runs), the `coverage` block that states
where every number came from, Mugi's theme vocabulary in place of the
reference's Omarchy/Hyprland defaults, and a pane-sized SwiftUI layout. The data
sources are Mugi's own local records, never other agents' session logs;
sections with no source on this Mac (app focus, subagent models) are emitted
empty with a reason instead of invented numbers. Like the original, the
dashboard is retrospective and local: it reads records already on this Mac and
sends nothing anywhere.

```text
MIT License

Copyright (c) 2026 Angus Forbes

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 2. Python backend (bundled; installed into `~/.mugi/venv` on first run)

The backend is copied into the app bundle (`Contents/Resources/Backend/`) and
bootstrapped into a local virtual environment. Direct dependencies are listed in
`requirements-headless.txt` in that bundle. Representative packages:

| Component | Use | License |
|-----------|-----|---------|
| [FastAPI](https://github.com/tiangolo/fastapi) | HTTP API server | MIT |
| [Uvicorn](https://github.com/encode/uvicorn) | ASGI server | BSD 3-Clause |
| [Starlette](https://github.com/encode/starlette) | Web toolkit | BSD 3-Clause |
| [Pydantic](https://github.com/pydantic/pydantic) | Data validation | MIT |
| [OpenAI Python SDK](https://github.com/openai/openai-python) | LLM client | Apache 2.0 |
| [LangChain Core](https://github.com/langchain-ai/langchain) | Agent tooling | MIT |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | Model Context Protocol | MIT |
| [cryptography](https://github.com/pyca/cryptography) | Encryption | Apache 2.0 / BSD |
| [discord.py](https://github.com/Rapptz/discord.py) | Optional messaging bridge | MIT |
| [httpx](https://github.com/encode/httpx) / [requests](https://github.com/psf/requests) | HTTP clients | BSD 3-Clause / Apache 2.0 |
| [NumPy](https://github.com/numpy/numpy) | Numerics | BSD 3-Clause |
| [pandas](https://github.com/pandas-dev/pandas) | Data frames | BSD 3-Clause |
| [matplotlib](https://github.com/matplotlib/matplotlib) | Charts | BSD-style |
| [OpenCV (opencv-python)](https://github.com/opencv/opencv-python) | Image processing | Apache 2.0 |
| [Pillow](https://github.com/python-pillow/Pillow) | Images | HPND (permissive) |
| [pypdf](https://github.com/py-pdf/pypdf) | PDF parsing | BSD 3-Clause |
| [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/) | HTML parsing | MIT |
| [psutil](https://github.com/giampaolo/psutil) | System metrics | BSD 3-Clause |
| [zeroconf](https://github.com/python-zeroconf/python-zeroconf) | LAN discovery (mesh) | LGPL 2.1+ |
| [sqlite-vec](https://github.com/asg017/sqlite-vec) | Vector search extension | MIT / Apache 2.0 |
| [dulwich](https://www.dulwich.io/) | Pure-Python Git | Apache 2.0 |
| [pytest](https://github.com/pytest-dev/pytest) | Testing (dev/CI; may be present in venv) | MIT |

Additional transitive dependencies are installed by `pip` when the backend
venv is created. Most use MIT, Apache 2.0, or BSD-style licenses.

**Python runtime:** Mugi expects a compatible Python 3 interpreter on the
system or in the managed venv. Python is licensed under the [PSF License
Agreement](https://docs.python.org/3/license.html).

---

## 3. MLX inference stack (optional; installed on demand)

When you enable local models, Mugi installs the **mlx-serve** binary under
`~/.mugi/mlx-serve/` (not a pip venv). Speech-to-text may still use
`~/.mugi/mlx-audio-venv` / `whisper-venv`.

| Component | Use | License | Copyright |
|-----------|-----|---------|-----------|
| [mlx-serve](https://github.com/ddalcu/mlx-serve) | Local OpenAI-compatible engine | MIT | David Dalcu |
| [MLX](https://github.com/ml-explore/mlx) | Apple Silicon ML framework (used by mlx-serve) | MIT | Apple Inc. |

**Model weights** (e.g. from Hugging Face `mlx-community`) are separate
downloads with their own licenses (often MIT or Apache 2.0 per model card).
You are responsible for complying with each model's license when you download
it. Media-generation weights are the exception to "often permissive": video
models such as LTX-2.5 ship under a community license that adds attribution,
machine-generated-content disclosure and transparency obligations, and a
revenue threshold above which a paid license is required. Read the model card
and license before using those weights commercially.

---

## 4. Other optional components (installed only when you choose)

| Component | Location | Use | License |
|-----------|----------|-----|---------|
| [Chatterbox TTS](https://github.com/resemble-ai/chatterbox) | `~/.mugi/chatterbox-venv` | Reference-audio voice cloning | MIT |
| [mlx_whisper](https://github.com/ml-explore/mlx-examples/tree/main/whisper) / [mlx-whisper](https://pypi.org/project/mlx-whisper/) | `~/.mugi/whisper-venv` | Optional Chat file transcription (Settings → Advanced → Install) | MIT |
| Whisper weights (e.g. `mlx-community/whisper-tiny`) | `~/.mugi/models/mlx-whisper/` | On-device speech model for file transcription | Model card (often MIT / Apache 2.0) |
| [Hyperframes](https://github.com/heygen-com/hyperframes) | `~/.mugi/hyperframes` | HTML-to-video rendering | Apache 2.0 |
| Node.js | `~/.mugi/hyperframes/` (via installer) | Hyperframes runtime | MIT |
| Chromium | `~/.mugi/hyperframes/` (via installer) | Headless browser for Hyperframes | BSD-style |
| FFmpeg / FFprobe | `~/.mugi/hyperframes/` (via installer) | Media encoding | LGPL 2.1+ / GPL (build-dependent) |

Hyperframes installation may download additional npm packages; see the
Hyperframes repository for its dependency tree.

---

## 5. External services (not bundled; user-configured)

If you enable **external LLM backends**, **LM Studio**, **cloud APIs**, or
similar, those services and their client libraries are subject to their own
terms. Mugi does not bundle their server software.

---

## 6. Ideas and inspiration (no code bundled)

Some designs were influenced by other projects even though no code was copied.
Credit belongs where the thinking came from.

| Project | What it shaped |
|---------|----------------|
| [UniiChat](https://github.com/VictorTaelin/uniichat) by Victor Taelin (Apache 2.0) | Addressable context compaction: keeping a compacted conversation's message ranges — and a short prose head — reachable, instead of replacing history with one opaque summary. Mugi's implementation is `mugi/agent/anchor_segments.py`; no UniiChat code is bundled. |

---

## 7. Trademarks

Third-party names (Apple, MLX, Hugging Face, etc.) are trademarks of their
respective owners. Mugi is not affiliated with or endorsed by those parties
unless explicitly stated.

---

## 8. Questions

For questions about these notices, use the feedback channels on
[mugi-ai.com](https://mugi-ai.com) or **Help → About Mugi** in the application.

*This file is bundled in the Mugi app and published at mugi-ai.com/acknowledgements.html.*
