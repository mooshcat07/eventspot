# EventSpot Mobile

**Discover. Book. Experience.**

EventSpot is a mobile event discovery and ticket-booking application, starting with Malawi. It helps people discover events, view event information, reserve free tickets, purchase paid tickets, and keep their digital tickets in one place.

> **Repository scope:** This repository contains the Expo mobile application only. The backend will live in a separate repository: `eventspot-api`.

## Product goals

- Make events in Malawi easier to discover.
- Give attendees a clear view of event details, venues, dates, and ticket options.
- Support both free reservations and paid ticket bookings.
- Provide a digital ticket wallet with a unique QR code for each ticket.
- Give users a simple way to save events and manage their bookings.

## Planned technology

| Area | Technology |
|---|---|
| Mobile | React Native |
| Framework | Expo |
| Language | TypeScript |
| Navigation | Expo Router |
| Styling | NativeWind (if retained in the project setup) |
| Client state | Zustand, where shared client state is needed |
| Server state | TanStack Query |
| Forms and validation | React Hook Form + Zod |
| API communication | Fetch or Axios (choose one; avoid maintaining both without a reason) |
| Secure credential storage | Expo SecureStore |
| Backend | NestJS API in a separate repository |
| Database | PostgreSQL, managed by the backend with Prisma |

Use the versions already installed in `package.json` and the project's Expo SDK compatibility. Do not upgrade major versions or add dependencies without checking compatibility first.

## Main app navigation

The planned primary tabs are:

1. **Home** — featured events, trending events, upcoming events, categories, and recommendations.
2. **Explore** — search and filter events by category, city, date, and ticket price.
3. **Tickets** — upcoming and past bookings, ticket details, and QR codes.
4. **Saved** — events the user has favorited.
5. **Profile** — account information, preferences, settings, and support.

Additional screens include authentication, event details, ticket selection, checkout, booking confirmation, and individual ticket details.

## Core user journey

1. Discover an event.
2. Open its details and review the venue, date, organizer, description, and ticket options.
3. Select a ticket type and quantity.
4. Review the booking.
5. Reserve a free ticket or continue to payment for a paid ticket.
6. View the confirmed booking and issued digital tickets.

A payment screen returning successfully is **not** proof of payment. The backend must verify payment with the payment provider before a paid booking is confirmed and tickets are issued.

## Repository structure

The app should grow into a feature-oriented Expo Router project. Adapt this structure to the existing project rather than moving files unnecessarily.

```text
eventspot-mobile/
├── app/                       # Expo Router routes and layouts
│   ├── (auth)/
│   └── (app)/
├── src/
│   ├── components/             # Reusable UI components
│   ├── features/               # Feature-specific UI and logic
│   ├── services/               # API client and external services
│   ├── stores/                 # Small shared client-side stores
│   ├── hooks/
│   ├── constants/
│   ├── types/
│   └── utils/
├── assets/
├── docs/
├── .github/
├── .claude/
└── README.md
```

Do not create every directory just because it appears in this example. Add structure when a real feature needs it.

## Development

### Requirements

- Node.js version compatible with the installed Expo SDK.
- npm (unless the repository already uses another package manager).
- Expo Go or an Android/iOS development build, depending on the native packages used.

### Install and run

```bash
npm install
npx expo start
```

Use the scripts already defined in `package.json` where available.

### Useful checks

```bash
npx expo-doctor
npx tsc --noEmit
```

Run the project's lint and test scripts if they are configured.

## Environment variables

Do not commit secrets, private API keys, payment credentials, or production tokens.

If the app needs an API base URL, document the variable in `.env.example` and read it through the project's chosen Expo configuration approach. Values exposed to the client (commonly `EXPO_PUBLIC_*`) are public; never put secrets in them.

Example placeholder only:

```dotenv
EXPO_PUBLIC_API_URL=http://localhost:3000
```

For a physical phone, `localhost` refers to the phone itself, not your development computer. Use your computer's reachable LAN IP during local testing, or a development tunnel where appropriate.

## Important product and engineering rules

- Keep the mobile app independent of backend implementation details. Communicate through documented API contracts.
- Treat the backend as the source of truth for ticket availability, booking status, payment status, and ticket validity.
- Never calculate or guarantee available inventory only from client state.
- Never mark a paid booking as confirmed based only on a client-side payment result.
- Do not place passwords, payment PINs, access tokens, or refresh tokens in ordinary application state or logs.
- Store authentication credentials using an appropriate secure storage mechanism.
- Handle loading, empty, error, offline, and success states for every data-driven screen.
- Make forms accessible and validate user input before sending requests.
- Keep components small and feature-focused; avoid premature abstractions.

## Project documentation

- [Product overview](docs/product-overview.md)
- [Mobile architecture](docs/mobile-architecture.md)
- [Screen and navigation plan](docs/screens-and-navigation.md)
- [API integration contract](docs/api-integration.md)
- [Development workflow](docs/development-workflow.md)
- [Architecture decisions](docs/decisions/README.md)

## Status

This README describes the agreed product direction and planned architecture. It does not claim that all listed screens, services, or integrations have already been implemented. Update this section as the app progresses.
