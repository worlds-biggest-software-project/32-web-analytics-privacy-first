# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS with Immutable Event Store)

> Project: Web Analytics Privacy-First · Created: 2026-05-11

## Philosophy

This model treats every analytics event as an immutable fact in an append-only event store. The event store is the single source of truth; all dashboards, reports, and aggregations are materialised read models derived from replaying or projecting events. This is the CQRS (Command Query Responsibility Segregation) pattern applied to analytics.

The core insight is that web analytics data is naturally event-sourced — pageviews, clicks, and custom events are things that happened at a point in time and should never be mutated. By making this explicit in the architecture, we gain: a complete audit trail of every data point ever ingested (critical for GDPR compliance and data subject access requests), the ability to rebuild any read model from scratch if the aggregation logic changes, and temporal queries ("what did the dashboard show on March 15th?") without complex point-in-time reconstruction.

This pattern is used by systems like Apache Kafka + ClickHouse pipelines, PostHog's event ingestion architecture, and enterprise audit log systems following the OCSF (Open Cybersecurity Schema Framework). The privacy angle is strengthened: because no event is ever updated or deleted (only expired via TTL), there is no risk of silent data mutation. GDPR right-to-erasure is handled by cryptographic key deletion (crypto-shredding) rather than row deletion.

**Best for:** Teams that need provable data lineage, GDPR audit trails, the ability to retroactively recompute dashboards when logic changes, or plans to add AI anomaly detection that needs to replay historical event streams.

**Trade-offs:**
- (+) Complete audit trail — every event is immutable and timestamped
- (+) Retroactive recomputation — change aggregation logic and rebuild read models from the event store
- (+) GDPR compliance via crypto-shredding — delete encryption keys rather than hunting for rows
- (+) Natural fit for streaming pipelines (Kafka, Redpanda) feeding multiple read models
- (+) Temporal queries: reconstruct any past state by replaying events up to a timestamp
- (-) Higher storage cost — raw events retained indefinitely (or with long TTL) plus materialised read models
- (-) More complex architecture — requires event store, projection workers, and read model databases
- (-) Read model consistency lag — dashboards may be seconds behind real-time during high ingest
- (-) Crypto-shredding adds key management complexity
- (-) Operational complexity of managing projections, dead-letter queues, and replay mechanisms

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OCSF v1.1 (Open Cybersecurity Schema Framework) | Event envelope structure (event_id, timestamp, event_class, severity) follows OCSF patterns for structured event logs |
| CloudEvents v1.0 (CNCF) | Event metadata fields (id, source, type, time, datacontenttype) align with CloudEvents specification |
| ISO 3166-1 alpha-2 | Country codes in geo-enriched event data |
| ISO 8601 | All timestamps in RFC 3339 / ISO 8601 format with timezone |
| GDPR Art. 17 (Right to Erasure) | Crypto-shredding pattern: per-site encryption keys; deleting the key renders all events for that site unreadable |
| GDPR Art. 15 (Right of Access) | Event replay enables complete data export for any visitor hash within the retention window |
| W3C Navigation Timing API | Performance event payloads capture standardised Core Web Vitals metrics |

---

## Architecture Overview

```
                    ┌─────────────┐
  JS Snippet ──────>│  Ingest API  │
                    └──────┬──────┘
                           │ (validate, hash visitor, enrich geo)
                           ▼
                    ┌─────────────┐
                    │ Event Store  │ (ClickHouse — append-only, immutable)
                    └──────┬──────┘
                           │ (projection workers consume events)
                    ┌──────┴──────┐
              ┌─────┴─────┐ ┌─────┴─────┐
              │ Dashboard  │ │  Funnel    │  ... (more read models)
              │ Read Model │ │ Read Model │
              └────────────┘ └────────────┘
              (ClickHouse     (ClickHouse
               AggregatingMT)  MergeTree)
```

---

## PostgreSQL Control Plane

```sql
-- ============================================================
-- TENANT & SITE MANAGEMENT (PostgreSQL)
-- ============================================================

CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    email           TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE sites (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    domain          TEXT NOT NULL,
    timezone        TEXT NOT NULL DEFAULT 'UTC',
    -- Crypto-shredding: per-site encryption key (encrypted at rest with master key)
    encryption_key_id TEXT NOT NULL,                      -- reference to key in KMS / Vault
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, domain)
);

CREATE INDEX idx_sites_tenant ON sites(tenant_id);

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    key_hash        TEXT NOT NULL UNIQUE,
    scopes          TEXT[] NOT NULL DEFAULT '{read}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- ENCRYPTION KEY MANAGEMENT (PostgreSQL)
-- ============================================================

CREATE TABLE encryption_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL REFERENCES sites(id) ON DELETE CASCADE,
    key_version     INTEGER NOT NULL DEFAULT 1,
    -- The actual key material is stored in an external KMS (AWS KMS, HashiCorp Vault)
    -- This table tracks key lifecycle
    kms_key_arn     TEXT NOT NULL,                        -- ARN / path in KMS
    status          TEXT NOT NULL DEFAULT 'active',       -- active | rotated | destroyed
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    destroyed_at    TIMESTAMPTZ,
    UNIQUE (site_id, key_version)
);

CREATE INDEX idx_encryption_keys_site ON encryption_keys(site_id);

-- ============================================================
-- PROJECTION STATE (PostgreSQL) — tracks which events each projection has processed
-- ============================================================

CREATE TABLE projection_checkpoints (
    projection_name TEXT NOT NULL,
    site_id         UUID NOT NULL,
    last_event_id   UUID NOT NULL,
    last_processed  TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (projection_name, site_id)
);

-- ============================================================
-- GOALS & FUNNELS CONFIGURATION (PostgreSQL)
-- ============================================================

CREATE TABLE goals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL REFERENCES sites(id) ON DELETE CASCADE,
    goal_type       TEXT NOT NULL,                        -- 'event' | 'page' | 'revenue'
    event_name      TEXT,
    page_path       TEXT,
    revenue_currency TEXT DEFAULT 'EUR',                  -- ISO 4217
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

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
    goal_id         UUID NOT NULL REFERENCES goals(id),
    UNIQUE (funnel_id, step_order)
);
```

## ClickHouse Event Store (Immutable)

```sql
-- ============================================================
-- RAW EVENT STORE (ClickHouse) — Append-only, immutable, single source of truth
-- ============================================================
-- Every event ever ingested lives here. Events are NEVER updated or deleted.
-- Data subject erasure is handled via crypto-shredding (destroying the site's encryption key).

CREATE TABLE event_store (
    -- CloudEvents-aligned envelope
    event_id        UUID DEFAULT generateUUIDv4(),       -- globally unique event identifier
    event_type      LowCardinality(String),              -- 'pageview' | 'custom_event' | 'performance' | 'session_start' | 'session_end'
    event_source    String,                              -- 'js-snippet/1.2.0' | 'server-sdk/go/0.5.0' | 'import/ga4'
    event_time      DateTime64(3, 'UTC'),                -- millisecond precision

    -- Partitioning / ordering
    event_date      Date MATERIALIZED toDate(event_time),
    site_id         UInt64,

    -- Privacy-safe identifiers (daily-rotating hashes)
    visitor_hash    UInt64,                              -- cityHash64(IP + UA + site_salt + daily_salt)
    session_hash    UInt64,                              -- cityHash64(visitor_hash + session_window)

    -- The event payload — encrypted with the site's encryption key
    -- When the key is destroyed (crypto-shredding), this becomes unreadable
    payload_encrypted FixedString(0) DEFAULT '',         -- placeholder: actual encryption at application layer

    -- Denormalised cleartext fields for aggregation (contain NO PII)
    -- These fields are safe to retain even after crypto-shredding because they contain only
    -- aggregate-safe dimensions, never individual-identifying data
    pathname        String DEFAULT '',
    hostname        String DEFAULT '',
    referrer_source LowCardinality(String) DEFAULT '',
    referrer_medium LowCardinality(String) DEFAULT '',
    utm_source      String DEFAULT '',
    utm_medium      String DEFAULT '',
    utm_campaign    String DEFAULT '',
    country_code    LowCardinality(FixedString(2)) DEFAULT '',
    device_type     LowCardinality(String) DEFAULT '',
    browser         LowCardinality(String) DEFAULT '',
    os              LowCardinality(String) DEFAULT '',
    language        LowCardinality(String) DEFAULT '',

    -- Custom event data
    event_name      String DEFAULT '',                   -- for custom events
    props           String DEFAULT '',                   -- JSON string of custom properties

    -- Revenue
    revenue_amount  Nullable(Decimal64(4)),
    revenue_currency LowCardinality(String) DEFAULT '',

    -- Performance metrics (only for event_type = 'performance')
    lcp             Nullable(Float32),
    inp             Nullable(Float32),
    cls             Nullable(Float32),
    fcp             Nullable(Float32),
    ttfb            Nullable(Float32),

    -- Ingestion metadata
    ingested_at     DateTime64(3, 'UTC') DEFAULT now64(3),
    schema_version  UInt8 DEFAULT 1                      -- enables schema evolution without migration
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(event_time)
ORDER BY (site_id, event_date, event_type, visitor_hash, event_time)
TTL event_date + INTERVAL 3 YEAR                         -- configurable per tenant via application logic
SETTINGS index_granularity = 8192;
```

## Read Models (Materialised Projections)

```sql
-- ============================================================
-- READ MODEL: Dashboard Stats (ClickHouse AggregatingMergeTree)
-- Projection: "dashboard" — rebuilt by replaying event_store if logic changes
-- ============================================================

CREATE TABLE rm_dashboard_hourly (
    site_id         UInt64,
    hour            DateTime('UTC'),
    pathname        String,
    referrer_source LowCardinality(String),
    country_code    LowCardinality(FixedString(2)),
    device_type     LowCardinality(String),
    browser         LowCardinality(String),
    os              LowCardinality(String),

    pageviews       AggregateFunction(count, UInt64),
    visitors        AggregateFunction(uniq, UInt64),
    sessions        AggregateFunction(uniq, UInt64)
)
ENGINE = AggregatingMergeTree
PARTITION BY toYYYYMM(hour)
ORDER BY (site_id, hour, pathname, referrer_source, country_code, device_type, browser, os);

CREATE MATERIALIZED VIEW rm_dashboard_hourly_mv TO rm_dashboard_hourly AS
SELECT
    site_id,
    toStartOfHour(event_time)       AS hour,
    pathname,
    referrer_source,
    country_code,
    device_type,
    browser,
    os,
    countState()                     AS pageviews,
    uniqState(visitor_hash)          AS visitors,
    uniqState(session_hash)          AS sessions
FROM event_store
WHERE event_type = 'pageview'
GROUP BY site_id, hour, pathname, referrer_source, country_code, device_type, browser, os;

-- ============================================================
-- READ MODEL: Funnel Progression (ClickHouse)
-- Tracks which visitors have reached each step in defined funnels
-- ============================================================

CREATE TABLE rm_funnel_progress (
    site_id         UInt64,
    funnel_id       UInt32,
    session_hash    UInt64,
    visitor_hash    UInt64,
    step_reached    UInt8,                               -- highest step number completed
    step_timestamp  DateTime64(3, 'UTC'),
    event_date      Date MATERIALIZED toDate(step_timestamp)
)
ENGINE = ReplacingMergeTree(step_timestamp)              -- latest step_reached wins on merge
PARTITION BY toYYYYMM(step_timestamp)
ORDER BY (site_id, funnel_id, session_hash);

-- ============================================================
-- READ MODEL: Real-Time Counters (ClickHouse)
-- Ultra-low-latency read model for "live visitors" widget
-- ============================================================

CREATE TABLE rm_realtime (
    site_id         UInt64,
    minute          DateTime('UTC'),
    pathname        String,
    visitors        AggregateFunction(uniq, UInt64)
)
ENGINE = AggregatingMergeTree
PARTITION BY toYYYYMMDD(minute)
ORDER BY (site_id, minute, pathname)
TTL minute + INTERVAL 1 DAY;                             -- only keep 24 hours

CREATE MATERIALIZED VIEW rm_realtime_mv TO rm_realtime AS
SELECT
    site_id,
    toStartOfMinute(event_time)     AS minute,
    pathname,
    uniqState(visitor_hash)          AS visitors
FROM event_store
WHERE event_type = 'pageview'
GROUP BY site_id, minute, pathname;

-- ============================================================
-- READ MODEL: AI Anomaly Detection Input (ClickHouse)
-- Pre-aggregated daily metrics optimised for time-series analysis
-- ============================================================

CREATE TABLE rm_anomaly_daily (
    site_id         UInt64,
    day             Date,
    metric_name     LowCardinality(String),              -- 'pageviews' | 'visitors' | 'bounce_rate' | 'avg_lcp'
    dimension_name  LowCardinality(String) DEFAULT '',   -- '' = site-wide | 'country' | 'source' | 'device'
    dimension_value String DEFAULT '',                   -- '' = site-wide | 'DE' | 'Google' | 'Mobile'
    metric_value    Float64,
    metric_count    UInt64                                -- sample size for statistical significance
)
ENGINE = ReplacingMergeTree
PARTITION BY toYYYYMM(day)
ORDER BY (site_id, day, metric_name, dimension_name, dimension_value);
```

## Event Replay & Projection Management

```sql
-- ============================================================
-- SYSTEM EVENTS (ClickHouse) — tracks projection rebuilds, schema migrations, system health
-- ============================================================

CREATE TABLE system_events (
    event_id        UUID DEFAULT generateUUIDv4(),
    event_time      DateTime64(3, 'UTC'),
    event_type      LowCardinality(String),              -- 'projection_rebuild_started' | 'projection_rebuild_completed' | 'schema_migration' | 'crypto_shred'
    site_id         Nullable(UInt64),
    projection_name String DEFAULT '',
    details         String DEFAULT '',                   -- JSON with rebuild stats, error details, etc.
    duration_ms     Nullable(UInt64)
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(event_time)
ORDER BY (event_type, event_time);
```

---

## Example Queries

### Replaying events to rebuild a read model

```sql
-- Full replay: rebuild dashboard hourly stats for a site
-- (Application code would TRUNCATE rm_dashboard_hourly for this site first)
INSERT INTO rm_dashboard_hourly
SELECT
    site_id,
    toStartOfHour(event_time)       AS hour,
    pathname,
    referrer_source,
    country_code,
    device_type,
    browser,
    os,
    countState()                     AS pageviews,
    uniqState(visitor_hash)          AS visitors,
    uniqState(session_hash)          AS sessions
FROM event_store
WHERE site_id = 42
  AND event_type = 'pageview'
GROUP BY site_id, hour, pathname, referrer_source, country_code, device_type, browser, os;
```

### Temporal query: dashboard as it appeared on a specific date

```sql
-- "What were the top pages for site 42 during the week of March 10-16,
--  using only events that had been ingested by March 17th?"
SELECT
    pathname,
    count()            AS pageviews,
    uniq(visitor_hash) AS visitors
FROM event_store
WHERE site_id = 42
  AND event_type = 'pageview'
  AND event_date BETWEEN '2026-03-10' AND '2026-03-16'
  AND ingested_at <= '2026-03-17 00:00:00'
GROUP BY pathname
ORDER BY pageviews DESC
LIMIT 10;
```

### GDPR data export for a visitor hash

```sql
-- Export all events for a specific visitor hash within retention window
SELECT
    event_id,
    event_type,
    event_time,
    pathname,
    referrer_source,
    country_code,
    device_type,
    browser,
    os,
    event_name,
    props
FROM event_store
WHERE site_id = 42
  AND visitor_hash = 1234567890
  AND event_date >= today() - 365
ORDER BY event_time;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant Management (PostgreSQL) | 3 | tenants, sites, api_keys |
| Key Management (PostgreSQL) | 1 | encryption_keys |
| Projection State (PostgreSQL) | 1 | projection_checkpoints |
| Goals & Funnels Config (PostgreSQL) | 3 | goals, funnels, funnel_steps |
| Event Store (ClickHouse) | 1 | event_store — single immutable append-only table |
| Read Models (ClickHouse) | 4 + 2 MVs | rm_dashboard_hourly, rm_funnel_progress, rm_realtime, rm_anomaly_daily |
| System Events (ClickHouse) | 1 | system_events |
| **Total** | **14 tables + 2 MVs** | |

---

## Key Design Decisions

1. **Immutable event store as single source of truth** — Events are never updated or deleted. All read models are projections that can be rebuilt from scratch. This enables retroactive recomputation when aggregation logic changes (e.g., changing bounce rate definition).

2. **Crypto-shredding for GDPR right to erasure** — Rather than deleting individual rows (expensive and violates immutability), each site has a per-site encryption key managed in KMS. To erase a site's data, the key is destroyed, rendering the encrypted payload unreadable. The cleartext dimension columns (country, browser, OS) are safe to retain because they contain no PII.

3. **Schema versioning in events** — The `schema_version` field enables forward-compatible schema evolution. New fields can be added to the event payload without migrating historical events. Projection workers handle multiple schema versions.

4. **CloudEvents-aligned envelope** — The event envelope (event_id, event_type, event_source, event_time) follows the CNCF CloudEvents specification, enabling interoperability with event-driven architectures, webhooks, and streaming platforms.

5. **Separate read models per use case** — Dashboard stats, funnel progress, real-time counters, and anomaly detection inputs each have their own read model. This avoids the "one table to rule them all" problem where a single aggregation table becomes a bottleneck.

6. **Projection checkpoints in PostgreSQL** — Each projection tracks its last-processed event_id per site, enabling incremental catch-up after downtime and ordered replay during rebuilds. PostgreSQL provides ACID guarantees for checkpoint updates.

7. **AI anomaly detection read model** — The `rm_anomaly_daily` table pre-aggregates metrics by dimension, producing exactly the time-series format that anomaly detection algorithms (STL decomposition, Prophet, isolation forest) need as input.

8. **Ingestion timestamp separate from event timestamp** — `ingested_at` records when the event entered the system, distinct from `event_time` (when it happened in the browser). This enables temporal queries and late-arriving event detection.

9. **ReplacingMergeTree for funnel progress** — Funnel progress uses ReplacingMergeTree so that as a visitor progresses through steps, the latest step_reached overwrites the previous one on compaction — a natural "last write wins" semantic.

10. **System events for observability** — Projection rebuilds, schema migrations, and crypto-shred operations are logged as events themselves, creating a meta-audit-trail of the system's own operations.
