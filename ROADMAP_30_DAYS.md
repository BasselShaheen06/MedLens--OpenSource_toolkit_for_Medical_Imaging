# 30-Day Development Plan

**Window:** Nov 25 → Dec 23, 2026 ~20 h/week (≈18 h products + ≈3 h research)
**Order:** imaging first (MLenz → MediPixel), then YoloTrack v2, with the research track running in parallel at low intensity.

---

## 1. Where the repo actually stands

| Project | State | Verdict |
|---|---|---|
| **MLenz** | Clean package (`core/` pure, `ui/` Qt), QThread loading, LRU slice cache, VTK volume rendering, mkdocs site, ruff. **No tests** even though `pyproject` points at `tests/`. `venv/` inside the project. Console-script entry point is broken. Git remote still points at `MPR_Viewer`. | **Primary product.** Ship this. |
| **MediPixel** | Largest codebase: 2,400-line `main_window.py` monolith, but a genuinely good `core/` boundary, real docs site, issue templates, LFS media, clear roadmap. No tests on pure functions. SNR/CNR ROI mapping bug still open. | **Second product.** Refactor + agent layer. |
| **DicomShow** | One 26 KB class, ~800 lines, hybrid tkinter + PyQt5 imports, **no VTK** despite both READMEs claiming it, no tests, requirements pinned to 2023. Anonymizer, metadata tabs and DICOM cine are genuinely useful. | **Freeze.** Harvest 3 features into MLenz, then archive. |
| **OrgoVision** | GUI lives in the last cell of a notebook (36 cells). 2 × 436 MB `.keras` files on disk (correctly gitignored). Hardcoded `D:/besooo/...` path in cell 34. "95% accuracy" with no documented split protocol. | **Freeze.** Archive as a teaching artifact. Not a development target. |
| **YoloTrack** | Hardcoded paths to another machine, YOLOv4 via `cv2.dnn`, no requirements.txt, no CLI, naive nearest-neighbour IDs, per-frame ORB homography against frame 0 (drifts, dies on camera cuts), no data schema, no eval. | **Delete and rewrite.** Confirmed. |
| **NOPIS** | 1-page concept note + 3 references. Mixes detector physics from incompatible energy regimes. | **Retire the device, keep the intuition.** See §5. |
| **OrganPuzzleGame** | Unity, untouched. | Park. |

### Three real bugs to fix before any feature work

1. `mlenz = "main:main"` / `medipixel = "main:main"` — the entry points target a root-level `main.py` that is **not** included in the wheel (`packages = ["mlenz"]` / `["medipixel"]`). `pip install .` succeeds, then the console command crashes. Move the launcher inside the package (`mlenz/app.py`, `medipixel/app.py`).
2. Parent repo has `D MPRViewer` + untracked `MLenz/`, because the submodule path was renamed locally but `.gitmodules` and MLenz's own `origin` still point at `MPR_Viewer`.
3. MediPixel `docs/assets/*.png` show as modified — LFS clean/smudge mismatch, not real edits. `git lfs pull`, then re-check.

---

## 2. Product positioning (decide once, then stop re-litigating)

**MLenz — "AI-assisted MPR viewer for radiology research and teaching."**
Not a PACS, not a diagnostic device. Win on: instant MPR, correct HU/windowing, real measurements, and an AI overlay whose every number is traceable to voxels. Distribution = `pip install`, one window, no server.

**MediPixel — "a bench for medical image processing, with an agent that runs the experiments for you."**
Not another filter GUI. Win on: every operation is measurable (SNR/CNR/histogram), every experiment is a replayable recipe file, and a sentence of English becomes a recipe you can inspect and re-run.

**YoloTrack v2 — "basketball tracking to a metric court plane, done properly."**
Win on: a clean data schema, a real tracker (not nearest-neighbour), calibration from court keypoints, and an evaluation table with IDF1/MOTA. One sport, one camera, honest numbers.

**Explicit non-goals for 30 days:** training foundation models from scratch, PACS/network DICOM, clinical claims, multi-sport support, web rewrite, mobile, jersey-number OCR.

---

## 3. Milestones

Each week ends with **a demo or it didn't happen**: a 60-second recording + green tests + a tag.

### Week 1 — Repo surgery + MLenz becomes credible

| # | Milestone | Done when |
|---|---|---|
| 1.1 | Repo hygiene | `MLenz` is a proper submodule with `origin` → MLenz repo; `MPRViewer` entry removed; `venv/` ignored; MediPixel LFS state clean. |
| 1.2 | Fix packaging | `pip install .` then `mlenz` launches on a clean venv. Same for `medipixel`. |
| 1.3 | Test floor | `tests/test_loader.py`: synthetic NIfTI (nibabel), uniform-volume edge case, spacing extraction, single DICOM slice → `(1,H,W)`. `pytest` green in CI. |
| 1.4 | Clinical windowing | DICOM series in the UI + HU from `RescaleSlope/Intercept` + presets: Brain (40/80), Bone (400/1800), Lung (−600/1500), Soft tissue (40/400). |
| 1.5 | Readout + ruler | Hover → raw value and HU; two-click distance in mm from voxel spacing; both drawn in the slice. |
| 1.6 | Metadata panel | DICOM tag table (reuse DicomShow's limited/all tabs) + PS3.15 basic de-identification action. |

**Exit demo:** open a real CT series, window to Bone, read HU off the cortex, measure a lesion in mm, view metadata.

### Week 2 — MLenz AI layer (the differentiator)

| # | Milestone | Done when |
|---|---|---|
| 2.1 | `mlenz/ai/` plugin API | `Segmenter` / `Detector` / `Reporter` protocols; ONNX Runtime backend; `pip install mlenz[ai]` optional extra so base install stays PyQt5+VTK only. **No torch dependency** — ONNX keeps the wheel distributable. |
| 2.2 | One segmentation model, working | Pretrained organ/brain-tumour ONNX runs in < 10 s on the RTX 4050; mask overlays with opacity slider, per-label colour, label list with visibility toggles. Check the weights licence before shipping (several medical segmentation weights are non-commercial). |
| 2.3 | Structured findings | Per-label volume (mL from spacing), centroid, bounding box → `findings.json`. Deterministic, testable, no LLM. |
| 2.4 | Assistant panel | LLM consumes `findings.json` + selected metadata and drafts a structured summary. Provider-agnostic (OpenAI-compatible or local Ollama). Hard banner: *research/teaching use only, not for diagnosis*. Numbers templated from the JSON, never invented. |
| 2.5 | Session save/load | `session.json` = volume path, crosshair, W/L, colormap, annotations, mask path → a case is reproducible. |

**Exit demo:** load → segment → toggle overlay → volume table → draft summary. This is the portfolio video.

### Week 3 — MediPixel: pipeline → recipe → agent

| # | Milestone | Done when |
|---|---|---|
| 3.1 | Extract the pipeline | `medipixel/pipeline.py` owns `load → subsample → noise → denoise → filter → contrast → zoom`; GUI and CLI both call it. No behaviour change. |
| 3.2 | Recipe format | `recipe.yaml` with typed steps + seed. `medipixel run recipe.yaml --out runs/x/` writes processed image, histogram PNG, `metrics.json`. |
| 3.3 | Core tests | Numeric assertions: Gaussian σ matches request; median kills salt & pepper; Butterworth cutoff monotonicity; CLAHE raises local std; SNR/CNR on synthetic phantoms. **Highest-ROI test work in the repo.** |
| 3.4 | Agent package | `medipixel.agent`: tool-calling loop over `{load, add_noise, denoise, filter, contrast, compute_snr, histogram, export, compare}`. Every tool call appends to a recipe, so the agent's work is always replayable. |
| 3.5 | Grounded explanation | "Explain this result" generated from `metrics.json` deltas, not free-form. |
| 3.6 | Bug + export | Fix the SNR/CNR ROI coordinate mapping; CSV export of ROI stats. |

**Exit demo:** "compare bilateral vs NLM at SNR 5" → agent writes recipe → runs three variants → table + figure + one-paragraph explanation, reproducible with one command.

### Week 4 — YoloTrack v2 (foundation sprint)

Basketball. FIBA court **28 × 15 m** (NBA 28.65 × 15.24 m — keep it a config constant).

| # | Milestone | Done when |
|---|---|---|
| 4.1 | Lock the spec | Fixed-camera broadcast clip (not a panning one) for v1. Court model in metres. Schema: `frame, track_id, bbox_xyxy, foot_x, foot_y, court_x, court_y, team, conf`. |
| 4.2 | New stack | Detection: Ultralytics YOLO (not YOLOv4). Tracking: ByteTrack (crowd-tolerant, uses low-confidence boxes). Calibration: manual 4–8 point court labelling → homography; detect-and-track court keypoints as the stretch goal. |
| 4.3 | **Feet, not centroids** | Project the bbox **bottom-centre** (feet) through the homography. The old code used the bbox centre, which floats every player ~1 m above the floor. |
| 4.4 | CLI pipeline | `track clip.mp4 --court fiba --out runs/x/` → `tracks.csv`, annotated MP4, per-player heatmap, team-coloured occupancy map. |
| 4.5 | Team assignment | KMeans on torso-jersey colour in LAB space → 2 clusters, with a manual override for outliers. |
| 4.6 | Eval harness | 2–3 min hand-labelled clip; report IDF1, MOTA, ID switches. Publish the numbers even if bad. |

**Exit demo:** end-to-end run on a real clip, a metrics table, one heatmap. A foundation with honest evaluation — not a finished product.

---

## 4. Definition of done ("polished")

Portfolio-ready only when all seven hold:

1. One-command install, verified on a clean virtualenv.
2. A 30-second GIF at the top of the README (MLenz and MediPixel both still have placeholder blocks).
3. `pytest` green, CI badge showing it.
4. The new feature has a docs page (both already have mkdocs — use it).
5. A tagged release with a changelog entry.
6. A one-page writeup with one figure: what it does, how it works, what it does not do.
7. A visible limitations section. Honesty is the differentiator at this stage.

---

## 5. Research track: from NOPIS to a real 1–3 page piece

### The verdict on NOPIS

Not valid as a research proposal. Valid as a vision document.

- **Incompatible energy regimes.** THz photons carry ~0.4–40 meV. ALICE-style ToF and calorimeters are built for GeV particles. Cherenkov needs charged particles above threshold in a medium — THz illumination does not produce it. SiPMs are visible/NIR devices; THz needs bolometers, HEB mixers or THz-TDS. The four detectors cannot observe the same signal.
- **The penetration number kills the headline application.** Water absorption at THz is ~100–300 cm⁻¹ → sub-millimetre to few-millimetre penetration. Imaging a pancreas at depth is not a detector-engineering problem.
- **Resolution is diffraction- and SNR-bound** (λ/2 ≈ 50–500 µm at THz), not metamaterial-bound. "Subatomic level" and "before physical occurrence" are not meaningful claims for a macroscopic imager.
- **No error budget, no dose analysis, no forward model, no reconstruction, no comparison protocol.**

### But the intuition was right, and it has a name

Least action says the classical path is the one where the phase is **stationary**. Everything else cancels. NOPIS asked: *what if we looked at the paths that aren't optimal?* The honest physical answer is the interesting one:

> The non-optimal paths are where the noise lives. The information lives in the paths that deviate **just enough** — and that deviation is measurable.

That is exactly what time-gated "early photon" imaging does (reject paths longer than the shortest by more than a gate width), and what entangled-photon coincidence imaging does without ultrafast detectors (post-select on arrival-time correlation). So the least-action framing is not decoration — it is the selection rule.

### The topic, grounded in what is live right now

QT4HEP 2026 is running at CERN **this week** (Nov 23–27). CERN QTI's sensing programme centres on SNSPDs (superconducting nanowire single-photon detectors, ps-scale timing), Rydberg atoms, and the new QUEST sensor-test facility. Meanwhile the arXiv feed for single-photon imaging is unusually active:

| Paper | Why it matters |
|---|---|
| `2611.10282` — *Experimental visual quantum state discrimination* (Nov 2026) | AI-optimised quantum measurement beats lens-based imaging in photon-starved conditions. Directly on your ML + imaging axis. |
| `2605.28998` — *Contrast enhanced imaging through weakly scattering media with spatially entangled photons* | Coincidence post-selection isolates ballistic from scattered photons — the rigorous version of "non-optimal path imaging". |
| `2608.18750` — *Seeded SU(1,1) interferometry for Fourier-domain OCT* | Quantum-enhanced **medical** imaging, already at 1550/810 nm. |
| `2608.25534` — *A loss-limited optimum … per absorbed photon* (Nov 24, 2026) | N00N states do **worse** per absorbed photon. Keeps the piece honest about "quantum advantage". |
| `2607.06047` — metal-superconductor nanowire SPD array | Metamaterial + SNSPD. The one part of NOPIS's hardware list that is real and current. |
| `2605.02621` + `2609.14480` | A live 2026 argument about whether QM can be derived from classical least action alone. Great sidebar. |

### The deliverable: "The Long Way Round"

A 1–3 page piece in two artefacts:

1. **An interactive explainer** (single HTML page, no build step, GitHub Pages). Three scrolls:
   - *Act I — the runner:* least action, then the path integral. A live toy where you drag a detector and watch phase arrows cancel everywhere except the stationary path. This is the "fun" hook.
   - *Act II — inside tissue:* ballistic vs snake vs diffuse photons; attenuation vs depth; a slider for gate width showing contrast collapse. This is where NOPIS gets answered.
   - *Act III — the real machines:* SNSPD timing, entangled-pair coincidence, AI-designed measurements, CERN's QUEST. Ends with what is still impossible.
2. **A 2-page simulation note** (PDF + repo) with one figure and one table: contrast and SNR versus depth for (a) direct imaging, (b) time-gated, (c) coincidence post-selection, on a defined phantom, with an explicit information-per-photon accounting.

Both are honest: no invented device, no "subatomic", every number reproducible from a script in the repo.

### Research milestones (≈3 h/week)

| # | Week | Milestone | Done when |
|---|---|---|---|
| R1 | 1 | Read five papers, write a 300-word abstract | Abstract saved in `research/README.md`, one-sentence claim you can defend |
| R2 | 2 | Build the Act I toy: path integral on a 2-D grid, phase arrows, stationary-path highlight | Runs in the browser, drag to move detector, arrows visibly cancel |
| R3 | 3 | Monte Carlo photon budget → contrast vs depth for the three schemes | Figure generated from `research/sim.py`, seed fixed, one command |
| R4 | 4 | Write the note, publish the page, 90-second explainer video | URL live, PDF in repo, video on the README |

**If time collapses:** ship Act I + Act II and the figure. Drop Act III. A beautiful correct toy with one honest figure beats a thin survey of everything.

**What this is and isn't:** it is a rigorous, reproducible simulation + a genuinely good explainer. It is not a novel physics claim. That is fine for a first-year artifact, and it is the correct first step before any experimental collaboration.

---

## 6. Working rhythm

- **Monday:** pick the week's milestones, write them as GitHub issues.
- **Daily:** one commit minimum; message = what changed and why.
- **Friday:** record the demo, tag a pre-release, 5 lines in a devlog.
- **Rules:** no new dependency without a reason in the commit message. No model training in month 1 — inference and evaluation only.

### Risk register

| Risk | Mitigation |
|---|---|
| AI model won't fit 6 GB VRAM | ONNX Runtime CPU fallback; test on a 128³ crop first; sliding-window inference. |
| Week 2 overruns | 2.2 is the only must-have; 2.4 (assistant) can slip to week 3. |
| Basketball footage is panning/zooming | v1 requires a fixed camera; panning clips become the v2 motivation slide. |
| No labels for tracking eval | Budget 2 h to hand-label 3 short clips. That is the whole eval set. |
| Research piece grows | Hard caps: 1 HTML page, 2 PDF pages, 1 figure. |
| Scope creep from "radiology tool" | Every feature answers: does a radiologist need it in the first 60 seconds of looking at a scan? |
