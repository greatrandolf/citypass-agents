---
name: ui-design-system
description: Keep UI consistent and polished in this app - use the shared components in src/components and theme tokens, support light and dark mode, respect safe areas, and meet touch-target and accessibility basics. Use when building or changing any screen or component.
---

> App paths and commands in this skill are relative to `citypass-portal/` (run commands from `citypass-portal/`). Backend Cloud Functions live in `citypass-backend/functions/` (run `npm run build` / `npm run lint` from there). Feature reports live in `citypass-portal/docs/features/<feature-name>/`.

# UI design system

## Sources of truth

- Colors, spacing, and fonts: `src/constants/theme.ts` (`Colors`, `Spacing`, `Fonts`). Do not hardcode colors or spacing that already exist as tokens.
- Themed text and views: `src/components/themed-text.tsx` and `themed-view.tsx`.
- Shared components: `packages/ui/src/<Name>/` (e.g. `Button`), imported as `@packages/ui/<Name>`.
- Color scheme: `src/hooks/use-theme.ts`.

If a value is needed in more than one place and is not a token, add it to the theme rather than repeating it.

## Components

- Put a presentational component in `packages/ui/src/<Name>/` if more than one screen uses it. Keep it inside the screen folder (`src/screens/<group>/<Screen>/<Name>/`) if only one screen uses it.
- Each component folder has `index.ts`, `styles.ts`, and `<Name>.tsx`.
- Props: use a typed `Props` object. Give variant props a union type with a default value.
- Use `StyleSheet.create` in `styles.ts`, not inline style objects, except for values that change at runtime.

## Layout

- Wrap screen content in `SafeAreaView` from `react-native-safe-area-context` or use `useSafeAreaInsets`.
- Account for the bottom tab bar when the screen is inside tabs.
- Test at small and large phone widths. Use `useBreakpoint` from `@packages/responsive` for layout changes at tablet and web widths.
- No horizontal scroll unless the content is meant to scroll horizontally.

## Touch and accessibility

- Touch targets are at least 44×44 pt.
- Every interactive element has an `accessibilityRole` and a clear `accessibilityLabel` if its text is not descriptive.
- Text inputs have labels. Use `accessibilityLabel` or a visible label.
- Do not rely on color alone to show an error or state. Pair it with text.
- Support dynamic type where practical. Do not fix text heights that would clip larger text.

## Visual quality

- Use the same radius, spacing scale, and type scale across screens.
- Keep one primary action per screen where possible.
- Show progress for operations that take longer than about a second.
- Use the platform's native controls and gestures. Do not replace the back gesture or the tab bar.
