---
name: Video AI Clipper
description: >
  AI-powered intelligent video clipping. Automatically detects highlights,
  key moments, and interesting segments from long videos using audio analysis,
  scene detection, and transcript-based content analysis. Ideal for creating
  short-form content from long recordings, podcasts, streams, and lectures.
---

# 🤖 Video AI Clipper

Skill for intelligent, AI-powered automatic video clipping and highlight detection.

## When To Use This Skill
- User wants to find "best moments" or highlights from a long video
- User wants to create short clips from a podcast, stream, or lecture
- User wants automatic scene detection and splitting
- User wants to extract clips based on specific topics from a transcript

## Strategy Overview

AI clipping combines multiple detection methods:
1. **Scene Detection** — visual cuts and transitions
2. **Audio Energy Analysis** — loud/exciting moments
3. **Transcript Analysis** — topic-based or keyword-based clipping
4. **Silence Detection** — remove dead air, find segment boundaries

## Methods

### 1. Scene Detection (Visual Cuts)
Detect scene changes and split video at those points:
```bash
# Requires: pip install scenedetect[opencv]

# Detect scenes
scenedetect -i "<input>" detect-content --threshold 30 list-scenes -o /tmp/openclaw-video/

# Split at scene boundaries
scenedetect -i "<input>" detect-content --threshold 30 split-video -o /tmp/openclaw-video/
```

The `--threshold` controls sensitivity (lower = more scenes detected):
- `20` — very sensitive, many scenes
- `30` — balanced (default)
- `40` — only major scene changes

### 2. Silence Detection (Find Segment Boundaries)
Detect silence to identify natural break points:
```bash
ffmpeg -i "<input>" -af "silencedetect=noise=-30dB:d=1.5" -f null - 2>&1 | grep "silence_"
```
- `noise=-30dB`: silence threshold (adjust: -50dB more sensitive, -20dB less)
- `d=1.5`: minimum silence duration in seconds

Parse the output to get silence start/end timestamps, then use `video-trimmer` to cut between them.

### 3. Audio Energy Analysis (Loud/Exciting Moments)
Find high-energy audio segments (applause, laughter, excitement):
```bash
# Extract audio levels per second
ffmpeg -i "<input>" -af "astats=metadata=1:reset=1,ametadata=print:key=lavfi.astats.Overall.RMS_level:file=/tmp/openclaw-video/audio_levels.txt" -f null -

# Then analyze audio_levels.txt to find peaks
# Segments where RMS > threshold are likely highlights
```

### 4. Transcript-Based Clipping (Topic/Keyword Search)
```bash
# Step 1: Transcribe with Whisper (with timestamps)
# Requires: pip install openai-whisper
ffmpeg -i "<input>" -vn -acodec pcm_s16le -ar 16000 -ac 1 /tmp/openclaw-video/audio.wav
whisper /tmp/openclaw-video/audio.wav --model base --output_format json --output_dir /tmp/openclaw-video/

# Step 2: The JSON output contains segments with start/end timestamps
# Parse and search for keywords or topics in the transcript

# Step 3: Extract clips at matching timestamps
# Use video-trimmer skill with the detected timestamps
```

**Transcript JSON structure:**
```json
{
  "segments": [
    {
      "start": 12.5,
      "end": 18.3,
      "text": "This is the key insight about..."
    }
  ]
}
```

### 5. Combined Smart Clipping Workflow
The full AI clipping pipeline:

```
1. Transcribe video → get timestamped text
2. Analyze transcript → find topic shifts and key sentences
3. Detect scenes → align with transcript boundaries
4. Detect audio energy → identify exciting moments
5. Score segments → rank by relevance/energy
6. Present top N clips to user → get approval
7. Extract approved clips → use video-trimmer
8. Optionally export for social media → use video-export
```

### 6. Detect & Remove Filler Words / Dead Air
```bash
# Transcribe first, then identify segments with:
# - Long pauses (silence detection)
# - Filler words ("um", "uh", "like", "you know")
# - Off-topic tangents

# After identifying remove-segments, use video-trimmer
# to extract only the good parts and video-merger to
# stitch them together
```

## Dependencies

Check and install required tools:
```bash
# FFmpeg (required)
ffmpeg -version || echo "❌ Install FFmpeg first"

# PySceneDetect (for scene detection)
pip install scenedetect[opencv] 2>/dev/null || echo "⚠️ Optional: pip install scenedetect[opencv]"

# Whisper (for transcription)
pip install openai-whisper 2>/dev/null || echo "⚠️ Optional: pip install openai-whisper"
```

## User Interaction
1. Ask: what type of content? (podcast/stream/lecture/vlog/sports/music)
2. Ask: what clipping method? (auto-detect/keyword-search/highlight-reel)
3. If keyword: ask for target keywords or topics
4. Ask: desired clip length (15s/30s/60s/custom)
5. Ask: how many clips to generate? (top 3/5/10/all)
6. **Always present detected clips with timestamps for user approval before cutting**
7. After approval, extract clips and optionally export for social media

## Output Format
Present detected clips as a table before cutting:

```
🎬 Detected Clips:

| # | Start | End | Duration | Score | Preview Text |
|---|-------|-----|----------|-------|-------------|
| 1 | 05:23 | 06:15 | 52s | ⭐⭐⭐⭐⭐ | "The breakthrough moment was..." |
| 2 | 12:40 | 13:22 | 42s | ⭐⭐⭐⭐ | "When we realized that..." |
| 3 | 28:55 | 29:30 | 35s | ⭐⭐⭐ | [High audio energy segment] |

Which clips would you like to extract? (all / 1,2 / none)
```
