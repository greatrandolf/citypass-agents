---
name: react-native-testing
description: Write unit and component tests for React Native code in this Expo app using React Native Testing Library. Use when adding or changing components, hooks, or logic that needs test coverage.
---

> App paths and commands in this skill are relative to `citypass-portal/` (run commands from `citypass-portal/`). Backend Cloud Functions live in `citypass-backend/functions/` (run `npm run build` / `npm run lint` from there). Feature reports live in `citypass-portal/docs/features/<feature-name>/`.

# React Native testing

## Tools

- **Jest** with the `jest-expo` preset, for unit and component tests.
- **React Native Testing Library** (`@testing-library/react-native`) for rendering and interacting with components.
- Install test packages with `npx expo install` where Expo provides a compatible version. Otherwise use `npm install --save-dev` and check the versions against the Expo SDK.

If the project has no Jest setup yet, add the preset and a `test` script to `package.json` as the first step of the task, and report that you did so.

## What to test

- **Logic:** pure functions and hooks in `src/utils/`, `src/hooks/`, `packages/*/src/`, and `citypass-backend/functions/src/`. Test inputs and outputs, including edge cases.
- **Components:** render with realistic props. Check visible text, roles, and states (loading, error, empty, disabled).
- **Interactions:** use `fireEvent.press` or `userEvent` to press buttons and enter text. Assert the callback was called with the expected arguments.
- **Forms:** submitting with empty fields shows an error and does not call `onSubmit`.

## Query rules

- Prefer queries by role and label: `getByRole('button', { name: 'Log in' })`, `getByLabelText('Email')`.
- Use `getByText` for visible copy.
- Use `getByTestId` only when no role or label fits. Add `testID` in the component for that case.
- Do not query by style or internal component names.

## Example

```tsx
import { render, fireEvent, screen } from '@testing-library/react-native';
import { Button } from '@packages/ui/Button';

test('calls onPress when tapped', () => {
  const onPress = jest.fn();
  render(<Button title="Save" onPress={onPress} />);

  fireEvent.press(screen.getByRole('button', { name: 'Save' }));

  expect(onPress).toHaveBeenCalledTimes(1);
});
```

## Rules

- Tests must not depend on network access. Mock API calls at the service boundary, and mock `@tanstack/react-query` with a test `QueryClient` when a component uses it.
- Do not snapshot large component trees. Assert specific behavior.
- Each bug fix needs a regression test (see `bug-fixing`).
- Run the suite with `npm test` (or `npx jest`) before reporting done.
