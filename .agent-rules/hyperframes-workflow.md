# HyperFrames Workflow

## Before Building

- Read the installed HyperFrames `SKILL.md` before building any HyperFrames composition.
- Start from a scene and beat outline before writing code.
- Define the format first: `9:16` or `16:9`, total duration, fps, and scene count.
- Decide the narrative rhythm up front so timing choices stay coherent.

## Build Process

- Build reusable CSS variables and shared components early.
- Prefer deterministic animation patterns over random or uncontrolled behavior.
- Preview early so design issues are visible before the composition grows.
- Use semantic HTML and keep animation timing organized.
- Keep the structure readable so future edits stay easy.

## Validation

- Run available HyperFrames lint, validate, and preview commands when possible.
- Iterate from the visual result, not just code correctness.
- Avoid overcomplicated animations that are likely to break rendering.
- Keep performance and deterministic output in mind from the first draft.

## Practical Defaults

- Think in scenes, beats, and retention.
- Make the hero frame clear before adding motion.
- Treat the composition as a designed system, not a one-off page.

## Render Boundary

- Final renders happen through the public GitHub Actions render mirror, not on the local device, unless the user explicitly overrides that.
- Keep the public mirror sanitized and disposable.
- Use local work to build and preview, then sync only the safe render files to `hyperframes7-render`.
