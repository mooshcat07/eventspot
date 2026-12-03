# API integration notes

The NestJS backend is maintained in a separate repository (`eventspot-api`). This document is a placeholder contract guide, not a declaration that endpoints or response schemas already exist.

## Before integrating

Confirm with the backend repository:
- API base URL and versioning strategy.
- Authentication method and token refresh behavior.
- Endpoint paths, HTTP methods, request DTOs, and response DTOs.
- Pagination and filtering conventions.
- Error response format.
- Booking expiration behavior.
- Payment provider flow and webhook confirmation behavior.
- Ticket QR payload and validation rules.

Do not invent these details in the mobile app.

## Suggested resource areas

- Authentication and current user.
- Events and categories.
- Organizers and venues.
- Ticket types.
- Bookings and booking items.
- Payments.
- Tickets.
- Favorites.
- Notifications.

## Client API conventions

- Keep base URL configuration centralized.
- Use typed request and response models.
- Normalize errors in one place.
- Handle loading and retry states intentionally.
- Avoid logging tokens, personal information, or payment details.
- Use idempotency support for booking/payment requests if the backend contract provides it.

## Booking and payment rules

- The backend determines availability and final price.
- A booking may be pending while payment is in progress.
- The mobile app must not treat a payment-provider redirect or client callback as final proof of payment.
- The backend confirms payment after provider verification.
- Tickets are displayed as confirmed only after the backend issues them.
- Expired or failed bookings should be reflected from server state.
