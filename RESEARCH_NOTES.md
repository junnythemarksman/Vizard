# Vizard — Research Notes (landscape check, June 2026)

> **Status: unvetted by maintainer.** These are findings from a web cross-check of
> [`VIZARD_PROJECT_GUIDE.md`](VIZARD_PROJECT_GUIDE.md) against the 2025–2026 landscape.
> Nothing here has been folded into the guide yet. The **legal/regulatory items (§B-1)
> especially need a maintainer's sign-off** before they become "source of truth."
> Each claim carries a source URL and a year, per project convention.

The guide itself holds up well: the AGPL-vs-model-license split, the phase dependency
graph, and the "safety is a requirement, not an option" stance are all still correct.
What follows is only what is **outdated**, **factually shifted**, or **missing**.

---

## A. Corrections / updates to existing claims

### A-1. The Phase 4 "256/512-class swap model" now exists by name — `inswapper-512-live` — but its license is unusable for this fork
- **What it is (2025):** native 512×512, claims <1/10 the compute of `inswapper_128`
  for 16× the pixel count. InsightFace shipped real-time **iOS (2025-08-18)** and
  **macOS (2025-11-18)** apps built on it.
- **The catch:** weights are **not publicly downloadable**, and the license is
  *"academic use or personal testing only — no commercial purposes."* It is an
  app/API product, **not** a drop-in selectable backend.
- **Impact on guide:** [Phase 4](VIZARD_PROJECT_GUIDE.md#L187-L207)'s "validate license
  terms before adding" is correct — this is the concrete reason. Do **not** assume the
  obvious 512 model is integratable.
- Source: https://github.com/deepinsight/inswapper-512-live/blob/main/README.md (2025)

### A-2. InsightFace model licensing tightened in late 2025
- As of ~**2025-11-24**, the inswapper series routes all licensing to
  `contact@insightface.ai`; the canonical `inswapper_128.onnx` is no longer cleanly
  or officially distributed by InsightFace (community mirrors only).
- The **code** stays MIT; the **weights** are the gated part — which
  [§2.2](VIZARD_PROJECT_GUIDE.md#L39-L47) already separates correctly. The framing is
  right; the practical reality is now "contact for a license," not "freely downloadable
  for non-commercial research."
- Sources: https://github.com/deepinsight/insightface ,
  https://github.com/deepinsight/insightface/issues/2335 (2025)

### A-3. There is an open path that actually serves the §2.2 "swappable model for licensing flexibility" goal: `ReSwapper`
- `somanchiu/ReSwapper` is a clean-room reproduction of inswapper with **training +
  inference code and pretrained weights**, exportable to ONNX and usable through the
  original `INSwapper` class; supports multi-resolution training; already adopted in
  ComfyUI-ReActor.
- This is the realistic route to a retrainable / license-clean swap model behind the
  Phase 4 `Swapper` interface — more so than waiting on a licensed 512 model.
- **Caveat (unverified):** confirm ReSwapper's *own* license **and** its training-data
  provenance before relying on it commercially. Clean-room code does not by itself make
  the weights commercially clean.
- Source: https://github.com/somanchiu/ReSwapper/blob/main/README.md (2025)

### A-4. The "Current baseline" (§4) describes pre-2.0 Deep-Live-Cam
- Upstream is now **2.0 / 2.7-RC** (2025): onnxruntime 1.21 (10–40% faster), face
  sharpening, transparency/mix features.
- **Impact on guide:** [Phase 0](VIZARD_PROJECT_GUIDE.md#L97-L115) should **pin a
  specific upstream tag/commit**, and note that some [Phase 2](VIZARD_PROJECT_GUIDE.md#L142-L160)
  perf work may already be partly upstreamed — to avoid redoing it and to keep merges
  feasible.
- Sources: https://github.com/hacksider/Deep-Live-Cam/discussions/1074 ,
  https://github.com/hacksider/Deep-Live-Cam/releases (2025)

---

## B. Gaps (topics the guide does not currently cover)

### B-1. Legal/regulatory baseline — the single biggest omission *(needs maintainer sign-off)*
The guide frames safety as ethics + watermarking. In 2025–2026 that became **hard legal
obligation** for a tool of this kind. Suggest a new `§2.5 Legal/regulatory baseline`.

- **TAKE IT DOWN Act** (US federal, signed **2025-05-19**): criminalizes nonconsensual
  intimate imagery incl. deepfakes; any platform hosting user content must run
  notice-and-takedown with **48-hour removal**, mandatory by **May 2026**. Triggers the
  moment Vizard gains *any* sharing/hosted component.
  - https://www.skadden.com/insights/publications/2025/06/take-it-down-act
  - https://www.lw.com/en/insights/president-trump-signs-take-it-down-act-into-law
- **DEFIANCE Act** (passed US Senate **Jan 2026**): federal civil right of action;
  statutory damages up to **$150k ($250k aggravated)**, reaching distributors/hosts.
  - https://www.multistate.us/insider/2026/2/12/how-ai-generated-content-laws-are-changing-across-the-country
- **EU AI Act Art. 50** (applies **2026-08-02**; systems already on market by
  **2026-12-02**): deepfake outputs must be **machine-readable marked**, *and* deployers
  must give clear, prominent disclosure. For **live video specifically**: *"persistent
  visual indicators and opening disclaimers."*
  - https://www.resemble.ai/resources/the-eu-ai-act-what-generative-ai-companies-need-to-know-in-2026
  - https://www.ashurst.com/en/insights/transparency-of-ai-generated-content-the-eu-first-draft-code-of-practice/

**Implication for Phases 3 & 7:** a persistent on-stream "deepfake" label and a
machine-readable mark are not nice-to-haves — they are the EU compliance modality for
live video. Recommend a Phase 7 task making live-video disclosure + machine-readable
mark the **default output**, not an option.

### B-2. Name the provenance standard and version in Phase 7
- [Phase 7](VIZARD_PROJECT_GUIDE.md#L250-L268) says "watermarking and/or C2PA." The
  2026 de-facto stack is **C2PA / Content Credentials v2.3 (Jan 2026)** =
  **hard binding** (crypto manifest) **+ soft binding** (durable invisible watermark),
  increasingly paired with **SynthID** for the layer that survives metadata stripping.
- The guide's acceptance criterion *"watermark survives basic re-encoding"* **is** C2PA's
  "durable Content Credentials" concept — cite it by name so the implementer targets the
  right spec.
- **Trap to document:** plain C2PA *metadata* is trivially stripped, so the watermark
  layer is **mandatory** to meet the guide's own acceptance criterion.
- Sources: https://spec.c2pa.org/specifications/specifications/2.4/explainer/Explainer.html ,
  https://openai.com/index/advancing-content-provenance/ (2025–2026)

### B-3. Phase 6 lip-sync module is now concrete
- [Phase 6](VIZARD_PROJECT_GUIDE.md#L230-L246) is abstract about "audio-driven lip-sync."
  The current split that matches the live-vs-offline architecture:
  - **MuseTalk 1.5** — 256×256, >30 FPS, real-time → fits the live ethos.
  - **LatentSync** (ByteDance) — latent-space, higher fidelity but heavier → fits the
    offline render path.
- Verify each model's license before integration (same discipline as Phase 4).
- Sources: https://huggingface.co/TMElyralab/MuseTalk ,
  https://lipsync.com/blog/open-source-lip-sync (2025–2026)

### B-4. Phase 3 can be simpler than planned — but the "no OBS" goal has an asterisk
- `pyvirtualcam` (v0.13, **2025-05**; Win/mac/Linux, py3.13, numpy2) already wraps all
  three backends the guide lists per-OS.
- **Asterisk:** on **Windows and macOS it still relies on OBS being installed** as the
  system-camera shim. Only **Linux (v4l2loopback) is truly OBS-free** in v1 — which
  matches the guide's own "hardest cross-platform piece" risk note.
- **Recommendation:** make Linux the explicit v1 target; frame mac/Win as
  "OBS-as-backend (the vcam plugin, not the GUI)" until a real DAL/DirectShow filter is
  in scope.
- Source: https://github.com/letmaik/pyvirtualcam/blob/main/CHANGELOG.md (2025)

### B-5. Smaller items
- **Source-image provenance:** if a loaded source photo already carries C2PA Content
  Credentials, the pipeline should preserve/extend provenance rather than silently drop
  it (Phase 7).
- **Don't "optimize" the watermark away:** add an explicit note that the
  quality-vs-watermark-robustness tradeoff in the Phase 7 risk line must not be resolved
  by weakening the mark — it is a safety/legal control, not a quality knob.

---

## C. Suggested edits to the guide (if/when approved)
1. New `§2.5 Legal/regulatory baseline` (from B-1).
2. Update `§4 Current baseline` to DLC 2.x and pin an upstream tag (A-4).
3. Phase 4: cite `inswapper-512-live` (non-integratable) and `ReSwapper` (integratable)
   as worked examples behind the `Swapper` interface (A-1, A-3).
4. Phase 7: name **C2PA Content Credentials v2.3 + durable/soft-binding watermark
   (SynthID-class)**, and the metadata-stripping trap (B-2); add the EU live-video
   disclosure default (B-1).
5. Phase 6: name MuseTalk (live) / LatentSync (offline) (B-3).
6. Phase 3: name `pyvirtualcam`, scope v1 to Linux/v4l2loopback, document the OBS-shim
   dependency on mac/Win (B-4).
