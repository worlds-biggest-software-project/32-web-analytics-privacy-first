# Data Model Suggestion 1: ClickHouse-Native Wide Table (Denormalized Columnar)

> Project: Web Analytics Privacy-First · Created: 2026-05-11

## Philosophy

This model follows the ClickHouse-native idiom: wide, denormalized event tables optimised for append-only writes and fast columnar aggregation. Every event — pageview, custom event, or system event — lands in a single `events` table with all dimensions inlined. There are no JOINs at query time for the hot analytics path.

This is the architecture used by Plausible Analytics (events_v2), Umami, and the ClickHouse product analytics reference architecture. It works because ClickHouse compresses repeated low-cardinality values extremely efficiently, making wide tables with many columns cheaper to store than normalised schemas would be in a row-oriented database.

The PostgreSQL side holds only tenant management, API keys, billing, and configuration — the "control plane." All analytics data lives in ClickHouse, partitioned by month and ordered by the dimensions most commonly filtered (site_id, timestamp). Materialized views pre-aggregate hourly, daily, and monthly rollups so dashboard queries scan kilobytes rather than gigabytes.

**Best for:** Teams that want production-proven simplicity, the fastest possible dashboard queries, and direct alignment with how Plausible and Umami already work.

**Trade-offs:**
- (+) Extremely fast aggregation queries — no JOINs, columnar compression, pre-aggregated rollups
- (+) Simple mental model: one event, one row, all fields present
- (+) Battle-tested pattern used by Plausible, Umami, PostHog, and GitLab
- (+) Materialized views shift computation from query time to insert time
- (-) Schema changes require ClickHouse ALTER TABLE (adding a new dimension means adding a column)
- (-) No per-visitor state or identity resolution — by design for privacy, but limits funnel depth
- (-) Duplication of dimension values (country, browser, OS) across billions of rows (mitigated by columnar compression)
- (-) ClickHouse operational complexity: not a simple PostgreSQL deployment

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 3166-1 alpha-2 | `country_code` column uses two-letter country codes |
| ISO 639-1 | `language` column uses two-letter language codes |
| GDPR / CNIL guidance | No PII stored; visitor_id is a daily-rotating SHA-256 hash of IP + User-Agent + site salt; IP never persisted |
| CCPA / PECR | No personal data collected; no cookies; no cross-site tracking |
| IAB Tech Lab Content Taxonomy | `referrer_source` classification aligns with IAB channel definitions |
| W3C Navigation Timing API | Core Web Vitals fields (LCP, INP, CLS) sourced from browser Performance API |

---

## PostgreSQL Control Plane

These tables manage tenants, sites, API access, and configuration. They do NOT store analytics events.

```sql
-- ============================================================
-- TENANT & SITE MANAGEMENT (PostgreSQL)
-- ============================================================

CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    email           TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free',       -- free | starter | business | enterprise
    stripe_customer_id TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE sites (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    domain          TEXT NOT NULL,                       -- e.g. 'example.com'
    timezone        TEXT NOT NULL DEFAULT 'UTC',         -- IANA timezone
    public          BOOLEAN NOT NULL DEFAULT false,      -- public dashboard?
    snippet_installed BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, domain)
);

CREATE INDEX idx_sites_tenant ON sites(tenant_id);
CREATE INDEX idx_sites_domain ON sites(domain);

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    key_hash        TEXT NOT NULL UNIQUE,                -- SHA-256 of the API key
    name            TEXT NOT NULL DEFAULT 'default',
    scopes          TEXT[] NOT NULL DEFAULT '{read}',    -- read | write | admin
    last_used_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_api_keys_tenant ON api_keys(tenant_id);

CREATE TABLE goals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL REFERENCES sites(id) ON DELETE CASCADE,
    event_name      TEXT,                                -- custom event name trigger
    page_path       TEXT,                                -- page path trigger (regex)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (event_name IS NOT NULL OR page_path IS NOT NULL)
);

CREATE INDEX idx_goals_site ON goals(site_id);

CREATE TABLE shared_links (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL REFERENCES sites(id) ON DELETE CASCADE,
    slug            TEXT NOT NULL UNIQUE,
    password_hash   TEXT,                                -- optional password protection
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## ClickHouse Analytics Tables

### Core Events Table

```sql
-- ============================================================
-- EVENTS (ClickHouse) — The single source of truth for all analytics data
-- ============================================================

CREATE TABLE events (
    -- Identifiers
    site_id         UInt64,                              -- FK to PostgreSQL sites.id (mapped to integer for ClickHouse efficiency)
    visitor_id      UInt64,                              -- daily-rotating hash: cityHash64(IP + User-Agent + site_salt + daily_salt)
    session_id      UInt64,                              -- hash identifying a browsing session (30-min inactivity window)

    -- Timestamps
    timestamp       DateTime('UTC'),
    event_date      Date MATERIALIZED toDate(timestamp),

    -- Event classification
    event_type      LowCardinality(String),              -- 'pageview' | 'custom' | 'performance'
    event_name      String DEFAULT '',                   -- custom event name (empty for pageviews)

    -- Page data
    pathname        String,                              -- /blog/my-post
    hostname        String DEFAULT '',                   -- subdomain tracking
    page_title      String DEFAULT '',

    -- Referrer data
    referrer        String DEFAULT '',                   -- full referrer URL
    referrer_source LowCardinality(String) DEFAULT '',   -- 'Google' | 'Twitter' | 'Direct' | ...
    referrer_medium LowCardinality(String) DEFAULT '',   -- 'search' | 'social' | 'email' | 'referral'

    -- UTM parameters
    utm_source      String DEFAULT '',
    utm_medium      String DEFAULT '',
    utm_campaign    String DEFAULT '',
    utm_content     String DEFAULT '',
    utm_term        String DEFAULT '',

    -- Device & browser
    browser         LowCardinality(String) DEFAULT '',   -- 'Chrome' | 'Firefox' | 'Safari'
    browser_version LowCardinality(String) DEFAULT '',
    os              LowCardinality(String) DEFAULT '',   -- 'Windows' | 'macOS' | 'Linux' | 'iOS' | 'Android'
    os_version      LowCardinality(String) DEFAULT '',
    device_type     LowCardinality(String) DEFAULT '',   -- 'Desktop' | 'Mobile' | 'Tablet'
    screen_size     LowCardinality(String) DEFAULT '',   -- '1920x1080'

    -- Geo (derived from IP at ingest time; IP is never stored)
    country_code    LowCardinality(FixedString(2)),      -- ISO 3166-1 alpha-2
    subdivision     LowCardinality(String) DEFAULT '',   -- ISO 3166-2 region
    city            String DEFAULT '',
    -- Note: latitude/longitude NOT stored (privacy)

    -- Language
    language        LowCardinality(String) DEFAULT '',   -- ISO 639-1 + region, e.g. 'en-US'

    -- Performance (Core Web Vitals — only present when event_type = 'performance')
    lcp             Nullable(Float32),                   -- Largest Contentful Paint (ms)
    inp             Nullable(Float32),                   -- Interaction to Next Paint (ms)
    cls             Nullable(Float32),                   -- Cumulative Layout Shift (unitless)
    fcp             Nullable(Float32),                   -- First Contentful Paint (ms)
    ttfb            Nullable(Float32),                   -- Time to First Byte (ms)

    -- Custom event properties (key-value pairs serialised as JSON)
    props_keys      Array(String) DEFAULT [],
    props_values    Array(String) DEFAULT [],

    -- Revenue tracking
    revenue_amount  Nullable(Decimal64(4)),
    revenue_currency LowCardinality(String) DEFAULT ''   -- ISO 4217 currency code
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(timestamp)
ORDER BY (site_id, event_date, visitor_id, session_id, timestamp)
TTL event_date + INTERVAL 2 YEAR
SETTINGS index_granularity = 8192;
```

### Pre-Aggregated Rollup Tables

```sql
-- ============================================================
-- HOURLY ROLLUP (Materialized View target)
-- ============================================================

CREATE TABLE stats_hourly (
    site_id         UInt64,
    hour            DateTime('UTC'),                     -- truncated to hour
    pathname        String,
    referrer_source LowCardinality(String),
    country_code    LowCardinality(FixedString(2)),
    device_type     LowCardinality(String),
    browser         LowCardinality(String),
    os              LowCardinality(String),
    utm_source      String,
    utm_medium      String,
    utm_campaign    String,

    -- Aggregate metrics
    pageviews       AggregateFunction(count, UInt64),
    visitors        AggregateFunction(uniq, UInt64),
    sessions        AggregateFunction(uniq, UInt64),
    bounces         AggregateFunction(sum, UInt8),       -- 1 if single-pageview session

    -- Performance aggregates
    avg_lcp         AggregateFunction(avg, Float32),
    avg_inp         AggregateFunction(avg, Float32),
    avg_cls         AggregateFunction(avg, Float32)
)
ENGINE = AggregatingMergeTree
PARTITION BY toYYYYMM(hour)
ORDER BY (site_id, hour, pathname, referrer_source, country_code, device_type, browser, os, utm_source, utm_medium, utm_campaign)
TTL hour + INTERVAL 90 DAY;

CREATE MATERIALIZED VIEW stats_hourly_mv TO stats_hourly AS
SELECT
    site_id,
    toStartOfHour(timestamp)        AS hour,
    pathname,
    referrer_source,
    country_code,
    device_type,
    browser,
    os,
    utm_source,
    utm_medium,
    utm_campaign,
    countState()                     AS pageviews,
    uniqState(visitor_id)            AS visitors,
    uniqState(session_id)            AS sessions,
    sumState(toUInt8(0))             AS bounces,   -- bounce detection done in session processing
    avgState(lcp)                    AS avg_lcp,
    avgState(inp)                    AS avg_inp,
    avgState(cls)                    AS avg_cls
FROM events
WHERE event_type = 'pageview'
GROUP BY site_id, hour, pathname, referrer_source, country_code, device_type, browser, os, utm_source, utm_medium, utm_campaign;

-- ============================================================
-- DAILY ROLLUP (chained from hourly)
-- ============================================================

CREATE TABLE stats_daily (
    site_id         UInt64,
    day             Date,
    pathname        String,
    referrer_source LowCardinality(String),
    country_code    LowCardinality(FixedString(2)),
    device_type     LowCardinality(String),

    pageviews       AggregateFunction(count, UInt64),
    visitors        AggregateFunction(uniq, UInt64),
    sessions        AggregateFunction(uniq, UInt64),
    bounces         AggregateFunction(sum, UInt8)
)
ENGINE = AggregatingMergeTree
PARTITION BY toYYYYMM(day)
ORDER BY (site_id, day, pathname, referrer_source, country_code, device_type)
TTL day + INTERVAL 2 YEAR;

CREATE MATERIALIZED VIEW stats_daily_mv TO stats_daily AS
SELECT
    site_id,
    toDate(hour)                    AS day,
    pathname,
    referrer_source,
    country_code,
    device_type,
    countMergeState(pageviews)      AS pageviews,
    uniqMergeState(visitors)        AS visitors,
    uniqMergeState(sessions)        AS sessions,
    sumMergeState(bounces)          AS bounces
FROM stats_hourly
GROUP BY site_id, day, pathname, referrer_source, country_code, device_type;
```

### Funnel Steps Table

```sql
-- ============================================================
-- FUNNEL STEPS (ClickHouse) — for multi-step conversion tracking
-- ============================================================

CREATE TABLE funnel_steps (
    site_id         UInt64,
    funnel_id       UInt32,
    session_id      UInt64,
    visitor_id      UInt64,
    step_number     UInt8,
    step_name       String,
    timestamp       DateTime('UTC'),
    completed       UInt8                                -- 1 = visitor reached this step
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(timestamp)
ORDER BY (site_id, funnel_id, session_id, step_number, timestamp);
```

### Import Tables for GA Migration

```sql
-- ============================================================
-- IMPORTED DATA (ClickHouse) — historical data imported from GA4 or other platforms
-- ============================================================

CREATE TABLE imported_visitors (
    site_id         UInt64,
    import_id       UInt64,
    date            Date,
    visitors        UInt64,
    pageviews       UInt64,
    bounces         UInt64,
    visits          UInt64,
    visit_duration  UInt64                               -- total seconds
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(date)
ORDER BY (site_id, import_id, date);

CREATE TABLE imported_sources (
    site_id         UInt64,
    import_id       UInt64,
    date            Date,
    source          String,
    utm_medium      String DEFAULT '',
    utm_campaign    String DEFAULT '',
    visitors        UInt64,
    pageviews       UInt64,
    bounces         UInt64,
    visits          UInt64
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(date)
ORDER BY (site_id, import_id, date, source);
```

---

## Example Queries

### Dashboard: Top pages for a site in the last 7 days

```sql
SELECT
    pathname,
    countMerge(pageviews)   AS pageviews,
    uniqMerge(visitors)     AS visitors
FROM stats_daily
WHERE site_id = 42
  AND day >= today() - 7
GROUP BY pathname
ORDER BY pageviews DESC
LIMIT 10;
```

### Real-time: Live visitors in the last 5 minutes

```sql
SELECT uniq(visitor_id) AS live_visitors
FROM events
WHERE site_id = 42
  AND timestamp >= now() - INTERVAL 5 MINUTE
  AND event_type = 'pageview';
```

### Custom event revenue by source

```sql
SELECT
    referrer_source,
    sum(revenue_amount) AS total_revenue,
    count()             AS conversions
FROM events
WHERE site_id = 42
  AND event_name = 'purchase'
  AND event_date >= today() - 30
GROUP BY referrer_source
ORDER BY total_revenue DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant Management (PostgreSQL) | 5 | tenants, sites, api_keys, goals, shared_links |
| Core Analytics (ClickHouse) | 1 | events — single wide table |
| Rollup Views (ClickHouse) | 2 + 2 MVs | stats_hourly, stats_daily + their materialized views |
| Funnels (ClickHouse) | 1 | funnel_steps |
| Data Import (ClickHouse) | 2 | imported_visitors, imported_sources |
| **Total** | **11 tables + 2 MVs** | |

---

## Key Design Decisions

1. **Single wide events table** — All event data in one table avoids JOINs. ClickHouse's columnar compression means unused columns cost nearly zero storage when empty.

2. **Daily-rotating visitor hash** — `cityHash64(IP + User-Agent + site_salt + daily_salt)` creates a visitor identifier that cannot be linked across days, satisfying GDPR/CNIL requirements. The IP address is never persisted.

3. **LowCardinality for dimensions** — Browser, OS, device_type, country_code, and referrer_source use `LowCardinality(String)` for dictionary-encoded compression, reducing storage by 5-10x for these columns.

4. **Chained materialized views** — Raw events flow to hourly rollups, then daily rollups. Dashboard queries read pre-aggregated data, reducing query latency from seconds to milliseconds.

5. **AggregatingMergeTree with aggregate states** — Rollup tables store `AggregateFunction` columns that can be merged incrementally. This is more accurate than simple pre-computed counts when partitions are compacted.

6. **TTL-based data lifecycle** — Hourly rollups expire after 90 days (raw granularity not needed long-term); daily rollups and raw events expire after 2 years. Configurable per tenant.

7. **Custom event properties as parallel arrays** — `props_keys` and `props_values` arrays allow arbitrary key-value metadata without JSONB parsing overhead. ClickHouse can filter with `indexOf(props_keys, 'plan')`.

8. **PostgreSQL for control plane only** — Tenant management, API keys, and goals live in PostgreSQL where transactional integrity matters. Analytics data never touches PostgreSQL.

9. **No session table** — Sessions are derived from the events table using the 30-minute inactivity gap, computed at query time or via materialized views. This avoids mutable session state.

10. **Separate import tables** — Historical data from GA4 migrations has a different granularity (daily aggregates vs. raw events) and is kept in separate tables to avoid polluting the events schema.
