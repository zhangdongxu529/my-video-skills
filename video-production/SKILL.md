---
name: video-production
description: Global interactive hotel video orchestrator for Antigravity, Codex, and WorkBuddy. Scaffolds folders and single-hotel memory, discovers hotel docs, runs a /grill-me interview (ALWAYS asking fresh every video for video style, motion style, unique ending HF-END, music style, color look, slow-motion long takes, and Gemini Web AI music quota), checks true rotated orientation and NEVER stretches aspect ratios (designs silky animated 2/3-panel split-screen collages for cross-orientation clips), NEVER physically trims footage (100% full clip preserved), keeps HyperFrames overlays strictly decoupled on transparent alpha V3 tracks (NEVER baked into V1), supports slow-motion long takes (1 shot per 1-2 sentences), restores Log/flat ("灰片") clips, enforces 100% verbatim zero-typo copy, uses Gemini Web Lyria 3 Pro handoff (no CLI), builds a brand-new ChatCut project with workspace paths only, and guides scoped /learn capture.
---

# Video Production Orchestrator (Global Hotel Edition)

Interactive hotel video workflow: folder setup, hotel doc discovery, fresh `/grill-me` (video/motion/`HF-END`/music styles), visual & orientation screening, `/plan` approval, anti-offline copy, full-length native-aspect processing (zero trimming/stretching; silky animated multi-panel collages), Gemini Web Lyria 3 Pro BGM handoff (no CLI), decoupled alpha HyperFrames rendering (100% verbatim copy), brand-new ChatCut Desktop MCP assembly, and scoped `/learn` memory.

## Core Rules

- **Interactive First (Force Question Card)**: Ask **one question at a time**, putting `(Recommended)` first. Whenever `ask_question` is available (Antigravity), MUST call `ask_question` with 2-4 choices (even for folder naming/open questions; user can use Other) instead of plain chat text.
- **Ask Every Style Directly (四大风格每条直问，绝不写死)**: NEVER hardcode a fixed aesthetic. In Phase 3, **ALWAYS ask directly for EVERY video** (NEVER skip even if memory exists, unless already stated in this chat): (1) **Video Style**, (2) **Motion & Caption Style**, (3) **Unique Bespoke Ending (`HF-END`, different every video)**, (4) **Music Style & Soundscape**. Use `references/luxury-aesthetic-guide.md` as a multi-style playbook (apply Ultra-Luxury bar ONLY when chosen).
- **ZERO Stretching + Silky Animated Cross-Orientation Multi-Panel Design (严禁拉伸 + 跨方向高级分屏动效)**:
  - **ABSOLUTE BAN**: NEVER stretch 16:9 into 9:16 or 9:16 into 16:9, NEVER use `scaleX != scaleY` / "Stretch to Fill" / bare `ffmpeg -vf scale=1080:1920` or `scale=1920:1080`. Always detect true display orientation via `ffprobe` (`width`/`height`/`SAR`/`DAR` + `rotation` side_data) and preserve native aspect ratio (`setsar=1`) in `ffmpeg`.
  - **Cross-Orientation Design** (see `references/luxury-aesthetic-guide.md` Sec 2B):
    1. **Animated 2/3-Panel Collage (丝滑高级三分屏/双分屏动效, Recommended)**: Arrange **3 portrait clips side-by-side** in 16:9, OR **3 landscape clips stacked vertically** in 9:16 (or 2-panel split), with **silky motion** (staggered ease-out slide/mask reveal, gentle Ken Burns drift, decoupled alpha V3 `1px` hairline dividers/gutters, smooth exit). Stack panels independently on ChatCut (`V1a/V1b/V1c`) with `scaleX == scaleY`.
    2. **Uniform Scale-to-Fill Crop** when one high-res clip crops cleanly without losing subjects/clarity.
    3. **Blurred-BG Fit** or **Missing-Shot Gate** if neither collage nor crop fits cleanly.
- **ZERO Physical Clip Trimming - Full-Length Always (无论多长一律全片不裁)**: NEVER use `-ss`, `-t`, `-to`, `trim`, or `atrim` when writing to `05_work/processed-footage/`, regardless of clip length or shaky head/tail! Export **100% full original duration**. ALL cutting & steady-window selection MUST happen **non-destructively on ChatCut V1** so left/right handles always drag out freely.
- **Strict Track Decoupling - ZERO Baked-In Motion Graphics (动效与底片绝对分离)**: NEVER embed V1 footage inside a HyperFrames overlay (`<video>` baked into export), and NEVER burn overlays onto V1 via `ffmpeg overlay`/`drawtext`! Export every overlay (openers, titles, badges, callouts, multi-panel hairline dividers/frames, transparent `HF-END`) as a **standalone transparent-alpha file** (ProRes 4444 `.mov` `yuva444p10le` or verified ChatCut alpha format) on **Track V3**. Standalone opaque full-frame cards go on **Track V2**, separate from V1. Editing/replacing ANY V1 clip MUST leave V3/V2 overlays 100% intact.
- **Strict Verbatim Text Lock (一字不差、零错别字)**: EVERY ChatCut subtitle AND EVERY HyperFrames string MUST match `01_script/` **100% character-for-character** (or exact user-confirmed `/plan` copy). **NEVER trust raw ASR** - overwrite every caption directly from `01_script/` verbatim (line breaks only). Flag script vs. hotel-doc conflicts in `/plan`; NEVER silently edit wording. Character-diff ALL HyperFrames & ChatCut captions before delivery until **0 typos / 0 deviations** remain.
- **Fresh Design Mandate & Scoped Memory**: Every video MUST be original - NEVER list, open, clone, or reference other ChatCut drafts or prior HyperFrames code. Create a brand-new empty ChatCut project. Honor factual rules in `.agents/rules/video-revision-memory.md` (and `~/.gemini/config/rules/hotel-video-common.md`), NEVER inheriting old drafts or fixed style defaults.
- **Hotel Knowledge & Visual-First Screening**: Discover `*视频类型分类*`, `*酒店详情介绍以及卖点*`, and all other workspace hotel docs alongside `01_script/`. Visually inspect frames across the FULL clip + `ffprobe` metadata before mapping shots (never guess by filename).
- **Slow-Motion Long Takes + Smart Shake Salvage (允许长镜头 + 慢运镜 + 抖动三级评估)**:
  - Do NOT chop one sentence into rapid clips unless requested. Prefer **1 steady slow-motion shot for 1 sentence**, or **1 continuous long take spanning 2 consecutive sentences (6s-12s+)** when both match the same space/scene. Keep smooth slow camera movement across V1 (unless user approves an exception like talking-head).
  - **3-Tier Shake Salvage (Full Clip Preserved)**: (1) `Partial Stable`: keep **100% full clip**, soft-trim steady window on ChatCut V1; (2) fixable shake: stabilize full clip (ChatCut native or full-clip `ffmpeg` `vidstab`) and post-check; (3) reject ONLY unsalvageable blur/whip-pan or clips still shaky/warped after stabilization.
- **Strict Script-to-Visual Match & Proactive Missing-Shot Gate**: Every beat must match narration visually (span 1 long take across 2 sentences ONLY when BOTH fit). If any line lacks usable clips, **pause and ask the user** to drop missing clips into chat.
- **Unified Color Grading & Zero Ungraded "灰片"**: Ask color look in `/grill-me`. Detect ALL Log/flat/HLG ("灰片") clips; restore Rec.709 first (full clip, zero trimming, native aspect), then unify exposure, WB, and tone across V1 (especially across paired multi-panel clips) with contact-sheet QA.
- **Chat-Direct Media & Workspace-Path-Only (Anti-Offline)**: Inspect chat-dropped clips read-only during planning, then **COPY (never move) ONLY USED clips** into `<project-folder>/03_footage/` (used VO/BGM/script into `02_voiceover/`, `04_audio_bgm/`, `01_script/`). Import workspace paths inside `<project-folder>/` ONLY.
- **BGM via Gemini Web Lyria 3 Pro Handoff (Zero `gemini-api` CLI + Quota Gate)**: **NEVER check/ask about `gemini-api` CLI**. Ask Gemini Pro web quota & estimated usage -> after `/plan` approval, output a **ready-to-paste Lyria 3 Pro prompt** tailored to chosen Music Style & runtime -> user generates in Gemini Web and drops `.mp3`/`.wav` in chat -> COPY into `04_audio_bgm/` -> import to ChatCut A2. If exhausted, fall back immediately to ChatCut Desktop BGM matching chosen Music Style or user BGM.
- **No Premature Execution & Zero Surprise Credits**: Never copy bulk media, process video, render HyperFrames, or touch ChatCut before `/plan` approval. Use HyperFrames + ChatCut Desktop MCP only (no Remotion; 0 ChatCut cloud credits by default). Never modify/move user originals outside `<project-folder>/`.

## Phase 1: Project Folder Naming & Workspace Memory Auto-Init

1. Ask how to name the new project folder (via `ask_question` when available, offering 2-3 `YYYYMMDD-topic-name` options + Other).
2. Sanitize illegal path characters and create:

```text
<project-folder>/
├── 01_script/
├── 02_voiceover/
├── 03_footage/
├── 04_audio_bgm/
└── 05_work/
    ├── hyperframes-assets/
    └── processed-footage/
```

3. **Auto-Init Memory**: Create `.agents/rules/video-revision-memory.md` from `references/workspace-memory-template.md` if absent. Verify dirs and report paths.

## Phase 2: Workspace Memory & Full Hotel Knowledge Discovery

1. Read `.agents/rules/video-revision-memory.md` and note active global craft rules.
2. Scan workspace recursively, **EXCLUDING**: `.agents/`, `.agent/`, `.git/`, `node_modules/`, lock files (`~$*`), folders containing `05_work/`, and standalone video drafts. Bucket into `*视频类型分类*`, `*酒店详情介绍以及卖点*`, and all other hotel docs (brand manuals, room tables, menus, guides, FAQs, logos).
3. Resolution: 1 match -> auto-read; multiple -> newest first `(Recommended)`, ask user; 0 matches -> ask path or use fallback types (also check files containing both `酒店` and `卖点`). Read text directly; parse `.docx`/`.xlsx`/`.pdf` via tools/Python.
4. List loaded docs + memory status, present exact video types from `*视频类型分类*` as numbered options (plus `Custom`), and ask which type to produce.

## Phase 3: Type-Aware `/grill-me` Interview (Ask Every Style Fresh)

Read `references/interview-checklist.md` and `references/luxury-aesthetic-guide.md`.

1. **Inherit Facts First, Never Skip Style Questions**: Summarize standing rules from `*视频类型分类*`, verified hotel facts, and `.agents/rules/video-revision-memory.md`.
2. **Ask One Question at a Time** (via `ask_question` when available). **Items marked `[ALWAYS ASK]` MUST be asked directly for EVERY video**:
   - **Hero Selling Points**: Pick 1 to 3 verified highlights to prioritize.
   - **`[ALWAYS ASK]` Video Style & Pacing**: Ask vibe, pacing (1-to-2-sentence slow-motion long takes without choppy cuts), and transitions (3-4 options + Custom).
   - **`[ALWAYS ASK]` Motion Graphics & Caption Style**: Ask HyperFrames motion style, energy, density, and subtitle look (3-4 options + Custom; 100% verbatim copy; decoupled transparent V3 overlays).
   - **`[ALWAYS ASK]` Unique Bespoke Ending (`HF-END`)**: Ask THIS video's unique closing motion (3 fresh rotated concepts + Custom; verbatim copy/tagline, logo, V3 alpha overlay vs. V2 full card, duration). NEVER repeat a past ending.
   - **`[ALWAYS ASK]` Music Style, Ambient Sound & Gemini Web BGM Handoff**: Ask genre/mood/tempo (3-4 options + Custom), ambient policy, and BGM source (**Default: Gemini Web Lyria 3 Pro prompt handoff -> user drops `.mp3`/`.wav` in chat; NEVER ask about `gemini-api` CLI** vs. user BGM vs. ChatCut BGM). Ask remaining Gemini Pro quota, estimated usage, and ChatCut fallback.
   - **Color Grading & Log ("灰片") Check**: Offer 4 unified looks (+ Custom / `.cube` LUT) and check Log/HLG/flat clips.
   - **Slow-Motion, Long-Take & Shake Handling**: Confirm smooth slow-motion + long-take pacing + 3-tier shake salvage (100% full-length clips preserved).
   - **Delivery Specs, Cross-Orientation Multi-Panel & Intake**: Aspect ratio (`9:16` vs `16:9`), platform, fps (if unspecified), cross-orientation design (**Animated 2/3-Panel Collage with silky motion (Recommended)** vs. Uniform Crop vs. Blurred-BG Fit vs. Same-Orientation Only; NEVER stretch!), chat-direct intake, VO type, silence trimming, and missing-shot pause policy.
3. Save confirmed brief to `<project-folder>/05_work/project-brief.md`.

## Phase 4: Visual Audit, Missing-Shot Gate & Fresh `/plan` Storyboard

Read `references/footage-and-color-guide.md`, `references/luxury-aesthetic-guide.md`, and `references/storyboard-template.md`.

1. **Media Intake**: Prompt user to drop script, voiceover, candidate clips, and optional BGM/logo in chat (or project folders). Wait for confirmation.
2. **Deep Visual & Technical Inspection (Read-Only)**:
   - Record source path, resolution, **true rotated orientation (`9:16` vs `16:9`, checking `rotation` side_data + `SAR`/`DAR`)**, fps, duration, and color metadata (`ffprobe`).
   - **Visually inspect frames across the FULL clip** (start, middle, second half, end). Log visual content, composition (`A/B/C`, horizon tilt), orientation match & 2/3-panel grouping potential, segment stability (`Smooth Slow`, `Smooth Fast`, `Partial Stable` with ChatCut soft-trim window, `Shaky - Try Stabilize`, `Unsalvageable Shake`), safe slow-mo speed & usable duration (flagging **6s-12s+ long takes**), and color/`灰片` status.
   - Cross-check script against hotel docs: flag typos/mismatches for user decision; **NEVER silently rewrite wording**. Verify `chatcut_desktop` MCP, `/hyperframes`, and `ffmpeg`/`ffprobe` (**do NOT check `gemini-api` CLI**).
3. **Script-to-Visual Mapping & HARD Missing-Shot Gate**:
   - Align VO timestamps against `01_script/` verbatim. Prefer same-orientation clips. When cross-orientation clips appear, **group 2-3 cohesive clips into a silky animated multi-panel layout** (3 portrait side-by-side in 16:9, or 3 landscape stacked vertically in 9:16, with staggered motion & decoupled V3 dividers), OR use Uniform Crop / Blurred-BG Fit; NEVER stretch. Map shots without mid-sentence chopping (**1 shot/collage per 1-2 matching sentences**). Reserve tail room for `HF-END`.
   - If ANY beat lacks usable clips: **STOP before finalizing `/plan`**, output a **Missing Shots Request Table**, and ask user to drop replacement clips in chat.
4. **Build Fresh `/plan` Storyboard**: Save `<project-folder>/05_work/storyboard-plan.md` covering Style Anchor, `HF-END`, Verbatim Copy, Zero-Stretch & Multi-Panel Plan, Full-Length & Alpha Plan, Missing-Shot Summary, BGM Plan, Media Copy Manifest, and Shot-by-Shot Storyboard.
5. Present via `/plan` (or wait for approval). **HARD STOP** before copying bulk media, processing video, rendering HyperFrames, or touching ChatCut.

## Phase 5: Fresh Execution (After Plan Approval Only)

### Step 1: Selective Copy & Path Lock (Anti-Offline)

1. For every `USED` item outside `<project-folder>/`, **COPY (never move)** into `03_footage/`, `02_voiceover/`, `04_audio_bgm/`, or `01_script/` (save inline script byte-for-byte UTF-8 as `01_script/script.md`). Copy approved logo if used in `HF-END`.
2. Collision safety: skip identical byte-size files; append `_02` if different size; verify byte sizes match source. Skip unused clips. Lock all downstream paths strictly inside `<project-folder>/`.

### Step 2: Full-Length, Native-Aspect Non-Destructive Processing (ZERO Trimming, ZERO Stretching!)

Follow `references/footage-and-color-guide.md`:

1. **NEVER Hard-Trim (`-ss`/`-t`/`-to`/`trim` BANNED) & NEVER Stretch Aspect Ratio**: Export **100% full original duration** at exact native display aspect ratio (`setsar=1`, rotation normalized) into `05_work/processed-footage/`. NEVER bake overlays or subtitles into footage.
2. **Stabilize & QA (`Shaky - Try Stabilize`)**: Prefer ChatCut native stabilization; else full-clip two-pass `ffmpeg` `vidstab` into `05_work/processed-footage/`. **Post-Stabilization QA**: KEEP if steady/sharp; **REJECT** if still shaky/warped (swap backup or trigger Missing-Shot Gate).
3. **Full-Clip Slow-Mo & Two-Stage Grading**: Apply smooth slow-motion (or ChatCut native speed) + two-stage grading across the **entire clip**: (1) restore ALL **灰片 (Log/HLG/Flat)** clips to Rec.709; (2) unify exposure, WB, and tone across V1 (tightly matching clips paired inside any 2/3-panel collage). Verify via `ffprobe` that every clip preserves `original_duration / speed_factor` AND `SAR=1:1` with unchanged native `DAR`.
4. **Visual Grading & Proportion QA**: Inspect Before/After for restored 灰片 + contact sheet: ZERO grey clips, unified tone, AND **ZERO stretched/squashed geometry**.

### Step 3: Acquire BGM via Gemini Web Lyria 3 Pro Handoff (Zero CLI -> Fallback)

Follow `references/luxury-aesthetic-guide.md` Section 3:

1. **User-Supplied BGM**: Use workspace copy in `04_audio_bgm/`.
2. **Gemini Web Lyria 3 Pro Handoff (Default, 0 API Cost)**: NEVER invoke/check `gemini-api` CLI. Output one copy-paste-ready **Lyria 3 Pro English prompt** tailored to chosen Music Style & runtime (`VO + HF-END + 2s`). User generates in Gemini Web and drops `.mp3`/`.wav` in chat -> **COPY (never move)** into `04_audio_bgm/ai-bgm.<ext>` and verify non-zero size.
3. **Exhausted Quota / No-Web Fallback**: Switch immediately to **ChatCut Desktop BGM** matching chosen Music Style (free built-in library first; disclose credits before cloud music) or user-approved source.

### Step 4: Render Standalone Decoupled HyperFrames Motion Graphics (Transparent Alpha ONLY + Multi-Panel Frames + Verbatim Copy + Unique `HF-END`)

Follow `references/luxury-aesthetic-guide.md` Section 1 & 2B:

1. **Strict Alpha Separation (ZERO Baked-In Footage)**: Author ALL overlays at exact project canvas (`1080x1920` or `1920x1080`) with `background: transparent` and **ZERO `<video>` / V1 footage embedded** (including animated split-screen `1px` hairline dividers, gallery borders, and micro-labels for 2/3-panel beats). Render strictly with **alpha channel** (ProRes 4444 `.mov` `yuva444p10le` or verified ChatCut alpha format) to `05_work/hyperframes-assets/`. Run **`ffprobe` Alpha Audit** confirming alpha `pix_fmt` and 0 baked footage BEFORE importing.
2. **Mandatory Bespoke Closing Motion (`HF-END`)**: Build `hf-end.*` from scratch per THIS video's confirmed ending design (transparent alpha for V3 overlay, or standalone opaque card for V2 with zero baked V1 footage). Never reuse prior ending code.
3. **100% Verbatim Text Injection & Diff Check**: Copy strings **character-for-character** from `01_script/` and `storyboard-plan.md`. Verify **0 character differences**.
4. **Visual Aesthetic & Glyph QA**: Composite temporary preview frames ONLY inside `05_work/_inspect/` (NEVER export previews as deliverables!) to verify legibility, crisp glyphs (`0 □`), and zero clipping.

### Step 5: Brand-New Timeline in ChatCut Desktop (Uniform Scale + Animated Multi-Panel + Soft Trim + Strict Track Separation + Verbatim Subtitles)

1. NEVER inspect, open, clone, or reference other ChatCut drafts. Create a **brand-new empty local ChatCut project** named `<project-folder>` with confirmed canvas (`1080x1920` or `1920x1080`).
2. Import ONLY workspace paths inside `<project-folder>/`. Assemble strictly separated tracks (NEVER flatten/bake V3 into V1, NEVER group overlays into compound clips with V1):
   - **A1 (Voiceover)**
   - **V1 (Footage + Multi-Panel `V1a/V1b/V1c`)**: Place **full-length native-aspect clips**, soft-trim on timeline (1-2 sentence slow-motion long takes), lock **uniform scaling (`scaleX == scaleY`)**. For 2/3-panel collages, stack clips on adjacent tracks with mask/crop + **silky staggered ease-out entrance, 2%-4% slow drift, and smooth exit keyframes** so every panel stays independently editable.
   - **V2 (Standalone Full-Frame Cards ONLY)**: Pure full-frame cards (e.g., opaque `HF-END`), separate from V1.
   - **V3 (Standalone Transparent Alpha Overlays ONLY)**: Independent HyperFrames overlays (openers, badges, animated multi-panel hairline dividers/frames, transparent `HF-END`) aligned to timecode above V1 - editing/replacing ANY V1 clip NEVER breaks V3 overlays.
   - **A2 (BGM + Optional Clean Ambient)**: BGM from `04_audio_bgm/` or ChatCut fallback ducked cleanly under VO with intro/pause/`HF-END` swells & smooth fade-out.
3. **100% Verbatim Captions (Zero ASR Typos)**: Sync timing to A1, then **force-align / overwrite EVERY caption segment character-for-character against `01_script/`** so concatenated captions are **100% identical to the user's script**. Style per chosen Motion/Caption Style, clear of safe zones, V3 overlays, and `HF-END`.

### Step 6: Initial Delivery QA Checklist

- [ ] Brand-new ChatCut project created from scratch (zero reuse of other drafts).
- [ ] **ZERO Stretching & Animated Multi-Panel Passed**: Every V1 clip preserves native `DAR` (`SAR=1:1`, `scaleX == scaleY`); cross-orientation beats use silky animated 2/3-panel collages (staggered ease-out motion + decoupled V3 hairline dividers), uniform crop, or blurred-BG fit with **0 stretched frames**.
- [ ] **Full-Length Non-Destructive Handles Passed**: ZERO `ffmpeg` physical trimming (`-ss`/`-t`/`-to` never used); every V1 clip holds 100% full duration so left/right edges drag out freely.
- [ ] **Strict Track Decoupling Passed**: ZERO motion graphics baked into V1; every overlay verified via `ffprobe` as standalone transparent alpha on Track V3 (replacing any V1 clip keeps V3 intact).
- [ ] **User-Chosen Styles & 100% Verbatim Audit Passed**: Video/Motion/`HF-END`/Music match Phase 3; every ChatCut subtitle & HyperFrames/`HF-END` string character-diffed against `01_script/` with **0 typos, 0 ASR errors, 0 missing glyphs**.
- [ ] **Cinematography, Long-Take Pacing, Stability & Color/灰片 Passed**: Smooth slow-motion long takes (1 shot per 1-2 matching sentences); shaky segments soft-trimmed or stabilized+verified; ALL Log/flat clips restored to Rec.709 and color-matched.
- [ ] **BGM & Anti-Offline Passed**: BGM in `04_audio_bgm/` (Gemini Web Lyria 3 Pro handoff or fallback) with clean ducking/fade-out; only USED clips copied to `03_footage/`; 100% of timeline paths resolve inside `<project-folder>/`.

## Phase 6: User Revisions & Scoped `/learn` Memory Loop

1. **Apply Revisions**: Inspect newly dropped clips (incl. true orientation), COPY to `03_footage/`, process **full-length at native aspect ratio without physical trimming**, refine decoupled V3 motion (`HF-END` included) / multi-panel layout / music / captions (re-running verbatim diff on any text change), and update the current project.
2. **Classify Lessons**:
   - **Hotel-Specific (Workspace ONLY)**: Client wording taboos, brand colors/fonts/LUT, logo rules -> `.agents/rules/video-revision-memory.md`. **NEVER lock Video Style, Motion Style, `HF-END`, or Music Style as skip-question defaults**.
   - **Cross-Hotel General Craft (Optional Global)**: Universal craft habits (ZERO hotel names, ZERO hardcoded styles) -> `~/.gemini/config/rules/hotel-video-common.md`.
   - **One-Off Edits (including THIS video's styles & `HF-END`)**: Do NOT save.
3. **Provide Ready-to-Run `/learn` Commands** (do NOT silently edit rule files):
   - **This hotel only (Default / Safe)**:
     `/learn 将本次针对当前酒店的专属修改偏好（如调色偏好、话术禁忌等，但不要固化本条视频风格、动效风格、片尾样式或音乐风格），仅保存到当前工作区的 .agents/rules/video-revision-memory.md（严禁写入全局 ~/.gemini/，避免影响其他酒店；若有冲突则覆盖旧条目）`
   - **All hotels (Optional)**:
     `/learn 将本次跨酒店通用的剪辑、防抖、灰片调色、防拉伸分屏动效与零错别字字幕规范，保存到全局规则 ~/.gemini/config/rules/hotel-video-common.md（确保不包含任何单店名称、房型、特定甲方偏好或固定风格模板；若有冲突则覆盖旧条目）`

## Tool Setup Fallback

- **HyperFrames**: `npx skills add heygen-com/hyperframes` (or `npx hyperframes skills update`), select Core Skills & Antigravity, start a new chat.
- **ChatCut Desktop MCP**: Send `Read ChatCut.io/antigravity to install ChatCut`, sign in inside ChatCut Desktop, start a new chat.
