# Codex Operating Rules

## Working Style

- Prefer focused diffs.
- Explain file changes clearly.
- Run the most relevant checks after edits.
- Avoid unrelated rewrites.
- Keep context usage efficient by inspecting only what is needed.

## Reasoning Style

- Use a GPT-5.4-mini style workflow: simple execution, clear planning, and no bloated reasoning unless the task truly needs it.
- Make safe, useful assumptions when the answer is obvious enough.
- Ask fewer questions when the implementation path is straightforward.

## Safety and Scope

- Do not run destructive commands unless explicitly requested.
- Do not widen the scope of the task without a clear reason.
- Preserve existing work unless it directly conflicts with the requested setup.

## Render Boundary

- Final renders happen through the public GitHub Actions render mirror.
- Avoid local final renders unless the user explicitly asks for them.
- Treat the public mirror as sanitized infrastructure only.

## Reporting

- Summarize what changed.
- Note any important limitations.
- Call out follow-up checks only when they matter.
