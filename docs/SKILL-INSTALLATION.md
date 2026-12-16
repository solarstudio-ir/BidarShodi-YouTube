# 🧰 Installing Bidar Shodi Skills | نصب Skillها

## Claude Code
Claude Code discovers project-level skills from `.claude/skills/<skill-name>/SKILL.md` and user-level skills from `~/.claude/skills/`. This repository keeps portable skills under `skills/` for discoverability by all agents. To enable the episode producer skill in Claude Code, copy its folder to the project-level location:

```powershell
New-Item -ItemType Directory -Force .claude/skills
Copy-Item -Recurse skills/bidar-shodi-episode-producer .claude/skills/
```

To enable the other specialist skills, copy the required folders into `.claude/skills/` as well. Avoid duplicate conflicting skill names.

## Claude.ai
Custom skills can be packaged as ZIP files and uploaded in Claude's Skills settings where supported by the user's plan/workspace. Package each skill folder with its `SKILL.md` and any referenced files. Do not upload the entire repository as a skill; upload the skill folder(s).

## Other AI agents
- Read `AGENTS.md` as the repository-wide contract.
- Read `skills/README.md` to route tasks.
- Most agent frameworks can consume the Markdown skill files directly; adapt the loading mechanism to that agent's supported convention.
- The presence of a skill file does not mean the external tool (FFmpeg, Whisper, yt-dlp, Remotion, etc.) is installed.

## Important distinction
Skills are instruction packages; FFmpeg, Whisper and yt-dlp are tools/models/CLIs; Remotion and Three.js are development frameworks/libraries; Awesome lists are discovery indexes. Installation, licensing and runtime requirements differ.

## Official references
- Claude skill creation: https://support.claude.com/en/articles/12512198-how-to-create-custom-skills
- Agent Skills overview: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
- FFmpeg: https://ffmpeg.org/
- Whisper: https://github.com/openai/whisper
- yt-dlp: https://github.com/yt-dlp/yt-dlp
