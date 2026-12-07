---
name: ui-automation
description: Launch the Expo app on a simulator or emulator, drive it with Maestro flows, capture screenshots, and record results in ui-test-report.md. Use when testing the running app's interactions, navigation, layout, or visual state.
---

> App paths and commands in this skill are relative to `citypass-portal/` (run commands from `citypass-portal/`). Backend Cloud Functions live in `citypass-backend/functions/` (run `npm run build` / `npm run lint` from there). Feature reports live in `citypass-portal/docs/features/<feature-name>/`.

# UI automation

## Prerequisites

- A **development build** installed on the simulator or emulator. Expo Go does not provide the automation hooks needed here.
  - Local: `npx expo run:ios` or `npx expo run:android`.
  - Cloud: `eas build --profile development`.
- Metro running: `npx expo start --dev-client`.
- Maestro installed (`maestro --version` should work).

If any prerequisite is missing, stop and report it. Do not write a test report for a run that did not happen.

## Flow

1. Start Metro and open the app on the target device.
2. Write or update a Maestro flow for each acceptance criterion in `feature-plan.md`. Store flows in `.maestro/`.
3. Run the flows: `maestro test .maestro/<flow>.yaml`.
4. Take a screenshot at each key state: `maestro` `takeScreenshot` step, or the simulator's screenshot command.
5. Repeat for light and dark mode, and for a small and a large device.
6. Record results in `ui-test-report.md`.

## What to test

- **Navigation:** forward, back, tabs, deep links, Android hardware back.
- **Interactions:** taps, text entry, keyboard dismissal, pull-to-refresh where present.
- **Layout:** no clipped or overlapping content; safe areas respected; nothing off-screen on small devices.
- **States:** loading, error with retry, empty, and success.
- **Edge cases:** very long text, slow or failed network (simulate with the device's network settings), rapid repeated taps, and rotation if supported.

## Report format

```markdown
# UI test report: <feature>

## Environment
- Device / simulator:
- OS version:
- Build: development build, <commit or date>
- Mode: light / dark

## Results
| Criterion | Result | Evidence |
|---|---|---|
| AC1 | PASS / FAIL / NOT TESTED | screenshots/ac1.png |

## Bugs
### BUG-1: <title>
- Severity: critical / major / minor / cosmetic
- Steps:
- Expected:
- Actual:
- Screenshot:
```

## Rules

- Mark a criterion PASS only after its flow ran and you looked at the result.
- Save screenshots in `screenshots/` next to the report, with names that match the criterion ID.
- Do not change source code while testing. Report bugs instead.
