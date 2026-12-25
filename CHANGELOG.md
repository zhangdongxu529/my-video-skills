# Changelog

All notable updates to the `video-production` Hotel Video Skill are documented in this file.

## [1.2.0] - 2026-12-24

### Added
- **Silky Animated Cross-Orientation Multi-Panel Collages**:
  - Supports **3 portrait clips arranged horizontally side-by-side** (or 2-panel diptych) inside a `16:9` landscape canvas, and **3 landscape clips stacked vertically** (or 2-panel cinema filmstrip) inside a `9:16` portrait canvas.
  - Adds high-craft motion choreography: staggered ease-out slide/fade entrances (`0.14s-0.24s` stagger, zero bounce), gentle continuous Ken Burns slow drift (`1.00x -> 1.04x`), cohesive color matching across paired panels, and decoupled `1px` hairline divider / gallery border overlays on independent transparent alpha Track V3.
  - Keeps every panel clip non-destructively editable on stacked ChatCut tracks (`V1a/V1b/V1c`) with uniform scaling (`scaleX == scaleY`).

## [1.1.0] - 2026-12-24

### Added
- **Zero Aspect-Ratio Stretching Law**: Strictly bans stretching landscape (16:9) into portrait (9:16) or vice versa (`scaleX != scaleY` / forced `ffmpeg` target WxH scaling).
- **True Rotated Orientation Detection**: Inspects smartphone `rotation` side_data alongside `width`/`height`/`SAR`/`DAR` via `ffprobe` to accurately classify portrait vs. landscape clips.
- **Native-Aspect Non-Destructive Processing + Uniform ChatCut Scaling**: `ffmpeg` exports preserve exact original display aspect ratio with square pixels (`setsar=1`); cross-orientation clips use uniform scaling (`scaleX == scaleY`).

## [1.0.0] - 2026-12-24

### Added
- **Four-Style Fresh Interview (`[ALWAYS ASK]`)**: Every video asks fresh for Video Style, Motion & Caption Style, unique bespoke ending `HF-END`, and Music Style without hardcoded defaults.
- **Zero Physical Trimming (`Full-Length Always`)**: Strictly bans `ffmpeg` `-ss`/`-t`/`-to`/`trim` cutting; all clips retain 100% original length for non-destructive ChatCut V1 handle trimming.
- **Strict Track Decoupling (`Zero Baked-In Overlays`)**: All HyperFrames overlays render as standalone transparent-alpha assets placed independently on Track V3 (`ffprobe` verified), preventing motion loss when editing V1 footage.
- **Long-Take Friendly Slow-Motion**: Supports 1 shot per 1-2 matching sentences (6s-12s+ smooth slow-motion long takes) without forced mid-sentence chopping, paired with 3-tier shake triage.
- **100% Verbatim Character Lock**: Forces exact character-for-character alignment across ChatCut captions and HyperFrames graphics with mandatory zero-diff audit before delivery.
- **Log / Flat ("灰片") Restoration & Unified Grading**: Two-stage Rec.709 restoration and shot-to-shot color unification with contact-sheet visual QA.
- **Gemini Web Lyria 3 Pro BGM Handoff**: Uses zero-API-fee web prompt handoff (no `gemini-api` CLI dependency) with quota gate and ChatCut Desktop built-in BGM fallback.
- **Anti-Offline Workspace Copy & Scoped Memory**: Selective copy of USED assets only, workspace-path-only imports, brand-new empty ChatCut project per video, and single-hotel memory isolation.
