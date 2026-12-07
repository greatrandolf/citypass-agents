---
name: regression-testing
description: Confirm that existing features still work after a change, by running the full test suite, the existing UI flows, and checks on code that the change touches or depends on. Use after any implementation or bug fix, and before release.
---

> App paths and commands in this skill are relative to `citypass-portal/` (run commands from `citypass-portal/`). Backend Cloud Functions live in `citypass-backend/functions/` (run `npm run build` / `npm run lint` from there). Feature reports live in `citypass-portal/docs/features/<feature-name>/`.

# Regression testing

## Steps

1. **List what changed.** Use `git diff --stat` and `git diff` to list touched files and exports.
2. **Find dependents.** For each changed export, search for its importers (`Grep` for the name and the import path). Include any screen that uses a changed component or hook.
3. **Run the unit and component test suite** and record the result.
4. **Run the typecheck and lint:** `npx tsc --noEmit` and `npx expo lint`.
5. **Run the existing UI flows** that cover the dependent screens (Maestro flows in `.maestro/`). Add a flow for any dependent screen that has none.
6. **Compare with the baseline.** A failure that also happens on the base branch is pre-existing. Name it as such, and do not count it against the change. Confirm with `git stash` or a checkout of the base branch if unsure.
7. **Report.**

## Rules

- A new failure that did not exist on the base branch is a regression. Block the change.
- Do not skip, delete, or mark as pending a test to get a green run. If a test must be skipped, report why.
- Run the checks yourself. Do not rely on a previous run.

## Report

```markdown
# Regression report

Changed files: <count>
Dependent screens/components checked: <list>

| Check | Command | Exit | Notes |
|---|---|---|---|
| Unit / component tests | <command> | 0 | |
| Typecheck | npx tsc --noEmit | 2 | pre-existing: src/components/app-tabs.web.tsx |
| Lint | npx expo lint | 1 | pre-existing: src/hooks/use-color-scheme.web.ts |
| UI flows | maestro test ... | 0 | |

New regressions: none | <list>
```
