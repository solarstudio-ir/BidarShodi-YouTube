# 🎬 EP02 Edit Blueprint — The Night Persepolis Burned
**بیدار شدی؟ | BIDARSHODI-EP02 | MORAKAB_PERSEPOLIS_SURVIVOR**

> This is the authoritative editorial blueprint for the EP02 post-production handoff. It is a **timing-ready plan, not a fabricated final timeline**: exact timestamps and durations must be derived from the actual approved narration audio and the real image files.

## 1. Locked production decisions
- Working title: «شبی که تخت‌جمشید در آتش سوخت؛ چرا اسکندر این کار را کرد؟»
- Target runtime: 6–8 minutes; ~7:30 is a planning target, not a forced duration.
- 7 parts / 42 still images.
- **Still images only. Do not use any generated short video clips.**
- Generate motion in post-production: cinematic push/pull, pan, restrained parallax, environmental overlays, light and smoke/fire effects.
- Persian narration was generated separately with ElevenLabs. Inspect the actual audio before timing.
- Google Flow/Nano Banana generated visuals only; do not expect or use Flow audio.
- Claude is the intended editing/post-production assistant.
- Historical event: parts of the Persepolis royal complex burned around 330 BCE; do not claim the entire city was destroyed by one fire.
- Morakab's survival is fictional reconstruction, not historical testimony.

## 2. Story arc and pacing map
| Part | Images | Narrative function | Pacing / edit intent |
|---|---:|---|---|
| 1. The Night of the Fire | 01–06 | Cold open in immediate danger, then flashback | Fast, urgent opening; sharp contrast into calmer past |
| 2. Persepolis Before the Fire | 07–12 | Establish beauty, scale and human life | Slow, majestic, immersive; allow visual breathing room |
| 3. Alexander Arrives | 13–18 | Threat enters; power shifts | Build tension through scale, movement and sound |
| 4. The Banquet and the Spark | 19–24 | Ancient banquet account and decision point | Controlled unease; do not portray disputed story as certain |
| 5. The Escape | 25–30 | Morakab fights to survive | Highest action intensity; purposeful motion and sound |
| 6. The Truth Behind the Fire | 31–36 | Aftermath, ancient accounts and competing explanations | Slow down; clear visual hierarchy for evidence vs hypothesis |
| 7. The Last Embers | 37–42 | Emotional resolution and historical reflection | Quiet, reflective ending; hold final image and let sound breathe |

## 2A. Actual filename matching and editorial order (mandatory ingest rule)

The delivered image files may use descriptive names such as:
- `Character_waking_up_in_fire_90b4ec77`
- `Character_showing_fear_in_palace_6c1438a0`
- `Character_walking_away_from_palace_d40322fb`
- `Man_overlooking_palace_complex_62576b18`

These are examples of the user's real filename style, not a complete asset list. Preserve each complete original filename, including its trailing unique identifier/hash and extension. Never rename originals and never discard the suffix.

**Matching procedure**
1. Inventory every image and record its exact filename, extension, dimensions, orientation and file hash.
2. Use descriptive filename words as search clues only. Match each image to the 42 editorial IDs below by inspecting the actual image, composition, character/action, setting and continuity.
3. Create a contact sheet for all candidate images. Do not assign a shot from filename text alone.
4. If two files could match one shot, if a filename is misleading, or if a shot has no clear candidate, flag it in the manifest and request the user's decision. Do not silently guess.
5. Once confirmed, create a mapping table: `editorial_id, part, shot_number, scene_title, exact_original_filename, file_hash, visual_match_confidence, notes`.
6. The final edit order is the editorial ID order in Section 3: P01 images 01–06, P02 images 07–12, P03 images 13–18, P04 images 19–24, P05 images 25–30, P06 images 31–36, and P07 images 37–42. This is the narrative order, not alphabetical filename order.
7. Keep the original filenames in the edit project and manifest. If the editor needs shorter working aliases, create aliases only in a separate working-copy folder and preserve a reversible mapping to the originals.

**Known semantic clues (not final assignments):**
- `Character_waking_up_in_fire_...` is a strong candidate for E02_P01_IMG01 — Morakab Wakes in the Fire.
- `Character_showing_fear_in_palace_...` is a strong candidate for E02_P01_IMG02 — Fear Close-up.
- `Character_walking_away_from_palace_...` must be visually checked against the escape / final-walk shots; the filename alone is insufficient to choose between them.
- `Man_overlooking_palace_complex_...` must be visually checked to determine whether it belongs to the Persepolis establishing sequence or an Alexander-related scene. Do not assume the man is Alexander without visual/contextual confirmation.

Do not create exact shot timestamps at this stage. First confirm the image-to-shot mapping, then align the 42 stills to the actual ElevenLabs narration and its real duration. Never distribute the runtime evenly across 42 images.

## 3. Shot manifest — 42 stills
**Important:** IDs below are editorial IDs, not confirmed filenames. During ingest, map each ID to the actual file. Do not rename or overwrite originals without approval.

### Part 1 — The Night of the Fire
| ID | Scene | Editorial intent | Suggested motion |
|---|---|---|---|
| E02_P01_IMG01 | Morakab Wakes in the Fire | Immediate danger; establish the crisis | Slow urgent push-in; subtle smoke layer |
| E02_P01_IMG02 | Fear Close-up | Emotional connection | Very slow push toward eyes; restrained flicker |
| E02_P01_IMG03 | Tries to Stand | Physical vulnerability | Slight upward camera drift |
| E02_P01_IMG04 | Blocked Corridor | Obstacle and spatial danger | Push toward blockage; drifting smoke |
| E02_P01_IMG05 | Searches for Escape | Agency; movement toward a way out | Directional pan following gaze/body |
| E02_P01_IMG06 | Persepolis Before the Disaster | Flashback / contrast transition | Pull back or dissolve into warm calm |

### Part 2 — Persepolis Before the Fire
| ID | Scene | Editorial intent | Suggested motion |
|---|---|---|---|
| E02_P02_IMG07 | Grand View of Persepolis | Awe and scale | Slow wide push-in or lateral drift |
| E02_P02_IMG08 | Great Staircase | Guide viewer through architecture | Slow ascending pan |
| E02_P02_IMG09 | Stone Reliefs | Detail and cultural texture | Gentle lateral detail pan |
| E02_P02_IMG10 | Life Inside the Palace Complex | Human activity and lived-in setting | Subtle parallax between foreground/background |
| E02_P02_IMG11 | Hundred-Column Hall | Architectural scale | Slow centered push-in |
| E02_P02_IMG12 | Moment of Peace | Emotional calm before threat | Gentle pull-back; soft ambience |

### Part 3 — Alexander Arrives
| ID | Scene | Editorial intent | Suggested motion |
|---|---|---|---|
| E02_P03_IMG13 | Something Is Approaching | Foreshadowing | Slow push toward distant movement |
| E02_P03_IMG14 | The Macedonian Army | Establish invading force | Lateral tracking-style pan |
| E02_P03_IMG15 | Soldiers Enter the Palace | Threat crosses the threshold | Slow forward push |
| E02_P03_IMG16 | Alexander the Great | Introduce historical actor; no Morakab | Restrained portrait push-in |
| E02_P03_IMG17 | Morakab Watches the Conquerors | Personal fear and observation | Rack-like layered parallax if layers exist |
| E02_P03_IMG18 | There Is Nowhere Safe | Tighten stakes | Slow push with slight vignette |

### Part 4 — The Banquet and the Spark
| ID | Scene | Editorial intent | Suggested motion |
|---|---|---|---|
| E02_P04_IMG19 | A Night of Celebration | Contrast celebration with looming consequence | Gentle lateral drift |
| E02_P04_IMG20 | Alexander Among His Companions | Humanize the historical scene without asserting inner thoughts | Slow push-in |
| E02_P04_IMG21 | Thais Raises Her Voice | Depict an ancient-source account, not proven fact | Slow push; keep performance restrained |
| E02_P04_IMG22 | The Decision | Ambiguity and moral tension | Minimal movement; hold composition |
| E02_P04_IMG23 | Torches in the Night | Visual transition toward fire | Follow torch direction with subtle pan |
| E02_P04_IMG24 | Morakab Sees the First Flames | Return to immediate danger | Push toward firelight reflected in scene |

### Part 5 — The Escape
| ID | Scene | Editorial intent | Suggested motion |
|---|---|---|---|
| E02_P05_IMG25 | The Fire Spreads | Escalation | Gradual push; layered smoke/flame overlays |
| E02_P05_IMG26 | Run, Morakab! | Peak action begins | Directional pan; avoid excessive shake |
| E02_P05_IMG27 | The Falling Ceiling | Imminent physical danger | Brief controlled impact movement, then settle |
| E02_P05_IMG28 | No Way Out | Desperation / pause | Slow push-in; sound drops briefly |
| E02_P05_IMG29 | A Narrow Passage | Discovery of possible escape | Forward push following passage depth |
| E02_P05_IMG30 | One Last Look | Emotional cost | Slow pull-back; let narration breathe |

### Part 6 — The Truth Behind the Fire
| ID | Scene | Editorial intent | Suggested motion |
|---|---|---|---|
| E02_P06_IMG31 | The Morning After | Aftermath | Slow wide reveal |
| E02_P06_IMG32 | Alexander and the Ruins | Historical actor amid consequences | Gentle lateral drift |
| E02_P06_IMG33 | What Ancient Historians Recorded | Introduce source tradition | Restrained push toward relevant visual detail |
| E02_P06_IMG34 | One Fire, Different Explanations | Make uncertainty legible | Slow neutral movement; avoid dramatic bias |
| E02_P06_IMG35 | Evidence Beneath the Ashes | Material evidence | Slow detail push; clean, sober tone |
| E02_P06_IMG36 | Morakab Among the Questions | Character returns to unresolved mystery | Slow push toward Morakab, then hold |

### Part 7 — The Last Embers
| ID | Scene | Editorial intent | Suggested motion |
|---|---|---|---|
| E02_P07_IMG37 | The Silent Ruins | Quiet aftermath | Very slow pull-back |
| E02_P07_IMG38 | What Remains | Continuity and survival of memory | Gentle detail pan |
| E02_P07_IMG39 | A Survivor Looks Back | Emotional reflection | Slow push-in |
| E02_P07_IMG40 | History Outlives the Flames | Broader historical meaning | Slow upward or lateral reveal |
| E02_P07_IMG41 | The Final Walk | Closure | Slow tracking-style pan |
| E02_P07_IMG42 | The Last Embers | Final visual punctuation | Almost-static hold; fade to black |

## 4. Timeline construction — do not guess timestamps
1. Import the **actual final narration file** and inspect duration, sample rate, channels, peaks and silence.
2. Listen to the full narration and create a transcript with sentence/paragraph boundaries. Whisper may assist, but Persian names and punctuation require human review.
3. Mark narration beat boundaries: hook, flashback, each part transition, key historical explanation, escape climax and closing beat.
4. Map the 42 stills to those actual beats. Images may overlap narration; do not force equal durations.
5. Set each shot's start/end from narration, story rhythm and visual complexity.
6. Add breathing holds after important lines and before major reveals.
7. Export a CSV/JSON timeline only after exact timing is verified.

Required timeline columns:
`shot_id, actual_filename, part, scene, narration_start, narration_end, shot_start, shot_end, duration, motion_type, start_scale, end_scale, focal_point, transition_in, transition_out, music_cue, sfx_cue, subtitle_range, notes`

## 5. Audio direction
### Narration
- Narration is the anchor; preserve natural pauses and emotional arc.
- Do not time-stretch aggressively. If pacing is off, prefer shot timing adjustments before changing voice speed.
- Remove only clearly accidental noise/silence; preserve intentional dramatic pauses.
- Check Persian pronunciation, especially مُرَکَّب and historical names.

### Music arc
- Part 1: restrained low drone / urgent pulse; avoid overpowering the voice.
- Part 2: spacious, warm, ancient-world atmosphere.
- Part 3: gradual tension and low rhythmic build.
- Part 4: uneasy ceremonial texture; tension under the banquet account.
- Part 5: strongest percussive/low-frequency energy, carefully ducked under narration.
- Part 6: strip back to restrained investigative atmosphere.
- Part 7: sparse, emotional and reflective; allow a quiet ending.

### SFX
Use only motivated effects: distant fire, crackling, footsteps, stone/wood movement, falling debris, crowd/room tone, wind and embers. Avoid constant fire loops under every scene. Respect narration clarity and avoid startling peaks.

## 6. Visual treatment
- Master aspect ratio: 16:9.
- Preserve source image composition; use smart crop/reframe rather than stretching.
- Use slow motion curves with eased starts/ends.
- Vary movement by shot purpose; avoid 42 identical zoom-ins.
- Parallax only if foreground/background can be separated cleanly.
- Fire, smoke, dust and embers should match scene geography and light direction.
- Avoid excessive shake, glow, lens flare, generic transitions and over-sharpening.
- Keep the Morakab silhouette and face exactly consistent; do not animate extra facial features.

## 7. Subtitles
- Persian captions, manually proofread.
- Segment by meaning and breath, not arbitrary character count.
- Keep within safe margins and avoid covering Morakab's eyes or critical story details.
- Use consistent Persian typography, punctuation and number style.
- Create SRT/ASS only from verified narration and timing.

## 8. Export and quality control
Final export settings must be chosen after checking the source and intended YouTube delivery. Default review target: 1920×1080, 16:9, H.264 MP4, AAC audio, constant frame rate appropriate to project settings. Do not upscale low-quality sources unnecessarily.

QA:
- All 42 stills accounted for, no missing/duplicate/wrong-order images.
- Narration fully audible, no clipping, no accidental cuts.
- Music/SFX never mask speech.
- Subtitles match the final narration.
- Historical wording remains accurate and uncertainty is preserved.
- No generated short video clips used.
- Full render watched from start to finish.
- Record final duration, codec, frame rate, file size and render path.

## 9. Required handoff from user before exact edit
- The actual 42 image files (or one organized folder/ZIP).
- The final ElevenLabs narration audio file(s).
- Any approved subtitle/transcript file.
- Confirmed preferred editing environment (Claude workflow / local FFmpeg / Remotion).
- Any chosen music/SFX assets and license information.

Until these inputs are available, this document remains a blueprint and must not claim that a timeline or render has been completed.


## 10. Senior-editor execution bar
This blueprint must be executed under `docs/CINEMATIC-POST-PRODUCTION-STANDARD.md`. The 42 stills are raw visual ingredients for a cinematic edit—not 42 slides to display in order with identical movement.

- **Opening:** Treat shots 01–05 as a deliberate cold-open sequence. Establish danger and a question immediately; control the escalation and use the flashback transition in shot 06 as a meaningful contrast. Review the first 30 seconds separately.
- **Pacing:** Let the calm grandeur of Part 2 breathe, progressively tighten Part 3, create unease in Part 4, deliver the strongest visual/audio intensity in Part 5, then intentionally reduce density in Parts 6–7.
- **Shot grammar:** vary framing, focal point, motion direction, movement speed, duration and holds. Use hard cuts, match cuts, sound bridges and selective dissolves according to meaning. Do not apply the same zoom or transition to all 42 images.
- **Motion graphics:** use restrained animated titles, source labels, maps or timelines only where they clarify the history. Distinguish ancient-source accounts from established evidence. Persian typography must be legible and RTL-correct.
- **Compositing:** fire, smoke, embers and light must respect perspective, depth, occlusion and scene lighting. No generic overlay pasted identically onto every shot.
- **Sound:** design an intentional arc across all seven parts. Narration stays intelligible; music ducking, motivated SFX, sound bridges and selective silence shape the emotional rhythm.
- **Retention review:** identify dead air, repeated information, static stretches, predictable transitions and weak payoffs. Improve them without arbitrary cuts or unsupported clickbait.
- **Final review:** watch/listen to the complete rendered file and report actual editorial and technical QA.

The editor may make strong creative decisions inside these constraints; preserve the approved script, Morakab design, historical caveats, 42-image limit and no-generated-video-clips rule.


## 11. EP02 Persian typography, Captain captions and narration source — LOCKED

### Language and visual continuity
- Keep the edit, on-screen text, titles, labels and subtitles in Persian, matching the visual language and editorial identity established in EP01.
- Use **Vazirmatn** as the primary Persian typeface throughout. Use its available weights (Regular/Medium/SemiBold/Bold) to establish hierarchy; do not introduce unrelated Persian fonts.
- All Persian text must be true RTL, correctly shaped, properly aligned and checked for punctuation, numerals, line breaks and safe margins.
- Maintain the same restrained, cinematic title/subtitle treatment as EP01. Typography should feel intentional and premium, not like a default subtitle preset.

### Captain / subtitle text must be plain Persian
- The on-screen caption/subtitle text must match the approved ElevenLabs narration word-for-word, but **must not contain harakat/diacritics**. Use ordinary, clean Persian spelling so captions remain visually simple and readable.
- Do not remove, add, paraphrase, reorder or "improve" words to make the captions fit. Adjust segmentation and timing instead.
- Keep pronunciation aids used for ElevenLabs (for example selective diacritics in مُرَکَّب) out of the Captain/caption text. The spoken audio remains the timing and wording reference.
- Do not burn delivery/emotion directions, square-bracket notes or editor instructions into subtitles.
- Proofread names and Persian orthography manually after transcription. Whisper output is only a draft.

### Approved narration source — exact text required
The final Persian ElevenLabs narration is reported as generated, but its exact approved text is **not currently present in this repository's EP02 script/roadmap files**. Do not reconstruct it from the episode summary, invent missing lines, or substitute a newly written script.
- Before final subtitle creation, obtain the exact text that was actually submitted to ElevenLabs (including its final paragraph/section order).
- Preserve that text verbatim in a dedicated source document, recommended path: `episodes/EP02-NARRATION-ELEVENLABS-SOURCE.md`.
- Keep two clearly separated representations in that document: (1) the exact ElevenLabs input, preserving any pronunciation diacritics actually used; (2) a Captain/caption copy with harakat removed only, with wording and order otherwise identical.
- Use the ElevenLabs audio plus the verified source text together to create the final transcript and timed SRT/ASS. If audio and text differ, report every discrepancy; do not silently choose one.
- Until the exact source text is supplied and verified, mark the narration transcript and final subtitles as BLOCKED / NOT VERIFIED. Continue with asset ingest and other independent work.

## 12. Professional motion-design and skill execution requirements

Claude must act as a senior motion designer and use the repository's installed skills as an executable workflow, not merely mention them:
1. Read `AGENTS.md`, `docs/CINEMATIC-POST-PRODUCTION-STANDARD.md`, `skills/POST-PRODUCTION-EDITOR/SKILL.md`, the EP02 episode record and this blueprint.
2. Inspect the available Claude/project skills and installed editing tools. Read and apply relevant official skills/instructions for FFmpeg, Remotion, motion graphics, compositing, audio, subtitles and render QA when available. Do not claim a skill was used unless it was actually read and applied.
3. Select techniques based on the image and story beat. Build professional, controlled movement such as eased 2.5D camera moves, clean parallax, depth-aware push/pull, motivated reveals, tracked callouts, animated maps/timelines, layered atmosphere, particle/ember work, firelight interaction, masking and compositing where technically justified.
4. Use advanced techniques only when source resolution and clean layer separation support them. Protect Morakab's silhouette/eyes, architecture, perspective and image integrity. No AI-generated video clips; all motion must be post-production animation of the 42 approved stills and designed graphic/effect layers.
5. Every shot needs a written motion plan: purpose, movement, focal point, scale range, easing curve, layer/depth strategy, effect layers, transition and any technical risk. Vary the motion grammar; no repeated preset across all shots.
6. Effects must be cinematic and integrated: correct perspective, occlusion, depth, light direction, color, scale and motion blur where appropriate. Avoid stock-overlay repetition, excessive glow, random shake, overdone particles and effects that obscure story details.
7. Use professional motion curves (eased acceleration/deceleration), deliberate keyframe spacing, clean masks/edges, stable tracking, subtle motion blur only where it improves realism, and restrained compositing. Review at full resolution for warping, halos, flicker, banding and edge artifacts.
8. Create a small style test / representative motion proof before applying a complex technique across the episode. Keep editable source and reproducible project files. If a required skill/tool is unavailable, state that accurately and use a documented alternative; never pretend a tool or plugin exists.

## 13. CAPTAIN VISUAL STYLE — REFERENCE IMAGE LOCKED

Primary visual reference: repository-root image `captain o negah.PNG`. The editor must open and inspect this exact reference before grading, typography design or motion tests. This is the intended Captain visual language—not merely a subtitle preset and not a generic “captain” character theme.

### Visual identity to preserve
- **Illustration/rendering:** cinematic, hand-painted / painterly 2D animation-frame aesthetic. Keep visible organic brush/ink texture and softly illustrated edges; do not turn the episode into photorealistic live action, glossy 3D, flat vector art or generic AI-video styling.
- **Palette:** warm amber, honey-gold, sepia, aged wood, ochre and deep umber. Shadows may remain rich and dark, but the overall image should retain warm luminous highlights and nuanced brown midtones. Avoid cold blue/teal grading.
- **Lighting:** soft directional golden light, gentle bloom, luminous highlights and natural falloff. Preserve motivated light sources and believable shadow direction.
- **Depth and composition:** cinematic layered staging, foreground framing/occlusion, clear subject separation, shallow depth of field and softly defocused backgrounds where the source supports it. Use negative space and framing to guide the eye toward Morakab.
- **Atmosphere:** restrained dust motes, floating particles, subtle haze and soft film-like texture only where motivated. These details must enrich the frame, never become a repetitive overlay.
- **Morakab:** preserve the approved black ink-drop silhouette, bright expressive eyes and established scarf/costume. Do not add a mouth, nose, pupils or other unapproved facial features. Keep character proportions and design consistent across all 42 stills.
- **Historical environments:** retain the same painterly treatment while respecting the episode's Achaemenid/Persepolis setting. Do not let effects or grading erase architectural detail.

### Captain captions / typography
- Reproduce the reference's bold, highly legible Persian caption treatment: warm ivory/cream text, substantial dark brown/near-black outline and a controlled soft shadow for separation from busy imagery.
- Use Vazirmatn; choose weight and outline thickness to remain readable at phone size. Keep correct RTL shaping, clean line breaks and consistent placement in the lower safe area.
- Caption wording remains the exact approved ElevenLabs narration, in plain Persian without harakat. Do not paraphrase or add decorative words.
- Keep captions clear of Morakab's eyes/face and important story details. Use the reference as the style anchor, but adapt placement shot-by-shot when the composition requires it.
- Do not add unnecessary boxes, karaoke word-highlighting, bouncing letters, neon/glow treatments or modern social-media caption effects.

### Motion must belong to this visual world
- Animate the stills with deliberate, professional 2.5D camera language: subtle push/pull, pans, layered parallax and motivated reveals. Motion should feel like a carefully directed animated film camera moving through a painted scene—not a slideshow zoom.
- Keep movement smooth and weighty with polished easing; use restrained depth separation and avoid warping the painterly artwork.
- Dust, haze, embers, smoke and firelight must share the image's warm illustrated material language, perspective, depth and lighting. Do not paste photorealistic stock effects over painterly scenes.
- Preserve the reference's warm, soft, atmospheric quality during transitions and compositing. Avoid abrupt digital effects, excessive shake, hard artificial sharpening, cold grading and flashy transitions.
- Create a representative style test using one close-up of Morakab and one wide architectural shot. Compare both directly against `captain o negah.PNG` before applying the look to the full episode.

### Approval / QA rule
The Captain PNG is the visual source of truth. Before final render, review representative frames side-by-side with it for palette, painterly texture, lighting, depth, character consistency and caption treatment. If a creative choice conflicts with the reference, preserve the Captain identity unless the user explicitly approves a change.
