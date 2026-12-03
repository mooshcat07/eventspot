# Architecture decision records

Record decisions that affect the app's structure or long-term behavior. Keep each record short and include the context, decision, and consequences.

Suggested filename format: `0001-short-title.md`.

Current baseline decisions:
- EventSpot launches with a Malawi-first audience.
- The mobile app and NestJS API are maintained in separate Git repositories for now.
- The mobile app is built with React Native, Expo, and TypeScript.
- The attendee app supports free reservations and paid tickets.
- The backend is authoritative for inventory, payment verification, booking state, and ticket validity.
