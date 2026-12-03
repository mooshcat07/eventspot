# Screens and navigation plan

This document describes the planned attendee-facing app. Build incrementally; it is not a requirement to implement every screen at once.

## Authentication

- Welcome / onboarding
- Login
- Registration
- Forgot password
- Email verification, if required by the backend
- Interest selection, which can be deferred

## Main tabs

### Home

- Greeting and optional location context.
- Search entry point.
- Featured event.
- Category shortcuts.
- Trending and upcoming event sections.
- Recommended or nearby events when reliable data is available.

### Explore

- Search by event or organizer.
- Filters: category, city, date, and free/paid.
- Sorting: date and popularity where supported by the API.
- Loading, no-results, and error states.

### Tickets

- Upcoming and past bookings.
- Booking status.
- Entry into an individual ticket detail screen.
- Clear empty state when the user has no tickets.

### Saved

- List of favorited events.
- Remove saved events.
- Empty state with a route back to Explore.

### Profile

- Profile details.
- Edit profile.
- Preferences.
- Notification settings.
- Help/support, privacy, terms, and logout as these are implemented.

## Event details

- Event cover image and optional gallery.
- Event title and category.
- Date and time.
- Venue and address.
- Organizer.
- Description.
- Ticket types, prices, and availability.
- Save and share actions.
- Clear call to action to reserve or get tickets.

## Booking flow

1. Ticket selection: choose ticket type and quantity.
2. Booking summary: show itemized quantities and totals.
3. Checkout: collect only the information required by the API/payment provider.
4. Payment: only for paid ticket types.
5. Confirmation: display the server-confirmed result.
6. Ticket detail: display the individual ticket and QR code.

Do not show a confirmed state until the backend reports a confirmed booking. A pending payment should be presented as pending.

## Ticket detail

- Event and ticket type.
- Attendee information where applicable.
- Ticket reference.
- Status.
- QR code or secure ticket representation.
- Date and venue.
- Guidance for presenting the ticket at entry.

QR validation belongs to a trusted server-side check-in flow. A QR code displayed by the app is not proof that a ticket is valid or unused.
