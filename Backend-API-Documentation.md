# Naksha Backend API Documentation

---

## USER AUTHENTICATION / AUTHORIZATION

### Endpoints That Require Authentication
All endpoints below that require a logged-in user will return a 401 error if no valid JWT session is provided.

**Error Response: Authentication Required**
```json
{
  "message": "Authentication required"
}
````

### Endpoints That Require Proper Authorization

If a user attempts to access a resource they don't own:

```json
{
  "message": "Forbidden"
}
```

---

## SESSION / USER ROUTES

### GET /api/auth/current

Returns details of the authenticated user.

### POST /api/auth/signup

Creates a new user account and returns token.

### POST /api/auth/login

Authenticates a user and returns a JWT.

### PUT /api/users/me

Update user profile or preferences.

---

## CHART ROUTES

### GET /api/charts

Get all charts for the logged-in user.

### POST /api/charts

Create a new chart (e.g., natal, transit).

### GET /api/charts/\:id

Get a single chart by ID.

### PUT /api/charts/\:id

Update chart name.

### DELETE /api/charts/\:id

Delete a chart.

---

## CONVERSATIONS & MESSAGES

### POST /api/conversations

Start a new AI conversation (with chart reference).

### GET /api/conversations/\:id/messages

Fetch all messages from a conversation.

### POST /api/conversations/\:id/messages

Send a user message (invokes GPT response).

---

## JOURNAL ROUTES

### GET /api/journals

Fetch user’s journal entries.

### POST /api/journals

Create a new journal entry tied to a prompt or chart.

---

## REPORT ROUTES

### GET /api/reports

View previously generated reports.

### POST /api/reports

Create a new astrology report (deep natal, etc.).

---

## NOTIFICATION ROUTES

### GET /api/notifications

View upcoming or past notifications.

### POST /api/notifications

Schedule a custom or system notification.

---

## SUBSCRIPTION & PURCHASE ROUTES

### GET /api/subscriptions/me

Get the user’s current subscription.

### POST /api/subscriptions

Subscribe to a new plan.

### POST /api/purchases

Purchase a cosmetic or downloadable report.

---

## USAGE EVENT ROUTES

### POST /api/usage-events

Log feature usage, AI failures, or events for analytics.

---

## ERROR HANDLING

**500 Internal Server Error**

```json
{
  "message": "Internal server error"
}
```

---

## NOTES

* All timestamps follow ISO 8601 format.
* IDs are returned for relational entities (e.g., `chart_id`, `user_id`).
* JSONB is used for flexible fields: `chart_data`, `report_data`, `preferences`, `metadata`.
* Soft deletion is recommended for user-generated content via `deleted_at`.

---

```



