# Hotel Video Style Playbook (Video, Motion, Cross-Orientation Collage, Ending & Music Reference)

All creative styles (Video Style, Motion Style, Unique Ending Motion `HF-END`, and Music Style) MUST be asked directly to the user in Phase 3 (`/grill-me`) for EVERY video. NEVER force a single style across all videos.

Use this playbook to present clear, high-taste options during `/grill-me` and execute whichever direction the user selects (including the full Ultra-Luxury craft bar whenever the user picks Ultra-Luxury).

---

## 1. Motion Graphics & Caption Style Menu (动效风格选项库)

ALWAYS ask the user which motion style they want for THIS video (offer 3-4 options + Custom). Regardless of style, enforce **TWO ABSOLUTE TECHNICAL LAWS**:
1. **100% Verbatim Character Lock**: Zero typos, zero missing glyphs, zero paraphrasing of `01_script/`.
2. **Strict Standalone Transparent Alpha Track (动效绝对分离，严禁合成进底片)**:
   - NEVER embed V1 video footage (`<video>` / clip frames) inside a HyperFrames overlay export, and NEVER composite/burn motion graphics onto V1 clips via `ffmpeg overlay`!
   - Every overlay that sits above footage (including animated multi-panel hairline dividers, gallery borders, and labels) MUST be authored on a `background: transparent` canvas matching the exact project aspect ratio (`1080x1920` for 9:16 or `1920x1080` for 16:9) and rendered as a **standalone alpha-channel asset** (ProRes 4444 `.mov` with `yuva444p10le`, or ChatCut-verified alpha format) placed strictly on **Track V3** in ChatCut Desktop.
   - If you need to check legibility against footage before export, composite a temporary screenshot ONLY inside `05_work/_inspect/` - NEVER export a flattened footage+motion file as the timeline asset. Replacing or trimming ANY V1 clip in ChatCut MUST leave all V3 motion graphics 100% untouched.

### Option A: Ultra-Luxury Editorial (顶奢宣传片极简高级风)
- **Benchmark**: Aman, Four Seasons, Bulgari, Rosewood, Architectural Digest.
- **Typography & Palette**: Light/regular high-contrast serif (`Noto Serif SC` / `Source Han Serif SC` / `Songti SC`, weight `300-500`) + wide-tracked light sans eyebrow (`0.18em-0.35em`); warm ivory (`#F7F4EE`), matte obsidian (`#171614`), subtle champagne gold (`#C5AE88`) hairlines harmonized to film grade; whisper-soft feathered gradient scrim instead of solid boxes.
- **Choreography**: Weighted cinematic deceleration ONLY (`cubic-bezier(0.22, 1, 0.36, 1)` / `power3.out`), `0.85s-1.40s` entrances, `1px` hairline draws, baseline clip-mask reveals, subtle tracking settle, feathered `0.60s-0.95s` exits. Restrained `3-5` moments incl. `HF-END`.
- **Hard Bans (when Option A is chosen)**: NO bounce/elastic/overshoot, NO 3D flips/glitches/neon/heavy strokes, NO clunky opaque pills, NO yellow meme captions.
- **Captions**: Understated ivory editorial sans/serif, clean bottom safe zone.

### Option B: Warm Lifestyle & Resort Magazine (轻奢度假种草 / 杂志风)
- **Feel**: Airy, inviting, Xiaohongshu / boutique travel magazine polish.
- **Typography & Layout**: Clean modern sans or soft serif headers, subtle translucent glassmorphic/frosted pill tags or delicate rounded hairline cards for room size, distance, and perks; warm neutral palette.
- **Choreography**: Smooth crisp eases (`0.5s-0.9s`), gentle slide-fade reveals, clean icon/pin micro-accents for landmark & perk callouts.
- **Captions**: Clean bright modern sans with subtle soft shadow and optional gentle keyword highlight.

### Option C: High-Conversion Talking-Head / Guide (高转化探店 / 口播攻略风)
- **Feel**: Crisp, high-clarity, retention-friendly commercial hospitality showcase (still clean and tasteful, never messy).
- **Typography & Layout**: Legible medium/semibold sans-serif, structured highlight callouts (bullet perks, room specs, package highlights, pros/tips cards), clear visual hierarchy for mobile 9:16 viewing.
- **Choreography**: Snappy smooth eases (`0.35s-0.65s`), clean kinetic emphasis on key selling points, well-timed visual anchors matching voiceover beats.
- **Captions**: Clear readable mobile-first captions with clean accent highlight on key phrases.

### Option D: Oriental Zen / Heritage Cultural (东方禅意 / 文化隐世风)
- **Feel**: Poetic gallery exhibition aesthetic for courtyard, hot spring, mountain, and heritage properties.
- **Typography & Layout**: Refined vertical or asymmetric serif typography, subtle geometric seal/ink-line accents, generous negative space, parchment/stone/ink palette.
- **Choreography**: Slow ink-veil fades, vertical hairline draws, gentle floating mask reveals (`0.9s-1.5s`).
- **Captions**: Quiet, delicate serif or light sans captions with wide breathing room.

### Option E: Custom (自定义动效风格)
- Follow the user's exact visual reference, brand manual, typography, motion energy, and caption styling.

### Mandatory Unique Ending Motion (`HF-END`: Every Video Different, ALWAYS Ask User)
EVERY video MUST finish with a dedicated bespoke closing motion (`3.5s-6.0s`, or user-specified duration) kept strictly separate from V1 footage (transparent alpha on V3 when overlaying final shot, OR standalone full-frame card on V2 with zero baked V1 footage). **NEVER repeat the same ending twice** and **ALWAYS ask the user directly in Phase 3** (offer 3 fresh rotated options matched to the chosen Motion/Video Style + Custom):
1. **Architectural Hairline Aperture (建筑画框收束落版)**: Thin frame/corner lines draw in gently around hotel name & coordinates over fading final shot.
2. **Silk / Matte Veil Dissolve (丝幕/哑光渐融落版)**: Soft translucent veil deepens over final slow shot as brand lockup lifts from a hairline mask.
3. **Textured Signature End-Card (典藏质感全屏落版)**: Dissolves to a full-frame textured card (warm ivory, obsidian, or brand color) with logo, title, and location/CTA.
4. **Split-Horizon Reveal (地平线分屏字效落版)**: A sleek `1px` line sweeps across center; tagline rises above while hotel name & details glide beneath.
5. **Subtle Light-Sweep Lockup (微光掠影字标落版)**: Soft single-pass light sheen glides across the brand logo or display title on a clean dark/moody frame.
6. **Vertical Oriental Seal Layout (竖排东方印记落版)**: Asymmetric vertical title paired with subtle geometric seal/coordinate and clean English signature.
7. **Aerial Pull-Back Transparent Lockup (航拍缓拉透明印记)**: Minimal airy transparent typography centered over soaring slow-motion finale shot.
8. **Quote -> Brand Cross-Morph (金句化入品牌落版)**: Closing line fades in, holds briefly, and dissolves seamlessly into the official hotel title & CTA/location.
9. **Clean Perk / Booking Summary Closing Card (卖点总结与预约落版)**: Structured minimalist closing card summarizing 2-3 core perks + official hotel name/location (great for Option B/C).

---

## 2. Video & Editing Style Menu (视频风格与剪辑节奏选项库)

ALWAYS ask the user which Video Style they want for THIS video (offer 3-4 options + Custom).
**Universal Long-Take & Slow-Motion Rule**: Unless the user explicitly requests rapid montage cutting, NEVER chop a single sentence into multiple frantic cuts. Holding **1 smooth slow-motion shot for 1 full sentence** or **1 continuous long take spanning 2 consecutive sentences (6s-12s+)** is encouraged whenever the clip stays steady and visually matches all covered lines.

1. **Ultra-Luxury Brand Film (顶奢品牌宣传片风)**
   - Unhurried slow-motion shots and continuous long takes (`4s-12s+`, comfortably holding 1-2 full sentences per shot), architectural symmetry & golden/blue-hour light priority, `Wide -> Medium -> Detail -> Hero` progression, **clean hard cuts or soft `0.4s-0.8s` cross-dissolves ONLY** (ban flashy wipes/spins/zooms).
2. **Lifestyle Resort Showcase / Xiaohongshu Vibe (质感度假种草 / 氛围旅拍风)**
   - Relaxed `3.5s-8s` smooth slow-motion shots (1 shot per 1-2 sentences where fitting), sunlit lifestyle & sensory details (pool, breakfast, view, linen), clean cuts + occasional soft dissolves.
3. **Crisp Room Tour / High-Retention Commercial (节奏明快探店 / 高转化商业风)**
   - Clear beat-by-beat spatial walkthrough (`exterior -> lobby -> suite -> bath -> dining -> view`), still avoiding choppy mid-sentence cuts (1 steady slow-motion B-roll clip per selling-point sentence, or longer smooth room-glide takes across 1-2 sentences, paired with `1.0x` host/talking-head if used), crisp clean cuts.
4. **Cinematic Storytelling / Emotional Mood Film (电影叙事 / 情绪短片风)**
   - Poetic slow-motion long takes (`5s-12s+`) with deliberate breathing pauses without voiceover, atmospheric lighting & tactile close-ups, gentle fades and soft filmic dissolves, strong music-led emotional arc.
5. **Custom (自定义视频风格)**
   - User defines target pacing, shot rhythm, long-take preference, camera movement exceptions, and transition style.

---

## 2B. Silky Animated Cross-Orientation Multi-Panel Layouts (跨方向高级分屏拼贴动效设计规范)

Whenever a **Landscape (`16:9`)** video needs **Portrait (`9:16`)** footage, OR a **Portrait (`9:16`)** video needs **Landscape (`16:9`)** footage, NEVER stretch any clip! Instead, turn cross-orientation moments into intentional, high-craft visual highlights:

### Layout Archetypes (Strictly Uniform Scaling `scaleX == scaleY` Inside Every Slot)
1. **Horizontal Triptych for 16:9 Canvas (横屏三竖格画廊拼贴 - 3 Portrait Clips Side-by-Side)**:
   - Divide `1920x1080` into 3 balanced vertical gallery panels (`~628px` wide each with refined `12px-18px` warm ivory/matte obsidian gutters, OR full-bleed `640px` panels separated by razor-thin `1px` champagne/ivory hairlines).
   - Ideal for grouping 3 cohesive vertical hotel moments in one beat (e.g., Dining / Tea / Bath details, or 3 room angles, or Exterior / Lobby / Suite progression).
   - Also supports **2-Panel Diptych** (`2` portrait clips side-by-side framed over a subtle clean gallery mat or soft ambient blur) when only 2 portrait clips exist.
2. **Vertical Filmstrip Triptych for 9:16 Canvas (竖屏三横格电影感拼贴 - 3 Landscape Clips Stacked Vertically)**:
   - Divide `1080x1920` into 3 cinematic horizontal letterbox bands stacked top-to-bottom (`~628px` tall each with `12px-18px` gutters, OR full-bleed `640px` bands separated by `1px` hairlines), keeping safe clearance for top/bottom platform UI and subtitles.
   - Ideal for turning 3 scenic wide landscape clips (e.g., Drone panorama + Pool horizon + Sunset terrace) into a magazine-grade vertical triptych!
   - Also supports **2-Panel Split** (top/bottom dual 16:9 filmstrips with generous editorial negative space or subtle micro-typography between bands) when only 2 landscape clips exist.

### Silky High-End Motion Choreography (让分屏丝滑、高级、不生硬)
NEVER drop 3 static clips abruptly onto screen at once! Choreograph every multi-panel beat with smooth, restrained motion harmonized to the user's chosen Video & Motion Style:
1. **Staggered Silk Entrance (`0.14s-0.24s` Stagger, `0.75s-1.15s` Ease-Out)**:
   - Panels glide in sequentially (Left -> Center -> Right for horizontal triptych; Top -> Middle -> Bottom or alternating gentle left/right glide for vertical triptych) using silky deceleration (`cubic-bezier(0.22, 1, 0.36, 1)` / smooth ease-out) paired with soft `0 -> 100%` opacity fade or clean mask reveal.
   - **Zero bounce, zero elastic overshoot, zero harsh strobe cuts.**
2. **Living Slow Drift During Hold**:
   - Each panel runs smooth slow-motion footage AND adds a whisper-subtle continuous Ken Burns drift (`1.00x -> 1.04x` slow push or slight opposing parallax pan across the 3 panels) so the whole triptych breathes like a cinema exhibition.
3. **Decoupled V3 HyperFrames Architectural Frame / Divider Accent**:
   - Render the thin `1px` hairline dividers (which smoothly draw in right as the panels settle), subtle corner frame ticks, soft edge vignette, or minimal verbatim micro-labels as a **standalone transparent-alpha V3 HyperFrames file** (`hf-split-xx.mov`), NEVER baked into the video clips!
4. **Unified Color & Smooth Exit**:
   - Tightly match exposure, white balance, and color temperature across all 2-3 clips inside the same collage so they look shot together.
   - Exit with a cohesive soft cross-dissolve (`0.5s-0.8s`) or synchronized staggered curtain/fade-out into the next full-frame shot.
5. **Non-Destructive ChatCut Track Architecture**:
   - Stack the 2-3 full-length native-aspect clips independently on adjacent ChatCut tracks (`V1a / V1b / V1c`) with uniform scale + clean rectangular mask/crop + smooth position/scale/opacity keyframes, topped by the decoupled V3 alpha divider overlay - so the user can swap, trim, or reframe ANY single panel inside ChatCut without losing the other panels or the V3 divider motion!

---

## 3. Music & Soundscape Style Menu (音乐风格选项库)

ALWAYS ask the user which Music Style they want for THIS video (offer 3-4 options + Custom) before generating AI music or selecting ChatCut fallback BGM:

1. **Ultra-Luxury Atmospheric Sanctuary (顶奢静谧氛围感)**
   - Minimalist felt piano, warm sustained cello/chamber strings pad, airy hall reverb (`60-78 BPM`, deeply atmospheric, spacious mid-range for VO).
2. **Modern Neoclassical / Urban Chic (现代新古典 / 都市奢华感)**
   - Contemporary chamber strings, velvety Rhodes/analog pad, understated refined pulse (`68-86 BPM`, cultured, sleek, composed).
3. **Zen / Courtyard / Hot Spring Ambient (禅意东方 / 山居隐世氛围)**
   - Spacious ambient soundscape, subtle organic textures (sparse guzheng/xiao/soft wood resonance, never kitschy), tranquil meditative warmth (`55-72 BPM`).
4. **Warm Coastal / Chill Resort Groove (松弛海岛 / 轻快度假律动)**
   - Organic downtempo chillout, warm acoustic guitar/Rhodes, gentle breezy soft percussion or sunset electric guitar swells (`75-95 BPM`, effortless holiday vibe).
5. **Upbeat Modern Lifestyle / Crisp Commercial (轻快现代 / 明快种草节奏)**
   - Tasteful modern pop-instrumental, clean crisp light beat, bright warm synths/plucks (`95-115 BPM`, energetic yet polished for fast-paced tours/promos).
6. **Custom (自定义音乐风格)**
   - User names exact reference mood, genre, instruments, BPM, or drops their own BGM file.

### AI Music Prompt Formula (Lyria 3 / Lyria 3 Pro)
Tailor every prompt to the **user's chosen Music Style** with all 6 elements:
1. **Chosen Genre & Vibe**: Exact direction selected by the user.
2. **Instruments & Texture**: Specific timbres and spatial reverb matching that direction.
3. **Tempo & Emotional Arc**: Exact BPM and `[intro -> main body -> HF-END closing swell & resolve]` curve.
4. **Voiceover Clarity**: Clean mid-range space so spoken narration remains effortlessly intelligible.
5. **Exact Duration**: Match full timeline runtime including `HF-END` (`+ 2s` for natural tail fade).
6. **Negative Exclusions**: Strictly instrumental (no competing vocals/lyrics unless user asks) + exclude unwanted jarring/off-style sounds.

### Mixing & Soundscape Rules
- **Ambient Texture**: Per user's choice, either blend subtle clean natural hotel ambience (`-24 dB to -30 dB` with soft fades) or mute raw footage audio (always mute stretched slow-motion raw audio).
- **Ducking & Swells**: Tuck BGM smoothly beneath A1 voiceover (`~ -16 dB to -22 dB`), gently lift (`+3 dB to +6 dB`) during intro, breathing pauses, and `HF-END` closing motion, finishing with a clean natural fade-out.
