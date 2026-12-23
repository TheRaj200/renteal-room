# Rental Room

A brokerage-free rental platform where tenants can find rooms and request a stay directly from the owner.

**Project status** — System design. This repository documents the planned application. The first implementation milestone is an Express API connected to MySQL.

## How a room gets booked

An admin decides whether a listing can appear in search. The room owner decides who can book it.

```mermaid
flowchart TD
    A[Owner submits a room] --> B{Admin review}
    B -->|Needs changes| C[Owner edits the listing]
    C --> A
    B -->|Approved| D[Room appears in search]
    D --> E[Tenant requests dates]
    E --> F{Owner decision}
    F -->|Reject| G[Request rejected]
    F -->|Accept| H{Dates still free?}
    H -->|Yes| I[Booking confirmed]
    H -->|No| J[Return 409 Conflict]
```

### Three panels, one application

| Panel | What the person can do | Access rule |
| --- | --- | --- |
| Tenant (`USER`) | Filter by city and budget, view photos, request dates and track bookings | Can cancel their own pending requests or confirmed bookings before move-in |
| Owner (`OWNER`) | Create listings, upload photos, pause a listing and review incoming requests | Can manage only rooms they own and requests for those rooms |
| Admin (`ADMIN`) | Review submitted rooms, publish listings or return them with a reason | Admin access is assigned separately from public signup |

## Architecture

One React application serves all three panels. An Express API checks the signed-in user's role and ownership of the requested resource before applying the business rules.

| Layer | Planned technology | Responsibility |
| --- | --- | --- |
| Frontend | React | Search, room details and role-specific dashboards |
| API | Node.js and Express | Authentication, validation, listing reviews and booking decisions |
| Database | MySQL with InnoDB and `mysql2` | Relational data, parameterized queries and booking transactions |
| Photos | Cloudinary | Image storage and delivery |

## Data model

| Table | Key fields | Relationship |
| --- | --- | --- |
| `users` | `id`, `email`, `password_hash`, `role` | One account per unique email |
| `rooms` | `id`, `owner_id`, `city`, `locality`, `monthly_rent`, `status` | One owner can list multiple rooms |
| `room_photos` | `id`, `room_id`, `storage_key`, `sort_order` | One room can have multiple photos |
| `bookings` | `id`, `room_id`, `user_id`, `start_date`, `end_date`, `rent_at_request`, `status` | Each request links one tenant to one room |

The booking stores the advertised monthly rent at the time of the request so later price changes leave the original quote intact.

## Preventing double bookings

Only a `CONFIRMED` booking reserves dates. Two tenants can request the same room while both requests are `PENDING`.

For example, Room 101 is booked from **10 January to 20 January**. The move-out date is excluded from the stay.

| New request | Result | Reason |
| --- | --- | --- |
| 15–25 January | Conflict | The stays overlap from 15 January until move-out on 20 January |
| 20–28 January | Available | The previous tenant moves out on the new tenant's start date |

When an owner accepts a request, the API will use one MySQL connection for the full transaction.

1. Begin the transaction and lock the room row with `SELECT ... FOR UPDATE`.
2. Lock the booking row and verify the owner, listing status, request status and dates.
3. Check for confirmed stays where `start_date < requested_end AND end_date > requested_start` for the same room.
4. Roll back and return `409 Conflict` on overlap. Otherwise, confirm the booking and commit.

**Concurrency test** — Accept two overlapping requests for the same room at the same time. Exactly one should become `CONFIRMED`.

## Build plan

- [x] Define the roles, listing lifecycle, booking rules and SQL relationships.
- [ ] Connect Express to MySQL and add `GET /api/health`.
- [ ] Implement signup, login and role checks.
- [ ] Build the owner listing form and admin review queue.
- [ ] Add room search, filters and listing details in React.
- [ ] Implement booking requests, owner decisions and cancellations.
- [ ] Test simultaneous approvals and attempts to modify another owner's room.

The first release covers whole-room bookings. Payments and in-app chat are planned for a later release.
