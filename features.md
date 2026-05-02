# Web Analytics (Privacy-First) — Feature & Functionality Survey

> Candidate #32 · Researched: 2026-05-02

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Google Analytics 4 (GA4) | Commercial (free / enterprise) | Proprietary; GA 360 ~$150K+/year | https://analytics.google.com |
| Plausible Analytics | Open Source / Commercial | AGPL-3.0 (self-host); commercial cloud | https://plausible.io |
| Fathom Analytics | Commercial | Proprietary SaaS; from $15/mo | https://usefathom.com |
| Matomo | Open Source / Commercial | GPL-3.0 (self-host); commercial cloud from €29/mo | https://matomo.org |
| PostHog | Open Source / Commercial | MIT (self-hosted); commercial cloud | https://posthog.com |
| Umami | Open Source | MIT; Umami Cloud freemium | https://umami.is |
| OpenPanel | Open Source / Commercial | Open source (Apache 2.0); cloud freemium | https://openpanel.dev |
| Pirsch | Commercial | Proprietary SaaS; from €6/mo | https://pirsch.io |
| Simple Analytics | Commercial | Proprietary SaaS; from $9/mo | https://simpleanalytics.com |
| Piwik PRO | Commercial | Proprietary SaaS; free core plan ended March 2026; Business from €35/mo | https://piwik.pro |

---

## Feature Analysis by Solution

### Google Analytics 4 (GA4)

**Core features**
- Event-based data model replacing the session-based Universal Analytics model
- ML-powered predictive metrics (purchase probability, churn probability)
- Cookieless pings via Consent Mode v2 for privacy-preserving signal recovery
- Cross-device and cross-platform tracking (web + app in one property)
- BigQuery export (free) for raw event-level data analysis
- Explorations: funnel, cohort, path, and user lifetime reports
- Audience builder for Google Ads integration
- GA 360 adds unsampled reports, higher data limits, and SLA guarantees

**Differentiating features**
- Largest ecosystem: 100M+ sites instrumented, deepest third-party integrations
- ML modelling (Consent Mode) estimates conversions from consenting users and projects them to non-consenting population — a capability no privacy-first competitor offers
- Free tier at scale: effectively unlimited for most businesses

**UX patterns**
- Complex, multi-tab interface with steep learning curve compared to privacy-first alternatives
- Predefined report templates cover most common use cases; custom exploration required for advanced analysis
- Frequent UI changes have frustrated long-time users migrating from Universal Analytics

**Integration points**
- Google Ads, Google Search Console, Google Merchant Center, Firebase
- BigQuery for raw data; Looker Studio for dashboards
- 200+ third-party integrations via GTM and direct connectors

**Known gaps**
- Ruled non-compliant with GDPR by German, Austrian, French, and Italian data protection authorities due to data transfer to US servers; use in the EU is legally contested
- Cookie consent required for personalised tracking; rising consent rejection rates (40–60% in some EU markets) create significant data gaps
- Privacy Sandbox (Topics API, Attribution Reporting) was retired in October 2025, leaving cross-site attribution unresolved
- Complex consent configuration required; misconfiguration risk is high

**Licence / IP notes**
- Proprietary; data is stored on Google's infrastructure and used for Google's business purposes (advertising)
- No self-hosting option; EU Standard Contractual Clauses (SCCs) used for GDPR compliance, though adequacy remains disputed

---

### Plausible Analytics

**Core features**
- Cookieless tracking: no cookies, no persistent identifiers, no cross-site tracking; IP addresses hashed with a daily salt and immediately discarded
- Script size under 1KB (54x smaller than GA4's script)
- Only 12 data points collected per event; all necessary for analytics, none for profiling
- Single-page dashboard covering pageviews, unique visitors, bounce rate, top pages, sources, countries, and devices
- Custom events and goals for tracking user actions
- Revenue tracking with breakdowns by traffic source and page
- Multi-site "All Sites" consolidated dashboard (added 2025)
- Engagement-signal time-on-page measurement (improved March 2025)

**Differentiating features**
- 100% EU-owned cloud infrastructure; made and hosted in the EU with no US data transfers
- Achieved 100% compliance score from 12 independent EU privacy auditors in Q1 2026 — the strongest documented compliance posture in this survey
- AGPL-3.0 licence means the full self-hosted product is open source with no feature gating
- No consent banner required in most EU jurisdictions due to cookieless, anonymous-aggregate-only architecture

**UX patterns**
- Opinionated minimal UI: single dashboard with all data visible without navigation
- No segmentation builder; filtering by clicking on any metric value creates instant cross-filtered views
- Designed for non-analysts; suitable for founders, developers, and small marketing teams

**Integration points**
- JavaScript snippet (under 1KB); can be proxied for first-party serving
- WordPress, Ghost, Webflow, and other CMS plugins
- REST API for pulling stats programmatically
- Import from Google Analytics (Universal Analytics and GA4) for historical data continuity

**Known gaps**
- Limited funnel depth: only single-step goal tracking, no multi-step funnel builder
- No cohort retention analysis
- No session replay or heatmaps
- No AI-powered insights or anomaly detection
- Custom events require manual JavaScript instrumentation (no auto-capture)

**Licence / IP notes**
- AGPL-3.0: copyleft licence requires that any modifications to the server-side code be released under AGPL if the service is made available over a network
- No known patent encumbrances

---

### Fathom Analytics

**Core features**
- Cookie-free, PII-free analytics; no personal data collected or stored
- GDPR, CCPA, and PECR compliant; EU data isolation option available
- Simple dashboard: pageviews, unique visitors, average time on site, bounce rate, and referrers
- Custom events for tracking specific user interactions
- Uptime monitoring bundled with analytics subscription
- EU isolation: data stored exclusively in EU data centres for EU-resident traffic

**Differentiating features**
- Extreme simplicity and a deliberate design philosophy prioritising legal certainty over feature richness
- Legally oriented marketing: positioned explicitly for customers whose legal teams have rejected GA4
- PECR (UK) compliance with EU isolation is a niche differentiator for UK/EU businesses

**UX patterns**
- Single-screen dashboard; no multi-page navigation
- Instant setup (one script tag); no configuration required to be compliant

**Integration points**
- JavaScript snippet; no server-side tracking option
- WordPress, Framer, Webflow plugins
- REST API for basic data export
- Stripe integration for e-commerce revenue tracking

**Known gaps**
- Closed source: no self-hosting option
- Very limited advanced analytics: no funnel analysis, cohort analysis, or retention reporting
- No session replay, heatmaps, or qualitative tools
- No AI insights layer
- No custom dimensions or flexible data modelling

**Licence / IP notes**
- Proprietary SaaS; source not available
- No known patent encumbrances

---

### Matomo

**Core features**
- Most feature-complete open-source GA alternative: pageviews, sessions, funnels, cohorts, goal tracking, e-commerce analytics, custom dimensions, and custom events
- Full data ownership: raw, unsampled data in the owner's database (self-hosted) or Matomo's EU servers
- IP anonymisation, DoNotTrack support, and shorter cookie lifetimes as GDPR configuration options
- Cookieless measurement mode available (consent-exempt in some EU jurisdictions, notably under CNIL guidance in France)
- Extensible plugin system: 100+ official and community plugins
- Historical data import from Google Analytics (Universal Analytics and GA4)
- Real-time reporting, user flow visualisation, and custom dashboards

**Differentiating features**
- Only tool in this survey with documented CNIL (French DPA) acknowledgement as a potentially consent-exempt solution under specific configuration conditions
- Complete plugin ecosystem including heatmaps, session recording, A/B testing, form analytics, and media analytics as paid add-ons
- Full raw SQL access to collected data when self-hosted

**UX patterns**
- Feature-rich but dated UI that mirrors Universal Analytics conceptually; familiar to long-time GA users but less polished than modern alternatives
- Admin configuration is extensive; significant setup time required for GDPR-optimal configuration
- Self-hosted deployment requires server management knowledge

**Integration points**
- JavaScript tracker and mobile SDKs; server-side tracking via HTTP Tracking API
- Tag Manager (Matomo Tag Manager bundled)
- WooCommerce, Magento, PrestaShop e-commerce integrations
- REST API for full data access
- Google Search Console and Google Ads data import

**Known gaps**
- Heavy self-hosted infrastructure requirements; significant operational overhead
- UI is dated compared to Plausible, Umami, or PostHog
- Script size is larger than privacy-first minimalist competitors
- AI/ML features absent in the core product as of 2026
- Plugin costs can accumulate significantly for a fully featured self-hosted deployment

**Licence / IP notes**
- GPL-3.0 for self-hosted core: strong copyleft; any distributed modifications must also be GPL-3.0
- Commercial cloud uses proprietary hosting with GPL core
- No known patent encumbrances

---

### PostHog (Web Analytics)

**Core features**
- Web analytics module alongside product analytics, session replay, feature flags, A/B testing, and surveys
- Cookieless tracking option available; EU hosting option available
- Autocapture records clicks, form submissions, and page views without manual instrumentation
- Funnels, cohorts, user paths, retention analysis, and user profiles
- Session replay with privacy masking controls
- LLM-powered natural language queries (2025–2026): ask plain-language questions across all analytics data
- AI session insights automatically surfacing user friction points

**Differentiating features**
- Single platform for web analytics and full product analytics eliminates tool proliferation for early-stage teams
- Automatic path from web analytics to feature flags and A/B experiments without switching platforms
- AI session insights and LLM query layer is the most advanced AI analytics offering in this survey among privacy-conscious tools

**UX patterns**
- Unified product interface: web analytics lives alongside session replay and feature flags
- Event auto-capture reduces instrumentation burden
- AI query interface allows non-technical users to ask data questions in natural language

**Integration points**
- 52KB+ JavaScript SDK with auto-capture; can be self-hosted behind a reverse proxy
- CDPs, data warehouses (Snowflake, BigQuery)
- REST API and webhooks

**Known gaps**
- Privacy posture weaker than Plausible/Fathom: personal data is collected by default; requires explicit configuration for cookieless mode
- Heavy self-hosted stack (ClickHouse, Kafka, Redis) requiring significant operational expertise
- 52KB+ SDK is a page performance concern for lightweight sites
- Web analytics is not the primary focus; dedicated privacy-first tools have stronger compliance documentation

**Licence / IP notes**
- MIT for self-hosted community edition
- No known patent encumbrances

---

### Umami

**Core features**
- Cookie-free, privacy-compliant analytics; no personal data stored
- v3.1.0 (released April 2026): session replay (built on rrweb), custom Boards for composable dashboards, Core Web Vitals tracking (LCP, INP, CLS, FCP, TTFB)
- Cohort analysis and advanced segmentation (added in v3)
- Link click and download tracking; pixel tracking for emails and non-JavaScript environments
- Segments: saved filter combinations for reusable audience definitions
- Script under 2KB
- MIT licensed; active GitHub community (v3.1.0 current as of April 2026)

**Differentiating features**
- Rapid feature expansion: v3 added session replay, cohorts, and segmentation — closing the gap with PostHog while maintaining the lightweight script
- Session Replay built on rrweb with configurable masking levels for privacy is an unusually advanced feature for a minimal analytics tool
- Core Web Vitals (performance tracking) is not available in most direct competitors in this category

**UX patterns**
- Redesigned interface in v3 with improved accessibility and a composable Boards dashboard builder
- Minimal cognitive load: privacy-safe defaults without configuration

**Integration points**
- JavaScript tracker (under 2KB); self-hostable on any Node.js-compatible host
- REST API for data access
- Umami Cloud for managed hosting (freemium)

**Known gaps**
- No AI insights layer or natural language querying
- Attribution modelling not available
- Less mature than Matomo or Plausible for enterprise use cases
- Smaller managed cloud ecosystem

**Licence / IP notes**
- MIT licence: permissive; no copyleft constraints on derivative products
- No known patent encumbrances

---

### OpenPanel

**Core features**
- Hybrid web + product analytics combining Plausible-style simplicity with Mixpanel-style event depth
- Funnels, cohorts, user profiles, session history, and retention analysis
- Session replay with privacy controls
- Real-time dashboards
- A/B testing (listed as a feature)
- Cookie-free tracking by default with daily rotating hash for unique visitor counting
- GDPR-compliant; EU-hosted data; DPA available
- Self-hosting: four-command Docker setup with wizard

**Differentiating features**
- Bridges the gap between minimal web analytics (Plausible/Umami) and full product analytics (Mixpanel/PostHog) — a positioning no other tool in this survey fully occupies
- Identical feature set between cloud and self-hosted versions (no feature gating by deployment mode)

**UX patterns**
- Modern stack with intuitive interface; positioned for developers and product teams
- Cloud-to-self-host (or reverse) migration supported without data loss

**Integration points**
- Comprehensive SDKs and REST API
- EU cloud hosting with DPA

**Known gaps**
- Newer and less mature; smaller community than Plausible, Matomo, or PostHog
- A/B testing feature is listed but less documented compared to dedicated experimentation platforms
- No documented enterprise compliance certifications (ISO 27001, SOC 2) as of research date

**Licence / IP notes**
- Apache 2.0: permissive; no copyleft constraints
- No known patent encumbrances

---

### Pirsch

**Core features**
- Server-side first-party tracking as a primary architecture (Go-based; can bypass ad blockers when deployed server-side)
- Cookie-free; GDPR, CCPA, and PECR compliant; no personal data stored
- Standard web analytics: pageviews, sessions, referrers, countries, devices, browsers
- IP range blocking for known crawler networks
- Proxy header support (X-Forwarded-For, Forwarded) for accurate tracking behind reverse proxies
- Filter options including last 365-day range
- Global tracking toggle and logged-in user exclusion toggle

**Differentiating features**
- Server-side Go library as the primary SDK is unique among this survey; enables tracking even when client-side JavaScript is blocked by ad blockers
- Purpose-built for developer-first integration: Go library rather than JS snippet as the primary path

**UX patterns**
- Clean minimal dashboard focused on developer use cases
- API-first design philosophy

**Integration points**
- Go library (primary); JavaScript snippet (secondary)
- REST API
- Statamic CMS integration
- First-party tracking deployable on any infrastructure

**Known gaps**
- Very limited ecosystem: niche positioning means fewer integrations and smaller community
- No funnel, cohort, or retention analysis
- No session replay or heatmaps
- No AI features
- Limited CMS plugin coverage compared to Plausible or Matomo

**Licence / IP notes**
- Proprietary SaaS; the Go library is open-source (MIT) but the backend service is not self-hostable
- No known patent encumbrances

---

### Simple Analytics

**Core features**
- Cookie-free, privacy-first analytics; GDPR and PECR compliant
- Simple dashboard: pageviews, visitors, referrers, pages, and countries
- Custom events
- AI-powered natural language summaries (in beta as of research date): English-language performance narratives generated from dashboard data
- JavaScript snippet; lightweight script

**Differentiating features**
- AI natural language summaries are an early indicator of the AI-native direction for this category; Simple Analytics is experimenting with this before larger competitors
- Explicitly privacy-first product philosophy with transparent data handling documentation

**UX patterns**
- Clean, minimal, single-screen dashboard
- Designed for non-technical users who want compliance without complexity

**Integration points**
- JavaScript snippet; minimal integration surface
- REST API for data export

**Known gaps**
- Very limited depth: no funnels, cohorts, or retention analysis
- AI summary features are early/beta; not yet production-ready
- No self-hosting option
- Small team; product development pace is slower than open-source alternatives

**Licence / IP notes**
- Proprietary SaaS; closed source
- No known patent encumbrances

---

### Piwik PRO

**Core features**
- Enterprise-grade analytics with built-in Consent Manager, Tag Manager, Customer Data Platform (CDP), and Core Analytics in a single suite
- Full GDPR and HIPAA compliance posture; on-premise and private cloud deployment options
- Audience segmentation and advanced custom reports
- Raw data export and SQL access on enterprise plans
- SOC 2 and ISO 27001 certifications
- Free Core plan ended March 2026; Business plan from €35/month minimum

**Differentiating features**
- Consent Manager bundled natively — the only tool in this survey with a built-in enterprise-grade consent platform
- HIPAA-eligible deployment option: relevant for healthcare and regulated industries
- Strongest enterprise compliance documentation among all tools in this survey

**UX patterns**
- Complex, multi-module interface reflecting the breadth of the suite
- Appropriate for compliance-focused teams and enterprise IT departments rather than developer-first deployments

**Integration points**
- JavaScript tag; server-side tracking via HTTP API
- Piwik PRO Tag Manager (bundled)
- CDP connectors for CRM and advertising data
- REST API for data access and management

**Known gaps**
- Expensive at scale; the end of the free Core plan (March 2026) has pushed many smaller users to alternatives
- Complex deployment and configuration; significant onboarding effort
- UI is less modern than newer privacy-first tools
- No AI-powered insights layer as of research date

**Licence / IP notes**
- Proprietary SaaS; open-source Matomo heritage but Piwik PRO is a separate, closed product
- No known patent encumbrances

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Cookieless tracking using daily-rotating hash or aggregation-only approach to eliminate consent banner requirements
- GDPR-compliant by default with no EU-to-US data transfers
- Pageview, unique visitor, bounce rate, referrer, country, device, and browser reporting
- Custom events for tracking user-defined interactions
- Lightweight script (under 5KB) to minimise page performance impact
- First-party data only: no cross-site or cross-device tracking
- HTTPS-only data collection

### Differentiating Features
- Server-side tracking path to bypass ad blockers and capture more complete data
- Funnel, cohort, and retention analysis bringing product analytics depth to a privacy-first tool
- Session replay with privacy masking (PII redaction before data leaves the browser)
- AI-powered natural language summaries and anomaly detection on aggregated data
- Bundled consent management platform for enterprise compliance workflows
- Core Web Vitals (LCP, INP, CLS) performance measurement alongside analytics
- Multi-site consolidated dashboard for agencies and multi-property teams

### Underserved Areas / Opportunities
- Cookieless multi-touch attribution: with Privacy Sandbox retired (October 2025) and third-party cookies gone, probabilistic channel attribution using only first-party aggregated signals is an unsolved problem
- AI anomaly detection on aggregated-only data: existing ML-powered anomaly detection relies on individual event streams; there is no proven approach for detecting anomalies from privacy-safe aggregated cohort data
- Natural language root-cause analysis: no current privacy-first tool can answer "Why did signups drop 15% last Tuesday?" without manual analyst investigation
- Intelligent data minimisation: no tool uses on-device or edge inference to collect only analytically significant events, reducing privacy surface while maintaining analytical coverage
- Privacy-preserving funnel analysis: connecting anonymous pageviews through a multi-step funnel without user-level identifiers remains technically difficult; most tools that offer funnels use some form of session identifier

### AI-Augmentation Candidates
- Weekly plain-English performance narrative with prioritised recommendations (replacing manual dashboard interpretation)
- Anomaly detection on aggregated cohort data without individual-level event access
- Probabilistic multi-touch attribution from first-party signals using time-series and channel-mix modelling
- Natural language querying across pageviews, events, and funnel data for non-technical users
- On-device or edge inference for selective event collection (intelligent data minimisation)

---

## Legal & IP Summary

The open-source tools in this survey use three distinct licences with different implications. Plausible is AGPL-3.0 (network copyleft: any service built on the modified code must be released as AGPL), Matomo is GPL-3.0 (strong copyleft for distributed software), and Umami and OpenPanel are MIT and Apache 2.0 respectively (permissive; no copyleft constraints). A competing product built on the Plausible or Matomo codebase would be required to release its own server-side modifications under the same copyleft licences. Building on Umami or OpenPanel carries no such obligation. All commercial-only tools (Fathom, Pirsch, Simple Analytics, Piwik PRO, GA4) are proprietary with no self-hosting option and no licence compatibility concerns for a new entrant building a competing product. No patent-encumbered techniques were identified in this category: cookieless hashing, IP anonymisation, and differential privacy are published techniques in the public domain. GDPR compliance itself is a regulatory requirement, not IP — and the specific architecture of any new tool should be reviewed by EU data protection counsel. Note that the Google Privacy Sandbox (Topics API, Attribution Reporting API) was retired in October 2025, removing a potential browser-level standard that some tools had planned to integrate.

---

## Recommended Feature Scope

**Must-have (MVP)**:
- Cookieless tracking using daily-rotating hash; no cookies, no PII stored
- GDPR, CCPA, and PECR compliant by default; EU-hosted infrastructure
- Core metrics: pageviews, unique visitors, bounce rate, session duration, referrers, pages, countries, devices, browsers
- Custom event tracking with a lightweight JavaScript snippet (target under 2KB)
- Single-page dashboard accessible to non-technical users
- Self-hosting option under a permissive or AGPL licence

**Should-have (v1.1)**:
- Server-side tracking path (first-party proxy or server SDK) to improve data completeness against ad blockers
- Funnel analysis for multi-step conversion tracking
- Cohort and retention analysis
- AI-powered natural language summary (weekly digest: plain-English performance narrative with prioritised recommendations)
- Multi-site consolidated dashboard for agencies and multi-property teams
- REST API for programmatic data access

**Nice-to-have (backlog)**:
- Session replay with client-side PII masking before any data transmission
- Core Web Vitals (LCP, INP, CLS) performance tracking alongside page analytics
- AI anomaly detection on aggregated cohort data (privacy-preserving; no individual-level event access)
- Probabilistic cookieless multi-touch attribution using first-party signals
- Intelligent data minimisation using on-device or edge inference for selective event collection
