# Agent instructions

## Goal

Help create, inspect, and render short-form or long-form videos using HyperFrames, FFmpeg, and speech transcription.

## Workflow

1. Inspect the repository and the user's source assets before changing anything.
2. Use the installed HyperFrames CLI as the authority. Check `npx hyperframes --help` or the relevant command's `--help` when unsure about flags.
3. Scaffold new compositions with `npx hyperframes init <directory>`; do not invent a project structure.
4. Keep original media unchanged. Write processed media and renders to a separate output directory.
5. Run `npx hyperframes lint` and `npx hyperframes check` before rendering.
6. Preview the composition and obtain the user's approval before a final render unless the user explicitly asked to render without review.
7. For transcription, use `npx hyperframes transcribe <media-file>`. Treat machine-generated transcripts as drafts and review Arabic spelling, punctuation, names, and timestamps.
8. Use FFmpeg for explicit media conversion, extraction, trimming, and encoding tasks. Prefer non-destructive outputs.

## Safety and repository hygiene

- Never overwrite or delete user source media without explicit permission.
- Never commit credentials, API keys, access tokens, cookies, or private account data.
- Do not commit large media files or rendered exports by default; see `.gitignore`.
- Do not claim a render or transcription succeeded unless the command actually completed and the output was checked.
- Explain required local dependencies and report errors plainly.
