# Instructions for coding agents

These instructions apply to all AI coding agents working in this repository, including GitHub Copilot and Claude Code.

## 1. Understand before changing

- Read `README.md` and the relevant files in `docs/` before implementing a feature.
- Inspect the current source code, `package.json`, Expo SDK version, and existing conventions first.
- Treat the existing repository as the source of truth. Documentation describes intended direction, not proof that code already exists.
- Do not replace working project configuration or restructure the app without explaining why and getting approval.

## 2. Work in small steps

- Work on the specific task requested; do not implement unrelated features.
- Prefer a small, reviewable change over a large code dump.
- Before a multi-file change, briefly state the approach and the files likely to change.
- After changes, summarize what changed, why, and how to test it.
- If a requirement is unclear or a decision would materially affect architecture, ask one focused question rather than guessing.
- Do not claim a command, test, build, or device check succeeded unless it was actually run and passed.

## 3. Technical conventions

- Use TypeScript. Avoid `any`; use a specific type or `unknown` with narrowing.
- Follow the installed Expo SDK and React Native versions. Use `npx expo install` for Expo/native packages.
- Use Expo Router for navigation if it is already configured.
- Keep route files focused on routing and screen composition. Put reusable feature logic in the appropriate `src/features/` area.
- Separate API calls from presentation components.
- Use TanStack Query for remote/server state if it is installed and configured. Do not duplicate server state in Zustand.
- Use Zustand only for genuinely shared client state (for example, a small booking draft or UI preference), not as a replacement for API caching.
- Use React Hook Form and Zod if they are already part of the project form stack.
- Reuse existing components, tokens, utilities, and patterns before creating alternatives.
- Keep dependencies lean. Do not add a package for a trivial helper or install several libraries that solve the same problem.
- Do not change package versions or package manager lockfiles casually.

## 4. UI and accessibility

- Follow the EventSpot visual direction: dark, modern, vibrant, event-photography-led, and readable.
- Use consistent spacing, typography, colors, radii, and component states.
- Support small phone screens and safe areas.
- Provide loading, empty, error, disabled, and success states where relevant.
- Use accessible labels and touch targets. Do not communicate status through color alone.
- Avoid fake buttons or controls that appear interactive but do nothing.
- Use realistic mock event data only where a screen is explicitly in a mock-data phase. Clearly separate mock data from production API data.

## 5. API, booking, and payment safety

- The backend is a separate NestJS repository. Do not create backend code in this mobile repository unless explicitly requested.
- Do not assume endpoint names, payloads, response shapes, enum values, or authentication rules. Check `docs/api-integration.md` and ask for the actual API contract when it is not defined.
- The server is authoritative for event inventory, prices, booking status, payment status, and ticket validity.
- Never trust a price, inventory count, payment result, or ticket status supplied by the client.
- Never confirm a paid booking or generate a valid ticket solely because the payment UI reports success.
- Do not put payment secrets, provider credentials, or private signing keys in the app.
- Do not log credentials, tokens, personal information, or payment details.

## 6. Security and data handling

- Store authentication tokens using Expo SecureStore or the project's approved secure mechanism.
- Never commit `.env` files, secrets, certificates, signing keys, or real user data.
- Keep public Expo environment variables free of secrets.
- Handle expired sessions and unauthorized API responses consistently.
- Request device permissions only when the related feature is being used, and explain why the permission is needed.

## 7. Quality checks

After meaningful changes, run the relevant checks available in the project, such as:

```bash
npx tsc --noEmit
npx expo-doctor
```

Also run configured linting and tests. If a check cannot run, state that clearly and explain why.

## 8. Git discipline

- Do not commit, push, force-push, reset, or delete branches unless explicitly asked.
- Do not overwrite user changes.
- Inspect `git status` before risky operations.
- Keep commits focused and use descriptive messages when the user asks you to commit.

## 9. Response format

At the end of a task, report:
1. What was changed.
2. Important implementation decisions.
3. Commands/checks run and their actual results.
4. Any remaining work or assumptions.
