# GitHub Render Mirror

This repository uses two GitHub remotes with different jobs.

## Remote Roles

- `origin` is the private canonical repository.
- `render` is the public `hyperframes7-render` repository.

## Why the Public Repo Exists

- It is only a GitHub Actions render worker.
- It keeps render execution separate from the private project source.
- It should contain only sanitized, render-safe files.

## How to Save Project Changes

Use the private save script:

```bash
bash scripts/save-to-private.sh "Set up render mirror"
```

That script stages safe project files, blocks obvious secrets, commits, and pushes to `origin main`.

## How to Run a Remote Render

1. Sync the sanitized mirror.
2. Trigger the public GitHub Actions workflow.
3. Download the artifact from the workflow run.

Example:

```bash
bash .render-pipeline/sync-render-mirror.sh
bash .render-pipeline/trigger-render.sh
bash .render-pipeline/download-latest-render.sh
```

## What Must Never Be Pushed Public

- `.env` files
- credentials and tokens
- private notes
- business strategy documents
- paid assets or secrets
- full private repository history

## Troubleshooting GitHub Actions

- If the sync script fails, confirm `gh auth status` is healthy and the `hyperframes7-render` repo exists.
- If the render workflow fails, inspect the workflow logs in GitHub Actions.
- If the workflow says `package.json` is missing, add the actual renderable project files to the private repo before syncing again.
- If artifact download fails, check whether the render run completed successfully and whether the workflow uploaded any files.
