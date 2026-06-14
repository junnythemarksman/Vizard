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
