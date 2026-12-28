# Rental Room

Find a room, check the rent and request dates directly from the owner, without a brokerage fee.

[Booking flow](#how-a-room-gets-booked) · [Architecture](#architecture) · [Data model](#data-model) · [API examples](#api-examples) · [Availability](#preventing-double-bookings) · [Build plan](#build-plan)

> **Status · System design**  
> This repository currently contains the design for a React, Express and MySQL application. The first coding milestone is a database health check. The routes below are planned.

## How a room gets booked

An owner lists **Room 101 in Vijay Nagar, Indore** for **₹8,000 per month**. An admin reviews the listing. Once published, it appears in searches for rooms in Indore under ₹9,000.

```mermaid
flowchart TD
    A[Owner submits listing] --> B{Admin review}
    B -->|Needs changes| C[Owner edits listing]
    C --> A
    B -->|Approve| D[Listing appears in search]
    D --> E[Tenant requests dates]
    E --> F{Owner decision}
    F -->|Reject| G[Request rejected]
    F -->|Accept| H{Dates still free?}
    H -->|Yes| I[Booking confirmed]
    H -->|No| J[409 Conflict]
```

### Three panels, one application

| Panel | Actions | Access rules |
| --- | --- | --- |
| Tenant · `USER` | Search by city and budget, view photos and request dates | Can track their own requests, withdraw a pending request or cancel a confirmed stay before move-in |
| Owner · `OWNER` | Add photos, set rent, submit listings and review requests | Can manage only their own rooms and the requests for those rooms |
| Admin · `ADMIN` | Publish listings or return them with a reason | Admin access is assigned separately from public signup |

**Publishing and availability are separate.** Pausing a listing hides it from search and blocks new confirmations. Existing confirmed stays remain valid.

## Architecture

One React app serves all three panels. The Express API checks the signed-in account's role and its access to the specific room or booking on every protected request.

| Layer | Planned stack | Responsibility |
| --- | --- | --- |
| Interface | React | Search, room details and dashboards | All fast single 
| REST API | Node.js + Express | Authentication, validation, listing reviews and booking decisions |
| Database | MySQL InnoDB + `mysql2` | Relationships, parameterized queries and transactions |
| Photos | Cloudinary | Store and deliver images using keys saved in MySQL |

## Data model

```mermaid
erDiagram
    USERS ||--o{ ROOMS : owns
    ROOMS ||--o{ ROOM_PHOTOS : has
    USERS ||--o{ BOOKINGS : requests
    ROOMS ||--o{ BOOKINGS : receives
```

| Table | Primary key | Foreign keys | Other key fields |
| --- | --- | --- | --- |
| `users` | `id` | — | `email` (unique), `password_hash`, `role` |
| `rooms` | `id` | `owner_id` | `title`, `city`, `locality`, `monthly_rent`, `status`, `rejection_reason` |
| `room_photos` | `id` | `room_id` | `storage_key`, `sort_order` |
| `bookings` | `id` | `room_id`, `user_id` | `start_date`, `end_date`, `rent_at_request`, `status` |

**Why store the rent twice?** If the owner raises the rent to ₹8,500 tomorrow, the original request still shows the ₹8,000 monthly rate the tenant saw.

## API examples

| Who | Method and path | Expected result |
| --- | --- | --- |
| Public | `GET /api/rooms?city=Indore&maxRent=9000` | Published rooms within budget |
| Owner | `POST /api/rooms` | A new draft owned by the signed-in account |
| Owner | `PATCH /api/rooms/:id/status` | Submit, pause or resume a listing |
| Admin | `PATCH /api/admin/rooms/:id/review` | Publish a listing or reject it with a reason |
| Tenant | `POST /api/bookings` | A pending request for the selected dates |
| Owner | `PATCH /api/bookings/:id/decision` | Accept or reject a request for their room |
| Tenant | `PATCH /api/bookings/:id/cancel` | Cancel an eligible booking |

### Request a stay in Room 101

The tenant sends the room and dates. The API reads the tenant ID from the signed-in account and the monthly rent from the room record.

**Request** · `POST /api/bookings`

```json
{
  "roomId": 101,
  "startDate": "2027-01-10",
  "endDate": "2027-01-20"
}
```

**Example response** · `201 Created`

```json
{
  "id": 42,
  "roomId": 101,
  "status": "PENDING",
  "rentAtRequest": 8000
}
```

The owner can now review request **42**. Only a `CONFIRMED` booking reserves dates.

## Preventing double bookings

Suppose the owner confirms Room 101 for **10–20 January**. The move-out date is excluded, so another tenant can move in on 20 January.

| New request | Expected result | Reason |
| --- | --- | --- |
| 15–25 January | `409 Conflict` | The stays overlap |
| 20–28 January | Available | The first tenant moves out on the 20th |
| 20–20 January | `400 Bad Request` | Move-out must be after move-in |

Two tenants can have overlapping pending requests. To handle simultaneous approvals, every confirmation uses one MySQL connection and follows the same lock order.

1. Begin a transaction and lock the room row with `SELECT ... FOR UPDATE`.
2. Lock the request row. Verify ownership, the room ID, the dates and the `PUBLISHED` and `PENDING` states.
3. Run the conflict check below with `[roomId, requestedEnd, requestedStart]`.
4. If a row matches, roll back and return `409 Conflict`. Otherwise, set the request to `CONFIRMED` and commit.

```sql
SELECT id
FROM bookings
WHERE room_id = ?
  AND status = 'CONFIRMED'
  AND start_date < ?
  AND end_date > ?
LIMIT 1 FOR UPDATE
```

The second approval waits for the room lock. Once the first approval commits, the second check sees the confirmed stay.

## Build plan

- [x] Define roles, listing states, booking rules and table relationships.
- [ ] Connect Express to MySQL. Verify that `GET /api/health` returns `200` when the database responds and `503` when it is unavailable.
- [ ] Add signup, login and role checks. Reject public attempts to register as an admin.
- [ ] Build the owner form and admin queue. Keep drafts out of public search.
- [ ] Add React search and room details. Find Room 101 using the Indore budget filter.
- [ ] Implement booking requests, owner decisions and tenant cancellations.
- [ ] Test two simultaneous approvals for overlapping dates. Exactly one should succeed.
- [ ] Verify that an owner trying to edit another owner's room gets `403 Forbidden`.

The first release covers whole-room bookings. Payments and in-app chat are planned for a later release.
