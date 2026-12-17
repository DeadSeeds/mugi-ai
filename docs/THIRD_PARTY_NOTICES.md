# Mugi — Third-Party and Open Source Notices

**Last updated:** December 2026

Mugi (the proprietary macOS application and its bundled local backend) includes
or may download **third-party and open source software** ("Third-Party
Components"). Each component is licensed separately. This document lists the
major components and their licenses.

The Mugi application itself (original SwiftUI UI, orchestration, and
proprietary backend logic) is **not** open source and is governed by the
[End User License Agreement](EULA.md).

Full license texts for common permissive licenses (MIT, Apache 2.0, BSD
2-Clause, BSD 3-Clause) are in **OPEN_SOURCE_LICENSES.txt** in this bundle.

---

## 1. macOS application (shipped in the app bundle)

| Component | Use | License | Copyright / source |
|-----------|-----|---------|-------------------|
| [Sparkle](https://github.com/sparkle-project/Sparkle) | In-app software updates | MIT | Sparkle Project |
| [Phonon 31M — `xn-ptts`](https://github.com/gradium-ai/xn-ptts) | On-device neural speech synthesis (`PhononTTS` + prebuilt `PhononCore.xcframework`) | MIT OR Apache-2.0 | Gradium |
| [Phonon 31M English weights](https://huggingface.co/gradium/phonon-31m-en) | Core ML speech model, downloaded on first use into `~/.mugi/models/phonon-31m-en` (not bundled in the app) | Apache 2.0 | Gradium |
| [Smart Turn v3.2 (CoreML)](https://huggingface.co/aufklarer/Smart-Turn-v3.2-CoreML) | On-device end-of-turn detection for hands-free voice (bundled as `smart_turn.mlmodelc`) | BSD 2-Clause | Copyright (c) 2024-2025, Daily; weights from [pipecat-ai/smart-turn](https://github.com/pipecat-ai/smart-turn) |
| [Omarchy Agent Activity](https://github.com/angusforbes/omarchy-agent-activity-visualization) | Ported collector and dashboard behind the Agent Activity surface in the Activity pane | MIT | Copyright (c) 2026 Angus Forbes |
| [KNOCKKNOCK (SPECTRE//STEGO)](https://github.com/varien199x/KNOCKKNOCK) | Bundled steganography plugin (`templates/bundled_plugins/knockknock/`) implementing the VG v3 / M7 Deepwater JPEG-robust DCT protocol and forensics | MIT | Copyright (c) 2026 varien199x |
| [Apple Containerization](https://github.com/apple/containerization) | Lightweight Linux VM runtime linked into `Contents/Helpers/MugiSandboxHelper` | Apache 2.0 | Apple Inc. |
| [Swift Server / Apple Swift packages](https://github.com/apple/swift-nio) | Transitive SwiftPM dependencies of `MugiSandboxHelper` (`swift-nio`, `grpc-swift-2`, `swift-protobuf`, `swift-crypto`, `swift-collections`, `swift-log`, `async-http-client`, `swift-service-lifecycle`, etc.) | Apache 2.0 | Apple Inc. / Swift Server / gRPC contributors |
| [Zstandard (`zstd`)](https://github.com/facebook/zstd) | Compression library linked transitively into `MugiSandboxHelper` | BSD 3-Clause OR GPL-2.0 | Meta Platforms, Inc. |
| [python-build-standalone](https://github.com/astral-sh/python-build-standalone) | Standalone CPython runtime bundled as `PythonStandalone.zip` (and downloaded on demand for isolated Python 3.12 venvs) | PSF License Agreement (Python); MPL-2.0 / MIT (build scripts) | Python Software Foundation / Astral |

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

### KNOCKKNOCK (SPECTRE//STEGO) — MIT

The bundled **KNOCKKNOCK** steganography plugin
(`templates/bundled_plugins/knockknock/`) implements the normative VG v3 / M7
Deepwater JPEG-robust DCT steganography protocol and derives its Python decoder
structure from [KNOCKKNOCK](https://github.com/varien199x/KNOCKKNOCK)
(`scripts/independent_v3_decoder.py` and `docs/protocol-v3.md`).

```text
MIT License

Copyright (c) 2026 varien199x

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
| [websockets](https://github.com/python-websockets/websockets) | WebSocket transport | BSD 3-Clause |
| [python-multipart](https://github.com/Kludex/python-multipart) | Multipart form parsing | Apache 2.0 |
| [Pydantic](https://github.com/pydantic/pydantic) | Data validation | MIT |
| [OpenAI Python SDK](https://github.com/openai/openai-python) | LLM client | Apache 2.0 |
| [LangChain Core](https://github.com/langchain-ai/langchain) | Agent tooling | MIT |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | Model Context Protocol | MIT |
| [cryptography](https://github.com/pyca/cryptography) | Encryption | Apache 2.0 OR BSD 3-Clause |
| [keyring](https://github.com/jaraco/keyring) | Keychain integration | MIT |
| [sqlcipher3](https://github.com/coleifer/sqlcipher3) / [SQLCipher](https://github.com/sqlcipher/sqlcipher) | Encrypted SQLite containers and search indexes | zlib/libpng (wrapper); BSD 3-Clause (SQLCipher) |
| [sqlite-vec](https://github.com/asg017/sqlite-vec) | Vector search extension | MIT OR Apache 2.0 |
| [discord.py](https://github.com/Rapptz/discord.py) | Optional messaging bridge | MIT |
| [httpx](https://github.com/encode/httpx) / [requests](https://github.com/psf/requests) | HTTP clients | BSD 3-Clause / Apache 2.0 |
| [NumPy](https://github.com/numpy/numpy) | Numerics | BSD 3-Clause |
| [pandas](https://github.com/pandas-dev/pandas) | Data frames | BSD 3-Clause |
| [matplotlib](https://github.com/matplotlib/matplotlib) / [seaborn](https://github.com/mwaskom/seaborn) | Charts | BSD-style / BSD 3-Clause |
| [OpenCV (`opencv-python`)](https://github.com/opencv/opencv-python) | Image processing | Apache 2.0 |
| [Pillow](https://github.com/python-pillow/Pillow) | Images | MIT-CMU |
| [pypdf](https://github.com/py-pdf/pypdf) | PDF parsing | BSD 3-Clause |
| [PyMuPDF](https://github.com/pymupdf/PyMuPDF) | PDF rendering and editing | AGPL 3.0 / commercial |
| [pdf2image](https://github.com/Belval/pdf2image) / [pytesseract](https://github.com/madmaze/pytesseract) | PDF-to-image conversion and OCR wrapper | MIT / Apache 2.0 |
| [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/) / [readability-lxml](https://github.com/buriy/python-readability) | HTML and article extraction | MIT / Apache 2.0 |
| [Python-Markdown](https://github.com/Python-Markdown/markdown) | Markdown rendering | BSD 3-Clause |
| [python-docx](https://github.com/python-openxml/python-docx) / [openpyxl](https://openpyxl.readthedocs.io/) / [python-pptx](https://github.com/scanny/python-pptx) | Office document read/export | MIT |
| [firecrawl-anydoc](https://pypi.org/project/firecrawl-anydoc/) / [xlrd](https://github.com/python-excel/xlrd) / [odfpy](https://github.com/eea/odfpy) / [ebooklib](https://github.com/aerkalov/ebooklib) / [striprtf](https://github.com/joshy/striprtf) | Document parsers | MIT / BSD / Apache 2.0 / AGPL 3.0 / BSD 3-Clause |
| [psutil](https://github.com/giampaolo/psutil) | System metrics | BSD 3-Clause |
| [croniter](https://github.com/kiorky/croniter) / [watchdog](https://github.com/gorakhargosh/watchdog) | Scheduling and filesystem watching | MIT / Apache 2.0 |
| [zeroconf](https://github.com/python-zeroconf/python-zeroconf) | LAN discovery (mesh) | LGPL 2.1+ |
| [dulwich](https://www.dulwich.io/) | Pure-Python Git | Apache 2.0 OR GPL 2.0+ |
| [tomli-w](https://github.com/hukkin/tomli-w) | TOML config writer | MIT |

Additional transitive dependencies are installed by `pip` when the backend
venv is created. Most use MIT, Apache 2.0, or BSD-style licenses.

**Python runtime:** Mugi bundles a standalone Python 3 runtime (via
`python-build-standalone`) and installs the backend into `~/.mugi/venv`. Python
is licensed under the [PSF License Agreement](https://docs.python.org/3/license.html).

---

## 3. Local MLX inference & speech stack

Mugi supports two on-device MLX chat/media engines — **mlx-serve** (default
native binary under `~/.mugi/mlx-serve/`) and **oMLX** (optional peer engine in
`~/.mugi/omlx-venv`) — plus the on-device **mlx-audio** speech stack in
`~/.mugi/mlx-audio-venv` (and optional `mlx-whisper` file transcription in
`~/.mugi/whisper-venv`).

| Component | Use | License | Copyright / source |
|-----------|-----|---------|-------------------|
| [mlx-serve](https://github.com/ddalcu/mlx-serve) | Default native local OpenAI-compatible inference engine (`~/.mugi/mlx-serve/`) | MIT | David Dalcu |
| [oMLX](https://github.com/jundot/omlx) | Optional second local OpenAI-compatible MLX engine (`~/.mugi/omlx-venv`) | Apache 2.0 | jundot / oMLX contributors |
| [MLX](https://github.com/ml-explore/mlx) | Apple Silicon ML framework used by mlx-serve, oMLX, mlx-audio, and mlx-whisper | MIT | Apple Inc. |
| [mlx-audio](https://github.com/Blaizzy/mlx-audio) | On-device MLX speech stack (`~/.mugi/mlx-audio-venv`), with [misaki](https://github.com/hexgrad/misaki) (Apache 2.0) and [SentencePiece](https://github.com/google/sentencepiece) (Apache 2.0) | MIT | Prince Canuma / mlx-audio contributors |
| [Kokoro-82M](https://huggingface.co/mlx-community/Kokoro-82M-bf16) | On-device neural TTS weights for `mlx-audio` (`~/.mugi/models/mlx-audio/kokoro-82m`) | Apache 2.0 | hexgrad |
| [Whisper](https://huggingface.co/mlx-community/whisper-base-asr-fp16) | On-device speech-recognition weights (`whisper-base-asr-fp16` in `mlx-audio`; `whisper-large-v3-turbo-q4` in `mlx-whisper`) | MIT | OpenAI |

**Model weights** (e.g. from Hugging Face `mlx-community`, `mflux-community`,
and model publishers) are separate downloads with their own licenses (often MIT
or Apache 2.0 per model card). You are responsible for complying with each
model's license when you download it. Media-generation weights are a notable
exception to "often permissive": image and video models such as FLUX.2,
Qwen-Image, Krea, and LTX-2.5 carry model-specific or community licenses — for
example, LTX-2.5 adds attribution, machine-generated-content disclosure and
transparency obligations, and a revenue threshold above which a paid license is
required. Read the model card and license before using downloaded weights
commercially.

---

## 4. Local services, sandbox & optional components

These components are downloaded or provisioned on first use or when you enable
the corresponding feature.

### Linux Scratch Computer (Sandbox)

| Component | Location | Use | License |
|-----------|----------|-----|---------|
| [Kata Containers guest kernel (`vmlinux`)](https://github.com/kata-containers/kata-containers) | `~/.mugi/sandbox/base/kernel/vmlinux` | Linux arm64 guest kernel for sandbox VMs | GPL-2.0 (Linux kernel); Apache 2.0 (Kata Containers) |
| [Apple Containerization `vminit`](https://github.com/apple/containerization) | `~/.mugi/sandbox/` | Guest initfs (`ghcr.io/apple/containerization/vminit`) | Apache 2.0 |
| [Alpine Linux](https://alpinelinux.org/) | `~/.mugi/sandbox/` | Base Linux container image (`ghcr.io/linuxcontainers/alpine:3.20`) | MIT / package-specific open source licenses |

### Search, OCR, browser automation & optional installs

| Component | Location | Use | License |
|-----------|----------|-----|---------|
| [SearXNG](https://github.com/searxng/searxng) + [Waitress](https://github.com/Pylons/waitress) | `~/.mugi/cli-venvs/searxng` | Local privacy-preserving metasearch engine (installed from bundled wheelhouse) | AGPL 3.0+ / ZPL 2.1 |
| [Kraken OCR](https://kraken.re/) | `~/.mugi/kraken-venv` | Optional historical / scholarly document OCR | Apache 2.0 |
| [Playwright](https://github.com/microsoft/playwright-python) + Chromium | `~/.mugi/playwright-venv` / `~/.mugi/ms-playwright` | Optional full-page screenshots and opt-in web automation | Apache 2.0 / BSD-style |
| [mlx_whisper](https://github.com/ml-explore/mlx-examples/tree/main/whisper) / [mlx-whisper](https://pypi.org/project/mlx-whisper/) | `~/.mugi/whisper-venv` | Optional chat audio-file transcription (Settings → Advanced → Install; uses `mlx-community/whisper-large-v3-turbo-q4` in `~/.mugi/models/mlx-whisper/`) | MIT |
| [Hyperframes](https://github.com/heygen-com/hyperframes) | `~/.mugi/hyperframes` | Optional HTML-to-video rendering | Apache 2.0 |
| Node.js, Chromium, FFmpeg / FFprobe | `~/.mugi/hyperframes/` (via Hyperframes installer) | Hyperframes runtime, headless browser, and media encoding | MIT / BSD-style / LGPL 2.1+ or GPL (build-dependent) |
| [Homebrew](https://github.com/Homebrew/brew) | `~/.mugi/homebrew` | Isolated per-app package manager provisioned on demand for optional CLI tools | BSD 2-Clause |
| [DSPy (`dspy-ai`)](https://github.com/stanfordnlp/dspy) | `~/.mugi/venv` (on demand) | Optional skill and prompt optimization | MIT |

Hyperframes installation may download additional npm packages; see the
Hyperframes repository for its dependency tree.

---

## 5. External services (not bundled; user-configured)

If you enable **Exo** clusters, **LM Studio**, **external LLM backends**,
**cloud APIs**, or similar, those services and their client libraries are
subject to their own terms. Mugi does not bundle their server software.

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
