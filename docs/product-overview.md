# EventSpot product overview

## Product

EventSpot is a consumer mobile app for discovering events and booking admission, launching in Malawi.

**Tagline:** Discover. Book. Experience.

## Problem

Event information can be scattered across social platforms, group chats, and individual organizer pages. EventSpot aims to make event discovery and ticket access easier through one mobile experience.

## Intended users

- Students looking for campus events, workshops, and social activities.
- Young professionals looking for networking, business, and technology events.
- Music and entertainment fans.
- Sports fans.
- Members of the public looking for local activities.

## Main capabilities

### Discover events

- Featured and trending events.
- Upcoming events.
- Browse by category.
- Search by event name or organizer.
- Filters such as city, date, category, and free/paid.
- Event recommendations may be added after the basic discovery experience works.

### Event details

Display the event title, images, category, date and time, venue, location, organizer, description, ticket options, and availability. Users can save or share an event.

### Booking

Users select a ticket type and quantity, review an order, and complete a free reservation or paid checkout.

### Digital tickets

A confirmed booking can contain one or more individual tickets. Each ticket should have its own identifier and QR representation. Ticket validity and check-in are verified by the backend.

### Account

Users can manage their profile, saved events, booking history, and notification preferences.

## Initial categories

- Music
- Technology
- Business
- Education
- Sports
- Entertainment
- Lifestyle

Categories can be adjusted as real event supply and user behavior become clearer.

## Product boundaries

This repository is the attendee-facing mobile application. Organizer event management, admin moderation, and venue check-in tooling are not part of the initial consumer app scope. They may be delivered separately later.

## Important booking concepts

- A **booking** represents an order made by a user.
- A **booking item** represents a selected ticket type and quantity within that order.
- A **ticket** represents one individual admission. One booking for three tickets should result in three individual ticket records after confirmation.
- A **payment** is a payment attempt or transaction associated with a booking.
- A free reservation still consumes ticket inventory.
- Pending payment is not a confirmed booking.
- The backend is authoritative for inventory and payment verification.
