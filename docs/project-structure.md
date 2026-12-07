# Project Structure

Target layout. The root holds the AI-assistant configuration (`.claude/` agents, skills, rules). The app lives in `citypass/`: `citypass/packages/` is shared code and `citypass/src/` is the app. Every app path in this file and in `.claude/` is relative to `citypass/`.

```
./                              # AI agent setup (start Claude Code here)
├── .claude/
│   ├── agents/                 # 6 pipeline agents (see below)
│   ├── skills/<skill>/SKILL.md # 10 skills (see below)
│   ├── rules/feature-workflow.md
│   └── settings.json
├── docs/
│   └── project-structure.md    # this file
├── CLAUDE.md
├── AGENTS.md
└── citypass/ or /citypass-portal       # the app — all app paths below are relative to here
    ├── packages/
    │   ├── ui/
    │   │   ├── src/
    │   │   │   └── Button/
    │   │   │       ├── index.ts        # public export
    │   │   │       ├── styles.ts       # style definitions
    │   │   │       └── Button.tsx      # component
    │   │   └── tsconfig.json
    │   ├── tanstack/
    │   │   ├── ui/
    │   │   │   ├── src/
    │   │   │   └── tsconfig.json
    │   │   └── query/
    │   │       ├── src/
    │   │       └── tsconfig.json
    │   └── responsive/
    │       └── src/
    ├── src/
    │   ├── app/                    # Expo Router routes only
    │   │   ├── (auth)/             # login, role select — shared
    │   │   ├── (commuters)/        # commuter routes; files only import from screens/commuters
    │   │   └── (drivers)/          # driver routes; files only import from screens/drivers
    │   ├── screens/
    │   │   ├── shared/             # screens both roles use (e.g. Login/, RoleSelect/)
    │   │   │   └── Login/
    │   │   │       ├── index.ts
    │   │   │       ├── styles.ts
    │   │   │       └── LoginScreen.tsx
    │   │   ├── commuters/          # commuter-only screens, one folder each
    │   │   │   └── <Name>/
    │   │   └── drivers/            # driver-only screens, one folder each
    │   │       └── <Name>/
    │   ├── navigations/
    │   │   └── RootNavigators/
    │   ├── components/
    │   ├── constants/          # theme.ts
    │   ├── hooks/
    │   ├── services/
    │   ├── utils/
    │   └── types/
    ├── docs/
    │   └── features/<feature>/ # feature-plan.md, ui-test-report.md, review-report.md, fix-report.md, screenshots/
    ├── .maestro/               # UI flows
    ├── AGENTS.md
    ├── app.json
    ├── package.json
    ├── tsconfig.json
    └── tsconfig.base.json
```

## Folder responsibilities

### `packages/`
Shared, reusable code that can be imported across the app.

| Package | Purpose |
|---|---|
| `packages/ui` | Presentational components (e.g. `Button/`). Each component lives in its own folder with `index.ts`, `styles.ts`, and `ComponentName.tsx`. |
| `packages/tanstack/ui` | UI bindings built on TanStack. |
| `packages/tanstack/query` | Data-fetching layer built on TanStack Query. |
| `packages/responsive` | Responsive layout helpers (breakpoints, sizing). |

Each package with TypeScript has its own `tsconfig.json` that extends `tsconfig.base.json`.

### `src/`
App-specific code.

| Folder | Purpose |
|---|---|
| `navigations/` | Navigators. `RootNavigators/` holds the top-level navigator. |
| `screens/` | Split by user role: `screens/commuters/<Name>/`, `screens/drivers/<Name>/`, and `screens/shared/<Name>/` for screens both roles use (e.g. `Login/`). One folder per screen, named after the screen. |
| `hooks/` | Custom React hooks. |
| `services/` | API clients and external integrations. |
| `utils/` | Pure helper functions. |
| `types/` | Shared TypeScript types. |

## Conventions

- **Component / screen folders** contain an `index.ts` that re-exports the component, so imports use the folder path (`import { Button } from "@packages/ui/Button"`).
- **Styles** live in `styles.ts` next to the component, not inline.
- **Screens** own their own styles and sub-components; move anything reused by two or more screens into `packages/ui` or `src/hooks`.
- **Roles** are kept apart: a commuter screen never imports from `screens/drivers/` and vice versa. Anything both roles need goes in `screens/shared/`, `src/components/`, `src/hooks/`, or `packages/`. Routes mirror the split with the `(commuters)` and `(drivers)` route groups in `src/app/`.
- **Shared logic** goes in `packages/` only when more than one app or package needs it; otherwise keep it in `src/`.
- **Documentation** for each feature goes in `citypass/docs/features/<feature-name>/`, together with the pipeline reports.

## `.claude/` — agents, skills, rules

| Folder | Holds | File convention |
|---|---|---|
| `.claude/agents/` | Subagent definitions: a focused role with its own tools and instructions. | `<agent-name>.md` with frontmatter (`name`, `description`, `tools`). |
| `.claude/skills/` | Reusable task procedures the assistant loads on demand. | `<skill-name>/SKILL.md` with frontmatter (`name`, `description`). |
| `.claude/rules/` | Always-on or path-scoped rules for how code should be written. | `<topic>.md`, one topic per file. |

Guidance:

- Keep `CLAUDE.md` short. Put long procedures in `skills/` and specialist roles in `agents/`.
- Each skill's `description` should say *when* to use it, since that is what triggers it.
- Rules should be concrete and checkable (e.g. "Components import from `packages/ui`, never from `src/`"), not general advice.
- Do not put secrets in any file under `.claude/`.

### Agents

The main Claude Code session is the orchestrator. It delegates to six specialist agents:

| Agent file | Role | Output |
|---|---|---|
| `feature-planner.md` | Planning. Reads the request, inspects the architecture, identifies affected screens, components, and APIs, lists dependencies and risks, writes implementation steps and testable acceptance criteria. | `feature-plan.md` |
| `senior-react-native-dev.md` | Implementation. Builds UI and logic following Expo and React Native best practices and the existing architecture. Handles loading, error, and empty states, adds TypeScript types, and writes unit and component tests. | Working feature + tests |
| `ui-qa-engineer.md` | Testing. Launches the app, tests navigation and interactions, checks layout and responsiveness, captures screenshots, and looks for visual, functional, and edge-case bugs. | `ui-test-report.md` + screenshots |
| `acceptance-reviewer.md` | Quality gate. Independently checks every acceptance criterion, reviews code quality, architecture, security, and error handling, and rejects incomplete work. | PASS / FAIL + review report |
| `bug-fix-specialist.md` | Remediation. Finds root causes of verified issues, makes targeted fixes without unrelated changes, and adds regression tests. | Fix report + regression results |
| `release-reviewer.md` | Final verification. Runs regression tests, TypeScript, and lint, confirms acceptance criteria, and checks for unresolved critical issues. | RELEASE READY / NOT READY |

### Skills

Skills are reusable instructions the agents load. Each lives in its own folder as `SKILL.md`.

| Skill | Purpose |
|---|---|
| `feature-planning/` | Break features into tasks, with acceptance criteria. |
| `expo-development/` | Expo and React Native implementation patterns. |
| `ui-design-system/` | Consistent, polished UI using `packages/ui` and the theme in `src/constants/`. |
| `react-native-testing/` | Component and integration tests with React Native Testing Library. |
| `ui-automation/` | Device interaction and screenshots with Maestro. |
| `acceptance-review/` | Verify each requirement against the implementation. |
| `code-review/` | Find code quality, logic, and security issues. |
| `bug-fixing/` | Diagnose and resolve defects. |
| `regression-testing/` | Keep existing features from breaking. |
| `release-readiness/` | Final quality checks before merge. |

Tools the skills use (no skill folder needed): TypeScript and ESLint for static checks, Maestro for UI flows, and the Expo docs at `llms.txt` for Expo-specific guidance.

### Rules

`.claude/rules/feature-workflow.md` holds the pipeline rules: plan before code, pipeline order, the quality gates, and the three-cycle limit.

Automation note: simulator or device testing needs a running app and an automation setup. Expo Go alone does not provide screenshot or interaction automation, so use a development build.

### Feature development pipeline

1. **User request**, e.g. "Build a user profile screen with avatar upload."
2. **Feature Planner** writes `feature-plan.md` with tasks and acceptance criteria.
3. **Senior React Native Developer** implements the feature and its tests.
4. **UI / QA Engineer** runs the app, tests interactions, and captures screenshots.
5. **Acceptance Reviewer** checks every requirement and reports PASS or FAIL.
6. If FAIL, the **Bug Fix Specialist** fixes the reported issues and tests run again.
7. **Final Release Reviewer** runs final checks and reports RELEASE READY or NOT READY.

Quality rules:

- A feature is complete only when every gate passes.
- Allow at most three fix-and-retest cycles. If the feature still fails, stop and report the unresolved issues. Do not mark it as passed.
- No code is written before the plan exists.

## Current state vs. target

`citypass-portal/` is the reference implementation (vendor registration portal). `citypass/` is the
**CityPass Verifier** scanner app; since the `scanner-core` feature it has:

- **Routes** (`src/app/`): `_layout.tsx` (root navigator and auth gate), `(auth)/` (`_layout`, `login`),
  `(scanner)/` (`_layout` stack, `(tabs)/` with `_layout`, `index` = Scanner, `results`, `account`,
  and `result/[scanId]`). Route files only import from `src/screens/` or `src/navigations/`.
- **Screens**: `src/screens/shared/Login/`; `src/screens/scanner/Scanner/` (Viewfinder, ManualEntryCard),
  `ScanResult/` (StatusBanner, VendorCard, UnverifiedCard, ResultActions), `ScanHistory/` (HistoryRow),
  `Account/`.
- **Navigators** (`src/navigations/`): `RootNavigators/` (fonts, splash, providers, guards) and
  `ScannerNavigator/` (stack and bottom tabs).
- **Packages**: `packages/ui/` (Badge, Banner, BrandMark, Button, Card, Icon, IconButton,
  InitialsAvatar, TextField) and `packages/responsive/`, with the `@packages/*` aliases in
  `tsconfig.base.json`.
- **App code**: `src/components/` (AppHeader, DocumentTitle, web-theme-sync), `src/constants/theme.ts`
  (the portal's tokens), `src/hooks/` (use-auth, use-scan-history, use-pass-check, theme hooks),
  `src/services/` (auth and scans contracts, Firebase implementations, camera helpers),
  `src/utils/`, `src/types/`.
- **Tooling**: Jest (`jest-expo`, `jest.setup.tsx`, `jest/` fakes), `eslint.config.js`, `.env.example`.
- **Docs**: `docs/features/scanner-core/`.

Not created yet in `citypass/`: `packages/tanstack/` (the scanner caches nothing; every check goes to
the server) and `.maestro/`. The first feature that needs one creates it, following the layout above.

Note: `AGENTS.md` requires Expo Router routes to live in `src/app/`. The `src/screens/` folder holds screen components, and the route files in `src/app/` import from it rather than define the screen inline.
