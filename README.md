# Video-1 — HyperFrames video workflow

A starter repository for creating videos with **HyperFrames**, processing media with **FFmpeg**, and generating speech transcripts/captions with HyperFrames' transcription command (Whisper-backed).

## Requirements

- Node.js **22.19 or newer**
- FFmpeg and FFprobe installed and available on your PATH
- A terminal (Windows PowerShell, macOS Terminal, or Linux shell)

Check the tools:

```bash
node --version
ffmpeg -version
ffprobe -version
```

## Create and preview a video

From the directory where you keep projects:

```bash
npx hyperframes init my-video
cd my-video
npx hyperframes lint
npx hyperframes preview
```

Open the HyperFrames Studio URL printed by the preview command. Edit the composition, then run the checks again.

## Transcribe speech and create captions

Put a local audio or video file in the project folder, then run:

```bash
npx hyperframes transcribe input.mp4
```

You can also transcribe an audio file or import an existing SRT/VTT transcript. Check the installed CLI's exact options with:

```bash
npx hyperframes transcribe --help
```

Review the generated transcript and timings before using them as captions. Verify Arabic spelling, punctuation, names, and numbers manually.

## Process media with FFmpeg

Examples:

```bash
# Inspect a media file
ffprobe -hide_banner -i input.mp4

# Extract audio as WAV
ffmpeg -i input.mp4 -vn -ac 2 -ar 48000 audio.wav

# Convert a video to H.264 MP4
ffmpeg -i input.mov -c:v libx264 -pix_fmt yuv420p -c:a aac output.mp4
```

Keep source media in a local working folder; do not commit large source videos or rendered exports unless explicitly needed.

## Render the final video

After reviewing the preview:

```bash
npx hyperframes check
npx hyperframes render --output output.mp4
```

## Repository layout

- `AGENTS.md` — instructions for coding agents working in this repository.
- `.agents/skills/hyperframes-video/SKILL.md` — repeatable production workflow.
- `.gitignore` — excludes local dependencies, media, renders, and secrets.

This repository contains setup instructions only. Rendering and transcription happen on a machine or runner where Node.js, HyperFrames, and FFmpeg are installed.

## Official references

- HyperFrames CLI: https://github.com/heygen-com/hyperframes/blob/main/docs/packages/cli.mdx
- HyperFrames CLI guide: https://github.com/heygen-com/hyperframes/blob/main/docs/developers/cli.mdx
- FFmpeg documentation: https://ffmpeg.org/documentation.html
