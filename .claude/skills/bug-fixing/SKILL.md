---
name: bug-fixing
description: Diagnose and fix a verified defect with a root-cause analysis, the smallest correct change, and a regression test that fails before the fix. Use when a bug is reported by review, UI testing, or a user.
---

> App paths and commands in this skill are relative to `citypass-portal/` (run commands from `citypass-portal/`). Backend Cloud Functions live in `citypass-backend/functions/` (run `npm run build` / `npm run lint` from there). Feature reports live in `citypass-portal/docs/features/<feature-name>/`.

# Bug fixing

## Steps

1. **Reproduce.** Follow the reported steps. If the bug does not reproduce, record NOT REPRODUCED with what you tried, and stop.
2. **Isolate.** Narrow the cause: which screen, component, hook, or data path. Use logs, `console.log` temporarily, or the React DevTools / Expo dev tools. Remove temporary logs before finishing.
3. **Find the root cause.** Ask why until you reach the condition that produces the bug, not the place where it shows up.
4. **Write a failing regression test** that reproduces the root cause. Run it and confirm it fails.
5. **Make the smallest fix** at the root cause.
6. **Run the test again** and confirm it passes.
7. **Run the full suite**, `npx tsc --noEmit`, and `npx expo lint`.
8. **Check for side effects.** Look at other callers of the changed code.

## Rules

- Change only what the fix needs. No renames, reformatting, or cleanup in the same change.
- Do not weaken or delete an existing test to make the suite pass.
- Do not add `// @ts-ignore`, `any`, or `eslint-disable` to hide the problem.
- If the fix requires a change in requirements, stop and report it.

## Report

```markdown
# Fix report: <defect ID>

Status: FIXED | NOT REPRODUCED | BLOCKED
Root cause: <one or two sentences>
Files changed:
- <path>: <what changed>
Regression test: <path> - fails before fix: yes; passes after fix: yes
Full suite: <result>
Typecheck: <exit code>
Lint: <exit code>
Side effects checked: <what>
```
