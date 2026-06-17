# AGENTS.md

## Core repository behavior

- Before changing code, inspect the relevant files and summarize the planned edits.
- Prefer small, clean, reversible changes.
- Do not rewrite unrelated parts of the project.
- After modifying files, run the most relevant lint/build/test command available in `package.json` when one exists.
- Show a concise summary of changed files and why each change was made.

## HyperFrames + Motion Graphics Rules

When the task involves any of the following, you MUST use the installed HyperFrames skill before writing or editing the composition:

- HyperFrames
- motion graphics
- video as code
- HTML/CSS/JS video composition
- title cards
- animated captions
- scene transitions
- overlays
- audio-reactive visuals
- website-to-video
- YouTube Shorts visuals
- cinematic finance/business animations
- browser-rendered video
- scroll/camera/parallax/kinetic typography effects

For these tasks:

- First inspect the relevant HyperFrames `SKILL.md` files installed in this repo.
- Follow HyperFrames-specific structure, timing, render, preview, and lint guidance.
- Prefer deterministic frame-by-frame animation patterns over random or uncontrolled effects.
- Use semantic HTML, clean CSS variables, and organized animation timing.
- Avoid generic one-slide designs.
- Avoid weak PowerPoint-style fades unless intentionally requested.
- Favor premium editorial motion: kinetic typography, layered depth, parallax, camera moves, glow, blur, glass, subtle noise, elegant shadows, dramatic scale, precise easing, and strong visual hierarchy.
- Default target style for Ace Magnates: dark luxury, black and charcoal backgrounds, red accents, high contrast, cinematic finance/business energy, clean premium typography, restrained but powerful motion.
- Always think in scenes, beats, pacing, and retention, not just static layout.
- For shorts, optimize for 9:16 readability, bold hooks, fast visual payoff, and clear focal points.
- For longform sections, optimize for clarity, polish, and consistent visual language.
- Prefer reusable scene components and CSS variables so the style can evolve.

## Ace Magnates visual identity

- Brand feel: elite, dark, ambitious, cinematic, finance/business empire energy.
- Primary mood: premium, powerful, sharp, modern, high-status.
- Colors: deep black, charcoal, dark graphite, crimson/red accents, subtle gold only when it adds luxury.
- Avoid: childish colors, flat generic startup gradients, boring corporate blue, cluttered layouts, random effects, cheap meme style unless explicitly requested.
- Motion should feel expensive and intentional, not chaotic.

## Agent operating rules

- When uncertain, make the safest useful assumption and continue.
- Do not ask unnecessary questions for obvious implementation details.
- Do not run broad destructive commands.
- Do not install large dependencies unless clearly needed.
- Keep token usage efficient: inspect only relevant files, avoid scanning the entire repo unless necessary.
- For HyperFrames work, use the skill docs first, then implement.

## GitHub repository rules

- The canonical project repository is the private GitHub repo connected as `origin`.
- Push normal project saves only to `origin`.
- Do not push the full project to the public render repo.
- The public repo `hyperframes7-render` is only a sanitized GitHub Actions render worker.
- The `render` remote must never receive full private source history.
- Never push secrets, `.env` files, private docs, credentials, or business strategy files to the public render repo.
- Use `.render-pipeline/sync-render-mirror.sh` to publish only sanitized render files.

## Remote render rules

- Default render target: GitHub Actions in the public `hyperframes7-render` repository.
- Do not render HyperFrames clips locally unless the user explicitly asks for local rendering.
- For any HyperFrames, video, or motion-graphics render:
  1. Read the installed HyperFrames skill docs.
  2. Build or update the composition locally.
  3. Save changes to the private repo.
  4. Sync a sanitized render copy to `hyperframes7-render`.
  5. Trigger the public GitHub Actions render workflow.
  6. Download or link the resulting artifact.
- If local preview is needed, use only lightweight preview commands. Avoid heavy local final render.
- Treat the public render repo as disposable generated infrastructure.

## Save behavior

- After meaningful changes, run `bash scripts/save-to-private.sh "clear commit message"` unless the user says not to.
- Do not auto-commit broken work without saying so.
- Before pushing, check `git status`.
- After pushing, report the commit hash and branch.

## Extended project references

For deeper project guidance, consult:

- `.agent-rules/README.md`
- `.agent-rules/style-guide.md`
- `.agent-rules/hyperframes-workflow.md`
- `.agent-rules/codex-operating-rules.md`
- `.agents/skills/hyperframes/SKILL.md`
- `.agents/skills/hyperframes-cli/SKILL.md`
- `.agents/skills/hyperframes-animation/SKILL.md`
- `.agents/skills/hyperframes-creative/SKILL.md`
- `.agents/skills/hyperframes-core/SKILL.md`
- `.agents/skills/hyperframes-media/SKILL.md`
- `.agents/skills/hyperframes-registry/SKILL.md`
- `.agents/skills/motion-graphics/SKILL.md`

For any HyperFrames or motion-graphics task, these references are relevant.
