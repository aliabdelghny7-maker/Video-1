# THE FORGOTTEN ELEMENT — Episode 1

**Working title:** The Boy Without an Element  
**Language:** English  
**Format:** Vertical 9:16 short-form video (1080 × 1920)  
**Target runtime:** 49 seconds (based on the received narration WAV)  
**Visual direction:** Stylized fantasy animatic with dramatic dark-blue lighting, glowing elemental motifs, and bold yellow English captions.

## Story
In a kingdom where every fifteen-year-old discovers an elemental power by touching an ancient stone, the protagonist appears to have no power. After being mocked, he wanders into a forbidden forest and encounters the mysterious Dark King, who reveals that the boy's power is Darkness.

## Project files
- `composition/` — HyperFrames project scaffold and first animated 90-second animatic; visuals still need re-timing to narration.
- [SCRIPT.md](SCRIPT.md) — English voice-over script.
- [SHOTLIST.md](SHOTLIST.md) — Eight-scene visual plan.
- [CAPTION_PLAN.md](CAPTION_PLAN.md) — English caption copy.
- [captions/episode-1.en.srt](captions/episode-1.en.srt) — First-pass SRT timings for the received narration.
- [VOICEOVER.md](VOICEOVER.md) — timed English narration and recording direction.
- [VOICE_PROFILE.md](VOICE_PROFILE.md) — generic synthetic voice direction.
- [NARRATION_INTEGRATION.md](NARRATION_INTEGRATION.md) — measured audio details and remaining integration steps.
- [SOUND_DESIGN.md](SOUND_DESIGN.md) — music and sound-effects cue sheet.
- [PRODUCTION_CHECKLIST.md](PRODUCTION_CHECKLIST.md) — current production status and remaining work.

## Current status
The English narration WAV has been received and verified: PCM 16-bit mono, 22,050 Hz, 49.029 seconds. A first-pass SRT subtitle file has been committed. Subtitle timestamps are estimated from the narration text and total duration; they still need review against the waveform. The WAV binary is not yet present in the GitHub repository, so the HyperFrames composition does not yet contain the narration audio. The existing composition is a stylized vector animatic, not captured Roblox gameplay or a finished video.

## Remaining production work
1. Add the WAV binary at `composition/assets/episode-1-narration.wav`.
2. Re-time the visual sequence and captions against the 49.029-second narration.
3. Add approved music and sound effects.
4. Run HyperFrames lint and check, review the full preview, then render and verify the MP4.

No final MP4 export is included yet.
