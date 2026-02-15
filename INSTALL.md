# 🎬 Video Clipper — Panduan Install di OpenClaw

## Struktur File

```
~/.openclaw/
├── openclaw.json                          ← EDIT: tambahkan config agent
├── workspace/
│   ├── AGENTS.md                          ← EDIT: tambahkan delegation rules
│   └── skills/                            ← COPY: semua skill folders
│       ├── video-clipper/SKILL.md
│       ├── video-trimmer/SKILL.md
│       ├── video-merger/SKILL.md
│       ├── video-subtitles/SKILL.md
│       ├── video-audio/SKILL.md
│       ├── video-export/SKILL.md
│       └── video-ai-clipper/SKILL.md
└── agents/
    └── video-clipper/                     ← COPY: subagent folder
        ├── IDENTITY.md
        ├── SOUL.md
        ├── AGENTS.md
        └── TOOLS.md
```

---

## Step 1: Install Dependencies

```bash
# FFmpeg (WAJIB)
brew install ffmpeg

# Optional: untuk fitur AI Clipper
pip install openai-whisper scenedetect[opencv]
```

## Step 2: Copy Subagent Files

```bash
# Buat folder subagent
mkdir -p ~/.openclaw/agents/video-clipper

# Copy subagent files
cp agents/video-clipper/IDENTITY.md ~/.openclaw/agents/video-clipper/
cp agents/video-clipper/SOUL.md     ~/.openclaw/agents/video-clipper/
cp agents/video-clipper/AGENTS.md   ~/.openclaw/agents/video-clipper/
cp agents/video-clipper/TOOLS.md    ~/.openclaw/agents/video-clipper/
```

## Step 3: Copy Skill Files

```bash
# Buat folder skills
mkdir -p ~/.openclaw/workspace/skills/video-clipper
mkdir -p ~/.openclaw/workspace/skills/video-trimmer
mkdir -p ~/.openclaw/workspace/skills/video-merger
mkdir -p ~/.openclaw/workspace/skills/video-subtitles
mkdir -p ~/.openclaw/workspace/skills/video-audio
mkdir -p ~/.openclaw/workspace/skills/video-export
mkdir -p ~/.openclaw/workspace/skills/video-ai-clipper

# Copy semua skill
cp skills/video-clipper/SKILL.md    ~/.openclaw/workspace/skills/video-clipper/
cp skills/video-trimmer/SKILL.md    ~/.openclaw/workspace/skills/video-trimmer/
cp skills/video-merger/SKILL.md     ~/.openclaw/workspace/skills/video-merger/
cp skills/video-subtitles/SKILL.md  ~/.openclaw/workspace/skills/video-subtitles/
cp skills/video-audio/SKILL.md      ~/.openclaw/workspace/skills/video-audio/
cp skills/video-export/SKILL.md     ~/.openclaw/workspace/skills/video-export/
cp skills/video-ai-clipper/SKILL.md ~/.openclaw/workspace/skills/video-ai-clipper/
```

## Step 4: Update openclaw.json

Buka file `~/.openclaw/openclaw.json` dan **tambahkan** (jangan timpa) config dari `openclaw_config_snippet.jsonc`:

```bash
# Buka editor
nano ~/.openclaw/openclaw.json
# atau
code ~/.openclaw/openclaw.json
```

Cari atau buat section `"agents"` lalu tambahkan entry `"video-clipper"`:

```jsonc
{
  // ... config lain yang sudah ada ...
  "agents": {
    // ... agent lain yang sudah ada ...
    "video-clipper": {
      "name": "Video Clipper",
      "emoji": "🎬",
      "model": {
        "primary": "claude-sonnet-4-20250514"
      },
      "workspace": "~/.openclaw/agents/video-clipper",
      "skills": [
        "video-clipper",
        "video-trimmer",
        "video-merger",
        "video-subtitles",
        "video-audio",
        "video-export",
        "video-ai-clipper"
      ],
      "tools": {
        "shell": true,
        "files": true,
        "agentToAgent": false
      },
      "sandbox": {
        "enabled": true,
        "allowedPaths": [
          "/tmp/openclaw-video/",
          "~/.openclaw/workspace/"
        ]
      }
    }
  }
}
```

## Step 5: Tambahkan Delegation Rules ke AGENTS.md

Buka `~/.openclaw/workspace/AGENTS.md` dan **tambahkan di bagian bawah** (jangan timpa):

```markdown
## Video Clipper Delegation

When the user requests video editing, clipping, trimming, merging, subtitle,
audio editing, or social media export tasks — delegate to the `video-clipper`
subagent. Do not attempt video processing yourself.

Delegation trigger keywords:
- "clip", "trim", "cut", "potong" (video)
- "merge", "gabung", "concat" (video)
- "subtitle", "caption", "teks"
- "audio", "musik", "music", "sound"
- "export", "tiktok", "reels", "shorts", "youtube"
- "highlight", "moment", "ai clip"
```

## Step 6: Buat Working Directory

```bash
mkdir -p /tmp/openclaw-video
```

## Step 7: Verifikasi

Setelah install, minta OpenClaw:
```
"Tolong list semua skills yang tersedia"
```

Pastikan ke-7 video skills muncul di daftar. Lalu coba:
```
"Potong video /path/to/video.mp4 dari menit 1:00 sampai 2:30"
```

---

## Quick Install (One-Liner)

```bash
# Jalankan dari folder dimana file blueprint ini berada:
mkdir -p ~/.openclaw/agents/video-clipper && \
cp agents/video-clipper/*.md ~/.openclaw/agents/video-clipper/ && \
for skill in video-clipper video-trimmer video-merger video-subtitles video-audio video-export video-ai-clipper; do \
  mkdir -p ~/.openclaw/workspace/skills/$skill && \
  cp skills/$skill/SKILL.md ~/.openclaw/workspace/skills/$skill/; \
done && \
mkdir -p /tmp/openclaw-video && \
echo "✅ Video Clipper subagent installed! Edit ~/.openclaw/openclaw.json to add config."
```
