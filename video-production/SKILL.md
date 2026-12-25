---
name: video-production
description: Global interactive hotel video orchestrator for Antigravity, Codex, and WorkBuddy. Scaffolds folders and single-hotel memory, discovers hotel docs, runs a /grill-me interview (ALWAYS asking fresh every video for video style, motion style, unique ending HF-END, music style, color look, slow-motion long takes, and Gemini Web AI music quota), visually inspects clips to stabilize before rejecting, NEVER physically trims footage (100% full clip preserved for ChatCut soft-trim handles), keeps all HyperFrames overlays strictly decoupled on transparent alpha V3 tracks (NEVER baked into V1), supports slow-motion long takes (1 shot per 1-2 sentences), restores Log/flat ("灰片") clips, enforces 100% verbatim zero-typo copy, uses Gemini Web Lyria 3 Pro handoff (no CLI), builds a brand-new ChatCut project with workspace paths only, and guides scoped /learn capture.
---

# Video Production Orchestrator (Global Hotel Edition)

Guide the user through folder setup, hotel knowledge discovery, `/grill-me` alignment (ALWAYS asking directly for THIS video's video style, motion style, unique `HF-END`, and music style), visual footage screening with shake salvage & long-take slow-motion mapping, missing-shot prompting, `/plan` approval, anti-offline workspace copy, **full-length non-destructive** processing (zero physical trimming), Gemini Web Lyria 3 Pro BGM handoff (zero CLI), **strictly decoupled transparent-alpha** HyperFrames rendering (100% verbatim copy & unique `HF-END`, zero baked footage), brand-new ChatCut Desktop MCP assembly (100% verbatim subtitles), and scoped `/learn` memory capture.

## Core Rules

- **Interactive First (Force Question Card)**: Ask **one question at a time** (putting `(Recommended)` first). Whenever `ask_question` is available (Antigravity), MUST call `ask_question` with 2-4 concrete choices (even for folder naming/open questions; user can use Other) instead of plain chat text.
- **Ask Every Style Directly (视频风格 / 动效风格 / 片尾动效 / 音乐风格全部直问，绝不写死)**: NEVER hardcode or auto-assume a fixed aesthetic. In Phase 3, **ALWAYS ask directly for EVERY video** (NEVER skip even if memory exists, unless already stated in this chat): (1) **Video Style**, (2) **Motion & Caption Style**, (3) **Unique Bespoke Ending Motion (`HF-END`, different every video)**, (4) **Music Style & Soundscape**. Use `references/luxury-aesthetic-guide.md` as a multi-style playbook (apply Ultra-Luxury bar ONLY when chosen).
- **ZERO Physical Clip Trimming - Full-Length Always (无论多长一律全片不裁，严禁 ffmpeg 物理截断)**:
  - **ABSOLUTE BAN**: When processing ANY clip (color grading, Log/灰片 restoration, slow-motion, stabilization, horizon leveling) into `05_work/processed-footage/`, **NEVER physically trim or cut clip duration** - NEVER use `-ss`, `-t`, `-to`, `trim`, or `atrim`, regardless of clip length or shaky head/tail! ALWAYS export **100% of the full original clip duration** from `00:00` to end.
  - **ChatCut Soft Trim ONLY**: ALL cutting, selecting steady windows (`Partial Stable`), and matching storyboard in/out points MUST happen **non-destructively on ChatCut V1**. The user MUST always be able to drag left/right handles in ChatCut to recover the full head/tail footage.
- **Strict Track Decoupling - ZERO Baked-In Motion Graphics (动效与底片绝对分离，严禁合成烧录进视频)**:
  - **ABSOLUTE BAN**: NEVER embed/composite V1 footage inside a HyperFrames overlay (`<video>` background baked into export), and NEVER burn overlays onto V1 via `ffmpeg overlay` or `drawtext`!
  - Every overlay over footage (openers, titles, badges, callouts, quotes, transparent `HF-END`) MUST export as a **100% standalone transparent-background alpha file** (ProRes 4444 `.mov` `yuva444p10le` or verified ChatCut alpha format) placed independently on **Track V3** above V1.
  - Pure standalone full-frame opaque cards with NO underlying V1 footage (e.g., solid/textured `HF-END`) go on **Track V2**, separate from V1. Editing, trimming, or replacing ANY V1 clip in ChatCut MUST leave all V3/V2 motion graphics 100% intact.
- **Strict Verbatim Text Lock (字幕与动效一字不差、零错别字)**: EVERY ChatCut subtitle AND EVERY HyperFrames string (openers, badges, callouts, quotes, `HF-END`) MUST match `01_script/` **100% character-for-character** (or exact user-confirmed `/plan` copy for extra labels). **NEVER trust raw ASR** - overwrite/align every caption segment directly from `01_script/` verbatim (line breaks only). Flag script vs. hotel-doc conflicts in `/plan` for user decision; NEVER silently edit wording. Character-diff ALL HyperFrames strings & ChatCut captions before delivery until **0 typos / 0 deviations** remain.
- **Fresh Design Mandate & Scoped Memory**: Every video MUST be original - NEVER list, open, clone, or reference other ChatCut drafts or prior HyperFrames code. Always create a brand-new empty ChatCut project. Honor factual preferences/taboos in `.agents/rules/video-revision-memory.md` (and active global rules like `~/.gemini/config/rules/hotel-video-common.md`), NEVER inheriting old drafts or fixed style defaults.
- **Hotel Knowledge & Visual-First Screening**: Discover `*视频类型分类*`, `*酒店详情介绍以及卖点*`, and all other workspace hotel docs alongside `01_script/`. Visually inspect frames across the FULL clip + `ffprobe` metadata before mapping shots (never guess by filename).
- **Slow-Motion Long Takes + Smart Shake Salvage (允许长镜头少切碎镜 + 保持慢运镜 + 抖动三级评估)**:
  - **No Forced Over-Cutting**: Do NOT chop one sentence into rapid clips unless requested. Prefer **1 steady slow-motion shot for 1 sentence**, or **1 continuous long take spanning 2 consecutive sentences (6s-12s+)** when both match the same space/scene and sustain smooth slow motion. Preserve smooth slow camera movement across V1 (unless user approves an exception like talking-head).
  - **3-Tier Shake Salvage (Full Clip Preserved)**: (1) `Partial Stable`: keep **100% full clip**, set ChatCut V1 soft in/out to steady window; (2) fixable shake: stabilize full clip (ChatCut native or full-clip `ffmpeg` `vidstab`) and post-check; (3) reject ONLY unsalvageable blur/whip-pan or clips still shaky/warped after stabilization.
- **Strict Script-to-Visual Match & Proactive Missing-Shot Gate**: Every beat must match narration visually (span 1 long take across 2 sentences ONLY when BOTH fit that clip). If any line lacks a usable clip, **pause and ask the user** to drop missing clips into chat.
- **Unified Color Grading & Zero Ungraded "灰片"**: Ask color look in `/grill-me`. Detect ALL Log/flat/HLG ("灰片") clips; restore Rec.709 first (full clip, zero trimming), then unify exposure, WB, and tone across all V1 clips with visual contact-sheet QA.
- **Chat-Direct Media & Workspace-Path-Only (Anti-Offline)**: Inspect chat-dropped clips read-only during planning, then **COPY (never move) ONLY USED clips** into `<project-folder>/03_footage/` (used VO/BGM/script into `02_voiceover/`, `04_audio_bgm/`, `01_script/`). Import workspace paths inside `<project-folder>/` ONLY.
- **BGM via Gemini Web Lyria 3 Pro Prompt Handoff (Zero `gemini-api` CLI + Quota Gate)**: **NEVER check for, require, or ask about `gemini-api` CLI**. Ask remaining Gemini Pro web quota & estimated usage -> after `/plan` approval, output a **ready-to-paste Lyria 3 Pro prompt** tailored to chosen Music Style & runtime -> user generates in Gemini Web and drops `.mp3`/`.wav` in chat -> COPY into `<project-folder>/04_audio_bgm/` -> import into ChatCut A2. If quota is exhausted, fall back immediately to ChatCut Desktop BGM matching chosen Music Style or user BGM.
- **No Premature Execution & Zero Surprise Credits**: Never copy bulk media, process video, render HyperFrames, or touch ChatCut before `/plan` approval. Use HyperFrames + ChatCut Desktop MCP only (no Remotion; 0 ChatCut cloud credits by default). Never modify/move user originals outside `<project-folder>/`.

## Phase 1: Project Folder Naming & Workspace Memory Auto-Init

1. Ask how to name the new project folder in the current hotel workspace (using `ask_question` when available, offering 2-3 suggested `YYYYMMDD-topic-name` options + Other).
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

3. **Auto-Init Single-Hotel Memory**: Create `.agents/rules/video-revision-memory.md` from `references/workspace-memory-template.md` if absent; otherwise leave untouched.
4. Verify created directories and report paths. If strict `/plan` read-only mode blocks creation, briefly explain, give the one-line command, and proceed once created.

## Phase 2: Workspace Memory & Full Hotel Knowledge Discovery

1. Read `.agents/rules/video-revision-memory.md` and note active global craft rules.
2. Scan workspace recursively, **ALWAYS EXCLUDING**: `.agents/`, `.agent/`, `.git/`, `node_modules/`, lock files (`~$*`), any folder containing `05_work/`, and standalone video drafts. Bucket into `*视频类型分类*`, `*酒店详情介绍以及卖点*`, and all other non-project hotel docs (brand manuals, room tables, menus, guides, FAQs, logos).
3. Resolution: 1 match -> auto-read; multiple -> newest first `(Recommended)`, ask user; 0 matches -> ask path or use fallback types (also check files containing both `酒店` and `卖点`). Read text directly; parse `.docx`/`.xlsx`/`.pdf` via available tools or Python.
4. List loaded docs + memory status, present exact video types from `*视频类型分类*` as numbered options (plus `Custom`), and ask which type to produce.

## Phase 3: Type-Aware `/grill-me` Interview (Ask Every Style Fresh)

Read `references/interview-checklist.md` and `references/luxury-aesthetic-guide.md`.

1. **Inherit Facts First, Never Skip Style Questions**: Summarize standing rules from `*视频类型分类*`, verified hotel facts, and `.agents/rules/video-revision-memory.md`.
2. **Ask One Question at a Time** (via `ask_question` when available). **Items marked `[ALWAYS ASK]` MUST be asked directly for EVERY video**:
   - **Hero Selling Points**: Pick 1 to 3 verified highlights to prioritize.
   - **`[ALWAYS ASK]` Video Style & Pacing**: Ask vibe, pacing (noting 1-to-2-sentence slow-motion long takes without choppy cuts), and transitions (3-4 options + Custom).
   - **`[ALWAYS ASK]` Motion Graphics & Caption Style**: Ask HyperFrames motion style, energy, density, and subtitle look (3-4 options + Custom; 100% verbatim copy; decoupled transparent V3 overlays).
   - **`[ALWAYS ASK]` Unique Bespoke Ending Motion (`HF-END`)**: Ask THIS video's unique closing motion (3 fresh rotated concepts + Custom; verbatim copy/tagline, logo, V3 alpha overlay vs. V2 full card, duration). NEVER repeat a past ending.
   - **`[ALWAYS ASK]` Music Style, Ambient Sound & Gemini Web BGM Handoff**: Ask genre/mood/tempo (3-4 options + Custom), ambient sound policy, and BGM source (**Default: Gemini Web Lyria 3 Pro prompt handoff -> user drops `.mp3`/`.wav` in chat; NEVER ask about `gemini-api` CLI** vs. user BGM vs. ChatCut BGM). Ask remaining Gemini Pro quota, estimated usage, and ChatCut fallback.
   - **Color Grading & Log ("灰片") Check**: Offer 4 unified looks (+ Custom / `.cube` LUT) and check Log/HLG/flat clips.
   - **Slow-Motion, Long-Take & Shake Handling**: Confirm smooth slow-motion + long-take pacing + 3-tier shake salvage (100% full-length clips preserved for ChatCut soft-trimming).
   - **Delivery Specs & Intake**: Aspect ratio, platform, fps (if unspecified); chat-direct intake (only USED clips copied after approval), VO type, silence trimming, and missing-shot pause policy.
3. Save confirmed brief to `<project-folder>/05_work/project-brief.md`.

## Phase 4: Visual Audit, Missing-Shot Gate & Fresh `/plan` Storyboard

Read `references/footage-and-color-guide.md`, `references/luxury-aesthetic-guide.md`, and `references/storyboard-template.md`.

1. **Media Intake**: Prompt user to drop script, voiceover, candidate clips, and optional BGM/logo in chat (or project folders). Wait for confirmation.
2. **Deep Visual & Technical Inspection (Read-Only)**:
   - Record source path, resolution, fps, duration, and color metadata (`ffprobe`).
   - **Visually inspect frames across the FULL clip** (start, middle, second half, end). Log visual content, composition (`A/B/C`, horizon tilt), segment stability (`Smooth Slow`, `Smooth Fast`, `Partial Stable` with ChatCut soft-trim window, `Shaky - Try Stabilize`, `Unsalvageable Shake`), safe slow-mo speed & usable duration (flagging **6s-12s+ long takes**), and color/`灰片` status.
   - Cross-check script against hotel docs: flag typos/mismatches for user decision; **NEVER silently rewrite wording**. Verify `chatcut_desktop` MCP, `/hyperframes`, and `ffmpeg`/`ffprobe` (**do NOT check `gemini-api` CLI**).
3. **Script-to-Visual Mapping (Long-Take Friendly) & HARD Missing-Shot Gate**:
   - Align VO timestamps against `01_script/` verbatim. Map shots without mid-sentence chopping: **1 steady slow-motion shot for 1 sentence, or 1 continuous long take spanning 2 consecutive sentences** when both match the same space/subject. Cut on topic/space change or end of steady window. Reserve tail room for `HF-END`.
   - If ANY beat lacks a usable clip: **STOP before finalizing `/plan`**, output a **Missing Shots Request Table**, and ask user to drop replacement clips in chat (or approve a card/alt clip). Re-inspect newly supplied clips.
4. **Build Fresh `/plan` Storyboard**: Save `<project-folder>/05_work/storyboard-plan.md` covering Style Anchor, **Unique `HF-END` Spec**, **Locked Verbatim Copy**, Full-Length Non-Destructive Processing & Decoupled Alpha Overlay Plan, Missing-Shot Summary, BGM Plan, Media Copy Manifest (`YES` vs. `Skip Copy`), and Shot-by-Shot Storyboard.
5. Present via `/plan` (or wait for approval). **HARD STOP** before copying bulk media, processing video, rendering HyperFrames, or touching ChatCut.

## Phase 5: Fresh Execution (After Plan Approval Only)

### Step 1: Selective Copy & Path Lock (Anti-Offline)

1. For every `USED` item outside `<project-folder>/`, **COPY (never move)** into `03_footage/`, `02_voiceover/`, `04_audio_bgm/`, or `01_script/` (save inline chat script byte-for-byte UTF-8 as `01_script/script.md`). Copy approved logo if used in `HF-END`.
2. Collision safety: skip identical byte-size files; append `_02` if different size; verify byte sizes match source. Skip unused clips.
3. **Path Lock**: All downstream processing, HyperFrames, and ChatCut imports use workspace paths inside `<project-folder>/` ONLY.

### Step 2: Full-Length Non-Destructive Footage Processing (ZERO Physical Trimming!)

Follow `references/footage-and-color-guide.md`:

1. **NEVER Hard-Trim Clips (`-ss` / `-t` / `-to` / `trim` BANNED)**: Regardless of clip length or `Partial Stable` status, ALWAYS process and export **100% of the full original clip duration** into `05_work/processed-footage/`. NEVER bake motion graphics or subtitles into processed footage.
2. **Stabilize & QA (`Shaky - Try Stabilize`)**: Prefer ChatCut native stabilization; if using local two-pass `ffmpeg` `vidstab`, stabilize the **full clip** into `05_work/processed-footage/` (leaving `03_footage/` untouched). **Post-Stabilization QA Gate**: inspect target window -> KEEP if steady/sharp; **REJECT** if still shaky/blurry/jello (swap backup or trigger Missing-Shot Gate).
3. **Full-Clip Horizon / Slow-Mo & Two-Stage Grading**: Apply smooth slow-motion (or ChatCut native speed) + two-stage grading across the **entire clip**: (1) restore ALL flagged **灰片 (Log/HLG/Flat)** clips to clean Rec.709; (2) unify exposure, WB, and chosen look across ALL V1 clips. Verify via `ffprobe` that every processed clip duration equals `original_duration / speed_factor` (zero head/tail truncation).
4. **Mandatory Visual Grading QA**: Extract Before/After for restored 灰片 clips + consecutive-shot contact sheet and visually inspect; re-tune any grey or mismatched clip before assembly.

### Step 3: Acquire BGM via Gemini Web Lyria 3 Pro Prompt Handoff (Zero CLI -> Fallback)

Follow `references/luxury-aesthetic-guide.md` Section 3:

1. **User-Supplied BGM**: Use workspace copy in `04_audio_bgm/`.
2. **Gemini Web Lyria 3 Pro Prompt Handoff (Default, 0 API Cost)**: NEVER invoke/check `gemini-api` CLI. Output one copy-paste-ready **Lyria 3 Pro English prompt** tailored strictly to chosen Music Style & runtime (`VO + HF-END + 2s`). Invite user to generate in Gemini Web and drop `.mp3`/`.wav` in chat -> **COPY (never move)** into `<project-folder>/04_audio_bgm/ai-bgm.<ext>` and verify non-zero size.
3. **Exhausted Quota / No-Web Fallback**: Switch immediately to **ChatCut Desktop BGM** matching chosen Music Style (free built-in library first; disclose credits before cloud music) or user-approved source.

### Step 4: Render Standalone Decoupled HyperFrames Motion Graphics (Transparent Alpha ONLY + Verbatim Copy + Unique `HF-END`)

Follow `references/luxury-aesthetic-guide.md` Section 1:

1. **Strict Alpha Separation (ZERO Baked-In Footage)**:
   - For ALL overlays over V1 footage (openers, titles, badges, callouts, quotes, transparent `HF-END`), author HTML/CSS/GSAP with `background: transparent` and **ZERO `<video>` / V1 footage embedded inside the composition**.
   - Render strictly with an **alpha transparency channel** (ProRes 4444 `.mov` `yuva444p10le`, or verified ChatCut alpha format) to `<project-folder>/05_work/hyperframes-assets/`.
   - **Mandatory `ffprobe` Alpha Audit**: Verify every overlay carries an alpha `pix_fmt` (`yuva444p10le` / `rgba` / `yuva420p`) and **0 baked footage** BEFORE importing into ChatCut.
2. **Mandatory Bespoke Closing Motion (`HF-END`)**: Build `hf-end.*` from scratch per THIS video's confirmed ending design (transparent alpha for V3 overlay, or standalone opaque card for V2 with zero baked V1 footage). Never reuse prior ending code.
3. **100% Verbatim Text Injection & Diff Check**: Copy strings **character-for-character** directly from `01_script/` and `storyboard-plan.md`. Verify every HTML/JS text node matches with **0 character differences**.
4. **Visual Aesthetic & Glyph QA**: Composite temporary preview frames over sample graded footage ONLY inside `05_work/_inspect/` (NEVER export previews as deliverables!) to check legibility, crisp glyphs (`0 □`), and zero clipping.

### Step 5: Brand-New Timeline in ChatCut Desktop (Soft Trim + Strict Track Separation + Verbatim Subtitles)

1. NEVER inspect, open, clone, or reference other ChatCut drafts. Create a **brand-new empty local ChatCut project** named `<project-folder>`.
2. Import ONLY workspace paths inside `<project-folder>/` (`02_voiceover/`, full-length clips from `05_work/processed-footage/` or `03_footage/`, `04_audio_bgm/`, standalone alpha overlays from `05_work/hyperframes-assets/`).
3. Assemble strictly separated tracks (NEVER flatten/bake V3 into V1, NEVER group overlays into compound clips with V1):
   - **A1 (Voiceover)**
   - **V1 (Pure Video Footage ONLY)**: Place **full-length clips** and apply **non-destructive in/out trim points** on ChatCut V1 to select steady windows and match storyboard durations (allowing 1-to-2-sentence slow-motion long takes). User can freely drag left/right handles at any time to reveal head/tail footage.
   - **V2 (Standalone Full-Frame Cards ONLY)**: Pure full-frame cards (e.g., opaque `HF-END`), separate from V1.
   - **V3 (Standalone Transparent Alpha Overlays ONLY)**: Independent HyperFrames overlays aligned to timecode above V1 - editing or replacing ANY V1 clip NEVER removes or breaks V3 motion graphics.
   - **A2 (BGM + Optional Clean Ambient)**: BGM from `04_audio_bgm/` or ChatCut fallback ducked cleanly under VO with intro/pause/`HF-END` swells & smooth fade-out.
4. **100% Verbatim Captions (Zero ASR Typos)**: Sync timing to A1, then **force-align / overwrite EVERY caption segment character-for-character against `01_script/`** so concatenated captions are **100% identical to the user's script**. Style per chosen Motion/Caption Style, clear of safe zones, V3 overlays, and `HF-END`.

### Step 6: Initial Delivery QA Checklist

- [ ] Brand-new ChatCut Desktop project created from scratch (zero reuse of other drafts).
- [ ] **Full-Length Non-Destructive Handles Passed**: ZERO `ffmpeg` physical trimming (`-ss`/`-t`/`-to` never used); every V1 clip in ChatCut holds 100% of its full duration so left/right edges drag out freely.
- [ ] **Strict Track Decoupling Passed**: ZERO motion graphics baked into V1 footage; every overlay in `05_work/hyperframes-assets/` verified via `ffprobe` as standalone transparent alpha and placed independently on Track V3 (replacing any V1 clip keeps all V3 overlays intact).
- [ ] **User-Chosen Styles & 100% Verbatim Audit Passed**: Video/Motion/`HF-END`/Music styles match Phase 3; every ChatCut subtitle & HyperFrames/`HF-END` string character-diffed against `01_script/` with **0 typos, 0 ASR errors, 0 missing glyphs**.
- [ ] **Cinematography, Long-Take Pacing, Stability & Color/灰片 Passed**: Smooth slow-motion long takes (1 shot per 1-2 matching sentences); shaky segments soft-trimmed or stabilized+verified; ALL Log/flat clips restored to Rec.709 and color-matched across all cuts.
- [ ] **BGM & Anti-Offline Passed**: BGM in `04_audio_bgm/` (Gemini Web Lyria 3 Pro handoff or fallback) with clean ducking/fade-out; only USED clips copied to `03_footage/`; 100% of timeline paths resolve inside `<project-folder>/`.

## Phase 6: User Revisions & Scoped `/learn` Memory Loop

1. **Apply Revisions**: Inspect newly dropped clips, COPY to `03_footage/`, process **full-length without physical trimming**, refine decoupled V3 motion (`HF-END` included) / music / captions (re-running verbatim diff on any text change), and update the current project.
2. **Classify Lessons**:
   - **Hotel-Specific (Workspace ONLY)**: Client wording taboos, brand colors/fonts/LUT, logo rules -> `.agents/rules/video-revision-memory.md`. **NEVER lock Video Style, Motion Style, `HF-END`, or Music Style as skip-question defaults**.
   - **Cross-Hotel General Craft (Optional Global)**: Universal craft habits (ZERO hotel names, ZERO hardcoded styles) -> `~/.gemini/config/rules/hotel-video-common.md`.
   - **One-Off Edits (including THIS video's styles & `HF-END`)**: Do NOT save.
3. **Provide Ready-to-Run `/learn` Commands** (do NOT silently edit rule files):
   - **This hotel only (Default / Safe)**:
     `/learn 将本次针对当前酒店的专属修改偏好（如调色偏好、话术禁忌等，但不要固化本条视频风格、动效风格、片尾样式或音乐风格），仅保存到当前工作区的 .agents/rules/video-revision-memory.md（严禁写入全局 ~/.gemini/，避免影响其他酒店；若有冲突则覆盖旧条目）`
   - **All hotels (Optional)**:
     `/learn 将本次跨酒店通用的剪辑、防抖、灰片调色与零错别字字幕规范，保存到全局规则 ~/.gemini/config/rules/hotel-video-common.md（确保不包含任何单店名称、房型、特定甲方偏好或固定风格模板；若有冲突则覆盖旧条目）`

## Tool Setup Fallback

- **HyperFrames**: `npx skills add heygen-com/hyperframes` (or `npx hyperframes skills update`), select Core Skills & Antigravity, start a new chat.
- **ChatCut Desktop MCP**: Send `Read ChatCut.io/antigravity to install ChatCut`, sign in inside ChatCut Desktop, start a new chat.
