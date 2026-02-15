---
name: Video Audio Editor
description: >
  Edit, replace, add, mix, and adjust audio tracks in video files.
  Supports background music, volume control, audio extraction, muting,
  and multi-track audio mixing.
---

# 🎵 Video Audio Editor

Skill for all audio-related operations on video files.

## When To Use This Skill
- User wants to add background music to a video
- User wants to replace the audio track
- User wants to adjust volume levels
- User wants to extract audio from video
- User wants to mute a video or specific segments
- User wants to mix multiple audio tracks

## Commands

### 1. Replace Audio Track
Remove original audio and add new audio:
```bash
ffmpeg -i "<video_input>" -i "<audio_input>" -c:v copy -c:a aac -map 0:v:0 -map 1:a:0 -shortest "<output>"
```

### 2. Add Background Music (Mix with Original Audio)
```bash
ffmpeg -i "<video_input>" -i "<music_file>" \
  -filter_complex "[0:a]volume=1.0[orig];[1:a]volume=0.3[music];[orig][music]amix=inputs=2:duration=first[outa]" \
  -map 0:v -map "[outa]" -c:v copy -c:a aac "<output>"
```
Adjust `volume=0.3` for music level (0.0–1.0).

### 3. Adjust Volume
```bash
# Increase volume by 50%
ffmpeg -i "<input>" -filter:a "volume=1.5" -c:v copy -c:a aac "<output>"

# Decrease volume to 50%
ffmpeg -i "<input>" -filter:a "volume=0.5" -c:v copy -c:a aac "<output>"

# Normalize audio (auto-level)
ffmpeg -i "<input>" -filter:a "loudnorm=I=-16:TP=-1.5:LRA=11" -c:v copy -c:a aac "<output>"
```

### 4. Mute Entire Video
```bash
ffmpeg -i "<input>" -c:v copy -an "<output>"
```

### 5. Mute a Specific Time Range
```bash
ffmpeg -i "<input>" -af "volume=enable='between(t,<start_sec>,<end_sec>)':volume=0" -c:v copy -c:a aac "<output>"
```

### 6. Extract Audio Only
```bash
# Extract as MP3
ffmpeg -i "<input>" -vn -acodec libmp3lame -q:a 2 "<output>.mp3"

# Extract as WAV (lossless)
ffmpeg -i "<input>" -vn -acodec pcm_s16le "<output>.wav"

# Extract as AAC
ffmpeg -i "<input>" -vn -acodec aac -b:a 192k "<output>.m4a"
```

### 7. Add Audio Fade In/Out
```bash
# Fade in first 3 seconds, fade out last 3 seconds
DURATION=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "<input>")
FADE_OUT_START=$(echo "$DURATION - 3" | bc)

ffmpeg -i "<input>" -af "afade=t=in:ss=0:d=3,afade=t=out:st=$FADE_OUT_START:d=3" -c:v copy -c:a aac "<output>"
```

### 8. Delay Audio (Fix Sync Issues)
```bash
# Delay audio by 0.5 seconds
ffmpeg -i "<input>" -itsoffset 0.5 -i "<input>" -map 0:v -map 1:a -c copy "<output>"

# Advance audio by 0.5 seconds
ffmpeg -i "<input>" -itsoffset -0.5 -i "<input>" -map 0:v -map 1:a -c copy "<output>"
```

## Audio Analysis
Check audio properties before editing:
```bash
ffprobe -v error -show_entries stream=codec_name,sample_rate,channels,bit_rate -select_streams a -of json "<input>"
```

## User Interaction
1. Ask: what audio operation? (add/replace/adjust/extract/mute/mix)
2. If adding music: ask for music file path and desired volume level
3. If adjusting: ask for target volume or if they want auto-normalization
4. If extracting: ask for output format (MP3/WAV/AAC)
5. Execute and verify audio sync visually if possible
