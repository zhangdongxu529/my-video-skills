# Footage Screening, Aspect-Ratio Lock, Multi-Panel Collages, Full-Length Processing, Long-Take Slow-Motion, Shake Salvage & Color Grading Guide

Use this reference alongside `references/luxury-aesthetic-guide.md` during Phase 4 (Inspection & Missing-Shot Gate) and Phase 5 (Footage Processing & Color Unification).

## 0. ABSOLUTE NON-DESTRUCTIVE & ANTI-STRETCH LAWS (严禁拉伸变形 & 严禁物理裁切 & 严禁烧录动效)

1. **ZERO Aspect-Ratio Stretching or Distortion (严禁横竖屏互相拉伸变形)**:
   - **ABSOLUTE BAN**: NEVER stretch landscape (`16:9`) into portrait (`9:16`), NEVER stretch portrait (`9:16`) into landscape (`16:9`), and NEVER use non-uniform scaling (`scaleX != scaleY`, "Stretch to Fill", or bare `ffmpeg -vf scale=1080:1920` / `scale=1920:1080`!).
   - **Check Real Rotated Orientation First**: Smartphones frequently store portrait clips as `1920x1080` with `rotation=90` or `-90` side_data! ALWAYS compute true display orientation from `width`, `height`, `SAR`/`DAR`, AND `displaymatrix` rotation metadata in `ffprobe`.
   - **Preserve Native Aspect Ratio in `ffmpeg`**: When writing to `05_work/processed-footage/`, ALWAYS preserve the clip's exact original display aspect ratio with square pixels (`setsar=1`, letting `ffmpeg` auto-rotate cleanly so no ambiguous rotation tags remain). NEVER force a 16:9 clip into 1080x1920 pixels or a 9:16 clip into 1920x1080 pixels in `ffmpeg`!
   - **Non-Distorted Cross-Orientation Handling on ChatCut**:
     - **Priority 1 (Same Orientation)**: Prefer clips whose true orientation matches the target project canvas (`9:16` -> Portrait clips; `16:9` -> Landscape clips).
     - **Priority 2 (Silky Animated 2/3-Panel Multi-Screen Collage, Recommended when 2-3 cohesive cross-orientation clips exist)**: Follow `references/luxury-aesthetic-guide.md` Section 2B:
       - **16:9 canvas with portrait clips**: Arrange **3 portrait clips side-by-side horizontally** (or 2-panel editorial diptych).
       - **9:16 canvas with landscape clips**: Stack **3 landscape clips vertically** (or 2-panel cinema filmstrip).
       - Place each full-length native-aspect clip independently on stacked ChatCut tracks (`V1a / V1b / V1c`) with **uniform scaling (`scaleX == scaleY`)**, crisp rectangular mask/crop bounds, **staggered silky slide/fade entrance keyframes (`0.14s-0.24s` stagger, smooth ease-out)**, gentle continuous slow Ken Burns drift (`1.00x -> 1.04x`), and a **decoupled transparent-alpha V3 HyperFrames hairline divider / frame overlay** so it looks silky, editorial, and remains 100% editable per panel!
     - **Priority 3 (Uniform Scale-to-Fill / Cover Crop)**: For a single high-res cross-orientation clip, lock `scaleX == scaleY` on ChatCut V1 until the shorter side fills cleanly (user can adjust X/Y framing in ChatCut). If heavy zoom noticeably degrades clarity (e.g., 1080p 16:9 zoomed 3.16x into 9:16) or cuts key subjects, do NOT force it - group into a Multi-Panel Collage, use Priority 4, or trigger Missing-Shot Gate!
     - **Priority 4 (Blurred-Background Fit / 模糊底衬等比居中)**: Scale uniformly to fit inside the canvas over a softly blurred, darkened duplicate background - still 100% zero stretching.
2. **ZERO Physical Clip Trimming (无论多长一律全片不裁)**:
   - NEVER use `ffmpeg` `-ss`, `-t`, `-to`, `trim`, or `atrim` when writing clips to `05_work/processed-footage/`.
   - Whether a clip is 3 seconds or 60 seconds, and even if only the middle window is used (`Partial Stable`), ALWAYS process and export **100% of the full original clip from `00:00` to end**.
   - ALL clip trimming MUST happen exclusively as **non-destructive in/out trim points on the ChatCut Desktop timeline**, so the user can always drag left/right clip edges in ChatCut to recover the full footage before and after any cut.
3. **ZERO Baked-In Overlays or Subtitles (严禁把动效/字幕合成进底片)**:
   - `05_work/processed-footage/` files MUST contain **pure V1 video footage ONLY** (stabilized/slowed/color-graded).
   - NEVER composite HyperFrames overlays, split-screen borders, text, logos, or subtitles onto V1 clips via `ffmpeg overlay` or `drawtext`. All overlays MUST live independently on Track V3 as standalone transparent-alpha assets.

## 1. Visual-First Clip Screening Protocol (NEVER Guess by Filename)

For EVERY candidate video clip provided by the user:

1. **Inspect Technical Metadata (`ffprobe`)**: Resolution (`width` x `height`), **`rotation` side_data**, `sample_aspect_ratio` (`SAR`), `display_aspect_ratio` (`DAR`), true display orientation (`Portrait 9:16` vs `Landscape 16:9` vs `Other`), duration, exact frame rate (`avg_frame_rate` / `r_frame_rate`), codec, bit depth (`pix_fmt`), and color tags (`color_space`, `color_transfer`, `color_primaries`).
2. **Inspect Actual Frames Across the Full Clip Duration**:
   - NEVER judge a clip from only its opening frame (many clips shake at start-up and turn silky in the second half!).
   - Use multimodal video analysis / `chatcut-visual-analysis`, OR extract evenly spaced frames across the full clip (10%, 25%, 45%, 65%, 85%, 95%) into `<project-folder>/05_work/_inspect/`.
3. **Log Six Mandatory Fields Per Clip**:
   - **True Orientation & Multi-Panel Potential**: `9:16 Portrait (Native Match)` / `16:9 Landscape (Cross-Orientation - Ideal for 3-Panel Vertical Triptych / Uniform Crop / Blurred Fit)`.
   - **Visual Content**: Exact subject, room/zone, lighting (golden hour/day/blue hour/night), framing (wide/medium/detail).
   - **Composition & Cleanliness Score**: `A (Hero Cinema)` / `B (Clean Usable)` / `C (Flawed: clutter, tourists, crooked horizon, harsh glare, messy sign)`. Note mild horizon tilt (`1-3 deg`) for leveling.
   - **Segment-Level Stability & Shake Triage**: Classify into Section 2 tiers with exact ChatCut soft-trim windows (e.g., `00:00-00:02.5 shaky -> 00:02.5-00:07.5 steady; full clip preserved, soft-trim on ChatCut V1`).
   - **Safe Slow-Motion Ratio & Usable Slow-Mo Duration**: Calculate effective duration after slowing (e.g., a steady 5s 60fps window slowed to `0.5x` gives a **10s silky slow-motion long take**, easily covering 1 to 2 full narration sentences).
   - **Color / Log ("灰片") Status**: `Log/Flat (灰片)`, `HLG/HDR`, `Rec.709 Normal`, `Dark/Overexposed`, or `WB Shift`.

## 2. Smooth Slow-Motion, Long-Take Pacing & Smart Shake Salvage

Maintain **smooth slow camera movement** across V1 while embracing **unhurried long takes** (no unnecessary rapid cuts within a single sentence), **native aspect ratio preservation**, **silky multi-panel cross-orientation design**, **full-length non-destructive files**, and smart shake triage.

### Step A: 3-Tier Shake Triage (DO NOT Blindly Reject Shaky Clips; DO NOT Physically Cut Files)

1. **Tier 1 - Partial Shake / Stable Sub-Segment (保留全片，在 ChatCut 时间轴软裁至稳定段)**:
   - Head/tail shakes while middle/second half is smooth and steady. Keep **100% of the full clip** in `03_footage/` / `05_work/processed-footage/`; set **non-destructive in/out trim points on ChatCut V1** strictly to the clean steady window (e.g., `00:03.0 - 00:08.0`).
2. **Tier 2 - Fixable Shake Throughout Needed Segment (全片防抖处理，再验收决定)**:
   - Mild/moderate handheld jitter or slight wind shake where image remains sharp (minimal motion blur). Mark `Shaky - Try Stabilize` in `/plan`.
   - In Phase 5: prefer native ChatCut stabilization (100% non-destructive, full clip intact); if using local two-pass `ffmpeg` (`vidstabdetect=shakiness=5:accuracy=15` -> `vidstabtransform=smoothing=15-30:optzoom=1:interpol=bicubic`), process the **entire full clip without `-ss`/`-t` and keeping native aspect ratio (`setsar=1`)** into `05_work/processed-footage/`.
   - **Post-Stabilization QA Gate**: Visually inspect the needed window. Smooth & sharp without heavy jello/warp -> **KEEP**. Still visibly shaky, warped, or blurry -> **REJECT** and swap backup (or pause & trigger Missing-Shot Gate if no backup).
3. **Tier 3 - Unsalvageable Shake (直接淘汰)**:
   - Extreme whip-pans, heavy motion blur throughout, violent camera drops, or complete loss of focus with zero usable sub-segment.

### Step B: Long-Take Shot Splicing & Smooth Slow-Motion Rules (长镜头拼接与慢运镜规则)

- **Do NOT Over-Cut Within a Sentence (不用一句话切很多镜头)**:
  - **1 Sentence = 1 Shot or 1 Cohesive Multi-Panel Beat**: Default to holding one steady, smooth slow-motion clip (or one cohesive animated 2/3-panel collage) across an entire narration sentence rather than chopping a single sentence into rapid cuts.
  - **2 Sentences = 1 Continuous Long Take (两句话共用一个长镜头, 约 6s - 12s+)**: Actively allow and encourage letting a single continuous slow-motion long take (or an evolving staggered 3-panel triptych) carry **2 consecutive sentences** whenever:
    1. Both sentences refer to the same space, view, architectural flow, or cohesive theme; AND
    2. The clip(s) sustain clean, steady, slow camera movement across both sentences without freezing or looping awkwardly.
  - **When to Cut**: Cut naturally at sentence boundaries when narration moves to a **new room/selling point/subject**, when switching scale purposefully (`Wide -> Medium -> Detail`), or when the steady segment ends.
- **Always Preserve Smooth Slow Camera Movement (Full-Clip Duration & Native Aspect Preserved)**:
  - **Speed Priority** (unless user explicitly approves an exception like `1.0x` talking-head): (1) Native smooth slow camera movement (`1.0x`); (2) High-fps (`50/60/100/120fps`) slowed cleanly to `30fps` timeline (`0.5x` for 60fps, `0.6x` for 50fps, `0.25x-0.5x` for 120fps, ideal for silky long takes); (3) Smooth `24/30fps` clip slowed moderately (`0.75x-0.85x`) with optical flow / `minterpolate` (visually verify zero ghosting). Prefer ChatCut native speed control when smooth, or process the **entire clip** in `ffmpeg` so `processed_duration == original_duration / speed_factor`.
- **Subtle Horizon Leveling**: Gently level tilted horizons (`1-3 deg` rotation + tiny clean uniform zoom-crop keeping exact native aspect ratio) across the full clip if noticeable in architectural/ocean shots.
- **Transitions**: Follow the user's chosen Video Style (favoring clean hard cuts or gentle `0.4s-0.8s` cross-dissolves).
- **Raw Audio**: Mute stretched slow-motion clip audio by default; selectively blend clean natural ambience gently if approved in Phase 3.

## 3. Strict Script-to-Visual Correspondence & Missing-Shot Gate

- Break `01_script/` into visual beats matching exact narration meaning (pool -> pool, ocean-view window -> window + view, dining -> food, bath/spring -> amenity). Only span 1 long take across 2 sentences when BOTH sentences genuinely match what is visible.
- Prefer same-orientation Tier A/B clean frames, OR group 2-3 thematically matching cross-orientation clips into a high-craft animated triptych/diptych.
- **HARD INTERACTIVE PAUSE**: Never quietly cover a specific feature line with unrelated generic B-roll, and never stretch a mismatched clip to hide a missing shot. Stop before finalizing `/plan` (or pause if stabilized clip fails QA with no backup), show the **Missing Shots Request Table**, and ask the user to drop replacement clips into chat (or explicitly approve Blurred-BG Fit / alternate / card).

## 4. Log / Flat ("灰片") Detection & Two-Stage Unified Color Grading

### Detection (Never Miss a "灰片" Clip)
Flag as **`LOG/FLAT (灰片)`** if ANY apply:
- Metadata indicates `arib-std-b67` (HLG), `smpte2084` (PQ), `log`, `bt2020nc`, OR filename/camera hints `S-Log`, `D-Log`, `D-Log M`, `C-Log`, `V-Log`, `F-Log`, `N-Log`, `Apple Log`, `HLG`, `ProRes Log`.
- Frames show lifted grey shadows, flat compressed highlights, pale/washed-out foliage/skin, and noticeably lower contrast/saturation than neighboring Rec.709 clips.

### Two-Stage Color Pipeline (Restore First -> Unify Second, Full Clip & Native Aspect Only)
1. **Stage A (Base Restoration to Rec.709)**: Apply user's `.cube` LUT if supplied; else tone-map HLG/PQ (`zscale` + `tonemap=hable` or native HDR-to-SDR) or restore Log/flat black/white points with smooth S-curve (`curves`), natural saturation (`eq=saturation=1.25-1.45` tuned visually), and cast neutralization.
2. **Stage B (Shot-to-Shot & Multi-Panel Unification)**: Match ALL V1 clips (restored Log + native Rec.709) to the user's chosen anchor, with **extra-tight exposure & WB matching across the 2-3 clips displayed simultaneously inside any multi-panel collage**:
   - **Warm Editorial Resort**: Warm highlights, rich natural wood/greens, clean shadow depth (no grey haze), controlled bright skies.
   - **Clean Bright Luxury**: Crisp neutral whites (no yellow/green cast on bedding/walls), airy bright exposure, refined contrast.
   - **Cinematic Moody Film**: Deep clean blacks, silky highlight roll-off, restrained filmic saturation, balanced warmth.
   - **Natural True-to-Life**: Accurate neutral WB, clean Rec.709 contrast, authentic hotel hues.
- **Routes**: Route A (native ChatCut non-destructive controls if full LUT/Log/stabilize/speed support exists) OR Route B (local `ffmpeg` from `03_footage/` into `05_work/processed-footage/<clip>_processed.mp4`, **FULL CLIP WITH ZERO `-ss`/`-t`/`-to` TRIMMING AND NATIVE ASPECT RATIO `setsar=1`**, high bitrate, explicit `bt709` tags, `yuv420p`, keeping `03_footage/` untouched).
- **Mandatory Full-Duration, Aspect-Ratio & Visual QA Gate**: (1) Verify via `ffprobe` that every processed clip preserves 100% of original footage length (adjusted only by speed factor) AND `SAR=1:1` with unchanged native `DAR`; (2) Extract Before/After for every restored 灰片 clip + side-by-side contact sheet across all consecutive V1 shots (and multi-panel pairings) and visually inspect: ZERO grey/flat clips, clean whites, natural skin tones, seamless exposure/WB flow, AND **ZERO stretched/squashed proportions**.
