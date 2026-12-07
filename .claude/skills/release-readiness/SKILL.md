---
name: release-readiness
description: Final checks before a feature merges - tests, typecheck, lint, open defects, acceptance criteria, and a clean diff - ending in RELEASE READY or NOT READY. Use as the last step of the feature pipeline.
---

> App paths and commands in this skill are relative to `citypass-portal/` (run commands from `citypass-portal/`). Backend Cloud Functions live in `citypass-backend/functions/` (run `npm run build` / `npm run lint` from there). Feature reports live in `citypass-portal/docs/features/<feature-name>/`.

# Release readiness

## Checklist

Run each item yourself. Record the command and exit status.

1. Full test suite, including regression tests: pass.
2. `npx tsc --noEmit`: exit 0, or only errors that already exist on the base branch and are listed as pre-existing.
3. `npx expo lint`: exit 0, or only pre-existing issues listed as such.
4. `review-report.md` verdict is PASS, and any later fixes were re-reviewed.
5. `ui-test-report.md` has no open critical or major bugs.
6. `fix-report.md` (if any) shows every defect FIXED, with a regression test.
7. Every acceptance criterion in `feature-plan.md` is MET.
8. The diff contains no `console.log` or debug code, commented-out code, `.only` or `.skip` in tests, hardcoded secrets, or changes outside the plan.
9. `docs/features/<feature>.md` exists if the plan requires it.

## Verdict

- **RELEASE READY:** all nine checks pass.
- **NOT READY:** any check fails. List each blocking item with its owner step.

## Report

```markdown
# Release report: <feature>

Verdict: RELEASE READY | NOT READY

## Checks
| # | Check | Result | Evidence |
|---|---|---|---|

## Blocking items
- <item> - fix in: <agent or step>

## Non-blocking notes
- <note>
```

## Rules

- Do not fix anything in this step. Report only.
- Do not mark RELEASE READY based on another agent's summary.
- If the pipeline has already used three fix-and-retest cycles and the feature still fails, report NOT READY and list the unresolved issues.
