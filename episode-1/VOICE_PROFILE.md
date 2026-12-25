# Episode 1 — Narration Voice Profile

## Selected voice direction

Use a **warm, low-mid male English narrator** with a cinematic fantasy-storytelling delivery. This is a newly selected, generic voice direction—not a clone or imitation of the reference narrator.

- Language/accent: English, neutral American.
- Timbre: warm, slightly deep, clear, mature, approachable.
- Delivery: energetic short-form story narration; controlled intensity.
- Pace: medium-fast overall (about 145–155 words per minute); slow down on reveals.
- Articulation: crisp consonants; natural phrasing; no exaggerated radio-announcer style.
- Emotion: mysterious at the opening, confident during the elemental reveal, tense in the forest, ominous and powerful at the Dark King reveal.
- Avoid: robotic cadence, excessive bass, shouting, heavy reverb, or a parody voice.

## Free local TTS candidate

First candidate for a no-cost, locally generated scratch narration: **Piper TTS, en_US-lessac-medium**. Check the current model card and license before distributing generated audio commercially. If the model is unavailable in the build environment, keep the pipeline optional and do not silently substitute a different voice.

## Mix direction

- Keep narration clearly above music and effects.
- Use subtle compression and light de-essing only.
- Keep music ducked under dialogue.
- Avoid clipping; leave headroom for final mastering.
- No voice cloning or reference-audio conversion is part of this workflow.

## Approval note

This profile is a production target. The final voice track must be listened to and approved before it is treated as final.


## Render target

- Output file: `episode-1-narration.wav` (mono narration master from the workflow).
- Generate a fresh WAV artifact from the checked-in narration text whenever the voice profile, narration text, or workflow changes.
- This is a generic synthetic voice preset; it is not intended to reproduce the identity of any reference speaker.
