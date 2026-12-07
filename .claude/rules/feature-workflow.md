# Feature workflow rules

These rules apply to every feature request in this repository. The app being built is CityPass: the Expo app is `citypass-portal/` and its Firebase Cloud Functions backend is `citypass-backend/`. Feature artifacts go in `citypass-portal/docs/features/<feature-name>/`.

- Plan before code. No implementation starts until `feature-plan.md` exists and has acceptance criteria.
- Pipeline order: feature-planner → senior-react-native-dev → ui-qa-engineer → acceptance-reviewer → bug-fix-specialist (only on FAIL) → release-reviewer.
- A feature is complete only when every quality gate passes: acceptance review PASS and release review RELEASE READY.
- At most three fix-and-retest cycles. After three failing cycles, stop and report the unresolved issues. Never report a failing feature as passed.
- Reviewers are read-only. Only the developer and the bug-fix specialist edit source code.
- Every verdict must come from checks run in the current cycle, not from a previous report.
