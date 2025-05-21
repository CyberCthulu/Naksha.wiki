
![Untitled](https://github.com/user-attachments/assets/eb5c524e-7457-42b8-bfee-76f3ff073941)

``` SQL

-- users: stores credentials and birth-profile
CREATE TABLE users (
  id              SERIAL PRIMARY KEY,
  email           VARCHAR(100) UNIQUE NOT NULL,
  password_hash   TEXT NOT NULL,
  first_name      VARCHAR(50),
  last_name       VARCHAR(50),
  birth_date      DATE NOT NULL,
  birth_time      TIME NOT NULL,
  birth_location  VARCHAR(255) NOT NULL,
  time_zone       VARCHAR(50) NOT NULL,
  created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- charts: raw natal chart data per user
CREATE TABLE charts (
  id         SERIAL PRIMARY KEY,
  user_id    INTEGER NOT NULL REFERENCES users(id),
  name       VARCHAR(100) NOT NULL,
  chart_data JSONB       NOT NULL,  -- e.g. planet positions, houses, aspects
  created_at TIMESTAMP   DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP   DEFAULT CURRENT_TIMESTAMP
);

-- conversations & messages: AI chat sessions
CREATE TABLE conversations (
  id         SERIAL PRIMARY KEY,
  user_id    INTEGER NOT NULL REFERENCES users(id),
  chart_id   INTEGER             REFERENCES charts(id),
  title      VARCHAR(150),
  created_at TIMESTAMP   DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE messages (
  id                SERIAL PRIMARY KEY,
  conversation_id   INTEGER NOT NULL REFERENCES conversations(id),
  sender            VARCHAR(20) NOT NULL,      -- 'user' or 'bot'
  content           TEXT        NOT NULL,
  prompt_template   VARCHAR(100),
  created_at        TIMESTAMP   DEFAULT CURRENT_TIMESTAMP
);

-- journals: user reflections tied to charts or prompts
CREATE TABLE journals (
  id               SERIAL PRIMARY KEY,
  user_id          INTEGER NOT NULL REFERENCES users(id),
  chart_id         INTEGER             REFERENCES charts(id),
  prompt_template  VARCHAR(100),
  content          TEXT        NOT NULL,
  created_at       TIMESTAMP   DEFAULT CURRENT_TIMESTAMP,
  updated_at       TIMESTAMP   DEFAULT CURRENT_TIMESTAMP
);

-- subscriptions: track user’s plan and dates
CREATE TABLE subscriptions (
  id          SERIAL PRIMARY KEY,
  user_id     INTEGER NOT NULL REFERENCES users(id),
  plan        VARCHAR(20) NOT NULL,    -- 'free', 'pro', 'elite'
  status      VARCHAR(20) NOT NULL,    -- 'active', 'cancelled', 'expired'
  start_date  DATE      NOT NULL,
  end_date    DATE,
  created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- purchases: in-app transactions (reports, cosmetics)
CREATE TABLE purchases (
  id           SERIAL PRIMARY KEY,
  user_id      INTEGER NOT NULL REFERENCES users(id),
  product_type VARCHAR(50) NOT NULL,  -- 'report', 'cosmetic'
  product_id   VARCHAR(100) NOT NULL,
  amount       DECIMAL(10,2) NOT NULL,
  currency     CHAR(3)     NOT NULL,
  purchase_date TIMESTAMP  DEFAULT CURRENT_TIMESTAMP
);

-- reports: generated astrology reports for reuse
CREATE TABLE reports (
  id          SERIAL PRIMARY KEY,
  user_id     INTEGER NOT NULL REFERENCES users(id),
  chart_id    INTEGER             REFERENCES charts(id),
  report_type VARCHAR(50) NOT NULL,   -- 'deep_natal', 'compatibility', 'transit_timeline'
  report_data JSONB       NOT NULL,   -- full content or structured data
  created_at  TIMESTAMP   DEFAULT CURRENT_TIMESTAMP,
  updated_at  TIMESTAMP   DEFAULT CURRENT_TIMESTAMP
);

-- notifications: scheduled or sent push alerts
CREATE TABLE notifications (
  id          SERIAL PRIMARY KEY,
  user_id     INTEGER NOT NULL REFERENCES users(id),
  type        VARCHAR(50)  NOT NULL,  -- 'daily', 'transit_alert', 'custom'
  message     TEXT         NOT NULL,
  target_date TIMESTAMP,
  is_read     BOOLEAN      DEFAULT FALSE,
  created_at  TIMESTAMP    DEFAULT CURRENT_TIMESTAMP,
  sent_at     TIMESTAMP
);

-- usage_events: app analytics & audit logs
CREATE TABLE usage_events (
  id          SERIAL PRIMARY KEY,
  user_id     INTEGER           REFERENCES users(id),
  event_type  VARCHAR(100) NOT NULL,
  metadata    JSONB,
  created_at  TIMESTAMP   DEFAULT CURRENT_TIMESTAMP
);

```
🧭 RELATIONSHIP OVERVIEW (Refined)
🧑 users is the central entity:
All other major data entities tie back to a single user.

users
│
├── 1 ────< charts
│         ├── 1 ────< conversations
│         ├── 1 ────< journals
│         └── 1 ────< reports
│
├── 1 ────< conversations
│           └── 1 ────< messages
│
├── 1 ────< journals
├── 1 ────< subscriptions
├── 1 ────< purchases
├── 1 ────< reports
├── 1 ────< notifications
└── 1 ────< usage_events

🔍 INDIVIDUAL RELATIONSHIP EXPLANATION
📌 1. users ↔ charts
Type: One-to-many

Meaning: A user can create multiple natal or derived charts.

Use Case: Used for all personalized astrology calculations.

📌 2. charts ↔ conversations
Type: One-to-many

Meaning: Each conversation may be tied to a specific chart (e.g., natal reading chat).

Note: chart_id is optional in the schema, but logically, most conversations will reference a chart.

📌 3. charts ↔ journals
Type: One-to-many

Meaning: Users may write multiple reflections based on one chart.

Use Case: After reading a report or interacting with a bot, a user may journal insights.

📌 4. charts ↔ reports
Type: One-to-many

Meaning: Each chart can have multiple types of reports generated.

Example: One natal chart can produce a natal report, a transit timeline, and a compatibility summary.

📌 5. users ↔ conversations
Type: One-to-many

Meaning: Users can have multiple chat sessions (each potentially tied to a different chart).

Use Case: Repeated spiritual inquiry, different context per session.

📌 6. conversations ↔ messages
Type: One-to-many

Meaning: A conversation contains many turns between the user and the bot.

📌 7. users ↔ journals
Type: One-to-many

Meaning: Journals belong to a user directly, even if they’re not tied to a chart.

📌 8. users ↔ subscriptions
Type: One-to-many

Note: Business logic enforces only one active subscription at a time.

Use Case: Tracks upgrade/downgrade history over time.

📌 9. users ↔ purchases
Type: One-to-many

Meaning: Tracks all one-off user purchases, such as custom reports or cosmetic add-ons.

📌 10. users ↔ reports
Type: One-to-many

Note: Dual ownership — report is tied to both user and chart.

Use Case: Allows fetching all reports created by a user across all charts.

📌 11. users ↔ notifications
Type: One-to-many

Meaning: Each notification is tied to one user.

Use Case: Personal daily readings, new transit alerts.

📌 12. users ↔ usage_events
Type: One-to-many

Meaning: App logs like “generated_chart”, “opened_report”, or “clicked_recommendation”.



### 📊 Relationships Overview

| Parent        | Child         | Cardinality | Notes                             |
|---------------|---------------|-------------|-----------------------------------|
| users         | charts        | 1 → many    | User can create many charts       |
| charts        | conversations | 1 → many    | Chat sessions per chart           |
| charts        | journals      | 1 → many    | Reflections per chart             |
| charts        | reports       | 1 → many    | Reports per chart                 |
| users         | conversations | 1 → many    | Direct access to conversations    |
| conversations | messages      | 1 → many    | Message history per session       |
| users         | journals      | 1 → many    | Journals not tied to charts       |
| users         | subscriptions | 1 → many    | Time-sequenced plans              |
| users         | purchases     | 1 → many    | Track individual transactions     |
| users         | reports       | 1 → many    | All generated reports             |
| users         | notifications | 1 → many    | Personalized alerts               |
| users         | usage_events  | 1 → many    | Behavior logs                     |

