# EventHive — Database Design & SQL Queries

A PostgreSQL database design and SQL reporting project for **EventHive**, an event management and ticket booking platform (Programming Hero Batch 8 · Assignment 3).

## Project Overview

EventHive allows organizers to host events and users to book one or multiple tickets. The database models users, events, and bookings with strict business rules and answers key operational questions such as:

- What is the complete booking history (including cancellations)?
- Which events have never received any booking?
- Which upcoming tech events still have available seats?
- How many confirmed bookings, tickets sold, and revenue have popular events generated?

## Design Considerations

- The database consists of three normalized tables: `users`, `events`, and `bookings`.
- Both `attendee` and `organizer` roles can book tickets (an organizer can only book tickets for events run by someone else).
- Different events can share the same title, so queries and groupings rely on `event_id` rather than `title`.
- Roles and booking statuses use `CHECK` constraints instead of `ENUM` types, making allowed values easy to update in the future.
- `total_price` in the `bookings` table stores a snapshot of `tickets_booked * event.price` at the time of booking so later price changes do not affect past bookings.
- `available_seats` always stays between `0` and `total_seats` (inclusive).
- Passwords are stored as hashes (`VARCHAR(255)`), never as plain text.
- All three tables include automatically populated `created_at` and `updated_at` timestamps (`TIMESTAMPTZ`).
- SQL keywords are written in `UPPERCASE` with short table aliases for readability.

## Database Tables

### 1. `users`

Stores user accounts for both attendees and organizers.

- `id` — `SERIAL`, Primary Key (PK)
- `name` — `VARCHAR(50)`, `NOT NULL`
- `email` — `VARCHAR(100)`, `UNIQUE`, `NOT NULL`
- `password` — `VARCHAR(255)`, `NOT NULL` (hashed password)
- `role` — `VARCHAR(20)`, `NOT NULL`, `DEFAULT 'attendee'`, `CHECK (role IN ('attendee', 'organizer'))`
- `created_at` — `TIMESTAMPTZ`, `NOT NULL`, `DEFAULT NOW()`
- `updated_at` — `TIMESTAMPTZ`, `NOT NULL`, `DEFAULT NOW()`

### 2. `events`

Stores events created by organizers.

- `id` — `SERIAL`, Primary Key (PK)
- `title` — `VARCHAR(150)`, `NOT NULL`
- `description` — `TEXT`, `NOT NULL`
- `category` — `VARCHAR(50)`, `NOT NULL`
- `date` — `TIMESTAMPTZ`, `NOT NULL`
- `location` — `VARCHAR(150)`, `NOT NULL`
- `total_seats` — `INT`, `NOT NULL`, `CHECK (total_seats > 0)`
- `available_seats` — `INT`, `NOT NULL`, `CHECK (available_seats >= 0 AND available_seats <= total_seats)`
- `price` — `NUMERIC(10, 2)`, `NOT NULL`, `CHECK (price >= 0)`
- `organizer_id` — `INT`, `NOT NULL`, Foreign Key (FK) referencing `users(id)`
- `created_at` — `TIMESTAMPTZ`, `NOT NULL`, `DEFAULT NOW()`
- `updated_at` — `TIMESTAMPTZ`, `NOT NULL`, `DEFAULT NOW()`

### 3. `bookings`

Stores ticket bookings made by users for events.

- `id` — `SERIAL`, Primary Key (PK)
- `event_id` — `INT`, `NOT NULL`, Foreign Key (FK) referencing `events(id)`
- `attendee_id` — `INT`, `NOT NULL`, Foreign Key (FK) referencing `users(id)`
- `tickets_booked` — `INT`, `NOT NULL`, `CHECK (tickets_booked >= 1)`
- `total_price` — `NUMERIC(10, 2)`, `NOT NULL`
- `status` — `VARCHAR(20)`, `NOT NULL`, `DEFAULT 'confirmed'`, `CHECK (status IN ('confirmed', 'cancelled'))`
- `created_at` — `TIMESTAMPTZ`, `NOT NULL`, `DEFAULT NOW()`
- `updated_at` — `TIMESTAMPTZ`, `NOT NULL`, `DEFAULT NOW()`

## Table Relationships

| Relationship                | Forward | Reverse | Meaning                                                                                           |
| :-------------------------- | :-----: | :-----: | :------------------------------------------------------------------------------------------------ |
| User organizes Events       |  `1:N`  |  `N:1`  | An organizer can run zero or more events. Each event belongs to one organizer.                    |
| User makes Bookings         |  `1:N`  |  `N:1`  | A user can make zero or more bookings. Each booking belongs to one user.                          |
| Event receives Bookings     |  `1:N`  |  `N:1`  | An event can have zero or more bookings. Each booking is for one event.                           |
| Users ↔ Events (Attendance) |  `M:N`  |  `M:N`  | Modeled through the `bookings` table, which also stores ticket count, price snapshot, and status. |

## ERD

- [EventHive Entity Relationship Diagram (ERD)](https://dbdiagram.io/d/6b2800d2458fa74b3115129b)

## `queries.sql` Explanation

All four SQL queries are written in `queries.sql`, in order, with clear comments.

### Query 1 · Booking History (`INNER JOIN`)

- **Requirement:** Return the booking ID, attendee's name, event ID, event title, ticket quantity, original booking total, and status for every booking (including cancelled ones), ordered by `booking_id` ascending.
- **Explanation:** Uses `INNER JOIN` to connect `bookings` with `users` (on `attendee_id`) and `events` (on `event_id`). No `WHERE` filter is applied, so both `confirmed` and `cancelled` bookings are returned.

### Query 2 · Events with No Booking History (`NOT EXISTS`)

- **Requirement:** Find events that have never received a booking (events with only cancelled bookings still count as having history).
- **Explanation:** Uses a correlated subquery inside `NOT EXISTS` to check if any row in `bookings` references `e.id`. Only events with zero rows in `bookings` are returned, sorted by `e.id` ascending.

### Query 3 · Available Tech Events (`WHERE`, `AND`, `ORDER BY`)

- **Requirement:** Find `tech` events with at least 1 available seat starting on or after `2027-02-01 09:00:00+06`, sorted by start time and then event ID (both ascending).
- **Explanation:** Combines three conditions with `AND`: `e.category = 'tech'`, `e.available_seats >= 1`, and `e.date >= '2027-02-01 09:00:00+06'`.

### Query 4 · Ticket Sales and Revenue (`WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`)

- **Requirement:** Report events with more than 2 confirmed bookings, showing event ID, title, confirmed booking count, total tickets sold, and total revenue, ordered by highest revenue first (ties broken by smallest `event_id`).
- **Explanation:**
  - `WHERE b.status = 'confirmed'` filters out cancelled bookings before grouping.
  - `GROUP BY e.id, e.title` keeps events with the same title separate.
  - `HAVING COUNT(b.id) > 2` keeps only events with more than two confirmed bookings.
  - `ORDER BY revenue DESC, e.id ASC` sorts by revenue (highest first) and then by `event_id`.

## Key Features

- Clean three-table relational schema with `PK`, `FK`, `UNIQUE`, `NOT NULL`, `DEFAULT`, and `CHECK` constraints
- Historical `total_price` snapshot preserved at booking time
- Practical PostgreSQL reporting using `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`

## Viva Video

- [Watch Viva Video](https://drive.google.com/drive/folders/180LnfcTEJ32hJVkgmodTa0Zm8m0-K4_Z?usp=sharing)

## Conclusion

EventHive demonstrates how a ticket booking platform can be modeled cleanly in PostgreSQL with three related tables, strong integrity constraints, and accurate SQL reports for booking history, availability, and revenue.
