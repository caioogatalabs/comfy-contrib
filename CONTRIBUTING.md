# Contributing workflow

This is **Caio's own workflow** for contributing upstream — not the
upstream `CONTRIBUTING.md`. The upstream rules always win when they
conflict; this doc covers the local discipline that wraps them.

## Before picking an issue

1. Filter the upstream tracker by labels: `good first issue`, `help wanted`,
   `area: ui`, `bug`.
2. Confirm no PR is already linked: `gh issue view <n> --json linkedBranches,closed`.
3. Skip issues with no maintainer activity in the last 6 months.
4. Estimate scope ≤ 2 days. Larger issues either get decomposed (after
   discussing upstream) or skipped.
5. Comment on the issue claiming it. Wait 24–48h for maintainer signal.

## Per-issue folder

```
issues/0001-<slug>/
├── README.md         # context, plan, status
├── investigation.md  # files touched, root cause
├── decisions.md      # tradeoffs, alternatives
└── pr.md             # PR link + review rounds + final status
```

## Branching (in `./ComfyUI_frontend/`)

- Base: upstream `main`, rebased before starting
- Naming: see `docs/patterns/pr-style.md` (extracted from upstream)
- One PR = one issue. No bundling.

## Validation pipeline

Run from `~/Projects/comfy-contrib/` root:

```bash
./scripts/validate.sh
```

Mirrors the upstream CI exactly. Must be green before any push. Failing
steps are debugged locally — never deferred to CI.

## PR hygiene checklist (Draft → Ready)

- [ ] Branch rebased on upstream `main`
- [ ] `validate.sh` green locally
- [ ] Commit messages follow `docs/patterns/commit-style.md`
- [ ] PR description follows `docs/patterns/pr-style.md`
- [ ] No files outside the issue's scope
- [ ] Tests added/updated for the change
- [ ] Self-reviewed the diff (`gh pr diff <n>`)

## After PR opens

1. Update root `README.md` tracking table.
2. Update `issues/<n>-<slug>/pr.md` with the PR URL and any review rounds.
3. On merge: close out the folder with the final status note.
