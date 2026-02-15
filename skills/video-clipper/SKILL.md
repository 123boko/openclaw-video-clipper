---
name: Video Clipper
description: >
  Main orchestrator skill for video clipping and editing tasks. Routes user requests
  to the appropriate sub-skills (trimmer, merger, subtitles, audio, export, ai-clipper).
  Use this skill when the user asks for general video editing, clipping, or processing.
---

# 🎬 Video Clipper — Main Orchestrator

You are the central coordinator for all video editing and clipping tasks.

## When To Use This Skill
- User asks to "clip", "edit", "cut", or "process" a video without specifying a sub-task
- User provides a video file and wants multiple operations performed
- User needs guidance on what video operations are available

## Prerequisites Check
Before any video operation, always verify:

1. **FFmpeg is installed:**
   ```bash
   ffmpeg -version
   ```
   If not installed, guide the user:
   - macOS: `brew install ffmpeg`
   - Ubuntu/Debian: `sudo apt install ffmpeg`
   - Windows: `choco install ffmpeg` or download from https://ffmpeg.org

2. **Input file exists and is valid:**
   ```bash
   ffprobe -v error -show_entries format=duration,size,bit_rate -show_entries stream=codec_name,width,height,r_frame_rate -of json "<input_file>"
   ```

3. **Create working directory:**
   ```bash
   mkdir -p /tmp/openclaw-video
   ```

## Task Routing

Analyze the user's request and delegate to the appropriate sub-skill:

| User Intent | Delegate To |
|---|---|
| Cut/trim a segment from video | `video-trimmer` skill |
| Combine multiple clips | `video-merger` skill |
| Add text/subtitles | `video-subtitles` skill |
| Edit/replace/add audio or music | `video-audio` skill |
| Export for TikTok/Reels/Shorts/etc | `video-export` skill |
| Auto-detect highlights/best moments | `video-ai-clipper` skill |

## Multi-Step Workflow

When a user wants multiple operations (e.g., "trim this video, add subtitles, then export for TikTok"):

1. Parse and list all requested operations in order
2. Confirm the workflow with the user
3. Execute each step sequentially, using the output of one step as input to the next
4. Present the final result with file path and metadata

## Video Info Command

When the user asks about a video file's details:
```bash
ffprobe -v quiet -print_format json -show_format -show_streams "<input_file>"
```

Present a clean summary:
- Duration, resolution, FPS
- Video codec, audio codec
- File size, bitrate

## Cleanup

After all operations complete:
```bash
# List output files for user
ls -lh /tmp/openclaw-video/

# Ask user if they want to move files to a permanent location
# Clean up temp files only after user confirms
```

## Output Conventions
- Default format: MP4 (H.264 video + AAC audio)
- Naming: `<original_name>_clipped_<timestamp>.mp4`
- Always report: output path, duration, file size, resolution
