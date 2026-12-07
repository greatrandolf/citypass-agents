---
name: expo-development
description: Expo and React Native implementation rules for this app - Expo Router routing, SDK-compatible installs, native configuration without ios/android edits, and when to use a development build. Use whenever writing or changing app code.
---

> App paths and commands in this skill are relative to `citypass-portal/` (run commands from `citypass-portal/`). Backend Cloud Functions live in `citypass-backend/functions/` (run `npm run build` / `npm run lint` from there). Feature reports live in `citypass-portal/docs/features/<feature-name>/`.

# Expo development

Follow `AGENTS.md` first. This skill summarizes how to apply it while coding.

## Before writing Expo code

1. Read the major version of `expo` in `package.json`.
2. Read the matching versioned docs: `https://docs.expo.dev/versions/v<major>.0.0/`.
3. For anything else, use `https://docs.expo.dev/llms.txt` and follow links to the specific page.

Do not answer Expo API questions from memory.

## Commands

- Install packages: `npx expo install <package>`. Never use `npm install`, `yarn add`, or `pnpm add` for Expo-managed packages.
- Fix mismatched versions: `npx expo install --fix`.
- Check dependency health: `npx expo-doctor`.
- Start: `npx expo start`.
- Typecheck: `npx tsc --noEmit`.
- Lint: `npx expo lint`.

## Routing

- Routes live only in `src/app/`. Every file there is a screen. `_layout.tsx` defines navigators.
- Route files only import and render a screen from `src/screens/<group>/<Name>/` (`shared`, or a module such as `vendors`) or a navigator from `src/navigations/`. Login lives in `src/app/(auth)/`; each accreditation module has its own group, e.g. `src/app/(vendors)/`. See `docs/project-structure.md`.
- Navigators go in `src/navigations/` (`RootNavigators/` for the top level).
- Import `Link`, `router`, and `useLocalSearchParams` from `expo-router`.
- Keep non-route code (components, hooks, utils) out of `src/app/`.

## Native configuration

- `ios/` and `android/` are generated. Never create or edit them by hand.
- Configure native behavior in `app.json` and config plugins.
- Expo Go only includes bundled native modules. After adding a library with native code, build a development build: `npx expo run:ios`, `npx expo run:android`, or `eas build --profile development`.

## Dependency choice

- Prefer Expo modules (`expo-*`) over third-party libraries.
- Check existing dependencies in `package.json` and code in `src/components/` and `src/hooks/` before adding a new one.

## State for loading, error, and empty

Every screen or data view must render:
- a loading state,
- an error state with a retry action where it makes sense,
- an empty state with a clear message.

Server data comes from the Firebase Cloud Functions in `citypass-backend/functions/`. Keep secrets and privileged logic there, not in the app.

## Performance and cross-platform

- Use `FlatList` or `FlashList` for lists longer than a screen. Do not map large arrays into a `ScrollView`.
- Check behavior on both iOS and Android. Use `Platform.select` only where the platforms truly differ.
- Keep images sized to their display size. Use `expo-image` for remote images.
