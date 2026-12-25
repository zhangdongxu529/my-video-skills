# Storyboard & Assembly Plan Template

Save completed plan to `<project-folder>/05_work/storyboard-plan.md` and present during `/plan` for approval.

## 1. Project Overview

- **Project Folder**: `<project-folder>`
- **ChatCut Target Project**: `NEW EMPTY PROJECT (<project-folder>) - Zero reuse of other drafts`
- **Classification Source File**: `<matched *视频类型分类* or Fallback>`
- **Primary Hotel Brief File**: `<matched *酒店详情介绍以及卖点* or None>`
- **Supplementary Hotel Docs Used**: `<list of other workspace hotel docs>`
- **Hotel Official Name / Video Type / Hero Selling Points**:
- **Inherited Rules & Active Memory**: `<classification rules + workspace memory rules>`
- **Target Canvas Resolution, Orientation (`9:16` / `16:9`), FPS, VO Duration & Total Runtime (incl. `HF-END`)**:

## 2. User-Selected Style Anchor (Asked Fresh for This Video)

- **Chosen Video Style**: `<user's exact Phase 3 choice: pacing, long-take rhythm (1 shot per 1-2 sentences without forced mid-sentence cuts), transition style>`
- **Chosen Motion Style**: `<user's exact Phase 3 choice: typography pairing, palette, easing energy, overlay density>`
- **Chosen Caption Style**: `<user's exact Phase 3 choice + 100% verbatim lock to 01_script/>`
- **Chosen Music Style**: `<user's exact Phase 3 choice: genre, mood, instruments, BPM>`

## 3. Mandatory Unique Ending Motion Spec (`HF-END` - This Video Only)

- **User-Confirmed Direction**: `<exact choice or custom description provided by the user in Phase 3>`
- **Fresh Concept Archetype**: `<confirm zero reuse from prior videos>`
- **Mode & Track Isolation**: `Standalone Transparent Alpha Overlay on V3 (0 baked V1 footage) / Standalone Full-Frame End-Card on V2`
- **Exact Verbatim Closing Copy / Logo**: `<character-for-character locked hotel name, quote/CTA, location, optional logo path>`
- **Choreography & Easing**: `<step-by-step unique entrance -> hold -> exit matching chosen Motion Style>`
- **Duration & Audio Sync**: `<e.g., 4.5s total; BGM gentle swell during reveal -> smooth fade-out>`

## 4. Zero-Stretch, Animated Multi-Panel, Full-Length Processing, Track Isolation & Color Plan

- **Zero Aspect-Ratio Distortion Guarantee**: `ZERO non-uniform scaling (scaleX == scaleY ALWAYS; NEVER stretch 16:9<->9:16; NEVER force target WxH in ffmpeg). All clips retain native DAR + SAR=1:1 with normalized rotation metadata.`
- **Cross-Orientation Design & Motion Plan**: `<Animated 3-Panel Horizontal/Vertical Triptych (staggered ease-out slide/fade + subtle Ken Burns drift + decoupled V3 1px hairline dividers, stacked independently on V1a/V1b/V1c) / Uniform Scale-to-Fill Crop / Blurred-BG Fit / Same-Orientation Only>`
- **Full-Length Non-Destructive Guarantee**: `ZERO ffmpeg physical trimming (-ss/-t/-to/trim BANNED regardless of clip duration). Every V1 clip is processed & imported at 100% full length; all cuts & steady windows are applied strictly as soft in/out trims on ChatCut V1.`
- **Track Decoupling Guarantee**: `ZERO motion graphics baked into V1 video. All overlays (incl. split-screen dividers/frames) render as standalone transparent alpha files on Track V3; replacing or editing any V1 clip keeps all V3 overlays 100% intact.`
- **Chosen Unified Color Look**: `<Warm Editorial Resort / Clean Bright Luxury / Cinematic Moody Film / Natural / Custom LUT>`
- **Slow-Motion, Long-Take & Shake Rule**: `Smooth slow camera movement across V1; allow 1 shot/collage per 1-2 matching sentences; full-length files soft-trimmed on ChatCut V1 -> full-clip stabilize & QA for fixable shake -> reject only unsalvageable/still-shaky`
- **Processing Route**: `ChatCut Native Controls / Local full-clip native-aspect ffmpeg into 05_work/processed-footage/`
- **ChatCut Soft-Trim Steady Windows (`Partial Stable`)**: `<clips + exact ChatCut V1 in/out windows; full clip length preserved, or None>`
- **Queued for Full-Clip Stabilization + Post-QA**: `<clips + backup if stabilization fails, or None>`
- **Horizon Leveling Needed**: `<clips rotated 1-3 deg full-clip, or None>`
- **Flagged Log / Flat ("灰片") Clips to Restore**: `<exact clip names + detected profiles (full-clip restore), or None detected>`
- **Color Unification Notes**: `<WB anchor, exposure matching across cameras/drone and across paired multi-panel clips>`

## 5. Missing-Shot Check Summary

- Confirm `All script beats visually matched with usable, non-distorted clips` OR list user-approved resolutions.

## 6. BGM, Soundscape & Credit Budget (Gemini Web Lyria 3 Pro Handoff - No CLI)

- **BGM Strategy**: `Gemini Web Lyria 3 Pro Prompt Handoff (0 API fee; user drops mp3/wav in chat -> copied to 04_audio_bgm/) / User-Supplied / ChatCut Desktop Fallback`
- **Music Style, BPM & Arc**: `<matches user's exact Phase 3 Music Style choice + emotional arc incl. HF-END>`
- **Negative Exclusions**: `<no competing vocals/lyrics + exclude off-style sounds>`
- **Ambient Texture Plan**: `<clean natural ambience softly layered at -24 to -30 dB, or Mute all>`
- **Ducking & Breathing**: `~ -16 to -22 dB under VO, gentle swells on intro/pauses/HF-END outro, smooth fade-out`
- **Remaining Gemini Pro Web Quota / Estimated Usage**: `<reported balance / e.g., 1 track + 1 reroll>`
- **Exhaustion Fallback / ChatCut Cloud Credits**: `ChatCut Desktop built-in BGM matching chosen Music Style | 0 ChatCut cloud credits`

## 7. Media Copy Manifest (Anti-Offline Path Lock)

After approval, **COPY (never move) ONLY `YES` items** into `<project-folder>/` and import strictly from workspace paths.

| Asset Type | Original Source Path | Used? | True Orientation / Composition / Stability / Slow-Mo / Color Audit | Target Workspace Copy Path | Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Script | `<chat inline / path>` | YES | `Verbatim UTF-8 Lock` | `01_script/script.md` | Save / Copy |
| Voiceover | `<path/vo.mp3>` | YES | - | `02_voiceover/vo.mp3` | Copy |
| BGM | `<Gemini Web drop after approval / user path>` | YES | `Lyria 3 Pro Web Handoff` | `04_audio_bgm/ai-bgm.mp3` | Copy on Drop |
| Video Clip | `<path/drone_pool.mp4>` | YES | `9:16 Native / A / 60fps (5s->10s Long Take) / D-Log (灰片)` | `03_footage/drone_pool.mp4` | Copy + Full-Clip Native-Aspect Grade |
| Video Clip | `<path/wide_01.mp4>` | YES | `16:9 (Vertical Triptych Top) / A / Smooth / Rec.709` | `03_footage/wide_01.mp4` | Copy + Full-Clip Grade (V1a Panel) |
| Video Clip | `<path/wide_02.mp4>` | YES | `16:9 (Vertical Triptych Mid) / A / Smooth / Rec.709` | `03_footage/wide_02.mp4` | Copy + Full-Clip Grade (V1b Panel) |
| Video Clip | `<path/wide_03.mp4>` | YES | `16:9 (Vertical Triptych Bot) / A / Smooth / Rec.709` | `03_footage/wide_03.mp4` | Copy + Full-Clip Grade (V1c Panel) |
| Video Clip | `<path/messy_lobby.mp4>` | NO | `16:9 1080p / C / Cluttered / Rejected` | `-` | Skip Copy |

## 8. Script vs. Hotel Docs Fact Check & Verbatim Text Lock

- **Fact / Typo Discrepancies Flagged for User Decision**: `<list any mismatch between user script and hotel docs, or write "None detected" - NEVER silently rewrite user wording>`
- **Verbatim Guarantee**: `All ChatCut captions and all HyperFrames text strings will be copied 100% character-for-character from the user-confirmed 01_script/ and Section 10 copy table, then audited with 0 character diff before delivery.`

## 9. Shot-by-Shot Storyboard (Zero-Stretch + Animated Multi-Panel + Full-Length V1 Soft Trim + Decoupled V3 Alpha + `HF-END`)

| Shot | Timecode | Scale / Layout | Exact Verbatim Script Line(s) Covered | Inspected Visual Match | V1 Full-Length Clip(s) + Motion / Reframe + ChatCut Soft In/Out | Color Action (Full-Clip 灰片 / Match) | V2 / V3 Decoupled HyperFrames (Alpha) | Transition & Audio |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | 00:00-00:09.0 | Wide (Long Take) | "Sentence 1... Sentence 2..." *(2 sentences, 1 continuous shot)* | Golden-hour drone glide across resort & infinity pool | `drone_pool.mp4 (9:16 Native; Full clip; ChatCut V1 trim 00:01-00:05.5 @ 0.5x)` | Full-clip D-Log -> Chosen Look | `V3 HF-01: Opener (Alpha)` | Per chosen Video Style |
| 02 | 00:09.0-00:15.5 | 3-Panel Vertical Triptych (Animated) | "Sentence 3..." *(3 cohesive 16:9 shots stacked in 9:16)* | Ocean view + infinity pool + terrace dining (3 wide bands) | `V1a/V1b/V1c: wide_01/02/03.mp4 (Full clips, scaleX=scaleY; 0.18s staggered ease-out slide + 3% slow drift)` | Tightly matched WB/exp across all 3 panels | `V3 HF-SPLIT-01: 1px Hairline Dividers (Alpha)` | Silky staggered reveal -> soft dissolve |
| END | `<tail 4.5s>` | Hero / Card | *(no VO / breathing room)* | Final hero view or custom end-card | `<full-length native-aspect finale clip on V1, or empty V1 for V2 card>` | Matched final anchor | **`V3 Alpha / V2 Card HF-END`** | Smooth dissolve + BGM swell & fade-out |

## 10. Fresh Decoupled HyperFrames Asset List (100% Standalone Alpha + Verbatim Copy + Mandatory `HF-END`)

| Asset ID | Track & Format (ZERO Baked Footage) | Duration | Exact Verbatim On-Screen Copy (Character-for-Character) | Motion Design (Per Chosen Motion Style) | Output Path |
| :--- | :--- | :--- | :--- | :--- | :--- |
| HF-01 | `V3 Standalone Alpha (.mov ProRes 4444)` | 4.0s | Exact verbatim hotel name + eyebrow copy | `<Matches chosen Motion Style; background: transparent>` | `05_work/hyperframes-assets/hf-01.mov` |
| HF-SPLIT-01 | `V3 Standalone Alpha (.mov ProRes 4444)` | 6.5s | *(hairline dividers / optional micro-label)* | `1px hairline dividers draw in synced to 3-panel staggered settle; 0 baked V1` | `05_work/hyperframes-assets/hf-split-01.mov` |
| **HF-END** | **`V3 Standalone Alpha / V2 Full Card`** | **4.5s** | **Exact verbatim closing lockup / quote / CTA** | **<User-chosen unique ending choreography; 0 baked V1 footage>** | **`05_work/hyperframes-assets/hf-end.mov`** |

## 11. Approval Gate

- **Confirm every character in Section 8, Section 9, and Section 10 copy tables matches your exact script/wording (0 typos).**
- **Confirm Video Style, Motion Style, unique `HF-END`, and Music Style match your choices for THIS video.**
- Confirm **ZERO aspect-ratio stretching (native DAR + uniform scale only)**, **silky animated 2/3-panel cross-orientation layouts** (if used), **100% full-length non-destructive V1 clips (zero physical trimming)**, and **strictly decoupled V3 transparent alpha overlays (zero baked footage)**.
- Confirm slow-motion long-take pacing (1 shot per 1-2 matching sentences), clean shots, shake triage, and unified color grading (including all `灰片` restorations).
- Confirm BGM plan (Gemini Web Lyria 3 Pro prompt handoff or fallback) and Media Copy Manifest (only USED assets copied; workspace paths locked).
- Reply **Proceed** (or approve `/plan`) to begin selective copying, full-clip native-aspect footage processing, Lyria 3 Pro prompt delivery, standalone alpha HyperFrames rendering, and creating the brand-new ChatCut project.
