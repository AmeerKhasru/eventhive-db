# EventHive Event Booking System

## Project Overview
EventHive is a PostgreSQL database project for booking event tickets.
It stores users, events and bookings, and answers simple questions such as which events have no bookings, and how much money each popular event has earned.

The project shows database design (primary keys, foreign keys, constraints) together with the four core SQL query types: joins, existence checks, filtering and grouping.

---

## Design Considerations
- The database has three tables: users, events and bookings.
- One user can book the same event more than once, and one event can be booked by many users.
- Roles and booking statuses use CHECK constraints, so only the allowed values can be saved.
- When a booking is confirmed, the seats are taken from the event automatically. If there are not enough seats, the booking is rejected.
- When a booking is cancelled, the seats go back to the event. The booking stays in the table as history.
- A booking keeps its total price as it was on the day of booking. A later price change does not change old bookings.
- The available seats of an event always stay between zero and the total seats.
- An organizer cannot book tickets for their own event.
- Every table has `created_at` and `updated_at` timestamps that fill in automatically.

---

## Database Tables

### Users Table
Stores the people who use EventHive.

Attributes:
- id (Primary Key, auto-generated)
- name (required)
- email (Unique, required)
- password_hash (required, hashed)
- role (attendee or organizer, default attendee)
- created_at, updated_at

---

### Events Table
Stores the events that organizers create.

Attributes:
- id (Primary Key, auto-generated)
- title (required, not unique because two events can share a title)
- description (required)
- category (required)
- date (required, date and time)
- location (required)
- total_seats (greater than 0)
- available_seats (between 0 and total_seats, starts equal to total_seats)
- price (0 or more, two decimal places)
- organizer_id (Foreign Key referencing Users)
- created_at, updated_at

---

### Bookings Table
Stores every booking. It links users and events.

Attributes:
- id (Primary Key, auto-generated)
- event_id (Foreign Key referencing Events)
- attendee_id (Foreign Key referencing Users)
- tickets_booked (at least 1)
- total_price (tickets × price, fixed at booking time)
- status (confirmed or cancelled, default confirmed)
- created_at, updated_at

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User → Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users ↔ Events | M:N | M:N | A user can attend many events and an event can have many attendees. The bookings table sits in the middle and holds the extra data such as tickets, price and status. |

---

## Project ERD Link
 https://drawsql.app/teams/amir-khasru/diagrams/eventhive-erd#

---

## queries.sql Explanation

All four queries are written in the queries.sql file, in order, and each one is labelled with a comment.

---

### Query 1: INNER JOIN
Requirement:
Show every booking with the attendee's name and the event's title, lowest booking ID first.

Explanation:
The bookings table is joined to users through attendee_id and to events through event_id, both with INNER JOIN.
Every booking has a valid user and a valid event because of the foreign keys, so no booking is lost.
Cancelled bookings also appear, because cancelling only changes the status. ORDER BY booking ID gives the required order.

---

### Query 2: NOT EXISTS
Requirement:
Find events that have never received a booking.

Explanation:
For each event, the inner SELECT looks for any row in bookings that points to it.
NOT EXISTS keeps the event only when that search finds nothing.
An event with only cancelled bookings still has history, so it is not listed.

---

### Query 3: WHERE
Requirement:
List tech events that still have a free seat and start on or after 1 February 2027, 09:00 (Dhaka time).

Explanation:
Three conditions are joined with AND: the category is tech, available_seats is above zero, and the date is on or after the fixed cutoff (the cutoff time itself is included).
A full event is filtered out.
The result is sorted by start time, then by event ID.

---

### Query 4: GROUP BY and HAVING
Requirement:
Find events with more than two confirmed bookings and show their bookings, tickets sold and revenue.

Explanation:
WHERE removes cancelled bookings before the grouping happens, because WHERE filters rows.
GROUP BY event ID makes one group per event, which keeps two events with the same title separate.
HAVING then removes groups with two or fewer confirmed bookings, because HAVING filters groups after COUNT and SUM are calculated.
The result is sorted by revenue (highest first), then by event ID.

---

## Key Features
- Clean three-table design with proper keys and constraints
- Seats are updated automatically when a booking is made or cancelled
- Total price stored at booking time
- Use of INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT and SUM
- Queries tested in PostgreSQL against a small sample dataset (6 users, 7 events, 11 bookings)

---

## Viva Video
https://drive.google.com/drive/folders/1vPWjOpWaic7_qSQolMZzrWpf98g6GCWy

---

## Conclusion
EventHive shows how a simple booking system can be modelled with three related tables and queried with joins, existence checks, filters and grouped reports.
