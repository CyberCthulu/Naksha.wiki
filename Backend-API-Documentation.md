# Naksha Backend API Documentation

---

## Error Responses

### Authentication Required (401)

Returned when a protected endpoint is accessed without a valid JWT.

**Response:**

```json
{
  "message": "Authentication required"
}
```

### Forbidden (403)

Returned when a user attempts to access or modify a resource they do not own.

**Response:**

```json
{
  "message": "Forbidden"
}
```

### Validation Error (400)

Returned when request body fails schema validation. Contains field-level errors.

**Response:**

```json
{
  "message": "Validation error",
  "errors": {
    "field_name": "Error description"
  }
}
```

### Internal Server Error (500)

Returned for unhandled exceptions.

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

Returns the authenticated user profile.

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
    "preferences": {
      "chart_style": "dark",
      "zodiac_system": "sidereal",
      "notifications": { "daily": true, "retrogrades": false }
    },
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

Invalidates the current JWT (if token revocation is implemented) or client should discard token.

**Response (200):**

```json
{
  "message": "Logged out successfully"
}
```

### PUT /api/users/me

**Auth:** Required

Update user profile or preferences.

**Request:**

```json
{
  "first_name": "Rudy",
  "preferences": {
    "chart_style": "minimal",
    "zodiac_system": "tropical"
  }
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

Retrieve all charts belonging to the user.

**Response (200):**

```json
{
  "charts": [
    {
      "id": 101,
      "user_id": 42,
      "name": "Natal Chart",
      "chart_type": "natal",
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
  "chart_type": "transit",
  "chart_data": { /* JSONB payload */ }
}
```

**Response (201):**

```json
{
  "chart": {
    "id": 102,
    /* full chart object as above */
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

Update chart metadata (e.g., name).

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

Delete (soft-delete) a chart.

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

Start a new AI chat session linked to a chart.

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
  "messages": [
    {
      "id": 301,
      "conversation_id": 201,
      "sender": "user",
      "content": "What does my Saturn return teach me?",
      "prompt_template": "saturn_return_v1",
      "created_at": "2025-05-26T20:21:00Z"
    },
    {
      "id": 302,
      "conversation_id": 201,
      "sender": "bot",
      "content": "Your Saturn return marks a turning point...",
      "prompt_template": "saturn_return_v1",
      "created_at": "2025-05-26T20:21:05Z"
    }
  ]
}
```

### POST /api/conversations/\:id/messages

**Auth:** Required

Send a message and receive an AI response.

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

List all journal entries for the user.

**Response (200):**

```json
{
  "journals": [
    {
      "id": 401,
      "user_id": 42,
      "chart_id": 101,
      "prompt_template": "daily_reflection_v1",
      "content": "I felt transformative energy during the eclipse...",
      "created_at": "2025-05-26T20:30:00Z",
      "updated_at": "2025-05-26T20:30:00Z"
    }
  ]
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
  "reports": [
    {
      "id": 501,
      "user_id": 42,
      "chart_id": 101,
      "report_type": "deep_natal",
      "report_data": { /* structured JSON data */ },
      "created_at": "2025-05-26T20:35:00Z",
      "updated_at": "2025-05-26T20:35:00Z"
    }
  ]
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

List all scheduled or sent notifications.

**Response (200):**

```json
{
  "notifications": [
    {
      "id": 601,
      "user_id": 42,
      "type": "daily",
      "message": "Your Moon is in Taurus today",
      "target_date": "2025-05-27T07:00:00Z",
      "is_read": false,
      "created_at": "2025-05-26T20:45:00Z",
      "sent_at": null
    }
  ]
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

Get current user subscription.

**Response (200):**

```json
{
  "subscription": {
    "id": 701,
    "user_id": 42,
    "plan": "pro",
    "status": "active",
    "start_date": "2025-05-01",
    "end_date": "2025-06-01",
    "created_at": "2025-05-01T12:00:00Z",
    "updated_at": "2025-05-01T12:00:00Z"
  }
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

Update or cancel a subscription (e.g., status change).

**Request:**

```json
{
  "status": "cancelled"
}
```

**Response (200):**

```json
{
  "subscription": { /* updated object */ }
}
```

### GET /api/purchases

**Auth:** Required

List all user purchases.

**Response (200):**

```json
{
  "purchases": [
    {
      "id": 801,
      "user_id": 42,
      "product_type": "cosmetic",
      "product_id": "chart_skin_dark",
      "amount": 2.99,
      "currency": "USD",
      "purchase_date": "2025-05-26T20:50:00Z"
    }
  ]
}
```

### POST /api/purchases

**Auth:** Required

Create a new purchase record.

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
  "event": {
    "id": 901,
    "user_id": 42,
    "event_type": "chart_view",
    "metadata": { "chart_id": 101 },
    "created_at": "2025-05-26T20:55:00Z"
  }
}
```

---

## Notes

* All dates and timestamps use ISO 8601 format (UTC).
* IDs are numeric and correspond to primary keys in the database schema.
* JSONB fields (`chart_data`, `report_data`, `preferences`, `metadata`) allow flexible payloads.
* Soft deletion is implemented via `deleted_at` on mutable entities (charts, reports, messages).
* Validation errors return a 400 with `errors` mapping field names to messages.
