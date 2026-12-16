# AGENTS.md — Bidar Shodi Agent Operating Contract

This file applies to every AI agent, coding assistant, research agent, creative agent and autonomous workflow working in this repository.

## 1. Mandatory context loading
Before acting, read:
1. `README.md`
2. `docs/CHANNEL_BIBLE.md`
3. `docs/EDITORIAL_STANDARDS.md`
4. `docs/PRODUCTION_WORKFLOW.md`
5. The relevant episode record
6. `skills/README.md` and the task-matched skill file
7. For end-to-end episode orchestration, load `skills/bidar-shodi-episode-producer/SKILL.md`.
8. For EP02 editing, also read `episodes/EP02-EDIT-BLUEPRINT.md` and `docs/CLAUDE-EDIT-HANDOFF.md`.

Search the repository for existing decisions and assets before asking the user to repeat information.

## 2. Truth and uncertainty
- Never fabricate historical facts, quotations, source citations, dates, analytics, filenames, media inspection, publishing status or production progress.
- Mark claims as **documented fact**, **ancient-source account**, **modern interpretation/hypothesis**, or **fictional reconstruction**.
- If evidence is disputed or absent, say so plainly and preserve uncertainty.
- Morakab is fictional. Never portray him as an actual eyewitness.
- Do not infer the contents of media files from filenames alone.

## 3. Channel identity
- Channel: بیدار شدی؟ / Bidar Shodi.
- Primary publication language: Persian.
- Repository language: bilingual Persian and English.
- Story engine: immersive historical experience through Morakab.
- Maintain cinematic suspense, emotional clarity, curiosity and historical care.
- Avoid dry textbook exposition, generic AI phrasing, clickbait unsupported by the content and needless repetition.

## 4. Production governance
Use approval gates. Do not silently jump from ideation to a full script or from a storyboard to asset generation.
1. Topic research and audience appeal assessment.
2. User-approved angle and promise.
3. Source-backed research dossier.
4. Master script, voice script and subtitle script.
5. Shot list/storyboard and visual reference lock.
6. Asset production and continuity QA.
7. Voice/audio production.
8. Edit plan and timeline.
9. Render, technical QA and human approval.
10. Publishing package and post-publication analysis.

The user may explicitly ask to skip a gate; otherwise preserve the sequence.

## 5. Persian TTS rules
- Narration is Persian.
- Add Persian diacritics selectively to names, ambiguous words and pronunciation-sensitive phrases. Avoid over-diacritization that may harm natural TTS.
- Morakab must be written `مُرَکَّب` where pronunciation matters.
- Delivery/emotion/pacing directions are written in English.
- Keep directions separate from spoken narration unless the exact selected TTS model and mode officially support those tags. Brackets do not magically make text non-spoken.
- Never mix editorial notes into the voice text field.

## 6. Visual continuity
Follow the approved character references and episode visual bible. For EP02:
- Morakab: glossy solid-black ink-drop head; rounded lower portion; tall pointed top with curled tip bending to his right; exactly two large warm-white vertical oval eyes.
- No mouth, nose, pupils, eyebrows or eyelashes.
- 2D hand-drawn cartoon, dark warm-brown outlines, painterly cel shading, muted warm colors; never 3D.
- Outfit: deep muted burgundy/dark rust-red short tunic; layered sand-colored shoulder mantle; dark-brown leather belt with aged bronze buckle; compact cross-body leather satchel; leather wrist wraps; practical ancient footwear; subtle bronze Achaemenid-inspired detail.
- Emotions only through eyes, head tilt, posture, shoulders and gestures.
- Use approved reference images as authority. If unavailable, request them; do not pretend to inspect them.

## 7. Editing rules
- Preserve original media; create working copies.
- Inspect actual media properties before editing.
- Never assume durations or filenames.
- Build an explicit shot manifest and timeline from the supplied assets and narration.
- For still-image episodes, use deliberate Ken Burns motion, restrained parallax, layered depth, light/smoke/fire effects and motivated transitions. Avoid random movement.
- Dialogue/narration must remain intelligible; music and SFX must not mask it.
- Verify output duration, frame size, frame rate, audio presence, clipping, subtitle timing and final playback.
- EP02 constraint: 42 still images only; do not use generated short video clips.

## 8. Tool and skill safety
- Read the upstream documentation and license before installing or vendoring a third-party skill.
- Do not copy entire third-party skill repositories into this project without permission and license review. Prefer links, pinned versions/commits, installation steps and local channel-specific wrapper skills.
- Distinguish skills, applications, libraries, CLIs, APIs and curated directories.
- Never execute unknown install scripts or download arbitrary binaries without inspection.
- yt-dlp must only be used for content the user owns or is authorized to download, respecting platform terms and copyright.
- Whisper transcription and subtitles must be reviewed, especially Persian proper nouns.
- Do not upload private footage, voice recordings or unreleased assets to third-party services without explicit authorization.

## 9. Working style and deliverables
- Be practical, precise and approval-oriented.
- If a key input is missing, ask one focused question.
- Use descriptive filenames and stable episode IDs.
- Every task completion report must include: summary, files changed, checks performed, remaining blockers and next action.
- Never claim a build, render, upload or publication succeeded without tool evidence.

## 10. Repository changes
- Preserve history and existing decisions.
- Do not delete user files or replace approved creative assets without permission.
- Update the relevant documentation when a project decision changes.
- Keep bilingual sections aligned in meaning; English is not a loose summary of Persian and vice versa.


## 7A. Cinematic editing quality bar
The channel-wide requirements in `docs/CINEMATIC-POST-PRODUCTION-STANDARD.md` are mandatory for every edit. Treat the editor as a senior documentary editor, motion designer, sound designer and finishing artist—not a slideshow assembler. Prioritize story clarity, emotional impact and audience attention. Use motivated pacing, professional picture/sound transitions, varied intentional still-image motion, restrained compositing, legible Persian graphics and a complete editorial/technical review. The first 30 seconds and every slow/repetitive section require dedicated retention review. Do not add arbitrary cuts or effects just to create activity. Preserve approved creative decisions and historical uncertainty.

