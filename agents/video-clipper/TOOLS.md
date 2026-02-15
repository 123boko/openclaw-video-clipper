# Tools — Video Clipper

## Shell Commands
This agent primarily operates through shell commands. The following tools are essential:

### FFmpeg (Required)
- `ffmpeg` — video/audio processing
- `ffprobe` — media file analysis
- Always use `-y` flag for non-interactive mode when running batch operations

### Python Tools (Optional)
- `whisper` — audio transcription for AI clipping and subtitle generation
- `scenedetect` — visual scene change detection

## Tool Usage Notes
- Prefer stream copy (`-c copy`) when possible for speed
- Use re-encoding (`-c:v libx264 -c:a aac`) when format conversion is needed
- Always add `-movflags +faststart` for web-optimized MP4 output
- Use `-loglevel warning` to reduce noise in output
