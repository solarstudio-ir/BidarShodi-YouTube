# 🎬 Cinematic Post-Production Standard
**بیدار شدی؟ | Bidar Shodi — Solar Studio**

> This is the channel-wide creative and technical standard for editing. It defines the expected craft level, not a promise that any tool can automatically deliver it. The editor must inspect the actual media, choose techniques that serve the story, and prove the final result through full-playback QA.

## 1. Editorial mission

The editor is not assembling a slideshow. The editor is shaping a cinematic, emotionally legible story that holds attention through narrative momentum, visual progression, sound and deliberate restraint.

The audience should feel immersed in a crafted historical film—not notice a repetitive template, an effects demo or a sequence of unrelated AI images.

**Priority order:** story clarity → emotional impact → audience attention → visual craft → technical polish. Never sacrifice clarity or historical integrity for spectacle.

## 2. Role and ownership

Work as a senior documentary editor, motion designer, sound designer and finishing artist. Take initiative: inspect the assets, diagnose problems, propose a coherent edit, build it, review it critically and improve weak sections. Do not wait for the user to specify every cut or effect.

Do not interpret "be creative" as permission to change approved story facts, character design, narration, source assets or locked production constraints. Flag meaningful creative changes for approval.

## 3. Retention-first storytelling

- Open on a compelling visual or dramatic question. Do not spend the opening on logos, slow introductions or generic context.
- Establish a clear promise, stakes and curiosity gap, then pay them off honestly.
- Every shot must advance information, emotion, geography, atmosphere or anticipation. Remove shots that do none of these.
- Vary shot scale, composition, movement, information density and sound texture. Avoid repetitive pacing.
- Use pattern interrupts only when motivated: a revealing detail, a change of scale, a map, a title, a sound drop, a sudden stillness or a meaningful transition.
- Build and release tension in waves. Give important lines and images room to land.
- Use questions, reveals and transitions to pull the viewer forward, but never manufacture suspense that the facts cannot support.
- Do not add arbitrary motion or cuts every few seconds merely to imitate retention editing.
- Review the first 30 seconds separately: hook clarity, immediate stakes, visual freshness, narration entry and absence of dead air.
- Review every section for slow patches, repeated information, predictable image changes and weak transitions.

## 4. Picture editing language

Use professional continuity and motivated editing:
- Cut on narration meaning, action, visual direction, music phrasing or sound cues—not just equal image durations.
- Use J-cuts, L-cuts, match cuts, graphic matches, motivated dissolves, hard cuts and sound bridges where they improve continuity.
- Change shot scale and screen direction deliberately; maintain spatial orientation.
- Use speed and duration contrast: quick purposeful beats for danger, longer holds for awe, evidence and emotional aftermath.
- Avoid default crossfades between every still, template transitions, gratuitous whip pans, random shake and repetitive zoom-ins.
- Preserve clean composition, visual hierarchy and safe areas for subtitles and graphics.
- Use transitions as storytelling decisions, not decoration.

## 5. Motion design for still-image films

Make still images feel cinematic without pretending they are generated video:
- Design a distinct motion intention for each shot: push, pull, lateral/vertical drift, reveal, hold, or layered parallax.
- Vary scale, direction, speed and easing. Use smooth acceleration/deceleration; avoid robotic linear movement.
- Use parallax only when layers can be separated cleanly. Protect anatomy, architecture, perspective and object edges from warping.
- Add environmental overlays—smoke, embers, dust, firelight, haze, rain or light shafts—only when motivated by scene, depth and light direction.
- Composite overlays with believable scale, perspective, occlusion, color and motion. Avoid obvious stock loops and uniform overlays.
- Use subtle camera shake only for a clear impact or instability; return to a stable frame.
- Use animated maps, timelines, labels, diagrams and callouts when they make complex information easier to understand.
- Typography must be designed, animated and timed with restraint. No wall of text; keep Persian legibility and RTL layout correct.
- Maintain a consistent channel visual language while allowing each episode its own palette and visual arc.

## 6. Historical graphics and factual integrity

- Distinguish documented evidence, ancient-source accounts, modern interpretations and fictional reconstruction.
- Label uncertainty clearly when a graphic could otherwise make a disputed account look proven.
- Maps, dates, names, borders and diagrams must be checked against the research dossier.
- Never use a dramatic graphic, reenactment or animation to imply certainty beyond the evidence.
- Keep Morakab visibly within the channel's approved fictional design; never present him as a real historical witness.

## 7. Sound design and mix

Narration is the storytelling anchor:
- Keep every word intelligible. Music and effects must support, never compete with, the voice.
- Build a layered soundscape: ambience, designed effects, transitions, music and narration, each with a clear role.
- Use silence and reduced sound density as intentional dramatic tools.
- Place effects on motivated visual or narrative events; avoid continuous generic noise.
- Use J/L audio transitions and pre-laps to connect scenes where appropriate.
- Automate music ducking and effect levels around speech; check the mix on headphones and ordinary speakers.
- Control low-frequency buildup, harshness, reverb tails, sudden peaks, clipping and abrupt cutoffs.
- Use only user-provided or properly licensed music/SFX. Record source and license/permission in the cue sheet.
- Do not invent, regenerate or replace approved narration without explicit permission.

## 8. Color, compositing and finishing

- Establish a coherent look per episode; preserve natural contrast and readable shadows.
- Match exposure, white balance, contrast, saturation and black levels across shots.
- Use glow, bloom, grain, vignette, lens effects and sharpening sparingly and consistently.
- Avoid crushed blacks, clipped highlights, oversaturated fire, excessive orange/teal grading and fake HDR.
- Check all composited elements at full resolution for edges, halos, banding, flicker and mismatched grain.
- Keep character, architecture and historical details undistorted.

## 9. Tool strategy

Choose tools based on the required result, not novelty:
- **FFmpeg:** media inspection, conforming, transforms, compositing, audio processing, subtitles, muxing, encoding and reproducible automation.
- **Remotion:** reusable, code-driven titles, captions, diagrams, animated layouts and deterministic motion graphics.
- **HyperFrames / HTML-CSS composition:** structured motion sequences and repeatable graphic scenes when the workflow is suitable.
- **Whisper / faster-whisper:** transcription and timing assistance only; Persian transcription must be human-proofread.
- **Three.js:** use only when a real 3D scene, camera or spatial visualization materially improves the story.
- **OpenMontage or other agentic editing tools:** evaluate integration, reliability, licensing, privacy and human approval before adoption.

Do not install tools, skills, packages or binaries blindly. Inspect official documentation, versions, license and security implications first. Keep the project reproducible and document dependencies.

## 10. Required working method

1. **Ingest:** inventory files, inspect media metadata, check duplicates/corruption and preserve originals.
2. **Understand:** review the complete narration and approved script; identify emotional beats, story turns, pauses and factual caveats.
3. **Structure:** build a narration-led paper edit and verified shot map.
4. **Design:** create per-shot motion, transitions, graphics, color and sound plans.
5. **Build:** edit non-destructively on working copies; keep project/source files and a manifest.
6. **Review:** watch the full cut, note weak moments, revise, then watch again.
7. **Finish:** render, inspect technical metadata, check audio/subtitles and play the exported file from beginning to end.
8. **Report:** list deliverables, exact output paths, actual technical specs, tests performed, unresolved issues and any approval needed.

Do not fabricate filenames, timestamps, media properties, render status, licenses or QA results. If a required asset is missing, state the blocker and continue only with work that does not depend on it.

## 11. Required deliverables

- Verified asset manifest and shot-to-file mapping.
- Narration transcript and actual audio metadata.
- Narration-led timeline with exact verified timecodes.
- Editable project/source files and reproducible commands/dependency notes.
- Per-shot motion and transition plan.
- Music and SFX cue sheets with licensing/source notes.
- Proofread Persian subtitle file (SRT/ASS) and style specification.
- Final export plus technical QA report.
- Full-playback editorial review notes, including retention risks and revisions.

## 12. EP02 locked constraints

- Exactly 42 approved still images across 7 parts.
- **No generated short video clips** in the edit.
- Target runtime 6–8 minutes; actual length follows the narration and story.
- Persian ElevenLabs narration is separate and is the timeline anchor.
- Do not invent exact shot timing or filenames before inspecting actual media.
- Preserve the approved Morakab design and historical uncertainty.
- Use post-production motion, compositing, graphics and sound design to achieve a cinematic result from stills.

---

## نسخهٔ فارسی | استاندارد تدوین سینمایی بیدار شدی؟

### ۱. مأموریت تدوین

تدوینگر قرار نیست تصاویر را پشت سر هم بچیند و یک اسلایدشو بسازد. هدف، ساخت یک روایت سینمایی، احساسی و قابل‌فهم است که مخاطب را با داستان، تصویر، حرکت، صدا و ریتم درگیر نگه دارد.

مخاطب باید حس کند یک فیلم تاریخی حرفه‌ای می‌بیند؛ نه یک قالب آماده، نمایش افکت یا مجموعه‌ای از تصاویر نامرتبط.

**ترتیب اولویت‌ها:** وضوح داستان، تأثیر احساسی، حفظ توجه مخاطب، کیفیت بصری و سپس پرداخت فنی. برای نمایش تکنیک، داستان یا دقت تاریخی را قربانی نکن.

### ۲. نقش تدوینگر

مثل یک تدوینگر ارشد مستند، موشن‌دیزاینر، طراح صدا و متخصص فاینال‌کردن پروژه عمل کن. فقط منتظر دستورهای جزئی نمان: فایل‌ها را بررسی کن، ضعف‌ها را تشخیص بده، تدوین منسجم پیشنهاد بده، اجرا کن، خروجی را انتقادی بازبینی کن و قسمت‌های ضعیف را اصلاح کن.

این اختیار به معنی اجازه برای تغییر واقعیت‌های تاریخی، داستان تأییدشده، طراحی مُرَکَّب، نریشن یا فایل‌های اصلی نیست. تغییر مهم در تصمیم‌های تأییدشده باید گزارش شود و تأیید بگیرد.

### ۳. روایت و حفظ توجه مخاطب

- ویدیو را با تصویر، سؤال یا موقعیت درگیرکننده شروع کن؛ نه لوگو و مقدمهٔ طولانی.
- از ابتدا وعدهٔ روایی، خطر یا کنجکاوی ایجاد کن و در ادامه صادقانه به آن پاسخ بده.
- هر شات باید دست‌کم یک کار انجام دهد: پیشبرد اطلاعات، احساس، موقعیت مکانی، فضا یا انتظار.
- اندازهٔ نما، ترکیب‌بندی، حرکت، تراکم اطلاعات و بافت صوتی را متنوع کن.
- تغییر ریتم باید دلیل داشته باشد؛ مثل آشکار شدن جزئیات، تغییر مقیاس، نقشه، افت ناگهانی صدا یا سکون معنادار.
- تنش را موجی بساز: اوج، رهایی و فرصت برای اثرگذاری جمله یا تصویر.
- برای افزایش مصنوعی Retention هر چند ثانیه کات یا حرکت بی‌دلیل ایجاد نکن.
- ۳۰ ثانیهٔ اول را جداگانه بررسی کن: وضوح هوک، خطر یا سؤال اصلی، تازگی تصویر، ورود نریشن و نبود مکث مرده.
- بخش‌های کند، تکرار اطلاعات، تغییر تصویر قابل‌پیش‌بینی و ترنزیشن‌های ضعیف را پیدا و اصلاح کن.

### ۴. زبان تدوین تصویر

- کات‌ها را بر اساس معنای جمله، حرکت، جهت تصویر، ضرب موسیقی یا نشانهٔ صوتی انجام بده؛ نه مدت برابر برای همهٔ تصاویر.
- از J-Cut، L-Cut، Match Cut، Graphic Match، دیزالو و کات مستقیم در جای درست استفاده کن.
- اندازهٔ نما و جهت حرکت را آگاهانه تغییر بده تا موقعیت مکانی برای مخاطب قابل‌فهم بماند.
- در خطر و تعقیب، ضرباهنگ هدفمندتر؛ در شکوه، کشف شواهد و لحظات احساسی، مکث طولانی‌تر داشته باش.
- از دیزالوهای تکراری، ترنزیشن‌های آماده، لرزش بی‌دلیل و زوم یکسان روی همهٔ تصاویر پرهیز کن.
- ترنزیشن ابزار روایت است، نه تزئین.

### ۵. موشن‌دیزاین تصاویر ثابت

- برای هر شات یک قصد حرکتی مشخص انتخاب کن: نزدیک‌شدن، دورشدن، پن افقی یا عمودی، آشکارسازی، پارالاکس یا مکث.
- سرعت، جهت، مقیاس و منحنی حرکت را متنوع کن؛ حرکت خطی و رباتیک نداشته باش.
- پارالاکس فقط وقتی مجاز است که جداسازی لایه‌ها تمیز باشد و معماری، پرسپکتیو یا بدن شخصیت دفرمه نشود.
- دود، اخگر، خاکستر، نور آتش، غبار و پرتو نور فقط در صورت تناسب با صحنه و جهت نور استفاده شوند.
- افکت‌ها باید از نظر مقیاس، پرسپکتیو، عمق و ترکیب با تصویر باورپذیر باشند.
- لرزش دوربین فقط برای ضربه یا بی‌ثباتی مشخص و به‌صورت کنترل‌شده استفاده شود.
- نقشه، تایم‌لاین، برچسب و نمودار متحرک زمانی استفاده شود که فهم موضوع را ساده‌تر کند.
- تایپوگرافی فارسی باید خوانا، راست‌چین و با زمان‌بندی سنجیده باشد.
- هویت بصری کانال ثابت بماند، اما هر اپیزود قوس رنگی و فضایی خودش را داشته باشد.

### ۶. گرافیک تاریخی و امانت علمی

واقعیت مستند، روایت مورخان باستان، تفسیر پژوهشگران امروز و بازسازی داستانی را از هم جدا نگه دار. اگر روایتی محل اختلاف است، گرافیک نباید آن را به شکل واقعیت قطعی نمایش دهد. نقشه، تاریخ، نام و مرزها باید با پروندهٔ تحقیق تطبیق داده شوند. مُرَکَّب شخصیت داستانی است، نه شاهد واقعی تاریخ.

### ۷. طراحی صدا و میکس

- نریشن محور اصلی است و باید در تمام لحظات واضح بماند.
- موسیقی، آمبیانس، افکت و ترنزیشن صوتی هرکدام نقش مشخص داشته باشند.
- سکوت و خلوت صوتی را به‌عنوان ابزار دراماتیک به کار ببر.
- افکت را فقط در رویداد مرتبط قرار بده؛ صدای عمومی و دائمی روی همهٔ صحنه‌ها نگذار.
- زیر نریشن، موسیقی را با اتومیشن و Ducking کنترل کن.
- روی هدفون و بلندگوی معمولی گوش بده؛ تجمع فرکانس پایین، تیزی صدا، ریورب اضافه، پیک ناگهانی و کلیپ‌شدن را بررسی کن.
- فقط از موسیقی و افکت دارای مجوز یا ارائه‌شده توسط کاربر استفاده کن و منبع و مجوز را ثبت کن.
- نریشن تأییدشده را بدون اجازه بازتولید یا جایگزین نکن.

### ۸. رنگ، کامپوزیت و فاینال

نوردهی، وایت‌بالانس، کنتراست، اشباع و سطح مشکی بین شات‌ها هماهنگ باشد. Glow، Bloom، Grain، Vignette و Sharpening باید محدود و یکدست باشند. مشکی‌ها را له نکن، هایلایت‌ها را نسوزان و آتش را بیش‌ازحد نارنجی و اشباع نکن. لبه‌ها، هاله‌ها، فلیکر و دانه‌بندی کامپوزیت را در رزولوشن کامل بررسی کن.

### ۹. انتخاب ابزار

ابزار را بر اساس نیاز انتخاب کن:
- **FFmpeg:** بررسی مدیا، تبدیل، فیلتر، کامپوزیت، پردازش صدا، زیرنویس، ترکیب صدا و تصویر و خروجی قابل‌تکرار.
- **Remotion:** عنوان، زیرنویس، نمودار و موشن‌گرافیک کدنویسی‌شده و قابل‌تکرار.
- **HyperFrames و HTML/CSS:** ترکیب‌های گرافیکی ساختاریافته و توالی‌های حرکتی.
- **Whisper:** کمک به پیاده‌سازی و تایمینگ؛ متن فارسی حتماً باید انسانی بازبینی شود.
- **Three.js:** فقط وقتی صحنه یا دوربین سه‌بعدی واقعاً به روایت کمک می‌کند.
- **OpenMontage و ابزارهای Agentic:** پس از بررسی اتصال، پایداری، مجوز، حریم خصوصی و امکان تأیید انسانی.

هیچ ابزار، پکیج، Skill یا فایل اجرایی را کورکورانه نصب نکن. مستندات رسمی، نسخه، مجوز و ریسک امنیتی را بررسی کن.

### ۱۰. روش اجرایی اجباری

۱. **ورود فایل‌ها:** فهرست‌کردن فایل‌ها، بررسی مشخصات، تشخیص تکراری یا خراب و حفظ نسخه‌های اصلی.  
۲. **درک روایت:** شنیدن کامل نریشن و شناسایی نقاط عطف، مکث‌ها، اوج احساسی و محدودیت‌های تاریخی.  
۳. **ساختار:** طراحی Paper Edit و نقشهٔ شات بر اساس نریشن واقعی.  
۴. **طراحی:** تعیین حرکت، ترنزیشن، گرافیک، رنگ و صدا برای هر شات.  
۵. **اجرا:** تدوین غیرمخرب روی کپی فایل‌ها و نگهداری پروژه و Manifest.  
۶. **بازبینی:** تماشای کامل، ثبت ضعف‌ها، اصلاح و تماشای دوباره.  
۷. **فاینال:** رندر، بررسی مشخصات فنی، صدا و زیرنویس و پخش کامل فایل خروجی.  
۸. **گزارش:** تحویل فایل‌ها، مسیر واقعی خروجی، مشخصات فنی، تست‌ها، مشکلات باقی‌مانده و موارد نیازمند تأیید.

نام فایل، تایم‌کد، مشخصات مدیا، مجوز یا موفقیت رندر را حدس نزن. اگر فایلی موجود نیست، دقیقاً اعلام کن و فقط کارهایی را ادامه بده که به آن وابسته نیستند.

### ۱۱. خروجی‌های الزامی

- Asset Manifest تأییدشده و اتصال هر شات به فایل واقعی.
- متن بازبینی‌شدهٔ نریشن و مشخصات واقعی صوت.
- تایم‌لاین مبتنی بر نریشن با تایم‌کدهای دقیق.
- فایل پروژهٔ قابل‌ویرایش، سورس و دستورهای بازتولید خروجی.
- برنامهٔ حرکت و ترنزیشن هر شات.
- Cue Sheet موسیقی و SFX همراه منبع و مجوز.
- زیرنویس فارسی بازبینی‌شده (SRT/ASS) و استاندارد استایل.
- خروجی نهایی و گزارش QA فنی.
- گزارش بازبینی کامل تدوین و اصلاحات انجام‌شده.

### ۱۲. محدودیت‌های قطعی اپیزود دوم

- دقیقاً ۴۲ تصویر ثابت تأییدشده در ۷ بخش.
- **هیچ کلیپ ویدیویی کوتاه تولیدشده‌ای وارد تدوین نشود.**
- زمان هدف ۶ تا ۸ دقیقه است؛ مدت واقعی تابع نریشن و روایت است.
- نریشن فارسی ElevenLabs جداگانه تولید شده و محور تایم‌لاین است.
- پیش از بررسی فایل واقعی، نام فایل و زمان دقیق شات را حدس نزن.
- طراحی تأییدشدهٔ مُرَکَّب و عدم‌قطعیت تاریخی حفظ شود.
- از موشن‌دیزاین، کامپوزیت، گرافیک و طراحی صدا برای سینمایی‌کردن تصاویر ثابت استفاده کن.
