---
name: eventspot-feature
description: Plan and implement a small attendee-facing EventSpot mobile feature using the repository's existing Expo and React Native conventions.
---

# EventSpot feature workflow

Use this skill when asked to build or modify a screen, component, or feature in EventSpot.

1. Read `AGENTS.md` and the relevant `docs/` pages.
2. Inspect the current implementation and installed dependencies before proposing changes.
3. Identify the user flow and the smallest set of files needed.
4. Reuse existing UI components, design tokens, hooks, and API patterns.
5. Keep route files focused; put reusable feature code in the existing feature structure.
6. Include loading, empty, error, and success states for data-driven screens.
7. Use realistic mock data only when the task is explicitly in the mock-data stage. Do not silently mix mock and API data.
8. Do not invent backend endpoints or response types. Ask for the API contract if missing.
9. Run relevant checks and report their actual results.

Keep the implementation small and explain it so the project owner can understand and maintain it.
