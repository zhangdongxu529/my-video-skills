# Hotel Video Discovery Interview Checklist & Fallback Types

Use during Phase 2 (fallback only) and Phase 3 (`/grill-me` Discovery Interview). Ask **one question at a time** (ALWAYS calling `ask_question` with 2-4 choices when available in Antigravity), putting `(Recommended)` first.

**MANDATORY NEVER-SKIP RULE**: Items **2 (Video Style)**, **3 (Motion Style)**, **4 (Unique Ending Motion `HF-END`)**, and **5 (Music Style)** MUST ALWAYS be asked directly to the user for EVERY video (unless already specified in the current chat). Never skip them based on memory or past videos.

### 1. Hero Selling Points
- Present verified highlights from `*酒店详情介绍以及卖点*` (enriched by other workspace hotel docs). Ask which **1 to 3 hero selling points** to prioritize and any mandatory on-screen facts.

### 2. `[ALWAYS ASK]` Video Style & Editing Pacing (视频风格)
- Directly ask what overall **Video Style (视频风格)** the user wants for THIS video (from `references/luxury-aesthetic-guide.md` Section 2; note that smooth slow-motion long takes covering 1-2 sentences per shot are supported by default without forced choppy cuts):
  1. **Ultra-Luxury Brand Film (顶奢品牌宣传片风)** - Unhurried slow-motion & continuous long takes (`4s-12s+`, 1-2 sentences per shot), clean cuts/soft dissolves, maximum architectural elegance (Recommended for flagship/luxury properties)
  2. **Lifestyle Resort Showcase (质感度假种草风)** - Relaxed `3.5s-8s` smooth slow-motion shots (1 shot per 1-2 sentences where fitting), sunlit lifestyle & sensory pacing
  3. **Crisp Room Tour / Commercial (明快探店高转化风)** - Clear room-by-room selling-point rhythm (1 steady slow-motion shot per sentence or continuous glide across 1-2 sentences, no choppy mid-sentence cuts)
  4. **Cinematic Emotional Mood Film (电影感氛围叙事风)** - Poetic slow-motion long takes (`5s-12s+`) with music breathing pauses and atmospheric visual flow
  5. **Other / Custom (自定义视频风格)** - User specifies exact reference vibe, pacing, or transitions

### 3. `[ALWAYS ASK]` Motion Graphics & Caption Style (动效与字幕风格)
- Directly ask what **Motion & Caption Style (动效风格)** the user wants for THIS video (from `references/luxury-aesthetic-guide.md` Section 1):
  1. **Ultra-Luxury Editorial (顶奢极简高级动效)** - Refined serif + wide-tracked sans, 1px hairline draws, silky slow masks, restrained 3-5 moments, subtle ivory captions
  2. **Warm Lifestyle Magazine (轻奢度假杂志动效)** - Frosted/hairline perk tags, clean airy transitions, crisp readable modern captions
  3. **High-Conversion Showcase (高转化探店信息动效)** - Clear structured perk/spec callouts, snappy smooth kinetic highlights, mobile-clear highlighted captions
  4. **Oriental Zen / Heritage (东方禅意雅致动效)** - Vertical/asymmetric serif, subtle seal/ink accents, quiet poetic reveals
  5. **Other / Custom (自定义动效风格)** - User describes exact look, motion density, and caption style
- Note: Regardless of style, ALL subtitles and motion text remain **100% character-for-character verbatim** to the user's script (zero typos), and all overlay graphics render as **standalone transparent-alpha V3 assets** (never baked into V1 footage).

### 4. `[ALWAYS ASK]` Unique Bespoke Ending Motion (`HF-END` 片尾专属动效 - Different Every Video)
- **HARD RULE**: NEVER skip this question and NEVER repeat/reuse any previous video's ending.
- Directly ask what **THIS video's unique closing motion** should look like, presenting **3 fresh distinct concepts** rotated from `references/luxury-aesthetic-guide.md` Section 1 (matched to the user's chosen Video & Motion Style) **+ Other / Custom**.
- Briefly confirm closing details: exact verbatim copy/tagline/CTA, optional logo file, transparent overlay vs. full-frame end-card, and target duration (`3.5s-6.0s`).

### 5. `[ALWAYS ASK]` Music Style, Ambient Sound & Gemini Web BGM Handoff (音乐风格)
- Directly ask what **Music Style (音乐风格)** the user wants for THIS video (from `references/luxury-aesthetic-guide.md` Section 3):
  1. **Ultra-Luxury Atmospheric Sanctuary (顶奢静谧氛围感)** - Felt piano, warm cello pad, spacious reverb (`60-78 BPM`)
  2. **Modern Neoclassical / Urban Chic (现代新古典都市感)** - Chamber strings, velvety Rhodes/pad, refined pulse (`68-86 BPM`)
  3. **Zen / Courtyard / Hot Spring Ambient (禅意东方隐世氛围)** - Spacious tranquil ambient soundscape (`55-72 BPM`)
  4. **Warm Coastal / Chill Resort Groove (松弛度假轻律动)** - Organic downtempo, warm guitar/Rhodes (`75-95 BPM`)
  5. **Upbeat Modern Lifestyle / Crisp Commercial (轻快明朗种草节奏)** - Polished modern instrumental groove (`95-115 BPM`)
  6. **Other / Custom (自定义音乐风格或自带音乐文件)**
- Also confirm concisely (one question at a time if unresolved; **NEVER check or ask about `gemini-api` CLI**):
  - **Ambient sound**: Subtle clean natural hotel ambience (`-24 to -30 dB`) vs. mute all raw footage audio.
  - **BGM sourcing & Gemini Pro Quota Gate**:
    1. **Gemini Web Lyria 3 Pro Prompt Handoff (Recommended, 0 extra API fee)** - Agent outputs a complete tailored Lyria 3 Pro English prompt after `/plan` approval; user generates in Gemini Web using Gemini Pro membership and drops the `.mp3`/`.wav` file into chat; agent copies it into `04_audio_bgm/`.
    2. **User supplies existing BGM file** (drop in chat or `04_audio_bgm/`).
    3. **ChatCut Desktop built-in BGM** matching the chosen Music Style (0 cloud credits).
  - When Option 1 (Gemini Web Lyria 3 Pro) is selected, **ALWAYS ask remaining Gemini Pro web AI music quota**, state estimated usage (e.g., 1 full track + 1 reroll), and confirm ChatCut Desktop BGM fallback matching the chosen Music Style if quota is exhausted.

### 6. Unified Color Grading Style & Log ("灰片") Check
- Pick **one unified color look** (all Log/flat "灰片" clips restored first, then matched across every shot):
  1. **Warm Editorial Resort (温暖通透度假感)** (Recommended for most resorts/courtyard hotels)
  2. **Clean Bright Luxury (通透高级白金感)** (modern city luxury & white minimalist spaces)
  3. **Cinematic Moody Film (电影感胶片质感)** (art/boutique/night-view hotels)
  4. **Natural True-to-Life (自然还原通透)**
  5. **Custom / Specific `.cube` LUT**
- Briefly ask if footage contains mixed cameras or **Log / HLG / D-Log / S-Log ("灰片")** clips.

### 7. Slow-Motion, Long-Take & Shake Handling Standard
- Confirm default **smooth slow camera movement + long-take friendly splicing** (1 smooth shot can hold 1 full sentence or span 2 matching consecutive sentences without forced mid-sentence cuts; note any exceptions like talking-head at 1.0x) + **3-tier shake salvage with 100% full-length files preserved** (soft-trim steady windows on ChatCut V1; full-clip stabilize fixable shake and verify; reject ONLY unsalvageable or still-shaky clips).

### 8. Format, Cross-Orientation Design, Script, Voiceover & Missing-Shot Policy (Ask only if unspecified)
- Aspect ratio (`9:16` vs. `16:9`) & fps (`30fps` Recommended vs. `60fps`).
- **Cross-orientation clip handling (NEVER stretch!)**: Prefer same-orientation clips; when cross-orientation clips (e.g., 16:9 in 9:16 or 9:16 in 16:9) are included, confirm preferred design:
  1. **Silky Animated 2/3-Panel Collage (高级分屏拼贴动效：横屏三竖格 / 竖屏三横格 + 交错丝滑入场与细线边框)** (Recommended when 2-3 cohesive cross-orientation clips exist; each clip stays independently editable on ChatCut tracks)
  2. **Uniform Scale-to-Fill Crop (等比放大裁切填满，无黑边无拉伸)** (for single high-res 4K/cleanly croppable clip)
  3. **Blurred-Background Fit (等比居中 + 模糊背景底衬，保留完整画面)**
  4. **Strict Same-Orientation Only (仅用同方向素材，缺片直接暂停补素材)**
- Chat-direct drop for script, voiceover, and candidate clips (only USED clips copied to `03_footage/` after approval; workspace paths locked anti-offline).
- Standalone audio (Recommended) vs. embedded VO; silence trimming preference.
- Missing-shot policy: **Proactively pause and ask the user to drop missing clips into chat before finalizing `/plan`** (Recommended) vs. HyperFrames card / AI B-roll.

---

## Fallback Video Types (ONLY if no `*视频类型分类*` file exists)
1. **Hotel Highlight / Selling-Point Showcase (酒店卖点种草 / 亮点展示)**
2. **Room & Facility Tour (房型与公区探店)**
3. **Talking-Head Recommendation (口播推荐 / 攻略避坑)**
4. **Cinematic Brand / Vibe Film (品牌氛围感短片)**
5. **Custom (自定义类型)**
