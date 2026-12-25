# Changelog

All notable updates to the `video-production` Hotel Video Skill are documented in this file.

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
