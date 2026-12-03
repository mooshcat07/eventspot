---
name: expo-quality-check
description: Review an EventSpot Expo change for SDK compatibility, TypeScript quality, navigation, accessibility, and mobile reliability.
---

# Expo quality check

Use this skill when reviewing a change or preparing a feature for testing.

Check:
- Expo SDK and React Native package compatibility.
- TypeScript types and unsafe `any` usage.
- Expo Router route and layout conventions used by this repository.
- Safe areas, small screens, keyboard behavior, and touch target sizes.
- Loading, empty, error, and offline states.
- Permission requests only when the relevant feature is used.
- Secure storage for authentication credentials.
- No secrets in source, logs, or public Expo environment variables.
- No client-side assumptions about ticket inventory, payment success, or ticket validity.

Run available checks such as `npx tsc --noEmit`, `npx expo-doctor`, lint, and tests. Never claim a check passed unless it was run.
