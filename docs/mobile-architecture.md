# Mobile architecture

## Principles

1. Keep the app feature-oriented and easy to navigate.
2. Keep screens focused on presentation and user interaction.
3. Keep network communication in service/API modules.
4. Keep server state separate from local UI state.
5. Add abstractions only when they solve a real repetition or complexity problem.
6. Follow the actual Expo SDK and package versions in the repository.

## Suggested structure

```text
app/
  _layout.tsx
  (auth)/
  (app)/
    (tabs)/
    events/
    booking/
    tickets/
    settings/

src/
  components/
    ui/
    events/
    tickets/
  features/
    auth/
    events/
    bookings/
    tickets/
    favorites/
    profile/
  services/
    api.ts
    query-client.ts
  stores/
  hooks/
  constants/
  types/
  utils/
```

This is a target structure, not a requirement to create empty folders immediately.

## Responsibilities

### `app/`

Expo Router route files, layouts, and route-level composition. Keep business logic out of route files where practical.

### `src/components/`

Reusable components. `ui/` contains generic building blocks; feature folders contain components that are specific to events, tickets, and similar concepts.

### `src/features/`

Feature-specific screens, components, hooks, schemas, and types. Keep related code together.

### `src/services/`

API client setup and external service integrations. Centralize base URL, headers, and common error handling.

### `src/stores/`

Small shared client-side state only. Avoid copying API responses into a global store when TanStack Query can manage them.

## State guidance

- **Remote/server state:** TanStack Query, if installed.
- **Local form state:** React Hook Form, if installed.
- **Validation:** Zod, if installed.
- **Shared client state:** Zustand only when multiple screens genuinely need the same client-owned state.
- **Short-lived component state:** React's local state.

## Navigation

The intended top-level tabs are Home, Explore, Tickets, Saved, and Profile. Authenticated and unauthenticated route groups should be separated if the current project uses Expo Router.

Protect authenticated screens based on the app's actual session implementation. Do not assume that hiding a screen is a security boundary; the API must enforce authorization too.

## API boundary

The mobile app calls the separately maintained NestJS API. Keep API request and response types in a predictable location and align them with the backend contract. Do not duplicate backend business rules in the client.

## Error handling

Provide a consistent approach for:
- Network unavailable.
- Request timeout.
- Unauthorized/expired session.
- Validation errors.
- Empty results.
- Server errors.
- Booking/payment states requiring user action.

Never display raw stack traces or sensitive server details to users.
