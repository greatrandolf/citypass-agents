---
name: feature-planning
description: Break a feature request into an implementation plan with tasks, affected files, risks, and testable acceptance criteria. Use at the start of any new feature, before writing code.
---

> App paths and commands in this skill are relative to `citypass-portal/` (run commands from `citypass-portal/`). Backend Cloud Functions live in `citypass-backend/functions/` (run `npm run build` / `npm run lint` from there). Feature reports live in `citypass-portal/docs/features/<feature-name>/`.

# Feature planning

Use this skill to produce `feature-plan.md` before implementation starts.

## Steps

1. **Restate the request** in one or two sentences. Note anything ambiguous as an open question.
2. **Survey the architecture.** Read `docs/project-structure.md` (repo root), `citypass-portal/AGENTS.md`, the relevant parts of `src/app/`, `src/screens/`, `src/navigations/`, `packages/`, `src/hooks/`, and `src/constants/theme.ts`, and `citypass-backend/functions/src/` for server-side work. Note existing components and hooks that can be reused.
3. **List affected parts:** screens, components, hooks, services, types, API endpoints, and navigation changes.
4. **List dependencies and risks:**
   - New packages (install with `npx expo install`).
   - Native modules that need a development build.
   - Platform differences (iOS, Android, web).
   - Offline, slow-network, and permission behavior.
   - Performance on long lists or large images.
5. **Write implementation steps.** Number them. Each step should be one reviewable change.
6. **Write acceptance criteria.** Each must be testable and written as `Given / When / Then` or as a checkable rule.
7. **List expected changed files** so scope can be checked later.

## Template

```markdown
# Feature plan: <name>

## Request
<one or two sentences>

## Open questions
- <question, or "None">

## Architecture notes
- Reuses: <components, hooks>
- New: <files and folders>

## Affected areas
- Screens:
- Components:
- Hooks / services / types:
- Navigation:
- APIs:

## Dependencies and risks
- Packages:
- Native / dev build needed: yes / no
- Risks:

## Implementation steps
1. ...
2. ...

## Acceptance criteria
- AC1: Given ..., when ..., then ...
- AC2: ...

## Expected changed files
- <path>
```

## Checks before finishing

- Every acceptance criterion is observable or checkable in code.
- Every affected area in the plan maps to at least one step.
- Any Expo API in the plan was checked against the versioned Expo docs.
