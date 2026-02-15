# 🎬 OpenClaw Video Clipper

A complete video clipper subagent system for [OpenClaw](https://openclaw.ai) — the open-source AI agent platform.

## Features

| Skill | Description |
|---|---|
| 🎬 `video-clipper` | Main orchestrator — routes tasks to sub-skills |
| ✂️ `video-trimmer` | Trim, cut, split, extract video segments |
| 🔗 `video-merger` | Merge clips with transitions (fade, wipe, dissolve) |
| 📝 `video-subtitles` | Add subtitles, text overlays, auto-generate via Whisper |
| 🎵 `video-audio` | Replace/mix audio, adjust volume, extract audio |
| 📱 `video-export` | Export presets for TikTok, Reels, Shorts, YouTube, Twitter |
| 🤖 `video-ai-clipper` | AI-powered highlight detection & smart clipping |

## Quick Install

```bash
# Clone the repo
git clone https://github.com/123boko/openclaw-video-clipper.git
cd openclaw-video-clipper

# Install FFmpeg (required)
brew install ffmpeg

# One-liner deploy to OpenClaw
mkdir -p ~/.openclaw/agents/video-clipper && \
cp agents/video-clipper/*.md ~/.openclaw/agents/video-clipper/ && \
for skill in video-clipper video-trimmer video-merger video-subtitles video-audio video-export video-ai-clipper; do \
  mkdir -p ~/.openclaw/workspace/skills/$skill && \
  cp skills/$skill/SKILL.md ~/.openclaw/workspace/skills/$skill/; \
done && \
mkdir -p /tmp/openclaw-video && \
echo "✅ Video Clipper subagent installed!"
```

Then add the config to `~/.openclaw/openclaw.json` — see [INSTALL.md](INSTALL.md) for details.

## Optional Dependencies

```bash
# For AI-powered clipping (auto-detect highlights)
pip install openai-whisper scenedetect[opencv]
```

## Documentation

- 📋 [INSTALL.md](INSTALL.md) — Full step-by-step install guide
- ⚙️ [openclaw_config_snippet.jsonc](openclaw_config_snippet.jsonc) — Config for openclaw.json

## License

MIT
