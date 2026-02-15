---
name: Video Export
description: >
  Export and convert videos optimized for social media platforms including
  TikTok, Instagram Reels, YouTube Shorts, Twitter/X, Facebook, and LinkedIn.
  Handles aspect ratio, resolution, duration limits, and platform-specific encoding.
---

# 📱 Video Export for Social Media

Skill for exporting videos with platform-specific optimizations.

## When To Use This Skill
- User wants to export video for a specific social media platform
- User wants to resize/crop video for vertical (9:16), square (1:1), or landscape (16:9)
- User wants to ensure video meets platform requirements
- User wants batch export for multiple platforms at once

## Platform Specifications

| Platform | Aspect Ratio | Resolution | Max Duration | Max Size | Format |
|---|---|---|---|---|---|
| TikTok | 9:16 | 1080×1920 | 10 min | 287 MB | MP4 H.264 |
| Instagram Reels | 9:16 | 1080×1920 | 90 sec | 250 MB | MP4 H.264 |
| YouTube Shorts | 9:16 | 1080×1920 | 60 sec | — | MP4 H.264 |
| Instagram Feed | 1:1 / 4:5 | 1080×1080 / 1080×1350 | 60 sec | 250 MB | MP4 H.264 |
| YouTube | 16:9 | 1920×1080 / 3840×2160 | 12 hr | 256 GB | MP4 H.264 |
| Twitter/X | 16:9 / 1:1 | 1920×1080 | 2:20 min | 512 MB | MP4 H.264 |
| Facebook | 16:9 / 9:16 / 1:1 | 1920×1080 | 240 min | 10 GB | MP4 H.264 |
| LinkedIn | 16:9 / 1:1 / 9:16 | 1920×1080 | 10 min | 5 GB | MP4 H.264 |

## Commands

### 1. Export for TikTok / Reels / Shorts (Vertical 9:16)
```bash
ffmpeg -i "<input>" \
  -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2:black,setsar=1" \
  -c:v libx264 -preset medium -crf 23 -profile:v high -level 4.0 \
  -c:a aac -b:a 128k -ar 44100 \
  -movflags +faststart \
  -t <max_duration> \
  "<output>"
```

### 2. Export for Instagram Feed (Square 1:1)
```bash
ffmpeg -i "<input>" \
  -vf "scale=1080:1080:force_original_aspect_ratio=decrease,pad=1080:1080:(ow-iw)/2:(oh-ih)/2:black,setsar=1" \
  -c:v libx264 -preset medium -crf 23 \
  -c:a aac -b:a 128k \
  -movflags +faststart \
  -t 60 \
  "<output>"
```

### 3. Export for YouTube (Landscape 16:9)
```bash
ffmpeg -i "<input>" \
  -vf "scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2:black,setsar=1" \
  -c:v libx264 -preset slow -crf 18 -profile:v high \
  -c:a aac -b:a 192k -ar 48000 \
  -movflags +faststart \
  "<output>"
```

### 4. Smart Crop (Center Crop for Aspect Ratio Change)
Instead of black bars, crop to fill:
```bash
# Landscape → Vertical (center crop)
ffmpeg -i "<input>" \
  -vf "crop=ih*9/16:ih,scale=1080:1920,setsar=1" \
  -c:v libx264 -preset medium -crf 23 \
  -c:a aac -b:a 128k \
  -movflags +faststart \
  "<output>"

# Vertical → Square (center crop)
ffmpeg -i "<input>" \
  -vf "crop=iw:iw,scale=1080:1080,setsar=1" \
  -c:v libx264 -preset medium -crf 23 \
  -c:a aac -b:a 128k \
  "<output>"
```

### 5. Batch Export (Multiple Platforms at Once)
```bash
INPUT="<input>"
BASE="/tmp/openclaw-video/export"
mkdir -p "$BASE"

# TikTok
ffmpeg -i "$INPUT" -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2:black" -c:v libx264 -crf 23 -c:a aac -b:a 128k -movflags +faststart "$BASE/tiktok.mp4"

# YouTube
ffmpeg -i "$INPUT" -vf "scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2:black" -c:v libx264 -crf 18 -c:a aac -b:a 192k -movflags +faststart "$BASE/youtube.mp4"

# Instagram Square
ffmpeg -i "$INPUT" -vf "scale=1080:1080:force_original_aspect_ratio=decrease,pad=1080:1080:(ow-iw)/2:(oh-ih)/2:black" -c:v libx264 -crf 23 -c:a aac -b:a 128k -movflags +faststart "$BASE/instagram_square.mp4"

echo "✅ Exported to $BASE/"
ls -lh "$BASE/"
```

### 6. Compress for File Size Limit
```bash
# Calculate target bitrate for desired file size
# bitrate = (target_size_MB * 8192) / duration_seconds
TARGET_SIZE_MB=250
DURATION=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "<input>")
BITRATE=$(echo "($TARGET_SIZE_MB * 8192) / $DURATION" | bc)

ffmpeg -i "<input>" \
  -c:v libx264 -b:v ${BITRATE}k -pass 1 -an -f null /dev/null && \
ffmpeg -i "<input>" \
  -c:v libx264 -b:v ${BITRATE}k -pass 2 -c:a aac -b:a 128k \
  -movflags +faststart "<output>"
```

## User Interaction
1. Ask: which platform(s)?
2. Ask: letterbox (black bars) or crop to fill?
3. Check duration against platform limits — warn if too long
4. Check file size against platform limits — offer compression if needed
5. Execute and report all output details
6. If batch: list all outputs with sizes
