---
name: Video Trimmer
description: >
  Trim, cut, and extract segments from video files using FFmpeg.
  Supports precise timestamp-based cutting, splitting videos into parts,
  and removing unwanted sections.
---

# ✂️ Video Trimmer

Skill for cutting and trimming video segments with precision.

## When To Use This Skill
- User wants to cut a specific segment (start–end) from a video
- User wants to split a video into multiple parts
- User wants to remove a section from a video
- User provides timestamps or time ranges

## Commands

### 1. Trim a Segment (Extract)
Extract from start time to end time:
```bash
ffmpeg -i "<input>" -ss <start_time> -to <end_time> -c:v libx264 -c:a aac -avoid_negative_ts make_zero "<output>"
```

**Time format examples:**
- `00:01:30` — 1 minute 30 seconds
- `90` — 90 seconds
- `00:01:30.500` — 1 min 30.5 seconds

### 2. Trim by Duration
Extract from start time for a specific duration:
```bash
ffmpeg -i "<input>" -ss <start_time> -t <duration> -c:v libx264 -c:a aac "<output>"
```

### 3. Fast Trim (Stream Copy — No Re-encoding)
Much faster but less precise on keyframes:
```bash
ffmpeg -i "<input>" -ss <start_time> -to <end_time> -c copy -avoid_negative_ts make_zero "<output>"
```

### 4. Split Video Into Equal Parts
```bash
# Get total duration first
DURATION=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "<input>")

# Calculate segment duration
SEGMENT=$((DURATION / <num_parts>))

# Generate segments
for i in $(seq 0 $((<num_parts> - 1))); do
  START=$(echo "$i * $SEGMENT" | bc)
  ffmpeg -i "<input>" -ss $START -t $SEGMENT -c:v libx264 -c:a aac "<output_part_$((i+1))>.mp4"
done
```

### 5. Remove a Section (Keep Before + After)
Remove from `CUT_START` to `CUT_END`:
```bash
# Part before the cut
ffmpeg -i "<input>" -to <cut_start> -c:v libx264 -c:a aac "/tmp/openclaw-video/before.mp4"

# Part after the cut
ffmpeg -i "<input>" -ss <cut_end> -c:v libx264 -c:a aac "/tmp/openclaw-video/after.mp4"

# Create concat list
echo "file 'before.mp4'" > /tmp/openclaw-video/concat.txt
echo "file 'after.mp4'" >> /tmp/openclaw-video/concat.txt

# Merge
ffmpeg -f concat -safe 0 -i /tmp/openclaw-video/concat.txt -c copy "<output>"

# Cleanup temp
rm /tmp/openclaw-video/before.mp4 /tmp/openclaw-video/after.mp4 /tmp/openclaw-video/concat.txt
```

## User Interaction
1. Ask for **input file path** if not provided
2. Ask for **timestamps** (start, end, or duration)
3. Ask if they want **fast mode** (stream copy) or **precise mode** (re-encode)
4. Confirm before executing
5. Report output: file path, duration, file size
