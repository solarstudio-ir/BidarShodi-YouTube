# 🧰 AI Skills & Tools Index | فهرست مهارت‌ها و ابزارها

This is a **curated routing catalog**, not a claim that every item is installed. Always check the upstream README, current release, supported agent, platform prerequisites and license before installation. Prefer the narrowest maintained tool that solves the task. Do not install every item by default.

## A. Channel-native skills in this repository
- `bidar-shodi-episode-producer`: orchestrates the complete episode workflow; portable skill under `skills/bidar-shodi-episode-producer/SKILL.md`.
These are original Bidar Shodi playbooks, designed to be portable across agents. Read the matching `SKILL.md`:
- `CHANNEL-STRATEGIST`: channel strategy, topic research, packaging and ideation.
- `HISTORICAL-RESEARCHER`: primary-source and archaeology-aware fact checking.
- `PERSIAN-SCRIPTWRITER`: immersive Persian scripts, voice and subtitle outputs.
- `STORYBOARD-DIRECTOR`: visual development, shot lists, prompts and continuity.
- `POST-PRODUCTION-EDITOR`: timeline, still-image motion, audio, edit handoff and QA.
- `YOUTUBE-PUBLISHER`: upload package, metadata and release checklist.
- `ANALYTICS-STRATEGIST`: CTR, retention and experiment design.

## B. Editing, media processing and transcription
| Tool / project | Type | Best use | Source |
|---|---|---|---|
| FFmpeg | CLI / media framework | Encode, filter, mux, audio processing and exports | https://ffmpeg.org/ |
| FFmpeg Skill (kajisho5) | Agent skill + local tools/MCP | Structured local edit operations, captions, audio, verification | https://github.com/kajisho5/ffmpeg-skill |\n| Claude FFmpeg Skill (ychoi-kr) | Claude Code skill / reference playbook | FFmpeg command recipes and editing workflows; compare against the maintained typed-tool option above | https://github.com/ychoi-kr/claude-ffmpeg-skill |
| Agent Video Editing Skills | Multi-agent skill collection | FFmpeg, Remotion, MoviePy, captions, voiceover and export playbooks | https://github.com/iamaanahmad/agents-video-editing-skills |
| Whisper | Speech recognition model/CLI | Transcription and timestamped text; review Persian output | https://github.com/openai/whisper |
| faster-whisper | Whisper implementation | Efficient local transcription | https://github.com/SYSTRAN/faster-whisper |
| yt-dlp | CLI downloader | Authorized downloads and media metadata; respect copyright/platform terms | https://github.com/yt-dlp/yt-dlp |
| Ghost Editor | Editing project / skill | Automated talking-head rough-cut workflow; upstream currently documents Mac/Apple Silicon requirements and is not a direct fit for a still-image historical documentary | https://github.com/kurbaitaev/ghost-editor |
| Claude Shorts | Claude-oriented project/skill | Repurpose long-form source into vertical Shorts; optional, not part of EP02 edit | https://github.com/AgriciDaniel/claude-shorts |
| auto-editor | CLI | Silence/segment-based rough cuts | https://github.com/WyattBlue/auto-editor |
| MoviePy | Python library | Programmatic timeline and compositing when FFmpeg alone is awkward | https://github.com/Zulko/moviepy |

## C. Motion graphics, animation and code-driven video
| Tool / project | Type | Best use | Source |
|---|---|---|---|
| Remotion | React video framework | Programmatic video, captions, reusable motion components | https://www.remotion.dev/ |
| Official Remotion Skills | Agent skills | Official best practices for Remotion workflows | https://github.com/remotion-dev/skills |
| HyperFrames | HTML/CSS video framework + agent workflows | Deterministic timeline and motion graphics rendered to video | https://github.com/heygen-com/hyperframes |
| OpenMontage | Agentic video production system | End-to-end research, assets, editing and composition pipelines | https://github.com/calesthio/OpenMontage |
| Video Shotcraft | Agent skill / Remotion recipes | Shot design, storyboard recipes, cinematic motion and previews | https://github.com/Vincentwei1021/video-shotcraft |
| Motion Skills | Agent skill collection | Motion design and animation guidance | https://github.com/iart-ai/motion-skills |
| MotionClone | Video/motion recreation tool | Analyze/recreate motion references; upstream states no project-wide open-source license is assigned, so do not assume commercial/redistribution rights | https://github.com/blixvip/MotionClone |
| Three.js | JavaScript 3D library | Custom 3D scenes, camera work and WebGL graphics | https://threejs.org/ |
| Three.js Skills | Agent skills | Agent guidance for Three.js scenes and animation | https://github.com/cloudai-x/threejs-skills |
| Lottie | Animation format/tooling | Lightweight vector motion graphics | https://github.com/airbnb/lottie-web |

## D. Discovery directories (indexes, not necessarily installable skills)
- **Awesome Agent Video Skills:** https://github.com/clonn/awesome-agent-video-skills
- **Awesome Video Skills:** https://github.com/Amal-David/awesome-video-skills
- **Awesome AI Video Agents:** https://github.com/vargHQ/awesome-ai-video-agents
- **Awesome AI Video Creation:** https://github.com/ZanePoe/awesome_ai_video_creation

Use directories to discover candidates, then verify the upstream project's own repository. Star count is not proof of quality or compatibility.

## E. Routing by task
| Task | Start with | Add when needed |
|---|---|---|
| New episode idea / CTR packaging | CHANNEL-STRATEGIST | current YouTube research and analytics |
| Ancient history research | HISTORICAL-RESEARCHER | primary sources, academic publications, museum/archaeology sources |
| Persian narration script | PERSIAN-SCRIPTWRITER | ElevenLabs exact model documentation |
| 42 still-image storyboard | STORYBOARD-DIRECTOR | image generation tool and approved references |
| EP02 still-image edit | POST-PRODUCTION-EDITOR + FFmpeg | Whisper only if transcript/timing needs verification; Remotion/HyperFrames for complex titles |
| Create animated captions / motion titles | Remotion Skills or HyperFrames | FFmpeg for final mux/export |
| Generate transcript / subtitles | Whisper or faster-whisper | manual Persian proofread |
| Extract authorized reference media | yt-dlp | FFmpeg for conversion/probing |
| Create 3D shot or scene | Three.js Skills | Three.js |
| Long-form to Shorts | Claude Shorts or Remotion | Whisper + FFmpeg; only when a Shorts task is approved |
| Full autonomous production pipeline | OpenMontage | inspect integrations and ensure human approval gates |

## F. Installation and security rules
1. Pin a release or commit when reproducibility matters.
2. Read license and dependencies; check platform support (Windows/macOS/Linux).
3. Prefer official installation instructions. Avoid piping unreviewed remote scripts into a shell.
4. Keep secrets, API keys, private voice files and unreleased footage out of Git.
5. Do not vendor third-party source code into this repository unless its license allows it and attribution is preserved.
6. A link in this catalog does not mean the tool is installed or connected.
7. Before a production edit, run a small test on copies of sample media and verify the result.


## Mandatory post-production quality standard
Before any edit, read `docs/CINEMATIC-POST-PRODUCTION-STANDARD.md`. This is the channel-wide quality bar for Claude and every editing agent: cinematic story-led editing, retention review, intentional still-image motion, professional motion graphics/compositing, layered sound design, Persian typography and full-playback QA. A repetitive slideshow or generic effects-template edit is not acceptable.
