# Naksha Backend API Documentation

---

## Error Responses

### 401 Authentication Required

Returned when accessing a protected endpoint without a valid JWT.

**Response:**

```json
{
  "message": "Authentication required"
}
```

### 403 Forbidden

Returned when attempting to access or modify a resource owned by another user.

**Response:**

```json
{
  "message": "Forbidden"
}
```

### 400 Validation Error

Returned when request body fails schema validation. Contains field-level details.

**Response:**

```json
{
  "message": "Validation error",
  "errors": {
    "field_name": "Description of issue"
  }
}
```

### 500 Internal Server Error

Returned for unexpected server exceptions.

**Response:**

```json
{
  "message": "Internal server error"
}
```

---

## Authentication & User Routes

### GET /api/auth/current

**Auth:** Required

Returns the authenticated user's profile.

**Response (200):**

```json
{
  "user": {
    "id": 42,
    "email": "vinal@example.com",
    "first_name": "Vinal",
    "last_name": "Chaudhary",
    "birth_date": "1997-09-15",
    "birth_time": "13:55:00",
    "birth_location": "Redwood City, CA",
    "time_zone": "America/Los_Angeles",
    "created_at": "2025-05-26T20:00:00Z",
    "updated_at": "2025-05-26T20:00:00Z"
  }
}
```

### POST /api/auth/signup

**Auth:** Not required

Creates a new user account and returns a JWT.

**Request:**

```json
{
  "email": "vinal@example.com",
  "password": "StrongP@ssw0rd",
  "first_name": "Vinal",
  "last_name": "Chaudhary",
  "birth_date": "1997-09-15",
  "birth_time": "13:55:00",
  "birth_location": "Redwood City, CA",
  "time_zone": "America/Los_Angeles"
}
```

**Response (201):**

```json
{
  "user": { /* same fields as GET /current */ },
  "token": "<jwt_token>"
}
```

### POST /api/auth/login

**Auth:** Not required

Authenticates a user and returns a JWT.

**Request:**

```json
{
  "email": "vinal@example.com",
  "password": "StrongP@ssw0rd"
}
```

**Response (200):**

```json
{
  "user": { /* same fields as GET /current */ },
  "token": "<jwt_token>"
}
```

### PUT /api/auth/logout

**Auth:** Required

Optional: invalidates server-side session or instructs client to discard the JWT.

**Response (200):**

```json
{
  "message": "Logged out successfully"
}
```

### PUT /api/users/me

**Auth:** Required

Update user profile details.

**Request:** *(any subset)*

```json
{
  "first_name": "Rudy",
  "last_name": "Chaudhary",
  "birth_date": "1997-09-15",
  "birth_time": "13:55:00",
  "birth_location": "Los Angeles, CA",
  "time_zone": "America/Los_Angeles"
}
```

**Response (200):**

```json
{
  "user": { /* updated user object */ }
}
```

---

## Chart Routes

### GET /api/charts

**Auth:** Required

Retrieve all charts for the user.

**Response (200):**

```json
{
  "charts": [
    {
      "id": 101,
      "user_id": 42,
      "name": "Natal Chart",
      "chart_data": { /* JSONB: planet positions, houses, aspects */ },
      "created_at": "2025-05-26T20:10:00Z",
      "updated_at": "2025-05-26T20:10:00Z"
    }
  ]
}
```

### POST /api/charts

**Auth:** Required

Create a new chart record.

**Request:**

```json
{
  "name": "Eclipse Transit",
  "chart_data": { /* JSONB payload */ }
}
```

**Response (201):**

```json
{
  "chart": {
    "id": 102,
    "user_id": 42,
    "name": "Eclipse Transit",
    "chart_data": { /* JSONB */ },
    "created_at": "2025-05-26T20:15:00Z",
    "updated_at": "2025-05-26T20:15:00Z"
  }
}
```

### GET /api/charts/\:id

**Auth:** Required

Retrieve a single chart by ID.

**Response (200):**

```json
{
  "chart": {
    "id": 101,
    /* full chart object */
  }
}
```

### PUT /api/charts/\:id

**Auth:** Required

Update chart name.

**Request:**

```json
{
  "name": "My Deep Natal"
}
```

**Response (200):**

```json
{
  "chart": {
    "id": 101,
    "name": "My Deep Natal",
    /* other unchanged fields */
  }
}
```

### DELETE /api/charts/\:id

**Auth:** Required

Delete a chart permanently.

**Response (200):**

```json
{
  "message": "Chart deleted successfully"
}
```

---

## Conversations & Messages

### POST /api/conversations

**Auth:** Required

Start a new AI conversation linked to a chart.

**Request:**

```json
{
  "chart_id": 101,
  "title": "Career Insight"
}
```

**Response (201):**

```json
{
  "conversation": {
    "id": 201,
    "user_id": 42,
    "chart_id": 101,
    "title": "Career Insight",
    "created_at": "2025-05-26T20:20:00Z"
  }
}
```

### GET /api/conversations/\:id/messages

**Auth:** Required

Fetch all messages in a conversation.

**Response (200):**

```json
{
  "messages": [ /* list of messages */ ]
}
```

### POST /api/conversations/\:id/messages

**Auth:** Required

Send a user message and receive the AI response.

**Request:**

```json
{
  "content": "How should I use Mars energy?",
  "prompt_template": "transit_guidance_v1"
}
```

**Response (201):**

```json
{
  "message": {
    "id": 303,
    "sender": "bot",
    "content": "Mars in your tenth house calls for bold career moves...",
    "prompt_template": "transit_guidance_v1",
    "created_at": "2025-05-26T20:22:00Z"
  }
}
```

---

## Journals

### GET /api/journals

**Auth:** Required

List all journal entries.

**Response (200):**

```json
{
  "journals": [ /* array of journal objects */ ]
}
```

### POST /api/journals

**Auth:** Required

Create a new journal entry.

**Request:**

```json
{
  "chart_id": 101,
  "prompt_template": "shadow_work_v1",
  "content": "Facing my fears under Scorpio moon..."
}
```

**Response (201):**

```json
{
  "journal": { /* full journal object */ }
}
```

---

## Reports

### GET /api/reports

**Auth:** Required

Retrieve all saved reports.

**Response (200):**

```json
{
  "reports": [ /* array of report objects */ ]
}
```

### POST /api/reports

**Auth:** Required

Generate and save an astrology report.

**Request:**

```json
{
  "chart_id": 101,
  "report_type": "deep_natal"
}
```

**Response (201):**

```json
{
  "report": { /* full report object */ }
}
```

---

## Notifications

### GET /api/notifications

**Auth:** Required

List all notifications.

**Response (200):**

```json
{
  "notifications": [ /* array of notification objects */ ]
}
```

### POST /api/notifications

**Auth:** Required

Schedule a new notification.

**Request:**

```json
{
  "type": "transit_alert",
  "message": "Mars enters Aries",
  "target_date": "2025-05-28T08:00:00Z"
}
```

**Response (201):**

```json
{
  "notification": { /* full notification object */ }
}
```

---

## Subscriptions & Purchases

### GET /api/subscriptions/me

**Auth:** Required

Get the current subscription.

**Response (200):**

```json
{
  "subscription": { /* subscription object */ }
}
```

### POST /api/subscriptions

**Auth:** Required

Create a new subscription.

**Request:**

```json
{
  "plan": "elite",
  "start_date": "2025-05-26"
}
```

**Response (201):**

```json
{
  "subscription": { /* full subscription object */ }
}
```

### PUT /api/subscriptions/\:id

**Auth:** Required

Update or cancel a subscription.

**Request:**

```json
{
  "status": "cancelled"
}
```

**Response (200):**

```json
{
  "subscription": { /* updated subscription object */ }
}
```

### GET /api/purchases

**Auth:** Required

List all user purchases.

**Response (200):**

```json
{
  "purchases": [ /* array of purchase objects */ ]
}
```

### POST /api/purchases

**Auth:** Required

Create a new purchase.

**Request:**

```json
{
  "product_type": "report",
  "product_id": "deep_natal_v1",
  "amount": 9.99,
  "currency": "USD"
}
```

**Response (201):**

```json
{
  "purchase": { /* full purchase object */ }
}
```

---

## Usage Events

### POST /api/usage-events

**Auth:** Required

Record an analytics or audit event.

**Request:**

```json
{
  "event_type": "chart_view",
  "metadata": { "chart_id": 101 }
}
```

**Response (201):**

```json
{
  "event": { /* full event object */ }
}
```

---

## Notes

* All dates and timestamps use ISO 8601 format (UTC).
* IDs correspond to primary keys in the database.
* JSONB fields (`chart_data`, `report_data`, `metadata`) allow flexible structures.
* Deletion endpoints remove records permanently.
* Validation errors return a 400 with `errors` mapping field names to messages.
