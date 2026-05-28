# Data Model Suggestion 4: Differential Privacy Aggregate-Only (No Raw Events Stored)

> Project: Web Analytics Privacy-First · Created: 2026-05-11

## Philosophy

This model takes the privacy-first premise to its logical extreme: **no individual-level event data is ever stored**. Instead of recording each pageview as a row, the ingest pipeline immediately aggregates incoming events into pre-defined statistical buckets and adds calibrated noise (Laplace mechanism) before writing. The only persisted data is differentially-private aggregate counts.

This is the architecture that Apple uses for its analytics (differential privacy in iOS telemetry), Google uses for RAPPOR (Randomized Aggregatable Privacy-Preserving Ordinal Response), and the US Census Bureau adopted for the 2020 census. The mathematical guarantee is that no individual visitor's presence or absence in the dataset can be reliably detected from the published aggregates, regardless of any auxiliary information an attacker may possess.

The privacy advantage is absolute: there are no raw events to subpoena, leak, or breach. GDPR compliance is trivially satisfied because no personal data — not even hashed identifiers — exists in the database. The trade-off is analytical flexibility: because raw events are discarded at ingest, queries that were not anticipated at schema design time cannot be answered retroactively. This model requires careful upfront definition of which dimensions and metrics matter.

**Best for:** Maximum privacy posture (government, healthcare, or education sectors), deployments where data breach liability must be minimised to zero, and products marketed to privacy-absolutist customers who distrust even hashed identifiers.

**Trade-offs:**
- (+) Mathematically provable privacy — differential privacy guarantees, not just policy promises
- (+) No raw events stored — nothing to breach, subpoena, or misuse
- (+) GDPR compliance is trivial — no personal data exists, period
- (+) Extremely low storage cost — aggregate buckets are orders of magnitude smaller than raw event tables
- (+) Fast queries — all reads are against small aggregate tables, never scanning raw events
- (+) No consent banner needed in any jurisdiction — not even edge cases
- (-) Cannot retroactively answer new questions — if a dimension was not defined at ingest, it is lost
- (-) Noise reduces accuracy for low-traffic sites — differential privacy adds noise proportional to sensitivity, which can swamp signal for sites with <1000 visitors/day
- (-) No funnel analysis — multi-step visitor journeys require individual-level tracking
- (-) No session replay, cohort analysis, or retention analysis
- (-) No visitor-level debugging ("what did visitor X do?")
- (-) Privacy budget management adds complexity — each query "spends" epsilon

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| Differential Privacy (Dwork et al., 2006) | Core mathematical framework; Laplace mechanism for count queries |
| Apple Differential Privacy (2017) | Inspiration for local DP on the client before data leaves the browser |
| Google RAPPOR | Randomized response technique for categorical data (referrer sources, browsers) |
| ISO 3166-1 alpha-2 | Country dimension in aggregate buckets |
| GDPR Art. 26 (Anonymous Data) | Aggregate-only data with DP noise falls outside GDPR scope entirely (Recital 26: "principles of data protection should not apply to anonymous information") |
| CCPA § 1798.140(a) | Deidentified data exemption applies when individual re-identification is mathematically infeasible |
| NIST SP 800-188 | De-identification of government datasets; epsilon/delta budget guidance |
| W3C Navigation Timing API | Performance metrics aggregated at ingest with DP noise |

---

## Architecture Overview

```
                         ┌──────────────┐
  JS Snippet ───────────>│  Ingest API   │
  (optional: local DP    │               │
   noise added in the    │  1. Validate  │
   browser before send)  │  2. Classify  │
                         │  3. Aggregate │
                         │  4. Add noise │
                         │  5. Write     │
                         └──────┬───────┘
                                │
                    ┌───────────┴───────────┐
                    │  Aggregate Buckets     │
                    │  (PostgreSQL)          │
                    │  No raw events exist   │
                    └───────────────────────┘
```

Individual events are **never written to disk**. The ingest API holds events in a short-lived memory buffer (configurable: 1-5 minutes), aggregates them into dimension buckets, adds Laplace noise, and writes only the noisy aggregates.

---

## PostgreSQL Schema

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
    plan            TEXT NOT NULL DEFAULT 'free',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE sites (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    domain          TEXT NOT NULL,
    timezone        TEXT NOT NULL DEFAULT 'UTC',
    public_dashboard BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, domain)
);

CREATE INDEX idx_sites_tenant ON sites(tenant_id);
CREATE INDEX idx_sites_domain ON sites(domain);

CREATE TABLE api_keys (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    key_hash        TEXT NOT NULL UNIQUE,
    scopes          TEXT[] NOT NULL DEFAULT '{read}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- PRIVACY BUDGET TRACKING
-- ============================================================

CREATE TABLE privacy_budgets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    site_id         UUID NOT NULL REFERENCES sites(id) ON DELETE CASCADE,
    budget_period   TEXT NOT NULL DEFAULT 'daily',       -- 'hourly' | 'daily' | 'weekly'
    period_start    TIMESTAMPTZ NOT NULL,
    total_epsilon   NUMERIC(10, 6) NOT NULL DEFAULT 1.0, -- total privacy budget for the period
    spent_epsilon   NUMERIC(10, 6) NOT NULL DEFAULT 0.0, -- epsilon consumed by queries
    total_delta     NUMERIC(20, 18) NOT NULL DEFAULT 0.000001, -- delta parameter
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (site_id, budget_period, period_start)
);

-- Tracks individual budget expenditures (which queries consumed how much epsilon)
CREATE TABLE budget_expenditures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    budget_id       UUID NOT NULL REFERENCES privacy_budgets(id) ON DELETE CASCADE,
    query_type      TEXT NOT NULL,                        -- 'pageview_count' | 'visitor_count' | 'top_pages' | ...
    epsilon_spent   NUMERIC(10, 6) NOT NULL,
    query_timestamp TIMESTAMPTZ NOT NULL DEFAULT now(),
    query_hash      TEXT NOT NULL                         -- hash of query parameters for deduplication
);

CREATE INDEX idx_budget_expenditures_budget ON budget_expenditures(budget_id);

-- ============================================================
-- AGGREGATE DIMENSION TABLES (reference data)
-- ============================================================

-- Canonical dimension values to ensure consistent bucketing
CREATE TABLE dim_countries (
    code            CHAR(2) PRIMARY KEY,                 -- ISO 3166-1 alpha-2
    name            TEXT NOT NULL
);

CREATE TABLE dim_browsers (
    id              SERIAL PRIMARY KEY,
    name            TEXT NOT NULL UNIQUE                  -- 'Chrome' | 'Firefox' | 'Safari' | 'Edge' | 'Other'
);

CREATE TABLE dim_operating_systems (
    id              SERIAL PRIMARY KEY,
    name            TEXT NOT NULL UNIQUE                  -- 'Windows' | 'macOS' | 'Linux' | 'iOS' | 'Android' | 'Other'
);

CREATE TABLE dim_device_types (
    id              SERIAL PRIMARY KEY,
    name            TEXT NOT NULL UNIQUE                  -- 'Desktop' | 'Mobile' | 'Tablet'
);

CREATE TABLE dim_referrer_sources (
    id              SERIAL PRIMARY KEY,
    name            TEXT NOT NULL UNIQUE,                 -- 'Google' | 'Twitter/X' | 'Facebook' | 'Direct' | ...
    medium          TEXT NOT NULL DEFAULT 'unknown'       -- 'search' | 'social' | 'email' | 'referral' | 'direct'
);

-- ============================================================
-- CORE AGGREGATE BUCKETS — Pageviews and Visitors
-- ============================================================
-- Each row is one hourly aggregate for one combination of dimensions.
-- The counts include calibrated Laplace noise (epsilon applied at ingest time).
-- There is NO way to reverse-engineer individual visitor behavior from these aggregates.

CREATE TABLE agg_pageviews_hourly (
    id              BIGSERIAL PRIMARY KEY,
    site_id         UUID NOT NULL,
    hour            TIMESTAMPTZ NOT NULL,                -- truncated to hour boundary
    pathname        TEXT NOT NULL,

    -- Dimension keys (nullable — NULL means "all" for that dimension)
    country_code    CHAR(2),
    browser_id      INTEGER REFERENCES dim_browsers(id),
    os_id           INTEGER REFERENCES dim_operating_systems(id),
    device_type_id  INTEGER REFERENCES dim_device_types(id),
    referrer_source_id INTEGER REFERENCES dim_referrer_sources(id),

    -- Noisy aggregate counts
    pageview_count  BIGINT NOT NULL,                     -- true count + Laplace noise
    visitor_count   BIGINT NOT NULL,                     -- approximate unique visitors + noise
    -- Note: visitor_count uses a probabilistic counter (HyperLogLog sketch)
    -- aggregated from in-memory sketches, NOT from stored visitor IDs

    -- Noise metadata (stored for transparency / auditability)
    epsilon_used    NUMERIC(10, 6) NOT NULL,             -- privacy budget consumed for this bucket
    noise_magnitude NUMERIC(10, 2) NOT NULL,             -- absolute noise added (for confidence interval)

    -- Constraints
    UNIQUE (site_id, hour, pathname, country_code, browser_id, os_id, device_type_id, referrer_source_id)
);

CREATE INDEX idx_agg_pv_site_hour ON agg_pageviews_hourly(site_id, hour);
CREATE INDEX idx_agg_pv_site_path ON agg_pageviews_hourly(site_id, pathname, hour);

-- ============================================================
-- DAILY ROLLUP (aggregated from hourly with additional noise for composition)
-- ============================================================

CREATE TABLE agg_pageviews_daily (
    id              BIGSERIAL PRIMARY KEY,
    site_id         UUID NOT NULL,
    day             DATE NOT NULL,
    pathname        TEXT NOT NULL,

    country_code    CHAR(2),
    browser_id      INTEGER REFERENCES dim_browsers(id),
    os_id           INTEGER REFERENCES dim_operating_systems(id),
    device_type_id  INTEGER REFERENCES dim_device_types(id),
    referrer_source_id INTEGER REFERENCES dim_referrer_sources(id),

    pageview_count  BIGINT NOT NULL,
    visitor_count   BIGINT NOT NULL,
    session_count   BIGINT NOT NULL,                     -- estimated from visitor_count * avg_pages ratio
    bounce_count    BIGINT NOT NULL,                     -- estimated single-page sessions

    -- Noise tracking
    epsilon_used    NUMERIC(10, 6) NOT NULL,
    noise_magnitude NUMERIC(10, 2) NOT NULL,
    confidence_low  BIGINT NOT NULL,                     -- lower bound of 95% confidence interval
    confidence_high BIGINT NOT NULL,                     -- upper bound of 95% confidence interval

    UNIQUE (site_id, day, pathname, country_code, browser_id, os_id, device_type_id, referrer_source_id)
);

CREATE INDEX idx_agg_daily_site ON agg_pageviews_daily(site_id, day);

-- ============================================================
-- CUSTOM EVENT AGGREGATES
-- ============================================================

CREATE TABLE agg_events_hourly (
    id              BIGSERIAL PRIMARY KEY,
    site_id         UUID NOT NULL,
    hour            TIMESTAMPTZ NOT NULL,
    event_name      TEXT NOT NULL,

    -- Only top-level dimensions (fewer dimensions = less noise needed)
    country_code    CHAR(2),
    device_type_id  INTEGER REFERENCES dim_device_types(id),

    event_count     BIGINT NOT NULL,                     -- true count + Laplace noise
    unique_visitors BIGINT NOT NULL,                     -- HLL sketch + noise

    epsilon_used    NUMERIC(10, 6) NOT NULL,
    noise_magnitude NUMERIC(10, 2) NOT NULL,

    UNIQUE (site_id, hour, event_name, country_code, device_type_id)
);

CREATE INDEX idx_agg_events_site ON agg_events_hourly(site_id, hour, event_name);

CREATE TABLE agg_events_daily (
    id              BIGSERIAL PRIMARY KEY,
    site_id         UUID NOT NULL,
    day             DATE NOT NULL,
    event_name      TEXT NOT NULL,

    country_code    CHAR(2),
    device_type_id  INTEGER REFERENCES dim_device_types(id),

    event_count     BIGINT NOT NULL,
    unique_visitors BIGINT NOT NULL,

    -- Revenue aggregates (for event_type = 'revenue')
    total_revenue   NUMERIC(12, 2),                      -- noisy sum
    revenue_currency TEXT DEFAULT 'EUR',                 -- ISO 4217

    epsilon_used    NUMERIC(10, 6) NOT NULL,
    noise_magnitude NUMERIC(10, 2) NOT NULL,

    UNIQUE (site_id, day, event_name, country_code, device_type_id)
);

-- ============================================================
-- PERFORMANCE AGGREGATES (Core Web Vitals)
-- ============================================================

CREATE TABLE agg_performance_daily (
    id              BIGSERIAL PRIMARY KEY,
    site_id         UUID NOT NULL,
    day             DATE NOT NULL,
    pathname        TEXT NOT NULL,

    -- Noisy aggregate performance metrics
    sample_count    BIGINT NOT NULL,                     -- number of measurements + noise
    avg_lcp_ms      NUMERIC(10, 2),                      -- Largest Contentful Paint + noise
    avg_inp_ms      NUMERIC(10, 2),                      -- Interaction to Next Paint + noise
    avg_cls         NUMERIC(8, 4),                        -- Cumulative Layout Shift + noise
    avg_fcp_ms      NUMERIC(10, 2),                      -- First Contentful Paint + noise
    avg_ttfb_ms     NUMERIC(10, 2),                      -- Time to First Byte + noise

    -- Percentile buckets (noisy counts of how many measurements fall in each range)
    lcp_good        BIGINT NOT NULL DEFAULT 0,           -- LCP <= 2500ms
    lcp_needs_improvement BIGINT NOT NULL DEFAULT 0,     -- 2500 < LCP <= 4000ms
    lcp_poor        BIGINT NOT NULL DEFAULT 0,           -- LCP > 4000ms

    inp_good        BIGINT NOT NULL DEFAULT 0,           -- INP <= 200ms
    inp_needs_improvement BIGINT NOT NULL DEFAULT 0,     -- 200 < INP <= 500ms
    inp_poor        BIGINT NOT NULL DEFAULT 0,           -- INP > 500ms

    epsilon_used    NUMERIC(10, 6) NOT NULL,
    noise_magnitude NUMERIC(10, 2) NOT NULL,

    UNIQUE (site_id, day, pathname)
);

CREATE INDEX idx_agg_perf_site ON agg_performance_daily(site_id, day);

-- ============================================================
-- TIME-SERIES FOR AI ANOMALY DETECTION
-- ============================================================

CREATE TABLE ts_site_metrics (
    site_id         UUID NOT NULL,
    day             DATE NOT NULL,
    metric          TEXT NOT NULL,                        -- 'pageviews' | 'visitors' | 'avg_lcp' | 'bounce_rate'
    value           NUMERIC(14, 4) NOT NULL,             -- noisy metric value
    noise_magnitude NUMERIC(10, 2) NOT NULL,             -- for AI to weight confidence
    PRIMARY KEY (site_id, day, metric)
);

-- ============================================================
-- INGEST BUFFER STATE (ephemeral — not a permanent store)
-- ============================================================
-- This table exists only for crash recovery of the in-memory ingest buffer.
-- Events are held here for the aggregation window (1-5 minutes), then deleted
-- after aggregates are written. Under normal operation, this table is nearly empty.

CREATE TABLE ingest_buffer (
    id              BIGSERIAL PRIMARY KEY,
    site_id         UUID NOT NULL,
    received_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Minimal event data held only until aggregation
    event_type      TEXT NOT NULL,
    pathname        TEXT NOT NULL,
    country_code    CHAR(2),
    browser         TEXT,
    os              TEXT,
    device_type     TEXT,
    referrer_source TEXT,
    event_name      TEXT,
    -- Performance fields
    lcp             NUMERIC(10, 2),
    inp             NUMERIC(10, 2),
    cls             NUMERIC(8, 4),
    -- Visitor hash for HLL sketch (NOT stored after aggregation)
    visitor_hash    BIGINT NOT NULL,
    -- Flag indicating this event has been aggregated and can be deleted
    aggregated      BOOLEAN NOT NULL DEFAULT false
);

-- Partial index: only un-aggregated events (the ones we care about)
CREATE INDEX idx_ingest_buffer_pending ON ingest_buffer(site_id, received_at)
    WHERE aggregated = false;

-- TTL enforcement: cron job deletes aggregated rows older than 10 minutes
-- DELETE FROM ingest_buffer WHERE aggregated = true AND received_at < now() - INTERVAL '10 minutes';
```

---

## Example Queries

### Dashboard: Top pages (last 7 days)

```sql
SELECT
    pathname,
    SUM(pageview_count) AS pageviews,
    SUM(visitor_count)  AS visitors,
    -- Confidence interval: aggregate noise magnitudes using quadrature (sqrt of sum of squares)
    ROUND(SQRT(SUM(noise_magnitude * noise_magnitude)), 1) AS combined_noise
FROM agg_pageviews_daily
WHERE site_id = '550e8400-e29b-41d4-a716-446655440000'
  AND day >= CURRENT_DATE - 7
GROUP BY pathname
ORDER BY pageviews DESC
LIMIT 10;
```

### Traffic by country with confidence intervals

```sql
SELECT
    dc.name AS country,
    SUM(a.visitor_count) AS visitors,
    SUM(a.confidence_low) AS visitors_low,
    SUM(a.confidence_high) AS visitors_high
FROM agg_pageviews_daily a
JOIN dim_countries dc ON dc.code = a.country_code
WHERE a.site_id = '550e8400-e29b-41d4-a716-446655440000'
  AND a.day >= CURRENT_DATE - 30
  AND a.country_code IS NOT NULL
GROUP BY dc.name
HAVING SUM(a.visitor_count) > 50    -- suppress low-count countries (noise dominates)
ORDER BY visitors DESC;
```

### Privacy budget status for today

```sql
SELECT
    total_epsilon,
    spent_epsilon,
    total_epsilon - spent_epsilon AS remaining_epsilon,
    ROUND(100.0 * spent_epsilon / total_epsilon, 1) AS pct_used
FROM privacy_budgets
WHERE site_id = '550e8400-e29b-41d4-a716-446655440000'
  AND budget_period = 'daily'
  AND period_start = date_trunc('day', now());
```

### Core Web Vitals: percentage good/needs-improvement/poor

```sql
SELECT
    pathname,
    sample_count,
    ROUND(100.0 * lcp_good / NULLIF(lcp_good + lcp_needs_improvement + lcp_poor, 0), 1) AS lcp_good_pct,
    ROUND(100.0 * lcp_needs_improvement / NULLIF(lcp_good + lcp_needs_improvement + lcp_poor, 0), 1) AS lcp_needs_pct,
    ROUND(100.0 * lcp_poor / NULLIF(lcp_good + lcp_needs_improvement + lcp_poor, 0), 1) AS lcp_poor_pct
FROM agg_performance_daily
WHERE site_id = '550e8400-e29b-41d4-a716-446655440000'
  AND day = CURRENT_DATE - 1
ORDER BY sample_count DESC;
```

---

## Noise Calibration Example

The Laplace mechanism adds noise drawn from `Laplace(0, sensitivity/epsilon)`:

```
For a simple count query (sensitivity = 1):
  epsilon = 0.1  →  noise scale = 10   →  95% CI: ±20 visitors
  epsilon = 0.5  →  noise scale = 2    →  95% CI: ±4 visitors
  epsilon = 1.0  →  noise scale = 1    →  95% CI: ±2 visitors

For a site with 10,000 daily visitors and epsilon = 0.5:
  True count: 10,000
  Reported count: ~9,996 to ~10,004 (95% of the time)
  Relative error: ±0.04%  →  excellent utility

For a site with 50 daily visitors and epsilon = 0.5:
  True count: 50
  Reported count: ~46 to ~54 (95% of the time)
  Relative error: ±8%  →  acceptable for aggregate trends
```

The ingest pipeline dynamically adjusts epsilon per bucket based on the site's traffic volume, allocating more privacy budget to low-traffic dimensions to maintain useful signal-to-noise ratios.

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant Management | 3 | tenants, sites, api_keys |
| Privacy Budget | 2 | privacy_budgets, budget_expenditures |
| Dimension Tables | 4 | dim_countries, dim_browsers, dim_operating_systems, dim_device_types, dim_referrer_sources |
| Pageview Aggregates | 2 | agg_pageviews_hourly, agg_pageviews_daily |
| Event Aggregates | 2 | agg_events_hourly, agg_events_daily |
| Performance Aggregates | 1 | agg_performance_daily |
| AI Time-Series | 1 | ts_site_metrics |
| Ingest Buffer | 1 | ingest_buffer (ephemeral; nearly empty under normal operation) |
| **Total** | **17 tables** | All in PostgreSQL; no ClickHouse required |

---

## Key Design Decisions

1. **No raw events stored** — Individual pageviews and events are never persisted. The ingest buffer holds events for 1-5 minutes purely for aggregation, then deletes them. After aggregation, the only data that exists is noisy aggregate counts. This is the strongest possible privacy guarantee.

2. **Laplace mechanism for differential privacy** — Each aggregate count has Laplace noise added proportional to `sensitivity / epsilon`. The epsilon and noise_magnitude are stored alongside every aggregate for full transparency and to enable confidence interval display in the dashboard.

3. **Privacy budget tracking** — Each site has a daily/weekly epsilon budget. Every query or aggregation consumes epsilon. When the budget is exhausted, further queries receive noisier results or are denied. This prevents privacy degradation through repeated querying.

4. **Dimension tables for canonical bucketing** — Browsers, operating systems, device types, and referrer sources are normalised into dimension tables. This ensures consistent aggregation (no "chrome" vs "Chrome" vs "Google Chrome" fragmentation) and reduces storage in aggregate tables.

5. **Confidence intervals exposed to users** — Every aggregate includes `noise_magnitude`, and daily rollups include `confidence_low` / `confidence_high`. The dashboard UI should display error bars, making the privacy-accuracy trade-off transparent rather than hidden.

6. **No visitor-level identifiers** — Unlike Models 1-3, there are no `visitor_id` or `session_id` columns in any persistent table. The HyperLogLog sketch for unique visitor counting is computed in-memory during the aggregation window and discarded after the noisy count is written.

7. **Performance metrics in categorical buckets** — Core Web Vitals are stored both as noisy averages and as "good / needs-improvement / poor" counts. The categorical buckets are more robust to noise than exact percentiles.

8. **Ingest buffer for crash recovery only** — The `ingest_buffer` table exists purely so that if the ingest process crashes mid-aggregation, un-aggregated events can be recovered on restart. Under normal operation, it is nearly empty.

9. **Minimum count suppression** — Dashboard queries should include `HAVING SUM(count) > threshold` to suppress dimension combinations where noise dominates signal. For sites with fewer than 100 daily visitors, some dimension breakdowns should be suppressed entirely.

10. **AI anomaly detection on noisy data** — The `ts_site_metrics` table provides time-series data with noise_magnitude metadata, allowing AI models to weight observations by confidence. Anomaly detection algorithms must account for the known noise distribution (Laplace) when computing significance thresholds.
