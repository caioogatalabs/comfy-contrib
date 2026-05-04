# Current Project

## What we are building
Sustained, upstream-quality contributions to `Comfy-Org/ComfyUI_frontend`
— the Vue 3 + TypeScript + PrimeVue + Vite frontend for ComfyUI, an
open-source node editor for generative AI workflows. Goal: open and
land PRs that match the team's existing patterns so closely they're
indistinguishable from internal work.

## What good looks like
- A merged (or in-review) PR that resolves a tracked issue.
- Code that follows the repo's lint, format, type, and test conventions
  with zero deviations.
- Commit messages and PR descriptions written in the team's voice.
- Local validation pipeline passes before push: ESLint + oxlint,
  StyleLint, tsc, Vitest, Playwright (when relevant).
- A short note in `issues/<n>-<slug>/README.md` capturing the
  approach, decisions, and tradeoffs — so future-Caio (or a reviewer)
  can pick up the thread.

## What to avoid
- Drive-by refactors. Stay inside the issue's scope.
- Introducing new abstractions, libraries, or patterns when an
  existing one already covers the case.
- Cosmetic churn (renaming, reformatting unrelated files).
- "Improving" code style away from the team's conventions.
- Skipping the pattern-analysis step and writing code in your own
  default voice.
- Pushing speculative changes without a corresponding issue or
  upstream discussion.
