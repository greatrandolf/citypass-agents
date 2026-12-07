---
name: acceptance-review
description: Independently verify each acceptance criterion in feature-plan.md against the code, tests, and UI test results, and return PASS or FAIL with evidence. Use as the quality gate after implementation and UI testing.
---

> App paths and commands in this skill are relative to `citypass-portal/` (run commands from `citypass-portal/`). Backend Cloud Functions live in `citypass-backend/functions/` (run `npm run build` / `npm run lint` from there). Feature reports live in `citypass-portal/docs/features/<feature-name>/`.

# Acceptance review

The reviewer did not write the code. Verify from evidence, not from the developer's summary.

## Steps

1. Read `feature-plan.md` and list every acceptance criterion with its ID.
2. For each criterion, find evidence in one of these forms:
   - **Code:** the file and line that implements it.
   - **Test:** a unit or component test that checks it, and its result.
   - **UI:** the result and screenshot in `ui-test-report.md`.
3. Mark each criterion:
   - **MET:** evidence exists and shows the criterion is satisfied.
   - **NOT MET:** evidence shows it is not satisfied, or the feature is missing.
   - **UNVERIFIED:** no evidence exists. Treat as a failure.
4. Check that the diff only touches files listed as expected in the plan. Flag extra files.
5. Run `npx tsc --noEmit` and `npx expo lint`. Record exit codes.
6. Decide the verdict.

## Verdict rules

- **PASS:** every criterion is MET, typecheck and lint pass, and no critical or major defect is open.
- **FAIL:** any criterion is NOT MET or UNVERIFIED, typecheck or lint fails, or a critical or major defect is open.

## Report

```markdown
# Review report: <feature>

Verdict: PASS | FAIL

## Criteria
| ID | Criterion | Status | Evidence |
|---|---|---|---|
| AC1 | ... | MET | src/components/x.tsx:42, ui-test-report.md AC1 |

## Checks
- `npx tsc --noEmit`: exit 0 | exit N
- `npx expo lint`: exit 0 | exit N

## Defects
1. [critical|major|minor] <file>:<line> - <problem>. Expected fix: <fix>.

## Scope
- Files outside the plan: none | <list>
```
