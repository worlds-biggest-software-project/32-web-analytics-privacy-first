# Data Model Suggestion 3: Hybrid PostgreSQL + JSONB (Single-Database MVP)

> Project: Web Analytics Privacy-First · Created: 2026-05-11

## Philosophy

This model uses PostgreSQL as the sole database for both the control plane and analytics data. Core dimensions (site, timestamp, pathname, country) are stored as typed relational columns for fast filtering and aggregation. Variable data — custom event properties, UTM parameters, performance metrics, and tenant-specific extensions — lives in JSONB columns that can be indexed with GIN indexes and queried with PostgreSQL's native JSON operators.

The key insight is that many privacy-first analytics platforms serve small-to-medium sites where total event volume is measured in millions per month, not billions. At this scale, PostgreSQL with table partitioning, partial indexes, and pre-aggregated materialized views performs well enough for sub-second dashboard queries — and the operational simplicity of a single database dramatically reduces hosting cost, deployment complexity, and the skills required to self-host.

This is the "boring technology" approach. It is explicitly designed for the MVP phase and for self-hosters who want a single `docker compose up` deployment without ClickHouse, Kafka, or any specialised infrastructure. When a tenant outgrows PostgreSQL (typically above 100M events/month), they can migrate to Model 1 (ClickHouse) or Model 2 (Event-Sourced) without changing the application's API contract.

**Best for:** MVP launch, self-hosted deployments, teams with PostgreSQL expertise but no ClickHouse experience, and sites with fewer than 50M events/month.

**Trade-offs:**
- (+) Single database — dramatically simpler operations, backup, and deployment
- (+) Full ACID transactions for all data — no eventual consistency between control plane and analytics
- (+) JSONB flexibility — custom properties, per-tenant extensions, and schema evolution without migrations
- (+) PostgreSQL is universally available: every cloud provider, every managed DB service, every developer's laptop
- (+) Table partitioning + materialised views provide acceptable query performance up to ~50M events/month
- (+) Self-hosters need only PostgreSQL and a web server
- (-) Not suitable for high-volume sites (>50M events/month) without sharding (Citus) or migration to ClickHouse
- (-) Row-oriented storage is inherently less efficient than columnar for aggregation queries
- (-) JSONB columns are slower to aggregate than typed columns — GIN indexes help but are not columnar-fast
- (-) Materialized views require explicit refresh (or triggers), unlike ClickHouse's insert-triggered MVs
- (-) No built-in columnar compression; storage per event is higher than ClickHouse

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 3166-1 alpha-2 | `country_code` column: CHAR(2) with CHECK constraint |
| ISO 639-1 | `language` column for browser language |
| ISO 4217 | Revenue currency codes in custom event JSONB properties |
| GDPR / CNIL | No PII stored; visitor_id is daily-rotating hash; IP never persisted |
| CCPA / PECR | No cookies, no personal data, no cross-site tracking |
| W3C Performance Timeline | Core Web Vitals stored in `performance` JSONB when event_type = 'performance' |
| Citus (PostgreSQL extension) | Schema designed for future horizontal sharding on `site_id` using Citus distribute |

---

## Complete Schema

```sql
-- ============================================================
-- EXTENSIONS
-- ============================================================

CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- ============================================================
-- TENANT & SITE MANAGEMENT
-- ============================================================

CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    email           TEXT NOT NULL UNIQUE,
    password_hash   TEXT,                                -- bcrypt hash; NULL for OAuth-only
    plan            TEXT NOT NULL DEFAULT 'free'
        CHECK (plan IN ('free', 'starter', 'business', 'enterprise')),
    max_events_per_month BIGINT NOT NULL DEFAULT 10000,  -- plan limit
    stripe_customer_id TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE sites (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    domain          TEXT NOT NULL,
    timezone        TEXT NOT NULL DEFAULT 'UTC',
    public_dashboard BOOLEAN NOT NULL DEFAULT false,
    -- Daily salt for visitor hashing (rotated by a cron job)
    daily_salt      TEXT NOT NULL DEFAULT encode(gen_random_bytes(32), 'hex'),
    daily_salt_date DATE NOT NULL DEFAULT CURRENT_DATE,
    -- Site-level settings stored as JSONB for flexibility
    settings        JSONB NOT NULL DEFAULT '{}'::jsonb,
    -- settings example:
    -- {
    --   "allowed_hostnames": ["example.com", "www.example.com"],
    --   "excluded_paths": ["/admin/*", "/internal/*"],
    --   "custom_dimensions": ["plan_type", "user_role"],
    --   "data_retention_days": 730
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, domain)
);

CREATE INDEX idx_sites_tenant ON sites(tenant_id);
CREATE INDEX idx_sites_domain ON sites(domain);

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL DEFAULT 'default',
    key_prefix      TEXT NOT NULL,                       -- first 8 chars for identification
    key_hash        TEXT NOT NULL UNIQUE,                -- SHA-256 of full key
    scopes          TEXT[] NOT NULL DEFAULT '{read}',
    last_used_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_api_keys_tenant ON api_keys(tenant_id);
CREATE INDEX idx_api_keys_hash ON api_keys(key_hash);

-- ============================================================
-- SHARED LINKS & TEAM ACCESS
-- ============================================================

CREATE TABLE shared_links (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL REFERENCES sites(id) ON DELETE CASCADE,
    slug            TEXT NOT NULL UNIQUE,
    password_hash   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE team_members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    email           TEXT NOT NULL,
    role            TEXT NOT NULL DEFAULT 'viewer'
        CHECK (role IN ('viewer', 'editor', 'admin')),
    invited_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    accepted_at     TIMESTAMPTZ,
    UNIQUE (tenant_id, email)
);

-- ============================================================
-- GOALS & FUNNELS
-- ============================================================

CREATE TABLE goals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL REFERENCES sites(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    goal_type       TEXT NOT NULL CHECK (goal_type IN ('pageview', 'event', 'revenue')),
    -- For pageview goals: match against pathname
    page_path       TEXT,                                -- supports wildcards: '/blog/*'
    -- For event goals: match against event_name
    event_name      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (
        (goal_type = 'pageview' AND page_path IS NOT NULL) OR
        (goal_type IN ('event', 'revenue') AND event_name IS NOT NULL)
    )
);

CREATE INDEX idx_goals_site ON goals(site_id);

CREATE TABLE funnels (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL REFERENCES sites(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE funnel_steps (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    funnel_id       UUID NOT NULL REFERENCES funnels(id) ON DELETE CASCADE,
    step_order      INTEGER NOT NULL,
    goal_id         UUID NOT NULL REFERENCES goals(id) ON DELETE CASCADE,
    UNIQUE (funnel_id, step_order)
);

-- ============================================================
-- EVENTS — The core analytics table (partitioned by month)
-- ============================================================

CREATE TABLE events (
    id              UUID NOT NULL DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL,                       -- NOT a FK for performance; validated at application layer
    event_date      DATE NOT NULL,                       -- partition key

    -- Event classification
    event_type      TEXT NOT NULL DEFAULT 'pageview'
        CHECK (event_type IN ('pageview', 'custom', 'performance')),
    event_name      TEXT DEFAULT '',                      -- for custom events

    -- Timestamps
    timestamp       TIMESTAMPTZ NOT NULL,

    -- Privacy-safe identifiers
    visitor_id      BIGINT NOT NULL,                     -- daily-rotating hash (never PII)
    session_id      BIGINT NOT NULL,                     -- session-scoped hash

    -- Core dimensions (typed columns for fast filtering)
    pathname        TEXT NOT NULL DEFAULT '/',
    hostname        TEXT DEFAULT '',
    referrer        TEXT DEFAULT '',
    referrer_source TEXT DEFAULT '',                      -- 'Google', 'Twitter', 'Direct'
    referrer_medium TEXT DEFAULT '',                      -- 'search', 'social', 'email'

    -- Geo (derived at ingest; IP never stored)
    country_code    CHAR(2) DEFAULT '',                  -- ISO 3166-1 alpha-2
    subdivision     TEXT DEFAULT '',                      -- ISO 3166-2 region
    city            TEXT DEFAULT '',

    -- Device
    browser         TEXT DEFAULT '',
    os              TEXT DEFAULT '',
    device_type     TEXT DEFAULT ''
        CHECK (device_type IN ('', 'Desktop', 'Mobile', 'Tablet')),
    screen_size     TEXT DEFAULT '',

    -- Language
    language        TEXT DEFAULT '',

    -- JSONB: UTM parameters (variable — not all events have UTMs)
    utm             JSONB DEFAULT '{}'::jsonb,
    -- utm example:
    -- {
    --   "source": "newsletter",
    --   "medium": "email",
    --   "campaign": "spring-2026",
    --   "content": "hero-cta",
    --   "term": "analytics"
    -- }

    -- JSONB: Custom event properties (fully flexible per-tenant)
    props           JSONB DEFAULT '{}'::jsonb,
    -- props example:
    -- {
    --   "plan": "business",
    --   "button_text": "Sign Up",
    --   "revenue": 49.99,
    --   "currency": "EUR"
    -- }

    -- JSONB: Performance metrics (only populated for event_type = 'performance')
    performance     JSONB DEFAULT NULL,
    -- performance example:
    -- {
    --   "lcp": 1250.5,
    --   "inp": 85.2,
    --   "cls": 0.04,
    --   "fcp": 890.1,
    --   "ttfb": 210.3
    -- }

    PRIMARY KEY (event_date, id)
) PARTITION BY RANGE (event_date);

-- Create partitions for the next 12 months (automated by cron in production)
-- Example for June 2026:
-- CREATE TABLE events_2026_06 PARTITION OF events
--     FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');

-- ============================================================
-- INDEXES on the events table
-- ============================================================

-- Primary query pattern: dashboard for a site within a date range
CREATE INDEX idx_events_site_date ON events(site_id, event_date);

-- Visitor / session lookups (for funnel analysis and session aggregation)
CREATE INDEX idx_events_session ON events(site_id, session_id, timestamp);

-- Referrer source filtering
CREATE INDEX idx_events_source ON events(site_id, event_date, referrer_source)
    WHERE referrer_source != '';

-- Country filtering
CREATE INDEX idx_events_country ON events(site_id, event_date, country_code)
    WHERE country_code != '';

-- Custom event name filtering
CREATE INDEX idx_events_custom ON events(site_id, event_date, event_name)
    WHERE event_type = 'custom';

-- GIN index on JSONB props for containment queries
CREATE INDEX idx_events_props ON events USING GIN (props jsonb_path_ops)
    WHERE props != '{}'::jsonb;

-- GIN index on UTM parameters
CREATE INDEX idx_events_utm ON events USING GIN (utm jsonb_path_ops)
    WHERE utm != '{}'::jsonb;

-- ============================================================
-- PRE-AGGREGATED STATS (Materialized Views)
-- ============================================================

-- Daily stats per page per source per country per device
CREATE MATERIALIZED VIEW mv_stats_daily AS
SELECT
    site_id,
    event_date                       AS day,
    pathname,
    referrer_source,
    country_code,
    device_type,
    browser,
    os,
    COUNT(*)                         AS pageviews,
    COUNT(DISTINCT visitor_id)       AS visitors,
    COUNT(DISTINCT session_id)       AS sessions
FROM events
WHERE event_type = 'pageview'
GROUP BY site_id, event_date, pathname, referrer_source, country_code,
         device_type, browser, os;

CREATE UNIQUE INDEX idx_mv_stats_daily ON mv_stats_daily(
    site_id, day, pathname, referrer_source, country_code, device_type, browser, os
);

-- Monthly rollup
CREATE MATERIALIZED VIEW mv_stats_monthly AS
SELECT
    site_id,
    date_trunc('month', day)::DATE   AS month,
    pathname,
    referrer_source,
    country_code,
    SUM(pageviews)                   AS pageviews,
    SUM(visitors)                    AS visitors,  -- Note: approximate; exact uniq requires HyperLogLog
    SUM(sessions)                    AS sessions
FROM mv_stats_daily
GROUP BY site_id, month, pathname, referrer_source, country_code;

CREATE UNIQUE INDEX idx_mv_stats_monthly ON mv_stats_monthly(
    site_id, month, pathname, referrer_source, country_code
);

-- ============================================================
-- SESSION SUMMARY TABLE
-- Populated by a background worker that closes sessions after 30-min inactivity
-- ============================================================

CREATE TABLE sessions (
    id              BIGINT NOT NULL,                     -- session_id hash
    site_id         UUID NOT NULL,
    visitor_id      BIGINT NOT NULL,
    started_at      TIMESTAMPTZ NOT NULL,
    ended_at        TIMESTAMPTZ NOT NULL,
    duration_seconds INTEGER GENERATED ALWAYS AS
        (EXTRACT(EPOCH FROM (ended_at - started_at))::INTEGER) STORED,
    pageviews       INTEGER NOT NULL DEFAULT 1,
    entry_page      TEXT NOT NULL,
    exit_page       TEXT NOT NULL,
    referrer_source TEXT DEFAULT '',
    country_code    CHAR(2) DEFAULT '',
    device_type     TEXT DEFAULT '',
    is_bounce       BOOLEAN GENERATED ALWAYS AS (pageviews = 1) STORED,
    session_date    DATE NOT NULL,

    PRIMARY KEY (session_date, id, site_id)
) PARTITION BY RANGE (session_date);

CREATE INDEX idx_sessions_site_date ON sessions(site_id, session_date);
CREATE INDEX idx_sessions_bounce ON sessions(site_id, session_date)
    WHERE is_bounce = true;

-- ============================================================
-- DATA IMPORTS (for GA4 migration)
-- ============================================================

CREATE TABLE imports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL REFERENCES sites(id) ON DELETE CASCADE,
    source          TEXT NOT NULL DEFAULT 'ga4',         -- 'ga4' | 'ua' | 'plausible' | 'csv'
    status          TEXT NOT NULL DEFAULT 'pending'
        CHECK (status IN ('pending', 'processing', 'completed', 'failed')),
    date_range_start DATE,
    date_range_end  DATE,
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE TABLE imported_stats (
    import_id       UUID NOT NULL REFERENCES imports(id) ON DELETE CASCADE,
    site_id         UUID NOT NULL,
    day             DATE NOT NULL,
    source          TEXT DEFAULT '',
    visitors        BIGINT NOT NULL DEFAULT 0,
    pageviews       BIGINT NOT NULL DEFAULT 0,
    sessions        BIGINT NOT NULL DEFAULT 0,
    bounces         BIGINT NOT NULL DEFAULT 0,
    visit_duration  BIGINT NOT NULL DEFAULT 0,           -- total seconds
    PRIMARY KEY (import_id, site_id, day, source)
);
```

---

## Example Queries

### Dashboard: Top pages this week

```sql
SELECT
    pathname,
    SUM(pageviews) AS pageviews,
    SUM(visitors)  AS visitors
FROM mv_stats_daily
WHERE site_id = '550e8400-e29b-41d4-a716-446655440000'
  AND day >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY pathname
ORDER BY pageviews DESC
LIMIT 10;
```

### Custom event with JSONB property filter

```sql
SELECT
    event_name,
    COUNT(*) AS occurrences,
    COUNT(DISTINCT visitor_id) AS unique_visitors,
    AVG((props->>'revenue')::numeric) AS avg_revenue
FROM events
WHERE site_id = '550e8400-e29b-41d4-a716-446655440000'
  AND event_type = 'custom'
  AND event_date >= CURRENT_DATE - 30
  AND props @> '{"plan": "business"}'::jsonb
GROUP BY event_name
ORDER BY occurrences DESC;
```

### Bounce rate by referrer source

```sql
SELECT
    referrer_source,
    COUNT(*) AS total_sessions,
    COUNT(*) FILTER (WHERE is_bounce) AS bounces,
    ROUND(100.0 * COUNT(*) FILTER (WHERE is_bounce) / COUNT(*), 1) AS bounce_rate
FROM sessions
WHERE site_id = '550e8400-e29b-41d4-a716-446655440000'
  AND session_date >= CURRENT_DATE - 30
  AND referrer_source != ''
GROUP BY referrer_source
HAVING COUNT(*) >= 10
ORDER BY total_sessions DESC;
```

### UTM campaign performance

```sql
SELECT
    utm->>'campaign' AS campaign,
    utm->>'medium'   AS medium,
    COUNT(*)         AS pageviews,
    COUNT(DISTINCT visitor_id) AS visitors
FROM events
WHERE site_id = '550e8400-e29b-41d4-a716-446655440000'
  AND event_date >= CURRENT_DATE - 30
  AND utm ? 'campaign'
GROUP BY utm->>'campaign', utm->>'medium'
ORDER BY visitors DESC;
```

### Core Web Vitals summary

```sql
SELECT
    pathname,
    COUNT(*)                                AS samples,
    ROUND(AVG((performance->>'lcp')::numeric), 0) AS avg_lcp_ms,
    ROUND(AVG((performance->>'inp')::numeric), 0) AS avg_inp_ms,
    ROUND(AVG((performance->>'cls')::numeric), 3) AS avg_cls,
    ROUND(PERCENTILE_CONT(0.75) WITHIN GROUP (
        ORDER BY (performance->>'lcp')::numeric
    ), 0)                                   AS p75_lcp_ms
FROM events
WHERE site_id = '550e8400-e29b-41d4-a716-446655440000'
  AND event_type = 'performance'
  AND event_date >= CURRENT_DATE - 7
  AND performance IS NOT NULL
GROUP BY pathname
HAVING COUNT(*) >= 20
ORDER BY avg_lcp_ms DESC;
```

---

## Materialized View Refresh Strategy

```sql
-- Refresh daily stats (run every 15 minutes via pg_cron or application scheduler)
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_stats_daily;

-- Refresh monthly stats (run once daily)
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_stats_monthly;
```

The `CONCURRENTLY` keyword allows reads during refresh. The unique indexes on the materialized views are required for concurrent refresh.

---

## Citus Sharding Path (Future Scale-Out)

When a single PostgreSQL instance is no longer sufficient, the schema is designed for Citus distributed PostgreSQL:

```sql
-- Distribute all analytics tables by site_id
SELECT create_distributed_table('events', 'site_id');
SELECT create_distributed_table('sessions', 'site_id');

-- Reference tables (small, replicated to all workers)
SELECT create_reference_table('tenants');
SELECT create_reference_table('sites');
```

This requires no schema changes — only the Citus extension and distribution commands.

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant Management | 4 | tenants, sites, api_keys, team_members |
| Access & Sharing | 1 | shared_links |
| Goals & Funnels | 3 | goals, funnels, funnel_steps |
| Core Analytics | 1 | events (partitioned) |
| Sessions | 1 | sessions (partitioned, populated by background worker) |
| Pre-Aggregated Views | 2 MVs | mv_stats_daily, mv_stats_monthly |
| Data Import | 2 | imports, imported_stats |
| **Total** | **12 tables + 2 MVs** | All in a single PostgreSQL database |

---

## Key Design Decisions

1. **Single PostgreSQL database** — All data in one database eliminates the operational complexity of managing ClickHouse, synchronising schemas across two databases, and debugging cross-system consistency issues. For the MVP and self-hosted deployments, this is the right trade-off.

2. **JSONB for variable data, typed columns for core dimensions** — `pathname`, `country_code`, `browser`, and `device_type` are typed columns because they appear in WHERE clauses and GROUP BY in every dashboard query. `utm`, `props`, and `performance` are JSONB because their shape varies per event and per tenant.

3. **Table partitioning by month** — Events and sessions are range-partitioned by `event_date` / `session_date`. This enables partition pruning (queries for "last 7 days" only scan 1-2 partitions), efficient bulk deletion for data retention, and partition-level VACUUM without locking the entire table.

4. **Explicit sessions table** — Unlike Model 1 (which derives sessions at query time), this model materialises sessions via a background worker. PostgreSQL cannot efficiently compute session boundaries over billions of rows at query time, so pre-computation is necessary.

5. **Materialized views with CONCURRENTLY refresh** — Dashboard queries hit pre-aggregated materialized views, not the raw events table. The `CONCURRENTLY` refresh allows reads during refresh. Refresh frequency (every 15 minutes) balances data freshness with computational cost.

6. **Generated columns for computed fields** — `sessions.duration_seconds` and `sessions.is_bounce` are `GENERATED ALWAYS AS ... STORED` columns, computed automatically from `started_at`/`ended_at` and `pageviews`. No application logic needed; the database enforces correctness.

7. **Partial indexes for sparse data** — Indexes on `referrer_source`, `country_code`, `event_name`, and JSONB columns use WHERE clauses to skip empty values, reducing index size by 30-60%.

8. **Citus-ready schema** — All analytics tables include `site_id` as a distribution key. Adding Citus requires zero schema changes, enabling horizontal scaling when a single node is outgrown.

9. **No foreign key from events to sites** — The events table does NOT have a FK constraint to sites for performance reasons. With millions of inserts per day, FK validation on every INSERT adds significant overhead. Site existence is validated at the application layer (ingest API).

10. **Partition creation via cron** — Partitions are created ahead of time (12 months forward) by a scheduled job. This avoids the risk of events failing to insert because a partition does not yet exist.
