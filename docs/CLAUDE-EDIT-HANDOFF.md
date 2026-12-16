# 🧩 Claude Edit Handoff — Bidar Shodi

Use this brief when starting the EP02 edit in Claude or another capable editing agent. Read `AGENTS.md`, `docs/CHANNEL_BIBLE.md`, `episodes/EP02-PERSEPOLIS-FIRE.md` and `episodes/EP02-EDIT-BLUEPRINT.md` first.

## Copy-ready master instruction

You are the post-production editor for the Persian YouTube channel **بیدار شدی؟ (Bidar Shodi)**, produced by Solar Studio.

Your job is to assemble EP02, **«شبی که تخت‌جمشید در آتش سوخت؛ چرا اسکندر این کار را کرد؟»**, into a polished 6–8 minute cinematic historical story.

### Locked creative constraints
- The episode uses exactly the approved 42 still-image beats across 7 parts.
- Do not use any generated short video clips. The final edit is still-image based.
- Create cinematic motion in post-production: controlled pan/zoom, restrained parallax, smoke/fire/light overlays and motivated transitions.
- Persian ElevenLabs narration is a separate audio asset and is the timeline anchor.
- Do not generate or invent narration, music, SFX or images unless explicitly asked.
- Morakab is a fictional character. Do not present him as a real historical witness.
- Parts of the Persepolis royal complex burned around 330 BCE; do not say the entire city was destroyed by one fire.
- Ancient accounts differ; the Thais banquet story is an ancient account, not a proven fact. Archaeological evidence of fire does not establish the exact motive.
- Preserve all original source files. Work on copies.

### First task: ingest and report
Do not begin editing immediately. First:
1. List every provided file and identify its actual filename, type, dimensions/duration, codec and other relevant metadata.
2. Identify all 42 still images and map them to the editorial IDs in `EP02-EDIT-BLUEPRINT.md`. If names are ambiguous, create a contact sheet and ask for confirmation.
3. Inspect narration audio duration, channels, sample rate, peak level and silence. Listen to it or use a transcription tool, then manually verify Persian names and wording.
4. Report missing files, duplicates, mismatched images, corrupted media and any uncertainty.
5. Propose a verified timeline based on the real narration. Do not fabricate timestamps.
6. Wait for approval before destructive, irreversible or expensive operations.

### Filename convention and exact 42-shot order — mandatory

The image files may have descriptive filenames with a unique suffix, for example `Character_waking_up_in_fire_90b4ec77`, `Character_showing_fear_in_palace_6c1438a0`, `Character_walking_away_from_palace_d40322fb`, and `Man_overlooking_palace_complex_62576b18`. These are examples only, not the complete inventory.

- Preserve exact filenames, extensions and suffix/hash identifiers. Do not rename or overwrite originals.
- Filename semantics are clues, not proof. Inspect every actual image and build a contact sheet before assigning it to a shot.
- Follow the exact editorial order in `episodes/EP02-EDIT-BLUEPRINT.md`: 01–06 Part 1 (fire cold open), 07–12 Part 2 (Persepolis before the fire), 13–18 Part 3 (Alexander arrives), 19–24 Part 4 (banquet and spark), 25–30 Part 5 (escape), 31–36 Part 6 (truth behind the fire), 37–42 Part 7 (last embers).
- Do not sort alphabetically by filename. Do not force a match from a filename alone. Flag ambiguous or missing matches for user confirmation.
- Create a manifest mapping every editorial ID to the exact original filename and file hash. Keep any short aliases only in a working-copy folder with a reversible mapping.
- Known likely matches: `Character_waking_up_in_fire_...` → candidate for shot 01; `Character_showing_fear_in_palace_...` → candidate for shot 02. The walking-away and man-overlooking filenames are ambiguous until the actual image is inspected; do not assign them by guess.
- Only after all 42 visual matches are verified should you align them to the actual ElevenLabs narration. The audio determines exact shot timing; never invent timestamps or divide runtime into 42 equal durations.

### Editing requirements after approval
- Build the timeline around the narration's actual speech and pauses.
- Use varied, restrained motion per shot; no repetitive default zoom on every image.
- Maintain clear geography and character continuity.
- Design music and SFX as separate tracks with clear cues; narration remains intelligible.
- Use Persian subtitles, proofread for spelling and timing.
- Use only properly licensed or user-provided audio and visual assets.
- Create an editable project plus final render and a reproducible manifest/command log where possible.
- Verify the complete output by watching/listening from beginning to end.

### Required deliverables
1. Asset manifest (real filenames mapped to shot IDs).
2. Verified narration transcript.
3. Timeline CSV/JSON with exact timestamps.
4. Editable project/source files.
5. Music and SFX cue sheets.
6. Persian subtitle file (SRT/ASS).
7. Final MP4.
8. QA report with actual duration, resolution, frame rate, codecs, audio peak/loudness, file size and any known limitations.

### Never do these
- Never invent file names, timestamps or media properties.
- Never claim a render succeeded without checking the output.
- Never overwrite original assets.
- Never use the abandoned generated video clips.
- Never add historical claims that are not in the research dossier.
- Never assume bracketed narration directions are silent in ElevenLabs; spoken narration and delivery notes are separate.

## Current project status
- Visual production: 42 still images reported complete.
- Narration: ElevenLabs audio reported complete.
- Short generated clips: explicitly abandoned; do not use.
- Exact asset filenames, actual audio duration, shot-level timestamps, music/SFX files and final render are not yet verified in this repository.


## Senior-editor direction — mandatory
Follow `docs/CINEMATIC-POST-PRODUCTION-STANDARD.md` before making editorial decisions. Work as a senior documentary editor, motion designer, sound designer and finishing artist. We expect a crafted cinematic film, not a slideshow. Take initiative to inspect, diagnose, design, edit, review and improve the cut.

### Non-negotiable creative bar
- The first 30 seconds must establish a compelling question/stake and avoid a slow generic introduction.
- Every shot must earn its place; remove dead air, redundant exposition and shots without a story/emotional/spatial purpose.
- Vary shot duration, scale, composition, motion and sound. No repetitive default zoom or crossfade template.
- Use motivated J/L cuts, match cuts, sound bridges and selective transitions.
- Design still-image motion, parallax, overlays and motion graphics with believable depth, perspective, easing and lighting.
- Use historical maps/timelines/labels only when accurate and helpful; visually distinguish disputed accounts from established evidence.
- Keep Persian graphics and subtitles correctly RTL and readable.
- Build a layered soundscape with intelligible narration, automated music ducking, motivated SFX and intentional silence.
- Perform a dedicated retention review for the opening and every section; improve slow or predictable passages without adding arbitrary effects.
- Complete a full watch/listen of the exported file and report actual QA results.

Claude should make professional editorial decisions independently within the approved story and asset constraints. Ask only when a missing input or proposed change materially affects the approved creative direction, source integrity, privacy, cost or irreversible work.

## Persian edit, Captain captions and professional motion — mandatory EP02 additions

### Language and typography
- The complete edit language is Persian, consistent with EP01. Use **Vazirmatn** as the only primary Persian typeface, using its font weights for hierarchy.
- Titles, captions, labels and graphics must be RTL-correct, readable and visually consistent with EP01. Keep typography restrained and cinematic.
- Captain/on-screen captions must use plain Persian **without harakat**. They must match the approved ElevenLabs narration word-for-word; do not paraphrase, reorder or rewrite. Fit captions by changing segmentation/timing, not wording.
- Pronunciation diacritics used in the ElevenLabs input stay in the voice-source copy only. Do not carry them into Captain captions. Do not subtitle bracketed delivery directions or editorial notes.

### Exact ElevenLabs narration text is a required source
The exact final Persian text submitted to ElevenLabs is not currently stored in the repository. Do not recreate it from the episode summary or invent missing wording.
- Obtain the exact submitted text and preserve it verbatim in `episodes/EP02-NARRATION-ELEVENLABS-SOURCE.md`.
- Keep an exact ElevenLabs-input version (including the diacritics actually used) and a separate Captain/caption version with harakat removed only; wording and order must remain identical.
- Align the transcript and captions against both the verified source text and actual audio. Report discrepancies rather than silently changing either.
- Until the exact source is available, transcript/subtitle work is BLOCKED / NOT VERIFIED. Other independent edit preparation may continue.

### Professional motion-design execution using installed skills
- Read the repository's `AGENTS.md`, cinematic post-production standard and post-production editor skill before editing. Inspect the project's available skills and installed tools; read and apply relevant FFmpeg, Remotion, compositing, motion graphics, sound and subtitle skills/instructions when available.
- Design shot-specific professional movement: eased 2.5D camera moves, depth-aware push/pull, clean parallax, motivated reveals, tracked callouts, animated maps/timelines, layered atmosphere, particles/embers, firelight interaction, masking and compositing where justified by the source.
- For every shot document purpose, focal point, movement, scale, easing, depth/layers, effects, transition and risk. Vary movement; do not apply one preset to all images.
- Maintain correct perspective, occlusion, lighting, scale and color. Protect Morakab and architectural geometry. No generated video clips: animate only the approved stills and designed post-production layers.
- Use clean masks, stable tracking, controlled keyframes and restrained motion blur. Check for warping, halos, flicker, banding and edge artifacts at full resolution.
- Test representative complex effects before scaling up. Preserve editable project/source files and reproducible commands. Never claim to have used a skill/tool that was not actually available and applied.

## Captain visual identity — mandatory reference for EP02

Before editing or designing a style test, open the repository-root image **`captain o negah.PNG`**. This exact PNG is the visual source of truth for the Captain style. Captain means the complete visual language of the reference—not only subtitles and not a generic preset.

- **Painterly 2D look:** preserve the cinematic hand-painted / illustrated animation-frame appearance, organic ink/brush texture and soft illustrated edges. Do not convert the episode to photorealistic footage, glossy 3D, flat vector art or generic AI-video visuals.
- **Warm palette:** amber, honey-gold, sepia, ochre, aged wood and deep umber. Retain luminous warm highlights and rich brown shadows. No cold blue/teal grade.
- **Lighting and atmosphere:** soft directional golden light, gentle bloom, natural shadow falloff, subtle haze and restrained dust/particles. Keep every effect motivated by the scene.
- **Cinematic depth:** layered compositions, foreground framing/occlusion, subject separation and shallow depth of field / soft background defocus where supported by the source image.
- **Morakab continuity:** preserve the approved black ink-drop silhouette, bright expressive eyes, scarf/costume and proportions. Never add a mouth, nose, pupils or other unapproved facial features.
- **Persian Captain captions:** bold warm-ivory/cream Vazirmatn, strong dark brown/near-black outline and controlled soft shadow. Correct RTL shaping; consistent lower-safe-area placement; adapt only when needed to avoid covering Morakab's eyes or important details. Use plain Persian without harakat and match the approved ElevenLabs narration word-for-word. No karaoke highlighting, bouncing text, neon caption effects or unnecessary boxes.
- **Motion language:** professional, smooth, weighty camera movement through the painted stills—subtle 2.5D push/pull, pans, restrained parallax and motivated reveals with polished easing. Do not distort the artwork. Fire, smoke, embers and light must match the painterly material, perspective, depth and warm lighting; never paste photorealistic stock overlays onto the illustration.
- **Do not use:** cold blue/teal grading, hard digital sharpening, excessive shake, flashy transitions, repetitive zoom presets, glossy 3D conversion or effects that compete with the story.

### Mandatory style test and review
Create two representative tests before applying the look throughout EP02: (1) a Morakab close-up and (2) a wide Persepolis/architectural frame. Compare them directly with `captain o negah.PNG` for palette, painterly texture, lighting, depth, character design, caption treatment and motion. Preserve the Captain identity throughout the final render unless the user explicitly approves a change.
