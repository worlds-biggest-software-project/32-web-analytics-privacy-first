# Development Plan: Web Analytics Privacy-First

> Candidate #032 · Created: 2026-05-25

---

## Table of Contents

1. [Technology Decisions](#technology-decisions)
2. [Project Structure](#project-structure)
3. [Phase Dependency Graph](#phase-dependency-graph)
4. [Phase 1 — Core Infrastructure & Ingest Pipeline](#phase-1--core-infrastructure--ingest-pipeline)
5. [Phase 2 — Tracking Script & Data Collection](#phase-2--tracking-script--data-collection)
6. [Phase 3 — Dashboard API & Frontend](#phase-3--dashboard-api--frontend)
7. [Phase 4 — Authentication, Multi-Tenancy & Billing](#phase-4--authentication-multi-tenancy--billing)
8. [Phase 5 — Goals, Custom Events & Revenue Tracking](#phase-5--goals-custom-events--revenue-tracking)
9. [Phase 6 — Server-Side Tracking & Ad-Block Resilience](#phase-6--server-side-tracking--ad-block-resilience)
10. [Phase 7 — Funnel, Cohort & Retention Analysis](#phase-7--funnel-cohort--retention-analysis)
11. [Phase 8 — Multi-Site Dashboard, Shared Links & REST API](#phase-8--multi-site-dashboard-shared-links--rest-api)
12. [Phase 9 — AI-Powered Summaries & Anomaly Detection](#phase-9--ai-powered-summaries--anomaly-detection)
13. [Phase 10 — Core Web Vitals & Performance Monitoring](#phase-10--core-web-vitals--performance-monitoring)
14. [Phase 11 — Data Import, Export & GDPR Compliance Tooling](#phase-11--data-import-export--gdpr-compliance-tooling)
15. [Phase 12 — Production Hardening, Self-Hosting & Scale-Out](#phase-12--production-hardening-self-hosting--scale-out)
16. [Definition of Done (Global)](#definition-of-done-global)

---

## Technology Decisions

### Backend: Elixir / Phoenix

**Rationale:** Elixir on the BEAM VM provides massive concurrency for handling high-throughput event ingestion (millions of HTTP requests per hour) with low latency. Phoenix LiveView enables real-time dashboard updates without a separate WebSocket layer. The BEAM's fault-tolerance model (supervisors, process isolation) is ideal for a service that must never lose events. Elixir's ecosystem includes Broadway for pipeline processing and Oban for background jobs. The language is well-suited to the functional, stateless event-processing pipeline this product requires.

**Alternatives considered:**
- Go: Excellent performance and simpler deployment, but lacks the concurrency primitives and fault-tolerance model that make Elixir superior for long-lived connection handling and pipeline processing.
- Rust: Overkill for this workload profile; the development velocity cost is not justified for a product where correctness matters more than raw throughput.
- Node.js/TypeScript: Single-threaded event loop creates backpressure problems at high ingest volumes. Would require clustering and external queue systems that Elixir handles natively.

### Frontend: SvelteKit

**Rationale:** Svelte compiles to minimal JavaScript with no runtime framework overhead, aligning with the product's lightweight philosophy. SvelteKit provides SSR for SEO on public dashboards and client-side navigation for the authenticated dashboard experience. The reactivity model is simpler than React's for real-time data updates. Bundle size is significantly smaller than React or Vue equivalents.

**Alternatives considered:**
- React/Next.js: Larger bundle, more complex state management, and a runtime cost that contradicts the "lightweight" positioning.
- Vue/Nuxt: Viable but smaller ecosystem for the charting and data visualization libraries needed.

### Database: PostgreSQL (MVP) with ClickHouse Migration Path

**Rationale:** Following Data Model Suggestion 3 (Hybrid PostgreSQL + JSONB) for the MVP eliminates operational complexity and enables a `docker compose up` self-hosting experience. PostgreSQL handles up to ~50M events/month with table partitioning and materialized views. The schema is designed with Citus-compatible distribution keys for horizontal scaling. When cloud tenants exceed PostgreSQL's capacity, migration to Data Model Suggestion 1 (ClickHouse-native wide table) is a planned Phase 12 activity with no API contract changes.

The MVP choice of PostgreSQL-only is a deliberate trade-off: faster time-to-market, simpler self-hosting, universal developer familiarity, and a single backup/restore story. ClickHouse is deferred, not rejected.

### Caching: Redis

**Rationale:** Caching layer for dashboard queries, rate limiting on the ingest API, and real-time visitor counting (HyperLogLog). Redis is universally available, lightweight, and Elixir has mature Redis client libraries (Redix).

### Geo-IP: MaxMind GeoLite2

**Rationale:** Industry standard for IP-to-country resolution. The GeoLite2 database is downloaded and used locally at ingest time; IP addresses are resolved to country/region and then immediately discarded. No external API call required per event. Free for the traffic volumes expected. GDPR-compatible because no IP is ever persisted.

### Deployment: Docker / Docker Compose

**Rationale:** Self-hosting is a core value proposition. A single `docker-compose.yml` with Elixir app, PostgreSQL, and Redis must be the primary deployment path. Cloud deployment uses the same containers on Fly.io or Railway for EU-hosted infrastructure.

### Licence: MIT

**Rationale:** The competitive analysis shows that AGPL (Plausible) and GPL (Matomo) create friction for enterprise adoption and derivative products. MIT maximizes adoption and positions the product as the most permissive open-source analytics platform. This is a direct competitive advantage over Plausible (AGPL) and Matomo (GPL).

---

## Project Structure

```
privacy-analytics/
├── docker-compose.yml              # Single-command self-hosting
├── docker-compose.prod.yml         # Production overrides
├── Dockerfile                      # Multi-stage Elixir build
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                  # Test, lint, type-check on PR
│   │   ├── release.yml             # Build and push Docker images
│   │   └── benchmark.yml           # Ingest throughput regression tests
│   └── ISSUE_TEMPLATE/
├── tracker/                        # JavaScript tracking script
│   ├── src/
│   │   ├── tracker.ts              # Core tracking logic (<2KB minified)
│   │   ├── performance.ts          # Core Web Vitals collection
│   │   └── events.ts               # Custom event API
│   ├── test/
│   ├── rollup.config.js
│   └── package.json
├── server/                         # Elixir/Phoenix backend
│   ├── config/
│   │   ├── config.exs
│   │   ├── dev.exs
│   │   ├── prod.exs
│   │   └── test.exs
│   ├── lib/
│   │   ├── analytics/              # Core domain logic
│   │   │   ├── ingest/             # Event ingestion pipeline
│   │   │   │   ├── pipeline.ex     # Broadway pipeline
│   │   │   │   ├── validator.ex    # Event schema validation
│   │   │   │   ├── enricher.ex     # Geo-IP, UA parsing, referrer classification
│   │   │   │   ├── hasher.ex       # Daily-rotating visitor hash
│   │   │   │   └── writer.ex       # Batch insert to PostgreSQL
│   │   │   ├── query/              # Dashboard query engine
│   │   │   │   ├── stats.ex        # Core metrics queries
│   │   │   │   ├── breakdown.ex    # Dimension breakdown queries
│   │   │   │   ├── timeseries.ex   # Time-series data
│   │   │   │   ├── funnel.ex       # Funnel analysis queries
│   │   │   │   └── realtime.ex     # Live visitor counting
│   │   │   ├── sites/              # Site management context
│   │   │   ├── accounts/           # Tenant & auth context
│   │   │   ├── billing/            # Stripe integration context
│   │   │   ├── goals/              # Goals & funnels context
│   │   │   ├── imports/            # Data import context
│   │   │   └── ai/                 # AI summaries & anomaly detection
│   │   ├── analytics_web/          # Phoenix web layer
│   │   │   ├── controllers/
│   │   │   │   ├── ingest_controller.ex
│   │   │   │   └── api/            # REST API v1 controllers
│   │   │   ├── live/               # LiveView pages
│   │   │   │   ├── dashboard_live.ex
│   │   │   │   ├── settings_live.ex
│   │   │   │   └── components/     # LiveView components
│   │   │   ├── plugs/              # Auth, rate limiting, CORS
│   │   │   └── router.ex
│   │   └── analytics.ex            # Application entry point
│   ├── priv/
│   │   ├── repo/
│   │   │   └── migrations/         # Ecto migrations
│   │   └── static/                 # Compiled tracker script served here
│   ├── test/
│   │   ├── analytics/
│   │   │   ├── ingest/
│   │   │   ├── query/
│   │   │   └── ...
│   │   ├── analytics_web/
│   │   └── support/
│   ├── mix.exs
│   └── mix.lock
├── dashboard/                      # SvelteKit frontend
│   ├── src/
│   │   ├── lib/
│   │   │   ├── components/         # Reusable UI components
│   │   │   │   ├── Chart.svelte
│   │   │   │   ├── MetricCard.svelte
│   │   │   │   ├── DataTable.svelte
│   │   │   │   ├── DatePicker.svelte
│   │   │   │   ├── FilterBar.svelte
│   │   │   │   └── WorldMap.svelte
│   │   │   ├── stores/             # Svelte stores for state
│   │   │   └── api/                # API client
│   │   ├── routes/
│   │   │   ├── +layout.svelte
│   │   │   ├── +page.svelte        # Login / landing
│   │   │   ├── [domain]/
│   │   │   │   ├── +page.svelte    # Main dashboard
│   │   │   │   ├── funnels/
│   │   │   │   ├── goals/
│   │   │   │   └── settings/
│   │   │   ├── sites/              # Multi-site management
│   │   │   └── settings/           # Account settings
│   │   └── app.html
│   ├── tests/
│   │   ├── e2e/                    # Playwright E2E tests
│   │   └── unit/                   # Vitest unit tests
│   ├── svelte.config.js
│   ├── vite.config.ts
│   └── package.json
└── docs/
    ├── self-hosting.md
    ├── api-reference.md
    └── tracker-integration.md
```

---

## Phase Dependency Graph

```
Phase 1 ──────────────┐
(Infrastructure)      │
                      ▼
Phase 2 ──────────> Phase 3
(Tracker)           (Dashboard)
                      │
                      ▼
                    Phase 4 ─────────────────────────┐
                    (Auth & Billing)                  │
                      │                              │
              ┌───────┼───────────┐                  │
              ▼       ▼           ▼                  │
           Phase 5  Phase 6    Phase 8               │
           (Goals)  (Server    (Multi-Site           │
              │      Tracking)  & API)               │
              ▼                                      │
           Phase 7                                   │
           (Funnels)                                 │
                                                     │
              ┌──────────────────────────────────────┘
              ▼
           Phase 9 ──────> Phase 10
           (AI)             (Web Vitals)
                               │
                               ▼
                            Phase 11
                            (Import/Export)
                               │
                               ▼
                            Phase 12
                            (Production)
```

**Dependency rules:**
- Phase 2 requires Phase 1 (database and ingest endpoint must exist before the tracker can send events)
- Phase 3 requires Phase 2 (dashboard needs data to display)
- Phase 4 requires Phase 3 (auth wraps around existing dashboard)
- Phases 5, 6, and 8 require Phase 4 (multi-tenancy must be in place) and can run in parallel
- Phase 7 requires Phase 5 (funnels are built on goals)
- Phase 9 requires Phase 4 (needs tenant context for AI features)
- Phase 10 requires Phase 2 (extends the tracker script) and Phase 9 (performance data feeds anomaly detection)
- Phase 11 requires Phase 4 (import/export is per-tenant)
- Phase 12 requires all prior phases

---

## Phase 1 — Core Infrastructure & Ingest Pipeline

**Duration:** 3 weeks
**Goal:** A running Elixir/Phoenix application with PostgreSQL, the events table, and a high-throughput event ingest HTTP endpoint that accepts, validates, enriches, hashes, and batch-inserts analytics events.

### Task 1.1: Project Scaffolding & Docker Setup

**What:** Create the Elixir/Phoenix project, configure Docker Compose for local development with PostgreSQL and Redis, and establish the CI pipeline.

**Design:**

```yaml
# docker-compose.yml
version: "3.8"
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: analytics_dev
      POSTGRES_USER: analytics
      POSTGRES_PASSWORD: analytics
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U analytics"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s

  app:
    build:
      context: ./server
      dockerfile: Dockerfile
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    environment:
      DATABASE_URL: ecto://analytics:analytics@db:5432/analytics_dev
      REDIS_URL: redis://redis:6379/0
      PHX_HOST: localhost
      SECRET_KEY_BASE: ${SECRET_KEY_BASE:-generate-a-real-one}
    ports:
      - "4000:4000"

volumes:
  pgdata:
```

```elixir
# mix.exs (key dependencies)
defp deps do
  [
    {:phoenix, "~> 1.7"},
    {:phoenix_ecto, "~> 4.4"},
    {:ecto_sql, "~> 3.10"},
    {:postgrex, ">= 0.0.0"},
    {:phoenix_live_view, "~> 0.20"},
    {:broadway, "~> 1.0"},
    {:redix, "~> 1.2"},
    {:geolix, "~> 2.0"},               # MaxMind GeoIP
    {:geolix_adapter_mmdb2, "~> 0.6"},
    {:ua_inspector, "~> 3.0"},         # User-Agent parsing
    {:plug_cowboy, "~> 2.6"},
    {:jason, "~> 1.4"},
    {:oban, "~> 2.17"},                # Background jobs
    {:ex_machina, "~> 2.7", only: :test},
    {:mox, "~> 1.0", only: :test}
  ]
end
```

**Testing:**
- `mix test` runs and passes with zero tests (scaffold verification)
- `docker compose up` starts all three services; `curl http://localhost:4000/health` returns `200 OK`
- CI pipeline (GitHub Actions) runs `mix test`, `mix format --check-formatted`, `mix credo`, and `mix dialyzer` on every push
- PostgreSQL connection verified via `Ecto.Adapters.SQL.query(Repo, "SELECT 1")`

---

### Task 1.2: Database Schema — Control Plane Tables

**What:** Create Ecto migrations for the tenant management tables: `tenants`, `sites`, `api_keys`, `shared_links`, `goals`, and `team_members`.

**Design:**

```elixir
# priv/repo/migrations/001_create_tenants.exs
defmodule Analytics.Repo.Migrations.CreateTenants do
  use Ecto.Migration

  def change do
    create table(:tenants, primary_key: false) do
      add :id, :uuid, primary_key: true, default: fragment("gen_random_uuid()")
      add :name, :text, null: false
      add :email, :text, null: false
      add :password_hash, :text
      add :plan, :text, null: false, default: "free"
      add :max_events_per_month, :bigint, null: false, default: 10_000
      add :stripe_customer_id, :text
      timestamps(type: :utc_datetime_usec)
    end

    create unique_index(:tenants, [:email])
  end
end
```

```elixir
# priv/repo/migrations/002_create_sites.exs
defmodule Analytics.Repo.Migrations.CreateSites do
  use Ecto.Migration

  def change do
    create table(:sites, primary_key: false) do
      add :id, :uuid, primary_key: true, default: fragment("gen_random_uuid()")
      add :tenant_id, references(:tenants, type: :uuid, on_delete: :delete_all), null: false
      add :domain, :text, null: false
      add :timezone, :text, null: false, default: "UTC"
      add :public_dashboard, :boolean, null: false, default: false
      add :daily_salt, :text, null: false
      add :daily_salt_date, :date, null: false, default: fragment("CURRENT_DATE")
      add :settings, :jsonb, null: false, default: "{}"
      timestamps(type: :utc_datetime_usec)
    end

    create unique_index(:sites, [:tenant_id, :domain])
    create index(:sites, [:tenant_id])
    create index(:sites, [:domain])
  end
end
```

**Testing:**
- `mix ecto.migrate` runs without errors
- `mix ecto.rollback --all` followed by `mix ecto.migrate` verifies reversibility
- Unit tests create a tenant and site via Ecto changesets and verify constraints:
  - Duplicate email on tenant is rejected
  - Duplicate (tenant_id, domain) on site is rejected
  - Deleting a tenant cascades to sites
  - Plan field only accepts valid values

---

### Task 1.3: Database Schema — Events Table with Partitioning

**What:** Create the partitioned `events` table following Data Model Suggestion 3, with indexes optimized for dashboard query patterns.

**Design:**

```elixir
# priv/repo/migrations/003_create_events.exs
defmodule Analytics.Repo.Migrations.CreateEvents do
  use Ecto.Migration

  def up do
    execute """
    CREATE TABLE events (
      id              UUID NOT NULL DEFAULT gen_random_uuid(),
      site_id         UUID NOT NULL,
      event_date      DATE NOT NULL,
      event_type      TEXT NOT NULL DEFAULT 'pageview'
        CHECK (event_type IN ('pageview', 'custom', 'performance')),
      event_name      TEXT DEFAULT '',
      timestamp       TIMESTAMPTZ NOT NULL,
      visitor_id      BIGINT NOT NULL,
      session_id      BIGINT NOT NULL,
      pathname        TEXT NOT NULL DEFAULT '/',
      hostname        TEXT DEFAULT '',
      referrer        TEXT DEFAULT '',
      referrer_source TEXT DEFAULT '',
      referrer_medium TEXT DEFAULT '',
      country_code    CHAR(2) DEFAULT '',
      subdivision     TEXT DEFAULT '',
      city            TEXT DEFAULT '',
      browser         TEXT DEFAULT '',
      os              TEXT DEFAULT '',
      device_type     TEXT DEFAULT ''
        CHECK (device_type IN ('', 'Desktop', 'Mobile', 'Tablet')),
      screen_size     TEXT DEFAULT '',
      language        TEXT DEFAULT '',
      utm             JSONB DEFAULT '{}'::jsonb,
      props           JSONB DEFAULT '{}'::jsonb,
      performance     JSONB DEFAULT NULL,
      PRIMARY KEY (event_date, id)
    ) PARTITION BY RANGE (event_date);
    """

    # Create partitions for the next 14 months
    for offset <- 0..13 do
      date = Date.utc_today() |> Date.beginning_of_month() |> Date.shift(month: offset)
      next = Date.shift(date, month: 1)
      suffix = Calendar.strftime(date, "%Y_%m")

      execute """
      CREATE TABLE events_#{suffix} PARTITION OF events
        FOR VALUES FROM ('#{date}') TO ('#{next}');
      """
    end

    # Indexes
    execute "CREATE INDEX idx_events_site_date ON events(site_id, event_date);"
    execute "CREATE INDEX idx_events_session ON events(site_id, session_id, timestamp);"
    execute """
    CREATE INDEX idx_events_source ON events(site_id, event_date, referrer_source)
      WHERE referrer_source != '';
    """
    execute """
    CREATE INDEX idx_events_country ON events(site_id, event_date, country_code)
      WHERE country_code != '';
    """
    execute """
    CREATE INDEX idx_events_custom ON events(site_id, event_date, event_name)
      WHERE event_type = 'custom';
    """
    execute """
    CREATE INDEX idx_events_props ON events USING GIN (props jsonb_path_ops)
      WHERE props != '{}'::jsonb;
    """
  end

  def down do
    execute "DROP TABLE IF EXISTS events CASCADE;"
  end
end
```

**Testing:**
- Migration runs without errors
- Insert 10,000 test events across 3 months; verify partition pruning by running `EXPLAIN ANALYZE` on a 7-day query and confirming only 1-2 partitions are scanned
- Insert events with invalid `event_type` and verify CHECK constraint rejects them
- Insert events with empty `props` and verify the partial GIN index does not index them (check `pg_stat_user_indexes` for index size)

---

### Task 1.4: Event Ingest Pipeline (Broadway)

**What:** Build the high-throughput event ingestion pipeline using Broadway for backpressure-aware batch processing. The pipeline validates incoming events, parses User-Agent strings, resolves IP to country (then discards IP), computes the daily-rotating visitor hash, and batch-inserts into PostgreSQL.

**Design:**

```elixir
# lib/analytics/ingest/pipeline.ex
defmodule Analytics.Ingest.Pipeline do
  use Broadway

  alias Analytics.Ingest.{Validator, Enricher, Hasher, Writer}

  def start_link(opts) do
    Broadway.start_link(__MODULE__,
      name: __MODULE__,
      producer: [
        module: {Analytics.Ingest.QueueProducer, []},
        concurrency: 1
      ],
      processors: [
        default: [concurrency: System.schedulers_online() * 2]
      ],
      batchers: [
        default: [
          batch_size: 500,
          batch_timeout: 1_000,
          concurrency: 4
        ]
      ]
    )
  end

  @impl true
  def handle_message(_processor, message, _context) do
    with {:ok, event} <- Validator.validate(message.data),
         {:ok, enriched} <- Enricher.enrich(event),
         {:ok, hashed} <- Hasher.apply_hashes(enriched) do
      Broadway.Message.put_data(message, hashed)
    else
      {:error, reason} ->
        Broadway.Message.failed(message, reason)
    end
  end

  @impl true
  def handle_batch(:default, messages, _batch_info, _context) do
    events = Enum.map(messages, & &1.data)
    Writer.batch_insert(events)
    messages
  end
end
```

```elixir
# lib/analytics/ingest/hasher.ex
defmodule Analytics.Ingest.Hasher do
  @doc """
  Computes privacy-safe visitor and session hashes.
  
  visitor_id = hash(IP + User-Agent + site_salt + daily_salt)
  session_id = hash(visitor_id + session_window_key)
  
  The IP address is NEVER stored. It is used only for this hash
  computation and then discarded.
  """
  def apply_hashes(%{ip: ip, user_agent: ua, site_id: site_id} = event) do
    daily_salt = get_daily_salt(site_id)
    site_salt = get_site_salt(site_id)

    visitor_id =
      :crypto.hash(:sha256, "#{ip}|#{ua}|#{site_salt}|#{daily_salt}")
      |> :binary.decode_unsigned()
      |> Bitwise.band(0xFFFFFFFFFFFFFFFF)

    # Session window: 30-minute buckets
    session_window = div(DateTime.to_unix(event.timestamp), 1_800)
    session_id =
      :crypto.hash(:sha256, "#{visitor_id}|#{session_window}")
      |> :binary.decode_unsigned()
      |> Bitwise.band(0xFFFFFFFFFFFFFFFF)

    {:ok, event
      |> Map.put(:visitor_id, visitor_id)
      |> Map.put(:session_id, session_id)
      |> Map.delete(:ip)}   # IP is never stored
  end
end
```

```elixir
# lib/analytics/ingest/enricher.ex
defmodule Analytics.Ingest.Enricher do
  @doc """
  Enriches raw event data with:
  - Country/subdivision from IP (via MaxMind GeoLite2)
  - Browser, OS, device type from User-Agent
  - Referrer source classification (Google, Twitter, Direct, etc.)
  """
  def enrich(event) do
    event
    |> enrich_geo()
    |> enrich_user_agent()
    |> classify_referrer()
    |> then(&{:ok, &1})
  end

  defp enrich_geo(%{ip: ip} = event) do
    case Geolix.lookup(ip, where: :city) do
      %{country: %{iso_code: code}, subdivisions: [%{iso_code: sub} | _]} ->
        %{event | country_code: code || "", subdivision: sub || ""}
      %{country: %{iso_code: code}} ->
        %{event | country_code: code || "", subdivision: ""}
      _ ->
        %{event | country_code: "", subdivision: ""}
    end
  end

  defp enrich_user_agent(%{user_agent: ua} = event) do
    case UAInspector.parse(ua) do
      %{client: %{name: browser}, os: %{name: os}, device: %{type: device}} ->
        %{event |
          browser: browser || "",
          os: os || "",
          device_type: classify_device(device)}
      _ ->
        event
    end
  end

  defp classify_referrer(%{referrer: ""} = event),
    do: %{event | referrer_source: "Direct", referrer_medium: "none"}
  defp classify_referrer(%{referrer: ref} = event) do
    {source, medium} = Analytics.Ingest.ReferrerClassifier.classify(ref)
    %{event | referrer_source: source, referrer_medium: medium}
  end

  defp classify_device("smartphone"), do: "Mobile"
  defp classify_device("tablet"), do: "Tablet"
  defp classify_device(_), do: "Desktop"
end
```

**Testing:**
- **Unit: Validator** — Valid event passes; event missing required fields (site_id, pathname, timestamp) is rejected; event with invalid event_type is rejected; oversized event (>10KB) is rejected
- **Unit: Hasher** — Same IP + UA + salt produces same visitor_id; different daily salt produces different visitor_id; IP is removed from output map; visitor_id fits in BIGINT range
- **Unit: Enricher** — Known IP resolves to correct country code; unknown IP produces empty country_code; Chrome UA string produces browser="Chrome", device_type="Desktop"; mobile UA produces device_type="Mobile"; Google referrer classified as source="Google", medium="search"
- **Integration: Pipeline** — Send 1,000 events via HTTP POST to `/api/event`; verify all 1,000 appear in the events table within 5 seconds; verify no IP addresses are stored; verify visitor_ids differ across daily salt rotations
- **Load: Throughput** — Send 10,000 events/second for 30 seconds; verify zero dropped events; verify p99 response latency < 50ms

---

### Task 1.5: Ingest HTTP Endpoint

**What:** Create the `/api/event` POST endpoint that accepts events from the tracking script and feeds them into the Broadway pipeline.

**Design:**

```elixir
# lib/analytics_web/controllers/ingest_controller.ex
defmodule AnalyticsWeb.IngestController do
  use AnalyticsWeb, :controller

  alias Analytics.Ingest.Pipeline

  @max_body_size 8_192  # 8KB max per event

  def create(conn, _params) do
    with {:ok, body, conn} <- Plug.Conn.read_body(conn, length: @max_body_size),
         {:ok, payload} <- Jason.decode(body),
         :ok <- validate_origin(conn, payload) do

      event = %{
        site_id: payload["d"],           # domain
        pathname: payload["p"],          # pathname
        event_name: payload["n"] || "",  # event name
        event_type: payload["t"] || "pageview",
        referrer: payload["r"] || "",
        screen_size: payload["s"] || "",
        timestamp: DateTime.utc_now(),
        ip: get_client_ip(conn),
        user_agent: get_req_header(conn, "user-agent") |> List.first() || "",
        language: get_req_header(conn, "accept-language") |> List.first() || "",
        hostname: payload["h"] || "",
        utm: extract_utm(payload),
        props: payload["props"] || %{}
      }

      Broadway.push_messages(Pipeline, [
        %Broadway.Message{
          data: event,
          acknowledger: {Broadway.NoopAcknowledger, nil, nil}
        }
      ])

      conn
      |> put_resp_header("access-control-allow-origin", "*")
      |> send_resp(202, "")
    else
      _ ->
        conn |> send_resp(400, "")
    end
  end

  # CORS preflight
  def options(conn, _params) do
    conn
    |> put_resp_header("access-control-allow-origin", "*")
    |> put_resp_header("access-control-allow-methods", "POST")
    |> put_resp_header("access-control-allow-headers", "content-type")
    |> send_resp(204, "")
  end

  defp get_client_ip(conn) do
    # Respect X-Forwarded-For for reverse proxy deployments
    case get_req_header(conn, "x-forwarded-for") do
      [forwarded | _] -> forwarded |> String.split(",") |> List.first() |> String.trim()
      [] -> conn.remote_ip |> :inet.ntoa() |> to_string()
    end
  end

  defp validate_origin(conn, %{"d" => domain}) do
    origin = get_req_header(conn, "origin") |> List.first() || ""
    if String.contains?(origin, domain), do: :ok, else: {:error, :invalid_origin}
  end

  defp extract_utm(payload) do
    %{
      "source" => payload["us"] || "",
      "medium" => payload["um"] || "",
      "campaign" => payload["uc"] || "",
      "content" => payload["ux"] || "",
      "term" => payload["ut"] || ""
    }
    |> Enum.reject(fn {_, v} -> v == "" end)
    |> Map.new()
  end
end
```

**Testing:**
- POST valid JSON to `/api/event` returns 202
- POST with missing `d` (domain) field returns 400
- POST with body > 8KB returns 400
- OPTIONS request returns CORS headers
- POST from mismatched origin is rejected
- POST with `X-Forwarded-For` header extracts correct client IP
- Verify the event appears in the database within 2 seconds of POST

---

### Task 1.6: Daily Salt Rotation

**What:** Implement a scheduled Oban job that rotates the `daily_salt` for every site at midnight UTC. This ensures visitor hashes cannot be correlated across days.

**Design:**

```elixir
# lib/analytics/ingest/salt_rotator.ex
defmodule Analytics.Ingest.SaltRotator do
  use Oban.Worker,
    queue: :maintenance,
    max_attempts: 3,
    unique: [period: :infinity, states: [:available, :scheduled, :executing]]

  import Ecto.Query
  alias Analytics.Repo

  @impl Oban.Worker
  def perform(%Oban.Job{}) do
    today = Date.utc_today()

    {count, _} =
      from(s in "sites",
        where: s.daily_salt_date < ^today
      )
      |> Repo.update_all(
        set: [
          daily_salt: fragment("encode(gen_random_bytes(32), 'hex')"),
          daily_salt_date: ^today
        ]
      )

    {:ok, %{rotated_sites: count}}
  end
end
```

```elixir
# config/config.exs (Oban configuration)
config :analytics, Oban,
  repo: Analytics.Repo,
  queues: [default: 10, maintenance: 2],
  plugins: [
    {Oban.Plugins.Cron, crontab: [
      {"0 0 * * *", Analytics.Ingest.SaltRotator}
    ]}
  ]
```

**Testing:**
- Create 3 sites with `daily_salt_date` = yesterday; run SaltRotator.perform/1; verify all 3 have new salts and today's date
- Create 1 site with `daily_salt_date` = today; run SaltRotator; verify it is NOT updated
- Verify that visitor hashes computed with old salt differ from hashes computed with new salt for the same IP + UA
- Verify the Oban cron schedule is `"0 0 * * *"` (midnight UTC)

---

## Phase 2 — Tracking Script & Data Collection

**Duration:** 2 weeks
**Goal:** A production-ready JavaScript tracking script under 2KB (minified + gzipped) that collects pageviews, handles SPA navigation, respects Do-Not-Track, and sends events to the ingest endpoint.

### Task 2.1: Core Tracking Script

**What:** Build the minimal tracking script that captures pageviews and sends them to the ingest API. Must be under 2KB minified+gzipped.

**Design:**

```typescript
// tracker/src/tracker.ts
(function() {
  'use strict';

  const scriptEl = document.currentScript as HTMLScriptElement;
  const domain = scriptEl.getAttribute('data-domain') || '';
  const apiHost = scriptEl.getAttribute('data-api') || scriptEl.src.replace(/\/js\/.*/, '');

  // Respect Do-Not-Track
  if (navigator.doNotTrack === '1' || (window as any).localStorage?.getItem('pa_ignore') === 'true') {
    return;
  }

  function getPath(): string {
    return location.pathname + location.search;
  }

  function getReferrer(): string {
    const ref = document.referrer;
    // Exclude self-referrals
    if (ref && new URL(ref).hostname === location.hostname) return '';
    return ref;
  }

  function getScreenSize(): string {
    const w = window.innerWidth;
    if (w < 576) return 'Mobile';
    if (w < 992) return 'Tablet';
    return 'Desktop';
  }

  function sendEvent(name: string, props?: Record<string, string | number>): void {
    const payload: Record<string, any> = {
      d: domain,
      p: getPath(),
      r: getReferrer(),
      s: getScreenSize(),
      h: location.hostname,
      t: name === 'pageview' ? 'pageview' : 'custom',
    };

    if (name !== 'pageview') payload.n = name;

    // Extract UTM parameters from URL
    const params = new URLSearchParams(location.search);
    if (params.get('utm_source')) payload.us = params.get('utm_source');
    if (params.get('utm_medium')) payload.um = params.get('utm_medium');
    if (params.get('utm_campaign')) payload.uc = params.get('utm_campaign');
    if (params.get('utm_content')) payload.ux = params.get('utm_content');
    if (params.get('utm_term')) payload.ut = params.get('utm_term');

    if (props) payload.props = props;

    // Use sendBeacon for reliability, fall back to fetch
    const url = apiHost + '/api/event';
    const body = JSON.stringify(payload);

    if (navigator.sendBeacon) {
      navigator.sendBeacon(url, body);
    } else {
      fetch(url, {
        method: 'POST',
        body,
        headers: { 'Content-Type': 'text/plain' },  // Avoid CORS preflight
        keepalive: true
      });
    }
  }

  // Track initial pageview
  sendEvent('pageview');

  // SPA support: track pushState/replaceState and popstate
  let lastPath = getPath();
  const originalPushState = history.pushState;
  const originalReplaceState = history.replaceState;

  function onUrlChange(): void {
    const currentPath = getPath();
    if (currentPath !== lastPath) {
      lastPath = currentPath;
      sendEvent('pageview');
    }
  }

  history.pushState = function(...args) {
    originalPushState.apply(this, args);
    onUrlChange();
  };

  history.replaceState = function(...args) {
    originalReplaceState.apply(this, args);
    onUrlChange();
  };

  window.addEventListener('popstate', onUrlChange);

  // Public API for custom events
  (window as any).pa = function(name: string, props?: Record<string, string | number>) {
    sendEvent(name, props);
  };
})();
```

```javascript
// tracker/rollup.config.js
import { terser } from 'rollup-plugin-terser';
import typescript from '@rollup/plugin-typescript';
import gzip from 'rollup-plugin-gzip';

export default {
  input: 'src/tracker.ts',
  output: {
    file: 'dist/pa.js',
    format: 'iife',
    sourcemap: false
  },
  plugins: [
    typescript({ tsconfig: './tsconfig.json' }),
    terser({
      compress: { passes: 3, pure_getters: true, unsafe_commas: true },
      mangle: { toplevel: true }
    }),
    gzip()
  ]
};
```

**Testing:**
- Built script is under 2KB minified+gzipped (check file size in CI)
- Unit tests (Vitest + jsdom): `sendEvent('pageview')` calls `navigator.sendBeacon` with correct JSON payload structure
- Unit tests: UTM parameters from `?utm_source=test&utm_medium=email` are extracted correctly
- Unit tests: Self-referral (same hostname) produces empty referrer
- Unit tests: `navigator.doNotTrack === '1'` prevents any event from being sent
- Unit tests: `history.pushState` triggers a new pageview with the updated pathname
- Unit tests: Calling `history.pushState` with the same path does NOT trigger a duplicate pageview
- Integration test: Load test page in Playwright, verify the POST to `/api/event` contains expected fields
- Integration test: SPA navigation (pushState) generates exactly one additional event per route change

---

### Task 2.2: Time-on-Page Measurement

**What:** Implement engagement-based time-on-page tracking that fires a "page leave" signal using `visibilitychange` and `pagehide` events. This avoids the bounce rate problem where single-page visits show 0 duration.

**Design:**

```typescript
// Addition to tracker/src/tracker.ts

let pageEntryTime = Date.now();
let totalEngagedTime = 0;
let lastVisibleTime = Date.now();
let isVisible = !document.hidden;

function onVisibilityChange(): void {
  if (document.hidden) {
    if (isVisible) {
      totalEngagedTime += Date.now() - lastVisibleTime;
      isVisible = false;
    }
  } else {
    lastVisibleTime = Date.now();
    isVisible = true;
  }
}

function onPageLeave(): void {
  if (isVisible) {
    totalEngagedTime += Date.now() - lastVisibleTime;
  }
  const duration = Math.round(totalEngagedTime / 1000); // seconds
  if (duration > 0) {
    const payload = JSON.stringify({
      d: domain,
      p: lastPath,
      t: 'pageleave',
      duration
    });
    navigator.sendBeacon?.(apiHost + '/api/event', payload);
  }
}

document.addEventListener('visibilitychange', onVisibilityChange);
window.addEventListener('pagehide', onPageLeave);
```

**Testing:**
- Simulate `visibilitychange` (document.hidden = true then false); verify `totalEngagedTime` accumulates correctly
- Simulate `pagehide`; verify sendBeacon is called with `t: 'pageleave'` and a non-zero `duration`
- If page is hidden for 5 seconds out of 10, `duration` should be approximately 5
- Zero-duration page leaves (immediate bounces) do NOT fire the leave event
- `pagehide` event fires even when `sendBeacon` is unavailable (graceful degradation)

---

### Task 2.3: Script Serving Endpoint

**What:** Create a Phoenix endpoint that serves the tracking script with aggressive caching headers and optional first-party proxying support.

**Design:**

```elixir
# lib/analytics_web/controllers/script_controller.ex
defmodule AnalyticsWeb.ScriptController do
  use AnalyticsWeb, :controller

  @script_path Application.app_dir(:analytics, "priv/static/js/pa.js")

  # Read at compile time and cache in module attribute
  @script_content File.read!(@script_path)
  @script_hash :crypto.hash(:sha256, @script_content) |> Base.encode16(case: :lower) |> binary_part(0, 8)

  def show(conn, _params) do
    conn
    |> put_resp_header("content-type", "application/javascript; charset=utf-8")
    |> put_resp_header("cache-control", "public, max-age=86400, s-maxage=604800")
    |> put_resp_header("etag", ~s("#{@script_hash}"))
    |> put_resp_header("x-content-type-options", "nosniff")
    |> put_resp_header("cross-origin-resource-policy", "cross-origin")
    |> send_resp(200, @script_content)
  end
end
```

**Testing:**
- GET `/js/pa.js` returns 200 with `content-type: application/javascript`
- Response includes `cache-control` with `max-age=86400`
- Response includes an `etag` header
- Conditional GET with matching `If-None-Match` returns 304
- Response body matches the built tracker script exactly

---

## Phase 3 — Dashboard API & Frontend

**Duration:** 4 weeks
**Goal:** A functional single-page analytics dashboard showing real-time and historical metrics with filtering by date range, page, source, country, device, and browser.

### Task 3.1: Query Engine — Core Stats

**What:** Build the query module that reads from the events table (and materialized views once created) to compute pageviews, unique visitors, bounce rate, visit duration, and top pages/sources/countries/devices.

**Design:**

```elixir
# lib/analytics/query/stats.ex
defmodule Analytics.Query.Stats do
  import Ecto.Query
  alias Analytics.Repo

  @type filter :: %{
    site_id: String.t(),
    date_from: Date.t(),
    date_to: Date.t(),
    pathname: String.t() | nil,
    country_code: String.t() | nil,
    referrer_source: String.t() | nil,
    device_type: String.t() | nil,
    browser: String.t() | nil
  }

  @doc "Returns aggregate stats for the given site and date range."
  def aggregate(filter) do
    base_query(filter)
    |> select([e], %{
      pageviews: count(e.id),
      visitors: count(e.visitor_id, :distinct),
      sessions: count(e.session_id, :distinct)
    })
    |> Repo.one()
  end

  @doc "Returns a time series of daily stats."
  def timeseries(filter) do
    base_query(filter)
    |> group_by([e], e.event_date)
    |> select([e], %{
      date: e.event_date,
      pageviews: count(e.id),
      visitors: count(e.visitor_id, :distinct)
    })
    |> order_by([e], asc: e.event_date)
    |> Repo.all()
  end

  @doc "Returns top N values for a given dimension."
  def breakdown(filter, dimension, opts \\ []) do
    limit = Keyword.get(opts, :limit, 10)

    base_query(filter)
    |> group_by([e], field(e, ^dimension))
    |> select([e], %{
      value: field(e, ^dimension),
      pageviews: count(e.id),
      visitors: count(e.visitor_id, :distinct)
    })
    |> order_by([e], desc: count(e.id))
    |> limit(^limit)
    |> Repo.all()
  end

  defp base_query(filter) do
    from(e in "events",
      where: e.site_id == ^filter.site_id,
      where: e.event_date >= ^filter.date_from,
      where: e.event_date <= ^filter.date_to,
      where: e.event_type == "pageview"
    )
    |> maybe_filter(:pathname, filter[:pathname])
    |> maybe_filter(:country_code, filter[:country_code])
    |> maybe_filter(:referrer_source, filter[:referrer_source])
    |> maybe_filter(:device_type, filter[:device_type])
    |> maybe_filter(:browser, filter[:browser])
  end

  defp maybe_filter(query, _field, nil), do: query
  defp maybe_filter(query, field, value) do
    where(query, [e], field(e, ^field) == ^value)
  end
end
```

**Testing:**
- Seed 5,000 events for a site across 30 days; `aggregate/1` returns correct pageview count, unique visitor count, and session count
- `timeseries/1` returns one row per day with correct counts
- `breakdown/2` for `:pathname` returns top 10 pages ordered by pageviews descending
- `breakdown/2` for `:country_code` returns correct country distribution
- Filtering by `pathname: "/blog"` restricts all results to that page
- Combined filters (country + device) return correct intersection
- Query with no matching events returns zeros, not errors

---

### Task 3.2: Materialized Views for Dashboard Performance

**What:** Create materialized views for daily and monthly pre-aggregated stats, and implement a periodic refresh mechanism.

**Design:**

```elixir
# priv/repo/migrations/005_create_materialized_views.exs
defmodule Analytics.Repo.Migrations.CreateMaterializedViews do
  use Ecto.Migration

  def up do
    execute """
    CREATE MATERIALIZED VIEW mv_stats_daily AS
    SELECT
      site_id,
      event_date AS day,
      pathname,
      referrer_source,
      country_code,
      device_type,
      browser,
      os,
      COUNT(*) AS pageviews,
      COUNT(DISTINCT visitor_id) AS visitors,
      COUNT(DISTINCT session_id) AS sessions
    FROM events
    WHERE event_type = 'pageview'
    GROUP BY site_id, event_date, pathname, referrer_source,
             country_code, device_type, browser, os;
    """

    execute """
    CREATE UNIQUE INDEX idx_mv_stats_daily
    ON mv_stats_daily(site_id, day, pathname, referrer_source,
                      country_code, device_type, browser, os);
    """

    execute """
    CREATE MATERIALIZED VIEW mv_stats_monthly AS
    SELECT
      site_id,
      date_trunc('month', day)::DATE AS month,
      pathname,
      referrer_source,
      country_code,
      SUM(pageviews) AS pageviews,
      SUM(visitors) AS visitors,
      SUM(sessions) AS sessions
    FROM mv_stats_daily
    GROUP BY site_id, month, pathname, referrer_source, country_code;
    """

    execute """
    CREATE UNIQUE INDEX idx_mv_stats_monthly
    ON mv_stats_monthly(site_id, month, pathname, referrer_source, country_code);
    """
  end

  def down do
    execute "DROP MATERIALIZED VIEW IF EXISTS mv_stats_monthly CASCADE;"
    execute "DROP MATERIALIZED VIEW IF EXISTS mv_stats_daily CASCADE;"
  end
end
```

```elixir
# lib/analytics/query/refresh_worker.ex
defmodule Analytics.Query.RefreshWorker do
  use Oban.Worker, queue: :maintenance, max_attempts: 3

  alias Analytics.Repo

  @impl Oban.Worker
  def perform(%Oban.Job{args: %{"view" => "daily"}}) do
    Repo.query!("REFRESH MATERIALIZED VIEW CONCURRENTLY mv_stats_daily")
    {:ok, :refreshed}
  end

  def perform(%Oban.Job{args: %{"view" => "monthly"}}) do
    Repo.query!("REFRESH MATERIALIZED VIEW CONCURRENTLY mv_stats_monthly")
    {:ok, :refreshed}
  end
end

# Oban cron entries (add to config):
# {"*/15 * * * *", Analytics.Query.RefreshWorker, args: %{"view" => "daily"}}
# {"0 1 * * *", Analytics.Query.RefreshWorker, args: %{"view" => "monthly"}}
```

**Testing:**
- Insert 10,000 events, refresh materialized view, query `mv_stats_daily` — results match raw events table
- Dashboard queries reading from `mv_stats_daily` return results in < 100ms for 30-day range with 1M events
- `REFRESH MATERIALIZED VIEW CONCURRENTLY` does not block concurrent reads
- Monthly view aggregates daily view correctly (spot-check 3 months)

---

### Task 3.3: Real-Time Visitor Count

**What:** Implement a live visitor counter using Redis HyperLogLog, showing the number of unique visitors on the site in the last 5 minutes.

**Design:**

```elixir
# lib/analytics/query/realtime.ex
defmodule Analytics.Query.Realtime do
  alias Analytics.Redis

  @window_seconds 300  # 5 minutes
  @bucket_seconds 60   # 1-minute buckets

  @doc "Record a visitor in the current real-time bucket."
  def record_visitor(site_id, visitor_id) do
    bucket = current_bucket()
    key = "rt:#{site_id}:#{bucket}"

    Redis.command(["PFADD", key, to_string(visitor_id)])
    Redis.command(["EXPIRE", key, @window_seconds + @bucket_seconds])
  end

  @doc "Count unique visitors in the last 5 minutes."
  def count_visitors(site_id) do
    buckets = for offset <- 0..div(@window_seconds, @bucket_seconds) do
      bucket = current_bucket() - offset
      "rt:#{site_id}:#{bucket}"
    end

    case Redis.command(["PFCOUNT" | buckets]) do
      {:ok, count} -> count
      _ -> 0
    end
  end

  defp current_bucket do
    div(System.system_time(:second), @bucket_seconds)
  end
end
```

**Testing:**
- Record 100 unique visitor IDs; `count_visitors/1` returns ~100 (HLL has ±2% error)
- Record the same visitor ID 50 times; count is 1
- After 6 minutes, old buckets expire and count drops
- Two different sites have independent counts
- Redis unavailability returns 0 (graceful degradation)

---

### Task 3.4: SvelteKit Dashboard — Layout & Core Components

**What:** Build the SvelteKit dashboard application shell with routing, a date picker, filter bar, and the main metrics display (pageviews, visitors, bounce rate, visit duration, current live visitors).

**Design:**

```svelte
<!-- dashboard/src/routes/[domain]/+page.svelte -->
<script lang="ts">
  import { page } from '$app/stores';
  import MetricCard from '$lib/components/MetricCard.svelte';
  import Chart from '$lib/components/Chart.svelte';
  import DataTable from '$lib/components/DataTable.svelte';
  import DatePicker from '$lib/components/DatePicker.svelte';
  import FilterBar from '$lib/components/FilterBar.svelte';
  import { fetchStats, fetchTimeseries, fetchBreakdown, fetchRealtime } from '$lib/api/client';

  let dateRange = { from: daysAgo(30), to: today() };
  let filters: Record<string, string> = {};
  let stats = fetchStats($page.params.domain, dateRange, filters);
  let timeseries = fetchTimeseries($page.params.domain, dateRange, filters);
  let topPages = fetchBreakdown($page.params.domain, 'pathname', dateRange, filters);
  let topSources = fetchBreakdown($page.params.domain, 'referrer_source', dateRange, filters);
  let topCountries = fetchBreakdown($page.params.domain, 'country_code', dateRange, filters);
  let topDevices = fetchBreakdown($page.params.domain, 'device_type', dateRange, filters);
  let liveVisitors = 0;

  // Poll live visitors every 30 seconds
  const realtimeInterval = setInterval(async () => {
    liveVisitors = await fetchRealtime($page.params.domain);
  }, 30_000);

  function onDateChange(e: CustomEvent) {
    dateRange = e.detail;
    refreshAll();
  }

  function onFilterChange(e: CustomEvent) {
    filters = e.detail;
    refreshAll();
  }

  function refreshAll() {
    stats = fetchStats($page.params.domain, dateRange, filters);
    timeseries = fetchTimeseries($page.params.domain, dateRange, filters);
    topPages = fetchBreakdown($page.params.domain, 'pathname', dateRange, filters);
    topSources = fetchBreakdown($page.params.domain, 'referrer_source', dateRange, filters);
    topCountries = fetchBreakdown($page.params.domain, 'country_code', dateRange, filters);
    topDevices = fetchBreakdown($page.params.domain, 'device_type', dateRange, filters);
  }
</script>

<div class="dashboard">
  <header>
    <h1>{$page.params.domain}</h1>
    <div class="controls">
      <span class="live-badge">{liveVisitors} current visitors</span>
      <DatePicker {dateRange} on:change={onDateChange} />
    </div>
  </header>

  <FilterBar {filters} on:change={onFilterChange} />

  <div class="metrics-row">
    {#await stats then s}
      <MetricCard label="Unique Visitors" value={s.visitors} />
      <MetricCard label="Total Pageviews" value={s.pageviews} />
      <MetricCard label="Bounce Rate" value={s.bounce_rate} format="percent" />
      <MetricCard label="Visit Duration" value={s.avg_duration} format="duration" />
    {/await}
  </div>

  {#await timeseries then ts}
    <Chart data={ts} xKey="date" yKey="visitors" />
  {/await}

  <div class="tables-grid">
    {#await topPages then pages}
      <DataTable title="Top Pages" data={pages} columns={['pathname', 'visitors', 'pageviews']} />
    {/await}
    {#await topSources then sources}
      <DataTable title="Sources" data={sources} columns={['referrer_source', 'visitors', 'pageviews']} />
    {/await}
    {#await topCountries then countries}
      <DataTable title="Countries" data={countries} columns={['country_code', 'visitors', 'pageviews']} />
    {/await}
    {#await topDevices then devices}
      <DataTable title="Devices" data={devices} columns={['device_type', 'visitors', 'pageviews']} />
    {/await}
  </div>
</div>
```

```svelte
<!-- dashboard/src/lib/components/MetricCard.svelte -->
<script lang="ts">
  export let label: string;
  export let value: number;
  export let format: 'number' | 'percent' | 'duration' = 'number';

  function formatValue(v: number, f: string): string {
    switch (f) {
      case 'percent': return `${(v * 100).toFixed(1)}%`;
      case 'duration': {
        const mins = Math.floor(v / 60);
        const secs = v % 60;
        return mins > 0 ? `${mins}m ${secs}s` : `${secs}s`;
      }
      default: return v.toLocaleString();
    }
  }
</script>

<div class="metric-card">
  <span class="label">{label}</span>
  <span class="value">{formatValue(value, format)}</span>
</div>
```

**Testing:**
- **Unit (Vitest):** MetricCard renders "1,234" for number format, "45.2%" for percent, "2m 30s" for duration
- **Unit:** DatePicker emits correct date range on selection
- **Unit:** FilterBar emits correct filter object when a country is selected
- **E2E (Playwright):** Load dashboard with seeded data; verify "Unique Visitors" card shows correct count; verify "Top Pages" table lists pages in descending order
- **E2E:** Change date range to "Last 7 days"; verify all metrics and tables update
- **E2E:** Click a country in the Countries table; verify FilterBar shows the active filter and all other tables update to reflect the filter
- **E2E:** Verify the live visitor badge shows a number and updates periodically
- **Visual regression:** Screenshot the dashboard and compare against baseline (Percy or Playwright screenshot assertions)

---

### Task 3.5: Dashboard API Endpoints

**What:** Create the JSON API endpoints that the SvelteKit dashboard calls for stats, timeseries, breakdown, and real-time data.

**Design:**

```elixir
# lib/analytics_web/controllers/api/stats_controller.ex
defmodule AnalyticsWeb.Api.StatsController do
  use AnalyticsWeb, :controller

  alias Analytics.Query.{Stats, Realtime}

  def aggregate(conn, %{"domain" => domain} = params) do
    filter = build_filter(domain, params)
    stats = Stats.aggregate(filter)
    json(conn, stats)
  end

  def timeseries(conn, %{"domain" => domain} = params) do
    filter = build_filter(domain, params)
    data = Stats.timeseries(filter)
    json(conn, %{results: data})
  end

  def breakdown(conn, %{"domain" => domain, "property" => property} = params) do
    filter = build_filter(domain, params)
    dimension = String.to_existing_atom(property)
    limit = Map.get(params, "limit", "10") |> String.to_integer()
    data = Stats.breakdown(filter, dimension, limit: limit)
    json(conn, %{results: data})
  end

  def realtime(conn, %{"domain" => domain}) do
    site = Analytics.Sites.get_by_domain!(domain)
    count = Realtime.count_visitors(site.id)
    json(conn, %{visitors: count})
  end

  defp build_filter(domain, params) do
    site = Analytics.Sites.get_by_domain!(domain)
    %{
      site_id: site.id,
      date_from: parse_date(params["date_from"], Date.shift(Date.utc_today(), day: -30)),
      date_to: parse_date(params["date_to"], Date.utc_today()),
      pathname: params["pathname"],
      country_code: params["country"],
      referrer_source: params["source"],
      device_type: params["device"],
      browser: params["browser"]
    }
  end

  defp parse_date(nil, default), do: default
  defp parse_date(str, _default), do: Date.from_iso8601!(str)
end
```

**Testing:**
- GET `/api/v1/stats/aggregate?domain=example.com` returns `{pageviews, visitors, sessions}`
- GET `/api/v1/stats/timeseries?domain=example.com&date_from=2026-05-01&date_to=2026-05-25` returns array with one entry per day
- GET `/api/v1/stats/breakdown?domain=example.com&property=pathname` returns top 10 pages
- GET `/api/v1/stats/breakdown?domain=example.com&property=country_code&limit=5` returns exactly 5 results
- GET `/api/v1/stats/realtime?domain=example.com` returns `{visitors: N}`
- Invalid domain returns 404
- Missing required params return 400 with error message

---

## Phase 4 — Authentication, Multi-Tenancy & Billing

**Duration:** 3 weeks
**Goal:** Secure the dashboard with email/password authentication, implement tenant isolation, team member invitations, and Stripe billing integration.

### Task 4.1: Authentication System

**What:** Implement email/password registration, login, session management, and password reset using Phoenix's built-in auth generator patterns (phx.gen.auth equivalent) with bcrypt hashing.

**Design:**

```elixir
# lib/analytics/accounts/accounts.ex
defmodule Analytics.Accounts do
  alias Analytics.Repo
  alias Analytics.Accounts.{Tenant, TenantToken}

  def register_tenant(attrs) do
    %Tenant{}
    |> Tenant.registration_changeset(attrs)
    |> Repo.insert()
  end

  def authenticate_tenant(email, password) do
    tenant = Repo.get_by(Tenant, email: email)

    if tenant && Bcrypt.verify_pass(password, tenant.password_hash) do
      {:ok, tenant}
    else
      Bcrypt.no_user_verify()
      {:error, :invalid_credentials}
    end
  end

  def generate_session_token(tenant) do
    {token, tenant_token} = TenantToken.build_session_token(tenant)
    Repo.insert!(tenant_token)
    token
  end

  def get_tenant_by_session_token(token) do
    TenantToken.verify_session_token_query(token)
    |> Repo.one()
  end

  def delete_session_token(token) do
    TenantToken.token_and_context_query(token, "session")
    |> Repo.delete_all()
    :ok
  end
end
```

```elixir
# lib/analytics_web/plugs/auth.ex
defmodule AnalyticsWeb.Plugs.Auth do
  import Plug.Conn
  import Phoenix.Controller

  def fetch_current_tenant(conn, _opts) do
    {tenant_token, conn} = ensure_tenant_token(conn)
    tenant = tenant_token && Analytics.Accounts.get_tenant_by_session_token(tenant_token)
    assign(conn, :current_tenant, tenant)
  end

  def require_authenticated_tenant(conn, _opts) do
    if conn.assigns[:current_tenant] do
      conn
    else
      conn
      |> put_flash(:error, "You must log in to access this page.")
      |> redirect(to: "/login")
      |> halt()
    end
  end

  defp ensure_tenant_token(conn) do
    if token = get_session(conn, :tenant_token) do
      {token, conn}
    else
      {nil, conn}
    end
  end
end
```

**Testing:**
- Register with valid email/password succeeds; password is hashed (not stored in plaintext)
- Register with duplicate email fails with changeset error
- Login with correct credentials returns session token
- Login with incorrect password fails
- Accessing `/dashboard` without session redirects to `/login`
- Session token expires after 60 days
- Logging out invalidates the session token

---

### Task 4.2: Tenant Isolation

**What:** Ensure every database query is scoped to the current tenant's sites. No tenant can access another tenant's data.

**Design:**

```elixir
# lib/analytics/sites/sites.ex
defmodule Analytics.Sites do
  import Ecto.Query
  alias Analytics.Repo
  alias Analytics.Sites.Site

  def list_sites(tenant_id) do
    from(s in Site, where: s.tenant_id == ^tenant_id, order_by: [asc: s.domain])
    |> Repo.all()
  end

  def get_site!(tenant_id, site_id) do
    Repo.get_by!(Site, id: site_id, tenant_id: tenant_id)
  end

  def get_by_domain!(domain) do
    Repo.get_by!(Site, domain: domain)
  end

  def create_site(tenant_id, attrs) do
    %Site{tenant_id: tenant_id}
    |> Site.changeset(attrs)
    |> Repo.insert()
  end

  def authorize_site_access(tenant_id, site_id) do
    case Repo.get_by(Site, id: site_id, tenant_id: tenant_id) do
      nil -> {:error, :not_found}
      site -> {:ok, site}
    end
  end
end
```

**Testing:**
- Tenant A creates site "a.com"; Tenant B cannot access "a.com" stats (returns 404)
- `list_sites/1` for Tenant A returns only Tenant A's sites
- `get_site!/2` with wrong tenant_id raises Ecto.NoResultsError
- API endpoint for stats verifies the requesting tenant owns the site before returning data
- SQL injection via domain parameter does not bypass tenant isolation

---

### Task 4.3: Stripe Billing Integration

**What:** Integrate Stripe for subscription management with plan tiers (free, starter, business, enterprise) and usage-based metering on monthly events.

**Design:**

```elixir
# lib/analytics/billing/billing.ex
defmodule Analytics.Billing do
  alias Analytics.Repo
  alias Analytics.Accounts.Tenant

  @plans %{
    "free" => %{max_events: 10_000, price_id: nil},
    "starter" => %{max_events: 100_000, price_id: "price_starter_monthly"},
    "business" => %{max_events: 1_000_000, price_id: "price_business_monthly"},
    "enterprise" => %{max_events: 10_000_000, price_id: "price_enterprise_monthly"}
  }

  def create_checkout_session(tenant, plan) do
    %{price_id: price_id} = Map.fetch!(@plans, plan)

    Stripe.Checkout.Session.create(%{
      customer: tenant.stripe_customer_id,
      mode: "subscription",
      line_items: [%{price: price_id, quantity: 1}],
      success_url: "#{base_url()}/settings/billing?success=true",
      cancel_url: "#{base_url()}/settings/billing?canceled=true"
    })
  end

  def handle_webhook(%{"type" => "checkout.session.completed"} = event) do
    customer_id = event["data"]["object"]["customer"]
    subscription_id = event["data"]["object"]["subscription"]

    tenant = Repo.get_by!(Tenant, stripe_customer_id: customer_id)
    plan = determine_plan_from_subscription(subscription_id)

    tenant
    |> Ecto.Changeset.change(%{plan: plan, max_events_per_month: @plans[plan].max_events})
    |> Repo.update!()
  end

  def check_usage_limit(site_id) do
    tenant = get_tenant_for_site(site_id)
    current_month_events = count_events_this_month(tenant.id)

    if current_month_events >= tenant.max_events_per_month do
      {:error, :limit_exceeded}
    else
      :ok
    end
  end
end
```

**Testing:**
- Creating a checkout session returns a valid Stripe URL (use Stripe test mode)
- Webhook `checkout.session.completed` updates tenant's plan and max_events
- Webhook `customer.subscription.deleted` downgrades tenant to free plan
- `check_usage_limit/1` returns `:ok` when under limit, `{:error, :limit_exceeded}` when over
- Events are still accepted when over limit (soft limit with warning), not hard-blocked
- Invalid webhook signature is rejected with 401

---

### Task 4.4: Team Member Invitations

**What:** Allow tenant owners to invite team members by email with role-based access (viewer, editor, admin).

**Design:**

```elixir
# lib/analytics/accounts/team.ex
defmodule Analytics.Accounts.Team do
  import Ecto.Query
  alias Analytics.Repo
  alias Analytics.Accounts.TeamMember

  def invite_member(tenant_id, email, role) do
    %TeamMember{tenant_id: tenant_id, email: email, role: role}
    |> TeamMember.changeset(%{})
    |> Repo.insert()
    |> case do
      {:ok, member} ->
        Analytics.Emails.send_invitation(member)
        {:ok, member}
      error -> error
    end
  end

  def accept_invitation(tenant_id, email) do
    from(tm in TeamMember,
      where: tm.tenant_id == ^tenant_id and tm.email == ^email and is_nil(tm.accepted_at)
    )
    |> Repo.update_all(set: [accepted_at: DateTime.utc_now()])
  end

  def list_members(tenant_id) do
    from(tm in TeamMember, where: tm.tenant_id == ^tenant_id)
    |> Repo.all()
  end

  def remove_member(tenant_id, member_id) do
    from(tm in TeamMember, where: tm.tenant_id == ^tenant_id and tm.id == ^member_id)
    |> Repo.delete_all()
  end
end
```

**Testing:**
- Inviting a new email creates a TeamMember with `accepted_at: nil`
- Inviting the same email twice for the same tenant fails (unique constraint)
- Accepting an invitation sets `accepted_at` to the current time
- A viewer-role member can access dashboard stats but cannot modify site settings
- An admin-role member can invite other members
- Removing a member prevents further access

---

## Phase 5 — Goals, Custom Events & Revenue Tracking

**Duration:** 2 weeks
**Goal:** Users can define goals (pageview-based and event-based), track custom events with arbitrary properties, and measure revenue attribution.

### Task 5.1: Goal Configuration CRUD

**What:** Implement goal creation, listing, updating, and deletion in the site settings UI and API.

**Design:**

```elixir
# lib/analytics/goals/goals.ex
defmodule Analytics.Goals do
  import Ecto.Query
  alias Analytics.Repo
  alias Analytics.Goals.Goal

  def create_goal(site_id, attrs) do
    %Goal{site_id: site_id}
    |> Goal.changeset(attrs)
    |> Repo.insert()
  end

  def list_goals(site_id) do
    from(g in Goal, where: g.site_id == ^site_id, order_by: [asc: g.name])
    |> Repo.all()
  end

  def delete_goal(site_id, goal_id) do
    from(g in Goal, where: g.site_id == ^site_id and g.id == ^goal_id)
    |> Repo.delete_all()
  end

  def check_goal_conversions(site_id, goal_id, date_range) do
    goal = Repo.get_by!(Goal, id: goal_id, site_id: site_id)

    query = case goal.goal_type do
      "pageview" ->
        from(e in "events",
          where: e.site_id == ^site_id,
          where: e.event_type == "pageview",
          where: e.event_date >= ^date_range.from,
          where: e.event_date <= ^date_range.to,
          where: like(e.pathname, ^goal_to_like_pattern(goal.page_path)),
          select: %{
            conversions: count(e.id),
            unique_conversions: count(e.visitor_id, :distinct)
          }
        )
      "event" ->
        from(e in "events",
          where: e.site_id == ^site_id,
          where: e.event_type == "custom",
          where: e.event_name == ^goal.event_name,
          where: e.event_date >= ^date_range.from,
          where: e.event_date <= ^date_range.to,
          select: %{
            conversions: count(e.id),
            unique_conversions: count(e.visitor_id, :distinct)
          }
        )
    end

    Repo.one(query)
  end
end
```

**Testing:**
- Create a pageview goal with `page_path: "/signup"`; verify it is stored correctly
- Create an event goal with `event_name: "purchase"`; verify it is stored correctly
- Attempting to create a pageview goal without `page_path` fails validation
- List goals returns only goals for the specified site
- Delete goal removes it and does not affect events data
- `check_goal_conversions/3` for a pageview goal counts matching pageviews correctly
- `check_goal_conversions/3` for an event goal counts matching custom events correctly
- Wildcard page path `/blog/*` matches `/blog/post-1` and `/blog/post-2`

---

### Task 5.2: Custom Event Properties & Revenue

**What:** Extend the ingest pipeline and query engine to support custom event properties (stored in JSONB `props` column) and revenue tracking.

**Design:**

```elixir
# lib/analytics/query/custom_events.ex
defmodule Analytics.Query.CustomEvents do
  import Ecto.Query
  alias Analytics.Repo

  def breakdown_by_event(site_id, date_range) do
    from(e in "events",
      where: e.site_id == ^site_id,
      where: e.event_type == "custom",
      where: e.event_date >= ^date_range.from,
      where: e.event_date <= ^date_range.to,
      group_by: e.event_name,
      select: %{
        event_name: e.event_name,
        count: count(e.id),
        unique_visitors: count(e.visitor_id, :distinct)
      },
      order_by: [desc: count(e.id)]
    )
    |> Repo.all()
  end

  def breakdown_by_property(site_id, event_name, property_key, date_range) do
    from(e in "events",
      where: e.site_id == ^site_id,
      where: e.event_type == "custom",
      where: e.event_name == ^event_name,
      where: e.event_date >= ^date_range.from,
      where: e.event_date <= ^date_range.to,
      where: fragment("props ? ?", ^property_key),
      group_by: fragment("props->>?", ^property_key),
      select: %{
        property_value: fragment("props->>?", ^property_key),
        count: count(e.id),
        unique_visitors: count(e.visitor_id, :distinct)
      },
      order_by: [desc: count(e.id)]
    )
    |> Repo.all()
  end

  def revenue_by_source(site_id, event_name, date_range) do
    from(e in "events",
      where: e.site_id == ^site_id,
      where: e.event_type == "custom",
      where: e.event_name == ^event_name,
      where: e.event_date >= ^date_range.from,
      where: e.event_date <= ^date_range.to,
      where: fragment("props ? 'revenue'"),
      group_by: e.referrer_source,
      select: %{
        source: e.referrer_source,
        total_revenue: fragment("SUM((props->>'revenue')::numeric)"),
        conversions: count(e.id)
      },
      order_by: [desc: fragment("SUM((props->>'revenue')::numeric)")]
    )
    |> Repo.all()
  end
end
```

**Testing:**
- Send custom event `pa('signup', {plan: 'business'})` from tracker; verify event appears with `event_name: "signup"` and `props: {"plan": "business"}`
- `breakdown_by_event/2` returns correct counts grouped by event name
- `breakdown_by_property/4` for "signup" event grouped by "plan" property returns correct counts per plan
- `revenue_by_source/3` for "purchase" event with `{revenue: 49.99}` returns correct sum grouped by referrer source
- Props with nested objects are flattened correctly
- Events without the queried property key are excluded from property breakdown

---

## Phase 6 — Server-Side Tracking & Ad-Block Resilience

**Duration:** 2 weeks
**Goal:** A server-side SDK (starting with Node.js and Go) and a first-party reverse proxy configuration that serves the tracking script from the customer's own domain, bypassing ad blockers.

### Task 6.1: Server-Side Tracking API

**What:** Create an authenticated server-side event ingestion endpoint that accepts events from backend SDKs, bypassing client-side ad blockers entirely.

**Design:**

```elixir
# lib/analytics_web/controllers/api/server_ingest_controller.ex
defmodule AnalyticsWeb.Api.ServerIngestController do
  use AnalyticsWeb, :controller

  alias Analytics.Ingest.Pipeline

  def create(conn, _params) do
    with {:ok, api_key} <- extract_api_key(conn),
         {:ok, tenant} <- Analytics.Accounts.verify_api_key(api_key),
         {:ok, body, conn} <- Plug.Conn.read_body(conn),
         {:ok, payload} <- Jason.decode(body),
         {:ok, site} <- authorize_site(tenant, payload["domain"]) do

      event = %{
        site_id: site.id,
        pathname: payload["pathname"],
        event_name: payload["event_name"] || "",
        event_type: payload["event_type"] || "pageview",
        referrer: payload["referrer"] || "",
        ip: payload["ip"] || get_client_ip(conn),  # Server provides the end-user IP
        user_agent: payload["user_agent"] || "",
        language: payload["language"] || "",
        hostname: payload["hostname"] || "",
        timestamp: parse_timestamp(payload["timestamp"]),
        utm: payload["utm"] || %{},
        props: payload["props"] || %{}
      }

      Broadway.push_messages(Pipeline, [
        %Broadway.Message{
          data: event,
          acknowledger: {Broadway.NoopAcknowledger, nil, nil}
        }
      ])

      json(conn, %{status: "accepted"})
    else
      {:error, :unauthorized} -> conn |> send_resp(401, "") |> halt()
      {:error, :not_found} -> conn |> send_resp(404, "") |> halt()
      _ -> conn |> send_resp(400, "") |> halt()
    end
  end

  defp extract_api_key(conn) do
    case get_req_header(conn, "authorization") do
      ["Bearer " <> key] -> {:ok, key}
      _ -> {:error, :unauthorized}
    end
  end
end
```

**Testing:**
- POST to `/api/v1/event` with valid Bearer token and correct payload returns 200
- POST without Bearer token returns 401
- POST with invalid API key returns 401
- POST with API key belonging to a different tenant than the site returns 404
- Server-sent events appear in the events table with correct geo enrichment from the provided IP
- Events with `event_type: "custom"` and properties are stored correctly

---

### Task 6.2: First-Party Proxy Documentation & Configuration

**What:** Document and implement support for customers to proxy the tracking script and ingest endpoint through their own domain (e.g., `example.com/pa/js/script.js` and `example.com/pa/api/event`), which is the primary mechanism for bypassing ad blockers.

**Design:**

```elixir
# lib/analytics_web/plugs/proxy_support.ex
defmodule AnalyticsWeb.Plugs.ProxySupport do
  @moduledoc """
  Handles requests arriving via customer first-party proxies.
  
  When a customer proxies through their own domain:
    example.com/pa/js/script.js  ->  analytics.example.com/js/pa.js
    example.com/pa/api/event     ->  analytics.example.com/api/event
  
  This plug extracts the real client IP from proxy headers and
  validates the request against the site's allowed_hostnames setting.
  """

  def init(opts), do: opts

  def call(conn, _opts) do
    conn
    |> extract_real_ip()
    |> validate_proxy_origin()
  end

  defp extract_real_ip(conn) do
    real_ip = case Plug.Conn.get_req_header(conn, "x-forwarded-for") do
      [ip_list | _] -> ip_list |> String.split(",") |> List.first() |> String.trim()
      _ -> conn.remote_ip |> :inet.ntoa() |> to_string()
    end
    Plug.Conn.assign(conn, :real_client_ip, real_ip)
  end
end
```

Nginx proxy configuration example (for documentation):
```nginx
# Customer's Nginx config to proxy analytics through their domain
location /pa/js/ {
    proxy_pass https://analytics.yourdomain.com/js/;
    proxy_set_header Host analytics.yourdomain.com;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_ssl_server_name on;
}

location /pa/api/ {
    proxy_pass https://analytics.yourdomain.com/api/;
    proxy_set_header Host analytics.yourdomain.com;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_ssl_server_name on;
}
```

**Testing:**
- Request via proxy with `X-Forwarded-For` header extracts correct client IP
- Tracking script served through proxy path works identically to direct access
- Events sent through proxy path are ingested correctly
- Country resolution uses the end-user IP from `X-Forwarded-For`, not the proxy IP
- Document: Nginx, Caddy, and Cloudflare Workers proxy configurations

---

## Phase 7 — Funnel, Cohort & Retention Analysis

**Duration:** 3 weeks
**Goal:** Multi-step funnel visualization, cohort-based retention tables, and session-level analytics for deeper product insights.

### Task 7.1: Sessions Table & Background Worker

**What:** Create the sessions summary table and a background worker that closes sessions after 30 minutes of inactivity, computing entry/exit pages, pageview counts, and bounce status.

**Design:**

```elixir
# lib/analytics/sessions/session_closer.ex
defmodule Analytics.Sessions.SessionCloser do
  use Oban.Worker, queue: :default, max_attempts: 3

  import Ecto.Query
  alias Analytics.Repo

  @session_timeout_minutes 30

  @impl Oban.Worker
  def perform(%Oban.Job{}) do
    cutoff = DateTime.add(DateTime.utc_now(), -@session_timeout_minutes, :minute)

    # Find sessions that have not received new events since the cutoff
    open_sessions = from(e in "events",
      where: e.event_type == "pageview",
      group_by: [e.site_id, e.session_id, e.visitor_id],
      having: max(e.timestamp) < ^cutoff,
      select: %{
        site_id: e.site_id,
        session_id: e.session_id,
        visitor_id: e.visitor_id,
        started_at: min(e.timestamp),
        ended_at: max(e.timestamp),
        pageviews: count(e.id),
        entry_page: fragment("(array_agg(? ORDER BY ? ASC))[1]", e.pathname, e.timestamp),
        exit_page: fragment("(array_agg(? ORDER BY ? DESC))[1]", e.pathname, e.timestamp),
        referrer_source: fragment("(array_agg(? ORDER BY ? ASC))[1]", e.referrer_source, e.timestamp),
        country_code: fragment("(array_agg(? ORDER BY ? ASC))[1]", e.country_code, e.timestamp),
        device_type: fragment("(array_agg(? ORDER BY ? ASC))[1]", e.device_type, e.timestamp)
      }
    )
    |> Repo.all()

    for session <- open_sessions do
      Repo.insert!(%Analytics.Sessions.Session{
        id: session.session_id,
        site_id: session.site_id,
        visitor_id: session.visitor_id,
        started_at: session.started_at,
        ended_at: session.ended_at,
        pageviews: session.pageviews,
        entry_page: session.entry_page,
        exit_page: session.exit_page,
        referrer_source: session.referrer_source || "",
        country_code: session.country_code || "",
        device_type: session.device_type || "",
        session_date: DateTime.to_date(session.started_at)
      }, on_conflict: :replace_all, conflict_target: [:session_date, :id, :site_id])
    end

    {:ok, %{closed_sessions: length(open_sessions)}}
  end
end

# Oban cron: {"*/5 * * * *", Analytics.Sessions.SessionCloser}
```

**Testing:**
- Insert 10 events for a session spanning 5 minutes; run SessionCloser after 30-min timeout; verify session row has correct entry_page, exit_page, and pageviews=10
- Insert 1 event; run SessionCloser; verify `is_bounce: true` and `duration_seconds: 0`
- Insert events for 3 different sessions; verify 3 session rows are created
- Verify sessions from 25 minutes ago are NOT closed (still within timeout)
- Verify duplicate session closing is handled via `on_conflict: :replace_all`

---

### Task 7.2: Funnel Analysis

**What:** Implement multi-step funnel tracking that shows how many visitors progress through a defined sequence of goals (e.g., Landing Page -> Signup Page -> Payment Page -> Confirmation).

**Design:**

```elixir
# lib/analytics/query/funnel.ex
defmodule Analytics.Query.Funnel do
  import Ecto.Query
  alias Analytics.Repo

  def calculate(site_id, funnel_id, date_range) do
    funnel = Analytics.Goals.get_funnel!(site_id, funnel_id)
    steps = Analytics.Goals.list_funnel_steps(funnel.id)

    # Build the funnel query using window functions
    # Each step checks if the visitor performed the action AFTER the previous step
    step_subqueries = Enum.map(steps, fn step ->
      goal = Analytics.Goals.get_goal!(step.goal_id)
      build_step_query(site_id, goal, date_range)
    end)

    # Sequential funnel: visitors must complete step N before step N+1
    result = compute_sequential_funnel(site_id, step_subqueries, date_range)

    Enum.zip(steps, result)
    |> Enum.map(fn {step, count} ->
      goal = Analytics.Goals.get_goal!(step.goal_id)
      %{
        step: step.step_order,
        name: goal.name || goal.event_name || goal.page_path,
        visitors: count,
        conversion_rate: if(List.first(result) > 0,
          do: Float.round(count / List.first(result) * 100, 1),
          else: 0.0)
      }
    end)
  end

  defp build_step_query(site_id, %{goal_type: "pageview", page_path: path}, date_range) do
    from(e in "events",
      where: e.site_id == ^site_id,
      where: e.event_type == "pageview",
      where: like(e.pathname, ^goal_to_like_pattern(path)),
      where: e.event_date >= ^date_range.from,
      where: e.event_date <= ^date_range.to,
      select: %{visitor_id: e.visitor_id, timestamp: e.timestamp}
    )
  end

  defp build_step_query(site_id, %{goal_type: "event", event_name: name}, date_range) do
    from(e in "events",
      where: e.site_id == ^site_id,
      where: e.event_type == "custom",
      where: e.event_name == ^name,
      where: e.event_date >= ^date_range.from,
      where: e.event_date <= ^date_range.to,
      select: %{visitor_id: e.visitor_id, timestamp: e.timestamp}
    )
  end

  defp compute_sequential_funnel(site_id, step_queries, _date_range) do
    # Uses a CTE chain where each step requires the visitor to have
    # completed the previous step with a later timestamp
    # Returns [step1_count, step2_count, ..., stepN_count]
    # Implementation uses raw SQL with CTEs for clarity and performance
    # ...
  end
end
```

**Testing:**
- Create 3-step funnel (Home -> Signup -> Payment); seed 100 visitors where 80 reach signup, 50 reach payment
- Funnel calculation returns `[100, 80, 50]` with correct conversion rates (100%, 80%, 50%)
- Visitors who reach step 3 without step 2 are NOT counted at step 3 (sequential requirement)
- Empty funnel (no matching events) returns zeros
- Funnel with date range filtering correctly excludes out-of-range events
- UI displays funnel as a visual bar chart with drop-off percentages between steps

---

### Task 7.3: Cohort Retention Analysis

**What:** Build a retention analysis table that shows what percentage of visitors from each weekly/monthly cohort return in subsequent periods.

**Design:**

```elixir
# lib/analytics/query/retention.ex
defmodule Analytics.Query.Retention do
  import Ecto.Query
  alias Analytics.Repo

  def cohort_retention(site_id, opts \\ []) do
    period = Keyword.get(opts, :period, :weekly)
    num_periods = Keyword.get(opts, :periods, 8)
    date_from = Keyword.get(opts, :date_from, Date.shift(Date.utc_today(), week: -num_periods))

    # Step 1: Assign each visitor to their first-visit cohort
    cohort_query = from(e in "events",
      where: e.site_id == ^site_id,
      where: e.event_type == "pageview",
      where: e.event_date >= ^date_from,
      group_by: e.visitor_id,
      select: %{
        visitor_id: e.visitor_id,
        cohort_date: fragment(
          "date_trunc(?, MIN(?)::date)::date",
          ^to_string(period),
          e.event_date
        )
      }
    )

    # Step 2: For each cohort, count how many visitors returned in period N
    retention_query = from(c in subquery(cohort_query),
      join: e in "events",
        on: e.visitor_id == c.visitor_id and e.site_id == ^site_id,
      where: e.event_type == "pageview",
      group_by: [c.cohort_date, fragment("date_trunc(?, ?::date)::date", ^to_string(period), e.event_date)],
      select: %{
        cohort_date: c.cohort_date,
        activity_date: fragment("date_trunc(?, ?::date)::date", ^to_string(period), e.event_date),
        visitors: count(c.visitor_id, :distinct)
      }
    )

    Repo.all(retention_query)
    |> build_retention_matrix(num_periods)
  end

  defp build_retention_matrix(rows, num_periods) do
    # Transform raw query results into a matrix:
    # [{cohort_date, cohort_size, [period_0_pct, period_1_pct, ...]}]
    # ...
  end
end
```

**Testing:**
- Seed visitors across 4 weekly cohorts with known return patterns; verify retention matrix matches expected percentages
- Cohort of 50 visitors where 30 return in week 1 shows 60% retention for period 1
- Visitors appearing in multiple periods are counted in each period they visit
- Monthly period grouping produces correct month boundaries
- Empty cohort (no visitors in a period) shows 0% retention, not errors

---

## Phase 8 — Multi-Site Dashboard, Shared Links & REST API

**Duration:** 2 weeks
**Goal:** Agencies and multi-property teams can view consolidated stats across sites, share public dashboard links, and access all data programmatically via REST API.

### Task 8.1: Multi-Site Consolidated Dashboard

**What:** Build an "All Sites" view that shows aggregate metrics across all sites owned by a tenant, with drill-down to individual sites.

**Design:**

```elixir
# lib/analytics/query/multi_site.ex
defmodule Analytics.Query.MultiSite do
  import Ecto.Query
  alias Analytics.Repo

  def aggregate_all_sites(tenant_id, date_range) do
    site_ids = Analytics.Sites.list_sites(tenant_id) |> Enum.map(& &1.id)

    from(e in "events",
      where: e.site_id in ^site_ids,
      where: e.event_type == "pageview",
      where: e.event_date >= ^date_range.from,
      where: e.event_date <= ^date_range.to,
      group_by: e.site_id,
      select: %{
        site_id: e.site_id,
        pageviews: count(e.id),
        visitors: count(e.visitor_id, :distinct)
      },
      order_by: [desc: count(e.id)]
    )
    |> Repo.all()
    |> enrich_with_domain_names(tenant_id)
  end
end
```

**Testing:**
- Tenant with 3 sites sees aggregate stats for all 3 on the "All Sites" page
- Each site's individual stats sum to the correct total
- Clicking a site drills down to that site's full dashboard
- A tenant with 0 sites sees an empty state prompting site creation
- Sites from other tenants are never included

---

### Task 8.2: Shared Links

**What:** Allow site owners to create shareable dashboard links (optionally password-protected) that provide read-only access to a site's analytics without requiring login.

**Design:**

```elixir
# lib/analytics/sites/shared_links.ex
defmodule Analytics.Sites.SharedLinks do
  alias Analytics.Repo
  alias Analytics.Sites.SharedLink

  def create(site_id, opts \\ []) do
    slug = generate_slug()
    password_hash = case Keyword.get(opts, :password) do
      nil -> nil
      pw -> Bcrypt.hash_pwd_salt(pw)
    end

    %SharedLink{site_id: site_id, slug: slug, password_hash: password_hash}
    |> Repo.insert()
  end

  def get_by_slug(slug) do
    Repo.get_by(SharedLink, slug: slug)
  end

  def verify_password(%SharedLink{password_hash: nil}, _password), do: :ok
  def verify_password(%SharedLink{password_hash: hash}, password) do
    if Bcrypt.verify_pass(password, hash) do
      :ok
    else
      {:error, :invalid_password}
    end
  end

  defp generate_slug do
    :crypto.strong_rand_bytes(16) |> Base.url_encode64(padding: false)
  end
end
```

**Testing:**
- Creating a shared link generates a unique slug
- Accessing `/share/{slug}` shows the dashboard without login
- Password-protected shared link prompts for password
- Correct password grants access; incorrect password is rejected
- Shared link shows the same data as the authenticated dashboard (read-only)
- Deleting a shared link makes the slug return 404

---

### Task 8.3: REST API v1

**What:** Expose a comprehensive REST API for programmatic access to all analytics data, authenticated via API keys with scope-based permissions.

**Design:**

```
API Endpoints:

GET  /api/v1/sites                              # List sites
POST /api/v1/sites                              # Create site
GET  /api/v1/stats/aggregate                    # Aggregate stats
GET  /api/v1/stats/timeseries                   # Time series
GET  /api/v1/stats/breakdown                    # Dimension breakdown
GET  /api/v1/stats/realtime                     # Live visitors
GET  /api/v1/goals                              # List goals
POST /api/v1/goals                              # Create goal
GET  /api/v1/funnels/:id                        # Funnel analysis
GET  /api/v1/retention                          # Retention cohorts
POST /api/v1/events                             # Server-side event ingestion

Authentication: Bearer token (API key)
Rate limiting: 600 requests/minute per API key (Redis-based)
Response format: JSON
Pagination: cursor-based for list endpoints
```

```elixir
# lib/analytics_web/plugs/api_auth.ex
defmodule AnalyticsWeb.Plugs.ApiAuth do
  import Plug.Conn

  def init(opts), do: opts

  def call(conn, _opts) do
    with ["Bearer " <> key] <- get_req_header(conn, "authorization"),
         {:ok, tenant} <- Analytics.Accounts.verify_api_key(key) do
      assign(conn, :current_tenant, tenant)
    else
      _ ->
        conn
        |> put_resp_content_type("application/json")
        |> send_resp(401, Jason.encode!(%{error: "Invalid API key"}))
        |> halt()
    end
  end
end

# lib/analytics_web/plugs/rate_limiter.ex
defmodule AnalyticsWeb.Plugs.RateLimiter do
  import Plug.Conn

  @max_requests 600
  @window_seconds 60

  def init(opts), do: opts

  def call(conn, _opts) do
    key = "rate:#{conn.assigns.current_tenant.id}"

    case Analytics.Redis.command(["INCR", key]) do
      {:ok, count} when count == 1 ->
        Analytics.Redis.command(["EXPIRE", key, @window_seconds])
        put_rate_limit_headers(conn, count)
      {:ok, count} when count <= @max_requests ->
        put_rate_limit_headers(conn, count)
      {:ok, count} ->
        conn
        |> put_rate_limit_headers(count)
        |> send_resp(429, Jason.encode!(%{error: "Rate limit exceeded"}))
        |> halt()
    end
  end

  defp put_rate_limit_headers(conn, count) do
    conn
    |> put_resp_header("x-ratelimit-limit", to_string(@max_requests))
    |> put_resp_header("x-ratelimit-remaining", to_string(max(0, @max_requests - count)))
  end
end
```

**Testing:**
- All endpoints return correct JSON responses with valid API key
- All endpoints return 401 with invalid or missing API key
- 601st request within 60 seconds returns 429 with rate limit headers
- Rate limit headers (`x-ratelimit-limit`, `x-ratelimit-remaining`) are present on every response
- Pagination cursor on `GET /api/v1/sites` returns next page correctly
- API key with `read` scope can GET but not POST; API key with `write` scope can POST
- All query parameters (date_from, date_to, property, filters) work identically to the dashboard API

---

## Phase 9 — AI-Powered Summaries & Anomaly Detection

**Duration:** 3 weeks
**Goal:** Weekly AI-generated plain-English performance narratives, automated anomaly detection on traffic patterns, and natural language querying of analytics data.

### Task 9.1: Weekly Performance Digest

**What:** Generate a weekly plain-English summary of a site's analytics performance, highlighting trends, notable changes, and actionable recommendations. Delivered via email and available in-dashboard.

**Design:**

```elixir
# lib/analytics/ai/weekly_digest.ex
defmodule Analytics.AI.WeeklyDigest do
  use Oban.Worker, queue: :ai, max_attempts: 3

  alias Analytics.Query.Stats
  alias Analytics.AI.LLM

  @impl Oban.Worker
  def perform(%Oban.Job{args: %{"site_id" => site_id}}) do
    this_week = %{from: Date.shift(Date.utc_today(), day: -7), to: Date.utc_today()}
    last_week = %{from: Date.shift(Date.utc_today(), day: -14), to: Date.shift(Date.utc_today(), day: -7)}

    current_stats = Stats.aggregate(%{site_id: site_id} |> Map.merge(this_week))
    previous_stats = Stats.aggregate(%{site_id: site_id} |> Map.merge(last_week))
    top_pages = Stats.breakdown(%{site_id: site_id} |> Map.merge(this_week), :pathname, limit: 5)
    top_sources = Stats.breakdown(%{site_id: site_id} |> Map.merge(this_week), :referrer_source, limit: 5)

    prompt = build_digest_prompt(current_stats, previous_stats, top_pages, top_sources)
    {:ok, narrative} = LLM.generate(prompt, max_tokens: 500)

    # Store digest
    Analytics.AI.store_digest(site_id, %{
      week_start: this_week.from,
      narrative: narrative,
      stats: current_stats,
      previous_stats: previous_stats
    })

    # Send email
    site = Analytics.Sites.get_site!(site_id)
    tenant = Analytics.Accounts.get_tenant!(site.tenant_id)
    Analytics.Emails.send_weekly_digest(tenant.email, site.domain, narrative)

    {:ok, :digest_sent}
  end

  defp build_digest_prompt(current, previous, top_pages, top_sources) do
    """
    You are an analytics assistant for a privacy-first web analytics platform.
    Generate a concise weekly performance summary in plain English.

    This week's metrics:
    - Visitors: #{current.visitors} (last week: #{previous.visitors})
    - Pageviews: #{current.pageviews} (last week: #{previous.pageviews})
    - Sessions: #{current.sessions} (last week: #{previous.sessions})

    Top pages this week:
    #{format_breakdown(top_pages)}

    Top traffic sources this week:
    #{format_breakdown(top_sources)}

    Write 3-5 sentences covering:
    1. Overall traffic trend (up/down/stable, percentage change)
    2. Most notable page or source change
    3. One actionable recommendation

    Keep the tone professional but approachable. No jargon.
    Do not mention specific technologies or tracking methods.
    """
  end
end
```

**Testing:**
- Seed 2 weeks of data with known trends (e.g., 20% traffic increase); verify the generated narrative mentions the increase
- Digest includes the top 5 pages and top 5 sources in the narrative context
- Digest is stored in the database and retrievable via API
- Email is sent to the tenant's email address
- Oban cron schedules the job for every Monday at 8:00 UTC
- Sites with < 100 visitors/week receive a simplified digest (not enough data for trends)

---

### Task 9.2: Anomaly Detection

**What:** Implement automated anomaly detection that identifies unusual traffic patterns (spikes, drops, source changes) using statistical methods on aggregated data, without any individual-level tracking.

**Design:**

```elixir
# lib/analytics/ai/anomaly_detector.ex
defmodule Analytics.AI.AnomalyDetector do
  use Oban.Worker, queue: :ai, max_attempts: 3

  alias Analytics.Query.Stats

  @z_score_threshold 2.5  # Standard deviations from mean

  @impl Oban.Worker
  def perform(%Oban.Job{args: %{"site_id" => site_id}}) do
    # Get last 90 days of daily stats for baseline
    date_range = %{
      from: Date.shift(Date.utc_today(), day: -90),
      to: Date.utc_today()
    }

    daily_data = Stats.timeseries(%{site_id: site_id} |> Map.merge(date_range))

    anomalies = detect_anomalies(daily_data)

    if anomalies != [] do
      store_anomalies(site_id, anomalies)
      notify_tenant(site_id, anomalies)
    end

    {:ok, %{anomalies_found: length(anomalies)}}
  end

  defp detect_anomalies(daily_data) do
    visitors = Enum.map(daily_data, & &1.visitors)

    # Simple z-score detection on a rolling 30-day window
    daily_data
    |> Enum.with_index()
    |> Enum.filter(fn {_day, idx} -> idx >= 30 end)  # Need 30 days of history
    |> Enum.flat_map(fn {day, idx} ->
      window = Enum.slice(visitors, (idx - 30)..(idx - 1))
      mean = Enum.sum(window) / length(window)
      std_dev = standard_deviation(window, mean)

      if std_dev > 0 do
        z_score = (day.visitors - mean) / std_dev
        if abs(z_score) > @z_score_threshold do
          [%{
            date: day.date,
            metric: "visitors",
            value: day.visitors,
            expected: Float.round(mean, 0),
            z_score: Float.round(z_score, 2),
            direction: if(z_score > 0, do: :spike, else: :drop)
          }]
        else
          []
        end
      else
        []
      end
    end)
  end

  defp standard_deviation(values, mean) do
    variance = Enum.reduce(values, 0, fn v, acc ->
      acc + :math.pow(v - mean, 2)
    end) / length(values)

    :math.sqrt(variance)
  end
end
```

**Testing:**
- Seed 90 days of steady traffic (1000 visitors/day +/- 50); inject a spike of 3000 on day 85; verify anomaly is detected with `direction: :spike`
- Inject a drop to 200 on day 87; verify anomaly detected with `direction: :drop`
- Normal variance (1000 +/- 100) does NOT trigger anomalies
- Anomalies are stored with the date, metric, value, expected value, and z-score
- Sites with < 30 days of data skip anomaly detection (not enough baseline)
- The z-score threshold is configurable per site

---

### Task 9.3: Natural Language Querying

**What:** Allow users to ask analytics questions in plain English (e.g., "What were my top traffic sources last month?") and receive structured query results.

**Design:**

```elixir
# lib/analytics/ai/nl_query.ex
defmodule Analytics.AI.NLQuery do
  alias Analytics.AI.LLM
  alias Analytics.Query.Stats

  @system_prompt """
  You are an analytics query translator. Convert natural language questions
  into structured query parameters. Respond ONLY with valid JSON.

  Available query types:
  - aggregate: {type: "aggregate", date_from: "YYYY-MM-DD", date_to: "YYYY-MM-DD", filters: {}}
  - timeseries: {type: "timeseries", date_from: "YYYY-MM-DD", date_to: "YYYY-MM-DD", filters: {}}
  - breakdown: {type: "breakdown", property: "pathname|referrer_source|country_code|device_type|browser", date_from, date_to, limit: N, filters: {}}

  Available filter keys: pathname, country_code, referrer_source, device_type, browser
  Today's date: #{Date.utc_today()}
  """

  def query(site_id, question) do
    {:ok, query_json} = LLM.generate(@system_prompt <> "\n\nQuestion: #{question}", max_tokens: 200)
    {:ok, query_params} = Jason.decode(query_json)

    filter = %{site_id: site_id}
      |> Map.merge(parse_dates(query_params))
      |> Map.merge(parse_filters(query_params))

    result = case query_params["type"] do
      "aggregate" -> Stats.aggregate(filter)
      "timeseries" -> Stats.timeseries(filter)
      "breakdown" -> Stats.breakdown(filter, String.to_existing_atom(query_params["property"]),
                       limit: query_params["limit"] || 10)
    end

    {:ok, %{query: query_params, result: result}}
  end
end
```

**Testing:**
- "How many visitors did I get last week?" returns an aggregate query with correct date range
- "What are my top 5 pages?" returns a breakdown query with `property: "pathname"` and `limit: 5`
- "Show me traffic from Germany" returns a query with `filters: {country_code: "DE"}`
- "Compare this month to last month" returns two aggregate queries with appropriate date ranges
- Invalid or nonsensical questions return a helpful error message rather than crashing
- Query results match what the dashboard shows for the same parameters

---

## Phase 10 — Core Web Vitals & Performance Monitoring

**Duration:** 2 weeks
**Goal:** Collect and display Core Web Vitals (LCP, INP, CLS, FCP, TTFB) alongside analytics data, enabling site owners to monitor real-user performance.

### Task 10.1: Performance Tracking in the Script

**What:** Extend the tracking script to collect Core Web Vitals using the browser's Performance API and send them as performance events.

**Design:**

```typescript
// tracker/src/performance.ts
export function trackPerformance(sendEvent: (name: string, data: any) => void): void {
  if (!('PerformanceObserver' in window)) return;

  const metrics: Record<string, number> = {};

  // Largest Contentful Paint
  try {
    new PerformanceObserver((list) => {
      const entries = list.getEntries();
      const last = entries[entries.length - 1];
      if (last) metrics.lcp = Math.round(last.startTime);
    }).observe({ type: 'largest-contentful-paint', buffered: true });
  } catch {}

  // Interaction to Next Paint
  try {
    new PerformanceObserver((list) => {
      for (const entry of list.getEntries()) {
        if (!metrics.inp || entry.duration > metrics.inp) {
          metrics.inp = Math.round(entry.duration);
        }
      }
    }).observe({ type: 'event', buffered: true, durationThreshold: 16 });
  } catch {}

  // Cumulative Layout Shift
  let clsValue = 0;
  try {
    new PerformanceObserver((list) => {
      for (const entry of list.getEntries()) {
        if (!(entry as any).hadRecentInput) {
          clsValue += (entry as any).value;
          metrics.cls = Math.round(clsValue * 1000) / 1000;
        }
      }
    }).observe({ type: 'layout-shift', buffered: true });
  } catch {}

  // First Contentful Paint
  try {
    new PerformanceObserver((list) => {
      const entries = list.getEntries();
      if (entries.length > 0) {
        metrics.fcp = Math.round(entries[0].startTime);
      }
    }).observe({ type: 'paint', buffered: true });
  } catch {}

  // Time to First Byte
  try {
    const nav = performance.getEntriesByType('navigation')[0] as PerformanceNavigationTiming;
    if (nav) metrics.ttfb = Math.round(nav.responseStart);
  } catch {}

  // Send after page is fully loaded and stable
  window.addEventListener('pagehide', () => {
    if (Object.keys(metrics).length > 0) {
      sendEvent('performance', metrics);
    }
  }, { once: true });
}
```

**Testing:**
- In a browser with PerformanceObserver support, verify LCP, FCP, and TTFB metrics are captured and sent
- In a browser without PerformanceObserver, verify the script does not throw errors (graceful degradation)
- The performance event payload contains only numeric values (no PII)
- Metrics are sent via `sendBeacon` on `pagehide` (reliable delivery)
- CLS accumulation excludes layout shifts with recent input
- Adding performance tracking does not increase script size beyond 2KB total

---

### Task 10.2: Performance Dashboard

**What:** Build a performance tab in the dashboard showing Core Web Vitals trends with good/needs-improvement/poor classification per the Google thresholds.

**Design:**

```elixir
# lib/analytics/query/performance.ex
defmodule Analytics.Query.Performance do
  import Ecto.Query
  alias Analytics.Repo

  @lcp_thresholds %{good: 2500, poor: 4000}
  @inp_thresholds %{good: 200, poor: 500}
  @cls_thresholds %{good: 0.1, poor: 0.25}

  def summary(site_id, date_range) do
    from(e in "events",
      where: e.site_id == ^site_id,
      where: e.event_type == "performance",
      where: e.event_date >= ^date_range.from,
      where: e.event_date <= ^date_range.to,
      where: not is_nil(e.performance),
      select: %{
        samples: count(e.id),
        avg_lcp: fragment("AVG((performance->>'lcp')::numeric)"),
        avg_inp: fragment("AVG((performance->>'inp')::numeric)"),
        avg_cls: fragment("AVG((performance->>'cls')::numeric)"),
        avg_fcp: fragment("AVG((performance->>'fcp')::numeric)"),
        avg_ttfb: fragment("AVG((performance->>'ttfb')::numeric)"),
        p75_lcp: fragment("PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY (performance->>'lcp')::numeric)"),
        p75_inp: fragment("PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY (performance->>'inp')::numeric)"),
        p75_cls: fragment("PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY (performance->>'cls')::numeric)")
      }
    )
    |> Repo.one()
  end

  def by_page(site_id, date_range) do
    from(e in "events",
      where: e.site_id == ^site_id,
      where: e.event_type == "performance",
      where: e.event_date >= ^date_range.from,
      where: e.event_date <= ^date_range.to,
      where: not is_nil(e.performance),
      group_by: e.pathname,
      having: count(e.id) >= 20,
      select: %{
        pathname: e.pathname,
        samples: count(e.id),
        p75_lcp: fragment("PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY (performance->>'lcp')::numeric)"),
        p75_inp: fragment("PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY (performance->>'inp')::numeric)"),
        p75_cls: fragment("PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY (performance->>'cls')::numeric)")
      },
      order_by: [desc: count(e.id)]
    )
    |> Repo.all()
  end
end
```

**Testing:**
- Seed 500 performance events with known metric distributions; verify avg and p75 calculations match expected values
- Pages with fewer than 20 samples are excluded from per-page breakdown
- LCP p75 < 2500ms is classified as "good" (green)
- LCP p75 between 2500-4000ms is "needs improvement" (orange)
- LCP p75 > 4000ms is "poor" (red)
- Same classification logic applies to INP and CLS with correct thresholds
- Performance data for pages with no performance events returns null, not errors

---

## Phase 11 — Data Import, Export & GDPR Compliance Tooling

**Duration:** 2 weeks
**Goal:** Import historical data from GA4 and other analytics platforms, export data via CSV/JSON, and provide GDPR compliance tools (data deletion, audit logs).

### Task 11.1: GA4 Data Import

**What:** Import historical daily aggregate data from Google Analytics 4 exports, mapping GA4 dimensions to the platform's schema.

**Design:**

```elixir
# lib/analytics/imports/ga4_importer.ex
defmodule Analytics.Imports.GA4Importer do
  use Oban.Worker, queue: :imports, max_attempts: 3

  alias Analytics.Repo

  @impl Oban.Worker
  def perform(%Oban.Job{args: %{"import_id" => import_id}}) do
    import_record = Repo.get!(Analytics.Imports.Import, import_id)

    with {:ok, data} <- parse_ga4_export(import_record),
         {:ok, count} <- insert_imported_stats(import_record, data) do
      import_record
      |> Ecto.Changeset.change(%{status: "completed", completed_at: DateTime.utc_now()})
      |> Repo.update!()

      {:ok, %{imported_rows: count}}
    else
      {:error, reason} ->
        import_record
        |> Ecto.Changeset.change(%{status: "failed", error_message: inspect(reason)})
        |> Repo.update!()

        {:error, reason}
    end
  end

  defp parse_ga4_export(%{source: "ga4"} = import_record) do
    # Parse GA4 CSV or BigQuery export format
    # Map GA4 dimensions to platform dimensions:
    # - ga:pageTitle -> pathname
    # - ga:source -> referrer_source
    # - ga:country -> country_code (ISO 3166-1 alpha-2)
    # - ga:deviceCategory -> device_type
    # ...
  end

  defp insert_imported_stats(import_record, data) do
    entries = Enum.map(data, fn row ->
      %{
        import_id: import_record.id,
        site_id: import_record.site_id,
        day: row.date,
        source: row.source || "",
        visitors: row.visitors,
        pageviews: row.pageviews,
        sessions: row.sessions,
        bounces: row.bounces,
        visit_duration: row.visit_duration
      }
    end)

    {count, _} = Repo.insert_all("imported_stats", entries)
    {:ok, count}
  end
end
```

**Testing:**
- Import a GA4 CSV export with 365 days of data; verify all rows appear in `imported_stats`
- GA4 country names are correctly mapped to ISO 3166-1 alpha-2 codes
- GA4 device categories ("desktop", "mobile", "tablet") are mapped to platform values
- Import with invalid CSV format sets status to "failed" with error message
- Dashboard queries merge imported_stats with live events for historical continuity
- Importing the same date range twice does not create duplicates (upsert behavior)

---

### Task 11.2: Data Export

**What:** Allow users to export their analytics data as CSV or JSON for any date range, via the dashboard UI and the REST API.

**Design:**

```elixir
# lib/analytics_web/controllers/api/export_controller.ex
defmodule AnalyticsWeb.Api.ExportController do
  use AnalyticsWeb, :controller

  alias Analytics.Query.Stats

  def export(conn, %{"domain" => domain, "format" => format} = params) do
    site = get_authorized_site(conn, domain)
    filter = build_filter(site.id, params)

    data = case params["type"] do
      "aggregate" -> [Stats.aggregate(filter)]
      "timeseries" -> Stats.timeseries(filter)
      "events" -> Stats.raw_events(filter, limit: 1_000_000)
    end

    case format do
      "csv" -> send_csv(conn, data, "#{domain}_export.csv")
      "json" -> json(conn, %{data: data})
    end
  end

  defp send_csv(conn, data, filename) do
    csv_content = data
    |> Enum.map(fn row -> Map.values(row) |> Enum.join(",") end)
    |> Enum.join("\n")

    conn
    |> put_resp_header("content-disposition", ~s(attachment; filename="#{filename}"))
    |> put_resp_content_type("text/csv")
    |> send_resp(200, csv_content)
  end
end
```

**Testing:**
- CSV export for 30 days of timeseries data returns a valid CSV with correct headers and row count
- JSON export returns the same data as the dashboard API
- Export with 1M events completes within 60 seconds
- Export is scoped to the authenticated tenant's sites only
- Export includes all dimensions: date, pathname, visitors, pageviews, sources, countries
- Large exports are streamed to avoid memory exhaustion

---

### Task 11.3: GDPR Compliance Tools

**What:** Implement data deletion tooling for GDPR compliance, including site data purge, data retention enforcement, and audit logging.

**Design:**

```elixir
# lib/analytics/compliance/gdpr.ex
defmodule Analytics.Compliance.GDPR do
  alias Analytics.Repo
  import Ecto.Query

  @doc "Delete all analytics data for a site (GDPR right to erasure)."
  def purge_site_data(site_id) do
    # Log the purge action for audit trail
    log_action(site_id, "site_data_purge")

    # Delete events (partition-aware for efficiency)
    from(e in "events", where: e.site_id == ^site_id) |> Repo.delete_all()

    # Delete sessions
    from(s in "sessions", where: s.site_id == ^site_id) |> Repo.delete_all()

    # Delete imported data
    from(i in "imported_stats", where: i.site_id == ^site_id) |> Repo.delete_all()

    # Refresh materialized views
    Repo.query!("REFRESH MATERIALIZED VIEW CONCURRENTLY mv_stats_daily")
    Repo.query!("REFRESH MATERIALIZED VIEW CONCURRENTLY mv_stats_monthly")

    :ok
  end

  @doc "Enforce data retention policy by deleting events older than the retention period."
  def enforce_retention do
    sites_with_retention = from(s in "sites",
      where: fragment("(settings->>'data_retention_days')::int IS NOT NULL")
    ) |> Repo.all()

    for site <- sites_with_retention do
      retention_days = site.settings["data_retention_days"]
      cutoff = Date.shift(Date.utc_today(), day: -retention_days)

      from(e in "events",
        where: e.site_id == ^site.id,
        where: e.event_date < ^cutoff
      ) |> Repo.delete_all()
    end
  end

  defp log_action(site_id, action) do
    Repo.insert!(%Analytics.Compliance.AuditLog{
      site_id: site_id,
      action: action,
      performed_at: DateTime.utc_now()
    })
  end
end
```

**Testing:**
- `purge_site_data/1` deletes all events, sessions, and imported data for the site
- After purge, dashboard shows zero data for the site
- Audit log entry is created before data deletion
- `enforce_retention/0` deletes events older than the configured retention period
- Site without retention settings retains all data (default: no expiry)
- Purging one site does not affect other sites' data
- Materialized views are refreshed after purge

---

## Phase 12 — Production Hardening, Self-Hosting & Scale-Out

**Duration:** 3 weeks
**Goal:** Production-ready deployment with self-hosting documentation, automated partition management, monitoring, and a documented migration path to ClickHouse for high-volume tenants.

### Task 12.1: Self-Hosting Package

**What:** Create a complete self-hosting package with Docker Compose, environment variable documentation, automated backup scripts, and a setup wizard.

**Design:**

```yaml
# docker-compose.prod.yml
version: "3.8"
services:
  db:
    image: postgres:16-alpine
    restart: always
    environment:
      POSTGRES_DB: ${DB_NAME:-analytics}
      POSTGRES_USER: ${DB_USER:-analytics}
      POSTGRES_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD is required}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-analytics}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    restart: always
    command: redis-server --requirepass ${REDIS_PASSWORD:-}
    volumes:
      - redisdata:/data

  app:
    image: ghcr.io/yourorg/privacy-analytics:latest
    restart: always
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "${PORT:-8000}:4000"
    environment:
      DATABASE_URL: ecto://${DB_USER:-analytics}:${DB_PASSWORD}@db:5432/${DB_NAME:-analytics}
      REDIS_URL: redis://:${REDIS_PASSWORD:-}@redis:6379/0
      SECRET_KEY_BASE: ${SECRET_KEY_BASE:?SECRET_KEY_BASE is required}
      PHX_HOST: ${PHX_HOST:?PHX_HOST is required}
      MAILER_SMTP_HOST: ${MAILER_SMTP_HOST:-}
      MAILER_SMTP_PORT: ${MAILER_SMTP_PORT:-587}
      MAXMIND_LICENSE_KEY: ${MAXMIND_LICENSE_KEY:-}
      GEOIP_DB_PATH: /app/data/GeoLite2-City.mmdb

  # Automated daily backup
  backup:
    image: postgres:16-alpine
    depends_on:
      db:
        condition: service_healthy
    volumes:
      - ./backups:/backups
    entrypoint: /bin/sh
    command: >
      -c 'while true; do
        pg_dump -h db -U ${DB_USER:-analytics} ${DB_NAME:-analytics}
          | gzip > /backups/analytics_$$(date +%Y%m%d_%H%M%S).sql.gz;
        find /backups -mtime +7 -name "*.sql.gz" -delete;
        sleep 86400;
      done'
    environment:
      PGPASSWORD: ${DB_PASSWORD}

volumes:
  pgdata:
  redisdata:
```

**Testing:**
- `docker compose -f docker-compose.prod.yml up` starts all services with required environment variables
- Missing required env vars (DB_PASSWORD, SECRET_KEY_BASE, PHX_HOST) cause a clear error message, not a silent failure
- Database backup runs daily and produces a valid gzip file
- Backup files older than 7 days are automatically deleted
- `docker compose down && docker compose up` preserves all data (volume persistence)
- The setup wizard (`/setup` route on first launch) creates the first admin tenant

---

### Task 12.2: Automated Partition Management

**What:** Implement automatic creation of future event table partitions and dropping of expired partitions based on retention policy.

**Design:**

```elixir
# lib/analytics/maintenance/partition_manager.ex
defmodule Analytics.Maintenance.PartitionManager do
  use Oban.Worker, queue: :maintenance, max_attempts: 3

  alias Analytics.Repo

  @months_ahead 3   # Create partitions 3 months in advance
  @default_retention_months 24

  @impl Oban.Worker
  def perform(%Oban.Job{}) do
    create_future_partitions()
    drop_expired_partitions()
    {:ok, :partitions_managed}
  end

  defp create_future_partitions do
    for offset <- 0..@months_ahead do
      date = Date.utc_today() |> Date.beginning_of_month() |> Date.shift(month: offset)
      next = Date.shift(date, month: 1)
      suffix = Calendar.strftime(date, "%Y_%m")
      table_name = "events_#{suffix}"

      unless partition_exists?(table_name) do
        Repo.query!("""
          CREATE TABLE IF NOT EXISTS #{table_name} PARTITION OF events
            FOR VALUES FROM ('#{date}') TO ('#{next}');
        """)
      end
    end
  end

  defp drop_expired_partitions do
    cutoff = Date.utc_today()
      |> Date.beginning_of_month()
      |> Date.shift(month: -@default_retention_months)

    # List existing partitions older than the cutoff
    %{rows: partitions} = Repo.query!("""
      SELECT relname FROM pg_class
      WHERE relname LIKE 'events_%'
        AND relkind = 'r'
      ORDER BY relname;
    """)

    for [partition_name] <- partitions do
      case parse_partition_date(partition_name) do
        {:ok, partition_date} when partition_date < cutoff ->
          Repo.query!("DROP TABLE IF EXISTS #{partition_name};")
        _ -> :skip
      end
    end
  end

  defp partition_exists?(table_name) do
    %{num_rows: count} = Repo.query!(
      "SELECT 1 FROM pg_class WHERE relname = $1", [table_name]
    )
    count > 0
  end

  defp parse_partition_date("events_" <> suffix) do
    case String.split(suffix, "_") do
      [year, month] ->
        Date.new(String.to_integer(year), String.to_integer(month), 1)
      _ -> :error
    end
  end
end

# Oban cron: {"0 2 1 * *", Analytics.Maintenance.PartitionManager}
# Runs at 2 AM on the 1st of each month
```

**Testing:**
- Running the worker creates partitions for the next 3 months if they do not exist
- Running the worker does not fail if partitions already exist (idempotent)
- Partitions older than 24 months are dropped
- After dropping a partition, events in that month are no longer queryable
- An event inserted into a date range with a missing partition raises an error (caught by the existence of the forward-created partitions)

---

### Task 12.3: ClickHouse Migration Path

**What:** Document and provide tooling for migrating from PostgreSQL to ClickHouse when a tenant's event volume exceeds PostgreSQL's capabilities (~50M events/month).

**Design:**

```elixir
# lib/analytics/maintenance/clickhouse_migrator.ex
defmodule Analytics.Maintenance.ClickHouseMigrator do
  @moduledoc """
  Migrates analytics data from PostgreSQL to ClickHouse for high-volume tenants.
  
  This is a phased migration:
  1. Set up ClickHouse tables (Data Model Suggestion 1 schema)
  2. Dual-write: ingest pipeline writes to both PostgreSQL and ClickHouse
  3. Backfill: copy historical data from PostgreSQL to ClickHouse
  4. Switch reads: query engine reads from ClickHouse
  5. Stop PostgreSQL writes: ingest pipeline writes only to ClickHouse
  6. Archive: keep PostgreSQL data for 30 days, then drop
  
  The API contract does not change. The query engine abstracts
  the data source, so the dashboard and REST API are unaffected.
  """

  def create_clickhouse_tables(clickhouse_conn) do
    # Execute the Data Model Suggestion 1 schema
    # (events wide table, stats_hourly, stats_daily, materialized views)
    # ...
  end

  def enable_dual_write(site_id) do
    # Update site settings to enable dual-write mode
    Analytics.Sites.update_settings(site_id, %{
      "clickhouse_enabled" => true,
      "clickhouse_mode" => "dual_write"
    })
  end

  def backfill(site_id, clickhouse_conn) do
    # Stream events from PostgreSQL to ClickHouse in batches of 10,000
    # ...
  end

  def switch_to_clickhouse(site_id) do
    Analytics.Sites.update_settings(site_id, %{
      "clickhouse_mode" => "read_write"
    })
  end
end
```

**Testing:**
- ClickHouse schema creation succeeds and matches Data Model Suggestion 1
- Dual-write mode inserts events into both PostgreSQL and ClickHouse
- Backfill of 10M events completes within 30 minutes
- After switching reads to ClickHouse, dashboard queries return identical results
- Query performance improves by at least 5x for 30-day aggregations on 10M+ event datasets
- Rollback from ClickHouse to PostgreSQL is possible by switching the mode back

---

### Task 12.4: Monitoring & Observability

**What:** Implement application monitoring with health checks, structured logging, metrics export (Prometheus), and alerting for key operational metrics.

**Design:**

```elixir
# lib/analytics_web/controllers/health_controller.ex
defmodule AnalyticsWeb.HealthController do
  use AnalyticsWeb, :controller

  def check(conn, _params) do
    checks = %{
      database: check_database(),
      redis: check_redis(),
      ingest_pipeline: check_pipeline()
    }

    status = if Enum.all?(Map.values(checks), &(&1 == :ok)), do: 200, else: 503

    conn |> put_status(status) |> json(%{status: status_text(status), checks: checks})
  end

  defp check_database do
    case Analytics.Repo.query("SELECT 1") do
      {:ok, _} -> :ok
      _ -> :error
    end
  end

  defp check_redis do
    case Analytics.Redis.command(["PING"]) do
      {:ok, "PONG"} -> :ok
      _ -> :error
    end
  end

  defp check_pipeline do
    if Process.whereis(Analytics.Ingest.Pipeline), do: :ok, else: :error
  end
end
```

```elixir
# lib/analytics/telemetry.ex
defmodule Analytics.Telemetry do
  use Supervisor
  import Telemetry.Metrics

  def start_link(arg), do: Supervisor.start_link(__MODULE__, arg, name: __MODULE__)

  def init(_arg) do
    children = [
      {TelemetryMetricsPrometheus, metrics: metrics()}
    ]
    Supervisor.init(children, strategy: :one_for_one)
  end

  defp metrics do
    [
      # Ingest pipeline
      counter("analytics.ingest.events.total", tags: [:event_type]),
      counter("analytics.ingest.errors.total", tags: [:reason]),
      summary("analytics.ingest.batch.duration", unit: {:native, :millisecond}),
      last_value("analytics.ingest.queue.length"),

      # Query engine
      summary("analytics.query.duration", unit: {:native, :millisecond}, tags: [:query_type]),

      # HTTP
      summary("phoenix.endpoint.stop.duration", unit: {:native, :millisecond}),
      counter("phoenix.router.dispatch.stop.count", tags: [:route]),

      # Database
      summary("analytics.repo.query.total_time", unit: {:native, :millisecond}),

      # System
      last_value("vm.memory.total", unit: :byte),
      last_value("vm.total_run_queue_lengths.total")
    ]
  end
end
```

**Testing:**
- GET `/health` returns 200 when all services are healthy
- GET `/health` returns 503 when database is unreachable
- GET `/health` returns 503 when Redis is unreachable
- Prometheus metrics endpoint `/metrics` returns valid Prometheus text format
- `analytics.ingest.events.total` counter increments with each ingested event
- `analytics.query.duration` histogram captures query latency
- Structured logs include request_id, tenant_id, and latency for every HTTP request

---

## Definition of Done (Global)

Every phase and task must satisfy the following criteria before being considered complete:

### Code Quality
- [ ] All new code has corresponding unit tests with >= 80% line coverage
- [ ] Integration tests verify cross-module behavior
- [ ] No compiler warnings
- [ ] Code passes `mix format --check-formatted`
- [ ] Code passes `mix credo --strict`
- [ ] Code passes `mix dialyzer` (type specs on all public functions)

### Security
- [ ] No PII (IP addresses, precise geolocation, personal identifiers) is ever persisted
- [ ] All user input is validated and sanitized before database insertion
- [ ] SQL injection is prevented (parameterized queries via Ecto)
- [ ] CORS headers are correctly configured
- [ ] Authentication and authorization are enforced on all protected endpoints
- [ ] API keys are hashed before storage (never stored in plaintext)
- [ ] Rate limiting is in place on all public endpoints

### Privacy
- [ ] Daily salt rotation ensures visitor hashes cannot be correlated across days
- [ ] No cookies are set by the tracking script
- [ ] No cross-site or cross-device tracking is possible
- [ ] IP addresses are used only for geo lookup and hash computation, then discarded
- [ ] Do-Not-Track header is respected
- [ ] GDPR compliance: data can be purged per site on request

### Performance
- [ ] Dashboard queries return in < 500ms for sites with up to 10M events
- [ ] Ingest pipeline handles > 5,000 events/second sustained throughput
- [ ] Tracking script is < 2KB minified + gzipped
- [ ] No measurable Core Web Vitals impact from the tracking script

### Operations
- [ ] Docker Compose deployment works with a single `docker compose up` command
- [ ] Database migrations are reversible
- [ ] Health check endpoint reports status of all dependencies
- [ ] Structured logging with correlation IDs
- [ ] Monitoring metrics exported in Prometheus format

### Documentation
- [ ] Self-hosting guide with environment variable reference
- [ ] REST API documentation with request/response examples
- [ ] Tracking script integration guide (HTML snippet, WordPress, Next.js)
- [ ] First-party proxy setup guide (Nginx, Caddy, Cloudflare Workers)
