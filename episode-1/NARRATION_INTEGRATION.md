# Narration Audio Integration — Episode 1

## Source file received
- Filename: `episode-1-narration.wav`
- Container received in chat: `episode-1-narration-wav.zip`
- Extracted audio: PCM signed 16-bit, mono, 22,050 Hz
- Measured duration: 49.029 seconds
- The ZIP contains one WAV file.

## Timing and captions
- `captions/episode-1.en.srt` contains a first-pass English subtitle timing map spanning the measured narration duration.
- These timestamps are estimated from the narration text and total duration. They are NOT forced-aligned to the spoken waveform; review them against playback before final export.
- Keep captions in the lower-center safe area, bold yellow with a dark outline, maximum two lines.

## Current integration status
- The WAV has been received and extracted in the working session.
- The GitHub repository connector available in this workflow can create text files, but cannot transfer this binary WAV into the repository. Therefore the audio is not yet present at `composition/assets/episode-1-narration.wav`, and the composition must not yet be described as audio-integrated.
- Once the WAV is added at that exact path, the HyperFrames composition can reference it as a local asset and be rendered with narration.

## Required next steps
1. Add the WAV binary at `episode-1/composition/assets/episode-1-narration.wav`.
2. Add an audio track in the composition that starts at 0 seconds and ends with the 49.029-second narration.
3. Re-time the visual sequence to the narration, preserving the Dark King reveal and Darkness awakening at the end.
4. Play the full preview and adjust subtitle cues against the actual waveform.
5. Run `npx --yes hyperframes@0.10.72 lint` and `npx --yes hyperframes@0.10.72 check`.
6. Render and verify the MP4 audio, duration, portrait resolution, and playback.

Do not stretch the audio to fill the old 90-second animatic. Re-time the visuals to the narration instead.
