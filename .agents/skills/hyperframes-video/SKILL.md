---
name: hyperframes-video
description: Create and render video compositions with HyperFrames, process media with FFmpeg, and transcribe speech for captions.
---

# HyperFrames video production

Use this workflow when asked to create or edit a video in this repository.

## 1. Inspect inputs

- List the supplied media files and identify their formats with `ffprobe`.
- Confirm the requested aspect ratio, target platform, duration, language, and output format when those details are not already clear.
- Preserve originals; work on copies.

## 2. Set up a composition

Use the HyperFrames scaffolder:

```bash
npx hyperframes init my-video
cd my-video
```

Follow the installed CLI prompts. For non-interactive usage, consult `npx hyperframes init --help`.

## 3. Prepare media with FFmpeg

Examples:

```bash
# Extract audio for separate review/transcription
ffmpeg -i input.mp4 -vn -ac 2 -ar 48000 audio.wav

# Create a smaller review copy
ffmpeg -i input.mp4 -vf "scale=1280:-2" -c:v libx264 -crf 23 -preset medium -c:a aac review.mp4
```

Choose conversion settings based on the delivery requirement; do not recompress the only original.

## 4. Transcribe and caption

Run HyperFrames transcription on the local media:

```bash
npx hyperframes transcribe input.mp4
```

The command can also accept audio files and existing subtitle/transcript files. Consult `npx hyperframes transcribe --help` for supported flags and output options in the installed version.

Review the transcript before publishing:
- Correct Arabic words, names, punctuation, and numerals.
- Check word-level timing against the audio.
- Keep captions readable and synchronized.
- Do not invent speech that is not audible.

## 5. Check and preview

```bash
npx hyperframes lint
npx hyperframes check
npx hyperframes preview
```

Fix structural, layout, timing, and contrast issues. Review the actual Studio preview.

## 6. Render

Only render the final output after review/approval, unless the user explicitly requests otherwise:

```bash
npx hyperframes render --output output.mp4
```

Verify the output:

```bash
ffprobe -hide_banner -i output.mp4
```

## 7. Report

Tell the user what was created, where it was saved, the output format and any remaining issues. Never report success without verifying the generated file.
