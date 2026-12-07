---
name: code-review
description: Review code changes for correctness, logic errors, architecture fit, security, and error handling in this Expo app. Use when checking a diff or a feature's implementation before it is accepted.
---

> App paths and commands in this skill are relative to `citypass-portal/` (run commands from `citypass-portal/`). Backend Cloud Functions live in `citypass-backend/functions/` (run `npm run build` / `npm run lint` from there). Feature reports live in `citypass-portal/docs/features/<feature-name>/`.

# Code review

Review the diff, not the whole codebase. Use `git diff` against the base branch and read the surrounding code for each change.

## Checklist

### Correctness
- Does each change do what the plan says?
- Are edge cases handled: empty arrays, `null` or `undefined`, zero, very long strings, failed network calls?
- Are async calls awaited, and do they handle rejection?
- Are effects and subscriptions cleaned up? Are dependency arrays correct?
- Are list keys stable and unique?

### Architecture
- Layout follows `docs/project-structure.md`: thin routes in `src/app/`; screens in `src/screens/shared/<Name>/` or `src/screens/<module>/<Name>/`; presentational UI in `packages/ui/src/<Name>/`; navigators in `src/navigations/`.
- Component and screen folders have `index.ts`, `styles.ts`, `<Name>.tsx`; no large inline style objects.
- No imports between different modules' `src/screens/<module>/` folders.
- `packages/` imports nothing from `src/` except design tokens (`@/constants/theme`, `@/hooks/use-theme`).
- Path aliases used (`@/`, `@packages/*`) instead of long relative paths.
- Secrets, privileged writes, and trusted logic live in `citypass-backend/functions/src/`, not in the app. Cloud Functions validate input and check auth before acting.
- No imports between `citypass-portal/` and `citypass-backend/`; share contracts through explicit types, not cross-folder imports.
- New code follows the folder conventions in `docs/project-structure.md`.

### Security
- No secrets, tokens, or API keys in source or in `app.json` committed values.
- User input is validated before use and not rendered as HTML or executed.
- Sensitive values are not written to logs, analytics, or unencrypted storage.
- Network calls use HTTPS.

### Error and state handling
- Every data view has loading, error, and empty states.
- Errors are shown to the user in plain language, and logged for debugging.
- Failed operations can be retried where that makes sense.

### Quality
- TypeScript types are specific. No `any` without a reason in a comment.
- No `console.log`, commented-out code, or `.only` / `.skip` left in.
- No unused imports or variables.
- Names describe the thing they hold.

### Performance
- Long lists use `FlatList` or `FlashList`.
- Expensive computations are memoized only where profiling or obvious cost justifies it.
- Images are sized to their display size.

## Report

Each finding:

```
[severity] <file>:<line> - <problem>
Why it matters: <one sentence>
Suggested fix: <concrete change>
```

Severity: `critical` (security, data loss, crash), `major` (wrong behavior, missing state), `minor` (quality, naming), `nit` (style).

Do not report style preferences that the project's lint config does not enforce.
