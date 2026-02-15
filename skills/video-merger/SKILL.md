---
name: Video Merger
description: >
  Merge and concatenate multiple video clips into a single video file.
  Supports same-format fast concat and cross-format re-encoding merge.
---

# 🔗 Video Merger

Skill for combining multiple video clips into one seamless video.

## When To Use This Skill
- User wants to join/merge/concatenate multiple video files
- User wants to combine clips into a compilation
- User has multiple segments and wants a single output

## Commands

### 1. Fast Concat (Same Format/Codec Videos)
When all clips have the same codec, resolution, and frame rate:
```bash
# Create concat list
for f in <file1> <file2> <file3>; do
  echo "file '$f'" >> /tmp/openclaw-video/concat_list.txt
done

# Concat without re-encoding (fastest)
ffmpeg -f concat -safe 0 -i /tmp/openclaw-video/concat_list.txt -c copy "<output>"

# Cleanup
rm /tmp/openclaw-video/concat_list.txt
```

### 2. Re-encode Merge (Different Formats/Resolutions)
When clips have different codecs, resolutions, or frame rates:
```bash
# Normalize all inputs to same format, then concat
ffmpeg \
  -i "<file1>" -i "<file2>" -i "<file3>" \
  -filter_complex "\
    [0:v]scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=30[v0]; \
    [1:v]scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=30[v1]; \
    [2:v]scale=1920:1080:force_original_aspect_ratio=decrease,pad=1920:1080:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=30[v2]; \
    [v0][0:a][v1][1:a][v2][2:a]concat=n=3:v=1:a=1[outv][outa]" \
  -map "[outv]" -map "[outa]" \
  -c:v libx264 -c:a aac "<output>"
```

### 3. Merge with Transition
Add a crossfade transition between clips:
```bash
ffmpeg \
  -i "<file1>" -i "<file2>" \
  -filter_complex "\
    [0:v]scale=1920:1080,setsar=1[v0]; \
    [1:v]scale=1920:1080,setsar=1[v1]; \
    [v0][v1]xfade=transition=fade:duration=1:offset=<transition_offset>[outv]; \
    [0:a][1:a]acrossfade=d=1[outa]" \
  -map "[outv]" -map "[outa]" \
  -c:v libx264 -c:a aac "<output>"
```

**Available transitions:** `fade`, `wipeleft`, `wiperight`, `wipeup`, `wipedown`, `slideleft`, `slideright`, `circlecrop`, `dissolve`, `pixelize`, `diagtl`, `diagtr`

## Pre-Merge Checks
Before merging, analyze all input files:
```bash
for f in <files>; do
  echo "=== $f ==="
  ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate -of compact "$f"
done
```

If formats differ, recommend re-encode merge and confirm target resolution with user.

## User Interaction
1. Collect all input file paths (in desired order)
2. Analyze and compare formats
3. Recommend fast concat or re-encode based on compatibility
4. Ask about transitions (optional)
5. Ask for target resolution if re-encoding (default: 1920x1080)
6. Execute and report output details
