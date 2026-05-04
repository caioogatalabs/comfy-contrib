# comfy-contrib

Public log of contributions to [`Comfy-Org/ComfyUI_frontend`](https://github.com/Comfy-Org/ComfyUI_frontend).

This repo holds workflow, patterns extracted from upstream, and per-issue
notes. The actual code work lives in a local clone of the user's fork
under `./ComfyUI_frontend/` (gitignored), with PRs opened against
upstream.

## Status

| # | Issue | Slug | Status | PR |
|---|-------|------|--------|----|
| _none yet_ | | | | |

Status values: `wip` · `review` · `merged` · `closed`.

## Layout

- `CLAUDE.md` — agent identity + rules
- `CONTEXT.md` — current project context
- `REFERENCES.md` — background links and notes
- `CONTRIBUTING.md` — Caio's own contribution workflow
- `docs/patterns/` — extracted upstream conventions (re-run `scripts/refresh-patterns.sh` to update)
- `docs/workflow.md` — local validation pipeline
- `issues/<n>-<slug>/` — one folder per tackled issue
- `scripts/validate.sh` — mirrors upstream CI; run before every push

## Quick start

```bash
# 1. Clone (fresh machine)
git clone https://github.com/caioogatalabs/comfy-contrib.git
cd comfy-contrib

# 2. Clone the fork into the gitignored subfolder
gh repo clone caioogatalabs/ComfyUI_frontend
git -C ComfyUI_frontend remote add upstream https://github.com/Comfy-Org/ComfyUI_frontend.git

# 3. Install + smoke test
cd ComfyUI_frontend && pnpm install && pnpm test
```
