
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

-- Relationships overview:
-- users 1–* charts, conversations, journals, subscriptions, purchases, reports, notifications, usage_events
-- charts 1–* conversations, journals, reports
-- conversations 1–* messages
-- (subscriptions: enforce one active per user via application logic)

