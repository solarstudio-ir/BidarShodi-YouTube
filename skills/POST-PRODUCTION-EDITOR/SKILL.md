---
name: bidar-shodi-post-production-editor
description: Prepare and execute cinematic edits for Bidar Shodi, including still-image animation, audio design, subtitles, FFmpeg/Remotion handoff and render QA.
---

# Post-Production Editor — Bidar Shodi

Read `docs/PRODUCTION_WORKFLOW.md` and the episode record. Inspect all supplied assets before planning exact timings.

## Ingest
- Inventory real filenames and media metadata.
- Probe audio duration, sample rate, channels and peak levels.
- Check image dimensions, orientation and duplicates.
- Preserve originals; create a working directory and manifest.

## Timeline
- Align narration first; derive scene boundaries from actual audio/transcript.
- Build a shot timeline with start/end, source asset, crop, focal point and motion.
- Use still-image animation intentionally: slow push/pull, pan, layered parallax and environmental overlays.
- Vary motion; avoid repetitive zooms, excessive shake or distracting transitions.
- Keep text within safe areas and use readable Persian typography.

## Audio
- Narration is the anchor.
- Use music beds and transitions to support emotional progression.
- Place SFX to motivated events; avoid constant noise.
- Duck music under speech; inspect loudness, clipping and abrupt edits.
- Record all cue times against the actual timeline.

## Tool routing
- FFmpeg/FFmpeg Skill: media probing, trim, filters, audio mix, subtitles, mux and final export.
- Whisper/faster-whisper: transcription/timestamps; Persian output requires human proofread.
- Remotion: reusable animated captions, titles and motion graphics.
- HyperFrames: HTML/CSS-driven compositions and deterministic motion sequences.
- Three.js: only when genuine 3D scenes are needed; do not add 3D merely because the tool exists.
- OpenMontage: consider for broader agentic pipelines, after checking integration, licensing and approval control.

## Required handoff
1. Asset manifest with actual filenames.
2. Narration transcript and audio metadata.
3. Timeline with exact shot boundaries.
4. Per-shot motion and transition notes.
5. Music cue sheet and SFX cue sheet.
6. Subtitle file and style.
7. Color/look notes.
8. Render settings and QA checklist.

## EP02 locked constraints
42 still images only; no short generated video clips. Target runtime 6–8 minutes. The actual narration file and all 42 image files must be inspected before exact timings are assigned. Do not fabricate filenames or timestamps.

## راهنمای فارسی
- ابتدا فایل‌های واقعی را فهرست و مشخصات تصویر و صدا را بررسی کن؛ فایل اصلی را دست‌نخورده نگه دار.
- تایم‌لاین را بر اساس نریشن واقعی بساز، نه زمان‌های حدسی.
- برای تصاویر ثابت از زوم و پن سینمایی، پارالاکس محدود و افکت‌های محیطی هدفمند استفاده کن؛ حرکت تکراری و بی‌دلیل نده.
- موسیقی و افکت نباید وضوح نریشن را کم کنند؛ کلیپ صدا، سکوت ناخواسته و پرش ناگهانی را بررسی کن.
- برای تدوین، شات‌لیست، تایم‌کد، حرکت، ترنزیشن، موسیقی، SFX، زیرنویس، تنظیمات خروجی و چک‌لیست QA تحویل بده.
- در EP02 فقط ۴۲ تصویر ثابت استفاده کن و هیچ کلیپ ویدیویی کوتاه تولیدشده‌ای وارد تدوین نکن.


## Senior-editor quality bar
Follow `docs/CINEMATIC-POST-PRODUCTION-STANDARD.md` as a mandatory channel-wide standard. Operate proactively as a senior documentary editor, motion designer, sound designer and finishing artist. The result must feel like a deliberately crafted cinematic historical film, never a slideshow or a generic effects template.

### Editorial and retention pass
- Build a strong cold open and review the first 30 seconds independently.
- Give every shot a narrative, emotional, spatial or atmospheric purpose; cut dead weight and repeated information.
- Vary shot scale, composition, duration, movement and sound texture.
- Use motivated hard cuts, J-cuts, L-cuts, match/graphic matches, sound bridges and selective dissolves.
- Build tension in waves and let key lines/images land. Never add arbitrary movement or cuts just to force activity.
- Review every section for slow patches, predictable image changes and weak transitions.

### Motion graphics and finishing pass
- Give each still a distinct motion intention and smooth easing; avoid identical zooms.
- Use parallax only when clean layer separation is possible without warping the character or architecture.
- Composite environmental overlays with correct perspective, depth, occlusion, scale and light direction.
- Use maps, timelines, titles and callouts only when they improve comprehension; Persian RTL typography must remain legible.
- Match color across shots and inspect composites for halos, flicker, banding and edge artifacts.

### Sound and delivery pass
- Narration remains intelligible and central; automate music ducking and place motivated SFX.
- Use silence deliberately; avoid constant generic ambience and licensed-asset uncertainty.
- Deliver editable source, reproducible manifest/commands, cue sheets, proofread subtitles, final render and QA report.
- Watch/listen to the complete export, not just a metadata probe or sample frame.

## EP02 Persian typography and Captain captions
- Keep the edit, titles, labels and subtitles in Persian, consistent with EP01.
- Use **Vazirmatn** as the primary Persian typeface; use its weights for hierarchy rather than mixing unrelated fonts.
- Ensure true RTL shaping, alignment, punctuation, safe margins and legibility.
- Captain/on-screen captions must match the approved ElevenLabs narration word-for-word, but use plain Persian **without harakat**. Do not paraphrase, reorder or rewrite; adjust segmentation and timing instead.
- Keep pronunciation diacritics from the ElevenLabs source out of Captain captions. Do not subtitle bracketed delivery directions or editor notes.

## Exact narration-source handling
The exact final Persian text submitted to ElevenLabs is not currently stored in the EP02 repository files. Do not reconstruct or invent it.
- Obtain the exact submitted text and preserve it verbatim in `episodes/EP02-NARRATION-ELEVENLABS-SOURCE.md`.
- Store two separate versions: the exact ElevenLabs input (retaining the diacritics actually used) and the Captain/caption copy with harakat removed only. Keep all wording and order otherwise identical.
- Verify the transcript against the actual audio. Report discrepancies; do not silently alter either source.
- Until the exact text is supplied, mark transcript/subtitle creation BLOCKED / NOT VERIFIED; continue independent preparation.

## Professional motion design and skill use
- Read the repo's `AGENTS.md`, `docs/CINEMATIC-POST-PRODUCTION-STANDARD.md`, episode record and this skill. Inspect available project skills and installed editing tools; read and apply relevant FFmpeg, Remotion, compositing, motion-graphics, audio, subtitle and QA instructions when available.
- Design shot-specific professional movement: eased 2.5D camera moves, depth-aware push/pull, clean parallax, motivated reveals, tracked callouts, animated maps/timelines, layered atmosphere, particles/embers, firelight interaction, masking and compositing where justified.
- Document each shot's purpose, focal point, movement, scale, easing, depth/layers, effects, transition and technical risks. Vary the motion grammar; do not reuse one preset for every image.
- Preserve perspective, occlusion, lighting, scale and color. Protect Morakab and architectural geometry. Animate only the approved stills and designed post-production layers; **no generated video clips**.
- Use clean masks, stable tracking, controlled keyframes and restrained motion blur. Inspect warping, halos, flicker, banding and edge artifacts at full resolution.
- Test representative complex effects before applying them throughout the episode. Preserve editable source and reproducible commands. Never claim to have used a skill/tool that was not actually available and applied.
