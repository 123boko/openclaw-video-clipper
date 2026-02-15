---
name: Video Subtitles
description: >
  Add subtitles, text overlays, and captions to videos. Supports SRT/ASS subtitle
  files, hardcoded (burned-in) subtitles, and dynamic text overlays with custom styling.
---

# 📝 Video Subtitles & Text Overlay

Skill for adding text, subtitles, and captions to video files.

## When To Use This Skill
- User wants to add subtitles (from SRT/ASS file or manual text)
- User wants burned-in (hardcoded) captions
- User wants text overlays (title cards, watermarks, lower thirds)
- User wants auto-generated subtitles from audio

## Commands

### 1. Burn-In Subtitles from SRT File
```bash
ffmpeg -i "<input>" -vf "subtitles=<subtitle_file.srt>:force_style='FontName=Arial,FontSize=24,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,Outline=2'" -c:v libx264 -c:a copy "<output>"
```

### 2. Burn-In Subtitles from ASS File (Styled)
```bash
ffmpeg -i "<input>" -vf "ass=<subtitle_file.ass>" -c:v libx264 -c:a copy "<output>"
```

### 3. Add Soft Subtitles (Toggleable by Player)
```bash
ffmpeg -i "<input>" -i "<subtitle_file.srt>" -c copy -c:s mov_text -metadata:s:s:0 language=<lang_code> "<output>"
```

### 4. Add Text Overlay (Static)
```bash
ffmpeg -i "<input>" -vf "drawtext=text='<text>':fontfile=/path/to/font.ttf:fontsize=48:fontcolor=white:borderw=3:bordercolor=black:x=(w-text_w)/2:y=h-th-50" -c:v libx264 -c:a copy "<output>"
```

**Position presets:**
- Center: `x=(w-text_w)/2:y=(h-text_h)/2`
- Top center: `x=(w-text_w)/2:y=50`
- Bottom center: `x=(w-text_w)/2:y=h-th-50`
- Top left: `x=20:y=20`
- Bottom right: `x=w-tw-20:y=h-th-20`

### 5. Add Timed Text (Appears/Disappears)
```bash
ffmpeg -i "<input>" -vf "drawtext=text='<text>':fontsize=36:fontcolor=white:borderw=2:bordercolor=black:x=(w-text_w)/2:y=h-th-60:enable='between(t,<start_sec>,<end_sec>)'" -c:v libx264 -c:a copy "<output>"
```

### 6. Auto-Generate Subtitles (Using Whisper)
```bash
# Requires: pip install openai-whisper
# Step 1: Extract audio
ffmpeg -i "<input>" -vn -acodec pcm_s16le -ar 16000 -ac 1 /tmp/openclaw-video/audio.wav

# Step 2: Transcribe with Whisper
whisper /tmp/openclaw-video/audio.wav --model base --output_format srt --output_dir /tmp/openclaw-video/

# Step 3: Burn-in the generated subtitles
ffmpeg -i "<input>" -vf "subtitles=/tmp/openclaw-video/audio.srt:force_style='FontSize=22,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,Outline=2,BackColour=&H80000000'" -c:v libx264 -c:a copy "<output>"

# Cleanup
rm /tmp/openclaw-video/audio.wav /tmp/openclaw-video/audio.srt
```

### 7. Create SRT File from User Input
When user provides subtitle text with timestamps, generate the SRT:
```
1
00:00:01,000 --> 00:00:04,000
First subtitle line

2
00:00:05,000 --> 00:00:08,000
Second subtitle line
```
Save to `/tmp/openclaw-video/custom_subs.srt` and then burn-in.

## Style Options
When user asks for custom styling, these FFmpeg subtitle style parameters are available:
- **FontName**: Arial, Helvetica, Impact, etc.
- **FontSize**: 16–72 (default: 24)
- **PrimaryColour**: `&H00FFFFFF` (white), `&H0000FFFF` (yellow), `&H000000FF` (red)
- **OutlineColour**: `&H00000000` (black outline)
- **Outline**: 1–4 (thickness)
- **Shadow**: 0–3
- **Bold**: 0 or 1
- **Alignment**: 2 (bottom-center), 8 (top-center), 5 (middle)

## User Interaction
1. Ask: subtitle file provided, manual text, or auto-generate from audio?
2. Ask: burned-in (hardcoded) or soft (toggleable)?
3. Ask for styling preferences (or use sensible defaults)
4. If auto-generate: confirm Whisper model size (tiny/base/small/medium/large)
5. Execute and preview
