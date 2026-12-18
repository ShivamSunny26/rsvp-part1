# Event Management Database Design

A relational database design exercise for an event-management application. The schema models users, events and RSVP responses, with foreign-key relationships to preserve referential integrity.

## Scope

- Store user profile records.
- Associate events with the user who created them.
- Record each user's RSVP response to an event.
- Represent RSVP choices as `Yes`, `No` or `Maybe`.

## Entity relationship model

```mermaid
erDiagram
    USERS ||--o{ EVENTS : creates
    USERS ||--o{ RSVPS : submits
    EVENTS ||--o{ RSVPS : receives
    USERS {
        uuid id PK
        text name
        text email
        timestamp created_at
    }
    EVENTS {
        uuid id PK
        text title
        text description
        date date
        text city
        uuid created_by FK
    }
    RSVPS {
        uuid id PK
        uuid user_id FK
        uuid event_id FK
        text status
    }
```

## Relationship rules

- One user can create multiple events.
- One user can RSVP to multiple events.
- One event can receive RSVP responses from multiple users.
- The RSVP table represents the many-to-many relationship between users and events.
- A unique constraint on `(user_id, event_id)` is recommended if each user should have only one current RSVP per event.

## Database considerations

- Use primary keys for stable row identity.
- Add foreign keys from `events.created_by` to `users.id`, and from `rsvps.user_id` / `rsvps.event_id` to their parent tables.
- Add indexes to foreign-key columns used in joins and lookups.
- Validate RSVP status values using a database constraint or enum.
- Choose timestamp and timezone conventions explicitly for event scheduling.

## Project context

This repository focuses on the database design portion of the event-management project. The application implementation is maintained separately in [rsvp-part2](https://github.com/ShivamSunny26/rsvp-part2).

## Author

**Shivam Kumar** · [GitHub](https://github.com/ShivamSunny26)
