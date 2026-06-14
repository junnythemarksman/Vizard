# Vizard — Project Guide for Claude Code

> A fork and modernization of [Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam)
> (real-time face swap / one-click video deepfake from a single image).
> This document is the source of truth for what to build and in what order.
> Read the **Critical Constraints** section before writing any code.

---

## 1. What this project is

Vizard is a derivative of Deep-Live-Cam (DLC). The upstream tool does real-time
single-image face swapping via an ONNX inference pipeline (InsightFace detection →
ArcFace identity embedding → `inswapper_128` swap → GFPGAN enhancement → blend →
output). It works, but it has a low resolution ceiling, no native virtual-camera
output, an aging GUI, and an unmaintained CLI.

**Goal of this fork:** keep the fast single-image live-swap workflow, but raise
output quality, make the pipeline faster and properly threaded, add native
virtual-camera output, modernize packaging, and build provenance/safety in as
first-class features.

**Non-goal:** stripping the upstream safety checks. They stay (see §2.3).

---

## 2. Critical constraints — READ FIRST

### 2.1 Code license: AGPL-3.0
Upstream is **AGPL-3.0**. This fork inherits it. That means:
- This repo and any distributed derivative **must remain AGPL-3.0** — do not
  relicense to MIT/Apache, do not add closed-source bundles to the distributed work.
- **Preserve** all upstream copyright notices and the `LICENSE` file.
- **State changes**: keep a `NOTICE` or `CHANGES.md` describing what we modified.
- **Affero/network clause**: if Vizard is ever run as a hosted service (web app,
  API, SaaS), the complete corresponding source must be offered to network users.
  Plan for a "Source" link in any served UI from day one.

### 2.2 Model license: separate and stricter than the code
The DLC *code* is AGPL, but the **models it depends on are not**.
- InsightFace `inswapper_128` and `buffalo_*` models are **non-commercial research
  use only**; commercial use requires a license from InsightFace.
- **Action:** do NOT commit model weights to the repo. Keep the download-on-first-run
  pattern, and surface the model license to the user in-app and in the README.
- If a commercial version is ever pursued, the models must be licensed or replaced
  with permissively-licensed alternatives. Treat the swap model as a swappable
  dependency behind an interface (see Phase 4) so this is possible later.

### 2.3 Safety features are requirements, not options
Upstream ships an NSFW/inappropriate-content check and default "DeepFake"
watermarking. **Keep these.** Phase 7 strengthens them. Do not remove or bypass the
content filter as part of any refactor. Any output path must pass through the
provenance/watermark layer.

### 2.4 Attribution
Maintain a `CREDITS.md` carrying over upstream credits (hacksider, s0md3v/roop,
InsightFace, GFPGAN, ffmpeg, contributors) plus our own additions.

---

## 3. How to work in this repo (conventions for Claude Code)

- **One phase per branch.** Branch name `phase-N-short-slug`. Open a PR per phase.
- **Don't start a phase until its "Depends on" phases are merged.**
- **Profile before and after** any performance work. Use the existing
  `benchmark_pipeline.py` as the baseline harness; extend it, don't replace it.
  Record FPS and per-stage latency in the PR description.
- **Keep changes reversible.** New behavior goes behind a flag/toggle until proven.
- **Verify each task** against its acceptance criteria before marking done.
- **No model weights, no large binaries, no API keys** committed. Check `.gitignore`.
- **Match upstream module layout** (`modules/`, `models/`, `locales/`) unless a phase
  explicitly restructures it, to keep upstream merges feasible.
- When unsure about a licensing or safety implication, **stop and flag it** in the PR
  rather than guessing.

---

## 4. Current baseline (as inherited)

- Language: Python (3.11 recommended). 100% Python today.
- Inference: ONNX Runtime, execution providers for CPU / CUDA / CoreML / DirectML / OpenVINO.
- Models: `inswapper_128_fp16.onnx`, `GFPGANv1.4.onnx`.
- GUI: tkinter. CLI: present but marked unmaintained.
- Existing features: Mouth Mask, Face Mapping (multi-face), image/video mode,
  live webcam mode, face enhancer, multi-language, multiple execution providers.
- Known gaps: 128×128 swap resolution ceiling, OBS required for streaming (no native
  virtual cam), per-frame detection, dated UI.

---

## 5. Phases

Each phase lists **Goal**, **Tasks**, **Acceptance criteria**, **Depends on**, **Risks**.

---

### Phase 0 — Fork, rename, license hygiene
**Goal:** A clean, running, properly-attributed Vizard baseline.

**Tasks**
- Fork upstream; get it running locally on the available hardware/execution provider.
- Rename product to **Vizard** across README, app title, metadata, package name.
  Keep a clear "forked from Deep-Live-Cam" line in the README.
- Add `CHANGES.md`, `CREDITS.md`, confirm `LICENSE` (AGPL-3.0) is intact.
- Confirm `.gitignore` excludes `models/`, weights, venvs, output media.
- Capture a **baseline benchmark** (FPS + per-stage latency) and commit the numbers
  to `CHANGES.md` as the reference point for all later phases.

**Acceptance criteria**
- App runs and performs a live swap end-to-end.
- No model weights tracked in git. License + attribution files present.
- Baseline benchmark recorded.

**Depends on:** nothing.
**Risks:** environment/driver setup (CUDA/cuDNN/CoreML) is the usual time sink.

---

### Phase 1 — Pipeline & code health
**Goal:** A clean, threaded pipeline that later phases can build on.

**Tasks**
- Introduce a **3-stage threaded pipeline**: capture → process → output, connected by
  **bounded, drop-oldest** queues (freshest-frame-wins for live mode).
- Centralize the inference sessions: **one warm `InferenceSession` per model**, reused;
  pre-allocate input/output buffers; no per-frame allocation in the hot loop.
- Cache the **source identity embedding once** at face-select time; never recompute per frame.
- Repair or formally deprecate the CLI (the README admits it's unmaintained). Pick one
  and document it.
- Add structured logging + a `--profile` mode that prints per-stage timings.

**Acceptance criteria**
- A slow frame (e.g. enhancement on) no longer stalls capture.
- Per-stage timings visible via `--profile`.
- No regression in swap quality vs Phase 0 baseline.

**Depends on:** Phase 0.
**Risks:** threading + GUI (tkinter) interaction; keep UI updates on the main thread.

---

### Phase 2 — Performance optimization
**Goal:** Higher sustained FPS at equal quality.

**Tasks**
- **Detect-every-N + track-between**: run face detection every N frames; between
  detections, track landmarks cheaply (optical flow or a Kalman filter). Make N configurable.
- **Batch** face crops where multiple faces are present (ONNX RT benefits notably at batch>1).
- **TensorRT FP16** path for NVIDIA (provider already available via ONNX RT); auto-select
  the best provider, fall back gracefully, and log which one is active.
- **Keep preprocessing on GPU** (resize / normalize / warp) to cut CPU↔GPU copies.
- Optional **INT8 quantization** for the recognition/detection models behind a flag.

**Acceptance criteria**
- Measurable FPS gain over Phase 1 on at least one GPU provider, documented in the PR.
- Tracking does not introduce visible identity drift within a detection interval.
- Provider selection + fallback verified on at least two providers if hardware allows.

**Depends on:** Phase 1.
**Risks:** TensorRT engine build times/caching; tracking jitter on fast motion (tune N).

---

### Phase 3 — Native virtual-camera output
**Goal:** Stream the result without requiring OBS.

**Tasks**
- Add a virtual-camera output sink alongside the on-screen preview.
  - **Linux:** write to a `v4l2loopback` device.
  - **macOS:** CoreMediaIO/DAL plugin (or document the OBS-vcam fallback if a full
    plugin is out of scope for v1).
  - **Windows:** OBS virtual-cam interface or a DirectShow filter.
- Provide setup docs/scripts per OS (e.g. `modprobe v4l2loopback` helper on Linux).
- Output thread converts to the device's required pixel format.

**Acceptance criteria**
- Vizard appears as a selectable camera in a third-party app (browser / Zoom / Meet)
  on at least one OS, end-to-end, without OBS.
- Setup steps documented and reproducible.

**Depends on:** Phase 1 (output thread).
**Risks:** macOS/Windows virtual-cam plumbing is the hardest cross-platform piece;
scope v1 to one OS fully, others as fast-follows.

---

### Phase 4 — Quality upgrades
**Goal:** Break the 128×128 ceiling and improve realism.

**Tasks**
- Put the swap model behind a **`Swapper` interface** so models are pluggable
  (this also serves the licensing-flexibility goal in §2.2).
- Integrate a **higher-resolution swap model** (256/512-class) as a selectable backend.
  Validate license terms of any model before adding it; document them.
- Add **CodeFormer** as an alternative restorer alongside GFPGAN (user-selectable).
- Improve **color/lighting matching** and **blend/feather** of the swapped region.
- Add **occlusion handling** (e.g. FaceDancer-style awareness) so hands/objects over
  the face don't break the swap.

**Acceptance criteria**
- User can select swap model and restorer; higher-res path produces visibly sharper
  output than the 128 baseline.
- Occlusion test clip degrades gracefully rather than glitching.
- Each added model's license recorded in `CREDITS.md` / README.

**Depends on:** Phase 1 (and ideally Phase 2 for headroom).
**Risks:** higher-res models cost FPS — keep them as a quality tier, not the live default.

---

### Phase 5 — Temporal stability (video)
**Goal:** Remove frame-to-frame flicker/jitter in video and recordings.

**Tasks**
- Add temporal smoothing across frames (landmark/embedding smoothing; optional
  optical-flow-guided warping of the previous result).
- Investigate a lightweight **anti-flicker / noise-stabilization** pass informed by
  recent training-free temporal-consistency techniques.
- Expose a "stabilization strength" control (off for lowest latency).

**Acceptance criteria**
- Side-by-side on a fixed test clip shows reduced flicker vs Phase 4 with no more than
  a small, documented latency cost.

**Depends on:** Phase 4.
**Risks:** over-smoothing causes lag/ghosting; keep it tunable and default-conservative.

---

### Phase 6 — New capabilities (research-stage, opt-in)
**Goal:** Extend beyond swapping. Treat as experiments behind flags.

**Tasks**
- **Diffusion "high-quality / offline render" mode** for recorded video (not live):
  a separate, slower path targeting 512-class fidelity. Clearly separated from the
  real-time pipeline.
- **Audio-driven lip-sync / talking-face** as an optional module (drive a face from
  audio rather than only swapping identity).
- Each capability is isolated, flagged experimental, and independently removable.

**Acceptance criteria**
- Offline mode produces higher-fidelity output than the live path on a test clip.
- New modules do not affect live-mode performance when disabled.

**Depends on:** Phases 4–5.
**Risks:** scope creep and heavy dependencies; gate strictly behind feature flags.

---

### Phase 7 — Safety & provenance (do not skip)
**Goal:** Make responsible use the default and distribution-ready.

**Tasks**
- Preserve and **strengthen the NSFW/inappropriate-content check**; add tests so a
  refactor can't silently disable it.
- Add **provenance**: robust watermarking and/or **C2PA content credentials** on all
  outputs. Every export path routes through this layer.
- In-app **consent/usage notice** and clear "this is a deepfake" labeling guidance,
  consistent with upstream's stated ethics.
- Surface the **model license terms** to the user at first run.

**Acceptance criteria**
- No output path bypasses the safety/provenance layer (covered by tests).
- Watermark/credential present on exported media and survives basic re-encoding.
- Content filter has automated test coverage.

**Depends on:** Phase 1 (so all outputs share one sink); finalize before any public release.
**Risks:** watermark robustness vs visual quality — tune; don't make it trivially strippable.

---

### Phase 8 — UI, packaging, distribution
**Goal:** A pleasant, installable app.

**Tasks**
- Modernize the GUI (replace/upgrade tkinter) — model selection, provider status,
  FPS/latency readout, stabilization and enhancement toggles, virtual-cam selector.
- One-command setup per OS; pinned dependencies; first-run model download with
  license display.
- Build installable artifacts. Remember: distributed builds stay **AGPL-compliant**
  (source offer included) and must **not** bundle non-commercially-licensed weights.

**Acceptance criteria**
- Fresh-machine install to working live swap in a documented, short sequence.
- Release artifact ships with license, attribution, and source offer.

**Depends on:** Phases 1–7.
**Risks:** packaging ML deps (CUDA/ORT) is notoriously heavy — document the matrix.

---

## 6. Suggested order & milestones

- **M1 (foundation):** Phases 0 → 1 → 2. A faster, cleaner, properly-licensed baseline.
- **M2 (usable product):** Phase 3 (native virtual cam) + Phase 7 (safety/provenance).
  This is the first genuinely shippable point.
- **M3 (quality):** Phases 4 → 5.
- **M4 (frontier + polish):** Phase 6, then Phase 8.

Phase 7 may be implemented earlier in parallel; it must be complete before any public
release regardless of where it lands in the sequence.

---

## 7. Open decisions to confirm with the maintainer

- Stay in **Python**, or port the hot path to **Rust/`ort`** later for a single-binary
  distribution? (Pipeline design here is language-agnostic and survives either choice.)
- Which **higher-res swap model** (Phase 4), given its license must permit the intended use?
- **Commercial intent?** If yes, models must be licensed/replaced (§2.2) before distribution.
- Primary **OS target** for the first native virtual-cam implementation (Phase 3)?
