# 🎞️ Production Workflow | گردش کار تولید

## Phase 1 — Development
- Gather candidate topics.
- Assess audience appeal, differentiation, visual feasibility and evidence quality.
- Present a concise concept brief and await approval.

## Phase 2 — Research
- Build a source dossier and claim ledger.
- Separate primary sources, archaeology, modern scholarship and speculation.
- Flag contested details and prohibited overclaims.

## Phase 3 — Writing
- Draft Master Script, Voice Script and Subtitle Script separately.
- Design hook, narrative beats, Morakab's agency and payoff.
- Read aloud / TTS-test difficult Persian names and phrases.
- Obtain approval before asset production.

## Phase 4 — Visual development
- Lock episode visual bible, character outfit and reference set.
- Create numbered shot list with scene purpose, framing, emotion, composition and continuity notes.
- Use a single output per scene unless user explicitly requests variations.
- Keep source images and generated media organized; record actual filenames only after receiving them.
- Run character and historical continuity QA.

## Phase 5 — Voice and sound
- Generate Persian narration separately from visuals.
- Record model, voice, settings, chunk order and actual output filenames.
- Review pronunciation, pauses, emotional consistency and clipping.
- Design music and SFX separately; music supports, never masks, narration.

## Phase 6 — Editing
Create a handoff package:
- Asset manifest (real filename, type, scene, duration/metadata).
- Narration transcript and audio files.
- Shot order and timeline with start/end time.
- Motion plan per still: scale, position, parallax layers, effects and easing.
- Transition plan with motivation and duration.
- Music cue sheet, SFX cue sheet and audio mix targets.
- Subtitle file, font, safe areas and animation.
- Color/look references and export settings.
- QA checklist.

### Still-image motion
Use restrained cinematic movement: slow push-ins, pull-outs, pans, layered parallax, subtle atmospheric particles, smoke/fire overlays and motivated light changes. Motion must support attention and geography. Avoid applying the same zoom to every image. Never distort character anatomy or historical architecture.

## Phase 7 — Quality assurance
Check:
- Narrative continuity and factual wording.
- Image order and missing/duplicate assets.
- Voice sync, pronunciation, pauses and intelligibility.
- Music/SFX balance, clipping and silence.
- Subtitle spelling, timing, safe areas and legibility.
- Resolution, aspect ratio, frame rate, codec, duration and audio.
- Full playback, not just a single frame or metadata probe.

## Phase 8 — Publishing and learning
- Package title, thumbnail, description, chapters, tags where useful, pinned comment and end screen.
- Confirm metadata matches the actual cut.
- Record publish date and URL only after publication.
- Review impressions, CTR, retention curve, average view duration, traffic sources and qualitative comments.
- Convert findings into testable hypotheses for the next upload.

## Episode-specific constraint: EP02
- Runtime target: approximately 6–8 minutes (not a forced duration).
- 42 still images across 7 parts.
- No short video clips in the final edit.
- Google Flow/Nano Banana stills; Persian narration generated separately with ElevenLabs.
- Claude is the intended post-production assistant.
- Do not invent asset filenames or per-shot timestamps. Build them from the actual delivered media and audio.

---

## نسخهٔ فارسی | گردش کار تولید
1. **توسعه:** چند موضوع متمایز پیشنهاد دهید، جذابیت، تفاوت، امکان روایت و دشواری تولید را بسنجید و برای تأیید ارائه کنید.
2. **تحقیق:** منابع اولیه، شواهد باستان‌شناسی و پژوهش‌های معتبر را بررسی کنید؛ ادعاها و عدم‌قطعیت‌ها را ثبت کنید.
3. **نگارش:** مستر اسکریپت، متن نریشن و متن زیرنویس را جدا تهیه کنید؛ هوک و قوس داستانی را بسازید.
4. **طراحی بصری:** هویت تصویری، لباس و رفرنس مُرَکَّب را قفل کنید؛ شات‌لیست شماره‌دار بسازید.
5. **تولید دارایی و صدا:** تصاویر را کنترل کنید؛ نریشن فارسی را جدا بسازید؛ تلفظ، مکث و کیفیت صدا را بررسی کنید.
6. **تدوین:** ابتدا نریشن واقعی را مبنا قرار دهید؛ ترتیب شات، تایمینگ، حرکت تصاویر ثابت، ترنزیشن، موسیقی، افکت و زیرنویس را تعیین کنید.
7. **کنترل کیفیت:** پیوستگی داستان، صحت تاریخی، تلفظ، میکس، زیرنویس، رزولوشن، نرخ فریم و پخش کامل خروجی را بررسی کنید.
8. **انتشار و تحلیل:** عنوان، کاور، توضیحات، فصل‌ها و کامنت پین‌شده را آماده کنید؛ پس از انتشار فقط آمار واقعی را ثبت و تحلیل کنید.

### محدودیت قطعی اپیزود دوم
۴۲ تصویر ثابت، ۷ بخش و بدون استفاده از کلیپ‌های ویدیویی کوتاه تولیدشده. زمان هدف ۶ تا ۸ دقیقه است. فایل صوتی و تصاویر واقعی باید بررسی شوند؛ تایم‌کد یا نام فایل را حدس نزنید.


## Mandatory cinematic post-production standard
All edits must follow `docs/CINEMATIC-POST-PRODUCTION-STANDARD.md`. Claude and other editing agents are expected to act as senior editors and motion designers: shape a compelling cold open, maintain narrative momentum, vary shot grammar, create intentional motion for stills, design restrained and believable composites, build a layered soundscape and perform full-playback editorial and technical QA. A sequence of images with repetitive zooms, generic transitions or unmotivated effects is not an acceptable final edit.

The editor must proactively identify and improve weak or repetitive passages, while preserving approved story decisions, source assets, historical uncertainty and character continuity. Review the first 30 seconds separately for hook clarity and retention. Do not manufacture activity with arbitrary cuts.

