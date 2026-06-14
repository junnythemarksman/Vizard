# CHANGES

This file records modifications made in **Vizard**, a derivative work of
**[Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam)** by hacksider and
contributors, in accordance with the **GNU Affero General Public License v3.0**
(AGPL-3.0) §5(a) — *"The work must carry prominent notices stating that you modified it,
and giving a relevant date."*

Vizard **remains licensed under AGPL-3.0** (see [`LICENSE`](LICENSE)). All upstream
copyright notices and the license file are preserved unmodified. Upstream attribution is
carried in [`CREDITS.md`](CREDITS.md).

## Fork baseline
- **Forked from:** hacksider/Deep-Live-Cam (release **Deep-Live-Cam 2.1.6**)
- **Upstream commit:** `3b69413d6169472bb895234ab28fcbd7215cc176` (2026-06-01)
- **Fork date:** 2026-06-14
- **Upstream remote retained** as `upstream` for ongoing merges (`git merge upstream/main`).

## Modifications

### 2026-06-14 — Project bootstrap (no source changes)
- Added planning/meta documents only; **no upstream source files were modified**:
  - `VIZARD_PROJECT_GUIDE.md` — project plan and phased roadmap.
  - `RESEARCH_NOTES.md` — 2025–2026 landscape / license check (unvetted draft).
  - `CHANGES.md` — this file (AGPL-3.0 §5(a) state-changes notice).
  - `CREDITS.md` — carried-over upstream attribution plus Vizard additions.
- License unchanged (AGPL-3.0). **No model weights added or tracked** (per `.gitignore`).

> Going forward, every change set that modifies upstream source must be logged here with
> a date, per AGPL-3.0 §5(a). The product rename to "Vizard" across README/app/metadata
> is tracked as Phase 0 code work on a dedicated `phase-0-*` branch, not in this commit.

### 2026-06-14 — Phase 0: uv-managed env + headless benchmark + baseline (branch `phase-0-setup-rename`)
**Modified upstream source:**
- `pyproject.toml` — adopted uv-managed dependencies: added a `[project]` table
  (name/version/`requires-python`), imported upstream `requirements.txt` verbatim via
  `uv add`, set `[tool.uv] package = false` (DLC is a script app, not a wheel), and added an
  optional `gpu` group of NVIDIA CUDA-12 runtime wheels (cuDNN 9 / cuBLAS / cudart / nvrtc)
  so onnxruntime-gpu's CUDA EP loads without a system CUDA toolkit. Added `uv.lock`.
- `benchmark_pipeline.py` — added an **opt-in headless mode** (env `VIZARD_BENCH_IMAGE`,
  `VIZARD_DET_THRESH`) that loops a fixed 1080p frame in place of the webcam, so the baseline
  is reproducible on machines without a camera. The camera path is unchanged when unset.

**Baseline benchmark — reference point for all later phases.**
- Harness: `benchmark_pipeline.py`, headless, 200 frames, single run.
- Stack: WSL2 (Linux 6.18), RTX 2070 SUPER 8 GB, driver 591.86, CUDA 12 (pip wheels) +
  cuDNN 9, Python 3.11.13, onnxruntime-gpu 1.23.2, insightface 0.7.3.
- Models: `inswapper_128.onnx` (fp32) on CUDAExecutionProvider; `buffalo_l` detection
  (`det_size=640`, detection every 3rd frame).
- Input: synthetic StyleGAN face letterboxed to 1080p (`det_thresh=0.2` for synthetic faces).

| stage | avg ms | n |
|---|---|---|
| queue.get (cam wait) | 0.0 | 200 |
| detection (every 3rd frame) | 15.5 | 66 |
| ONNX swap | 56.8 | 198 |
| `_fast_paste_back` | 7.5 | 198 |
| cvtColor BGR→RGB | 0.5 | 198 |
| **TOTAL per frame** | **69.4** | 200 |

- **Effective FPS: 14.4** (pure pipeline throughput; no 60 fps camera cap).
- Bottleneck: ONNX swap (56.8 ms ≈ 82% of frame). Phase 2 levers: fp16 model
  (`inswapper_128_fp16.onnx`), TensorRT FP16 EP, ORT cuDNN conv-algo tuning.
- Repro: `VIZARD_BENCH_IMAGE=<face.jpg> VIZARD_DET_THRESH=0.2 LD_LIBRARY_PATH=<.venv nvidia wheel lib dirs> uv run benchmark_pipeline.py`
- **Not** a live-webcam measurement — that must be captured on a camera-equipped host.
