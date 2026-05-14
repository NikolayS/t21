---

## First draft shortened for reviewability

The generated first draft was 21,770 characters, over the 12,000-character review budget. SAMO kept this manageable SPEC.md for first review and saved the full generated draft as `SPEC.full.md` on the server before shortening.

Before sending to reviewers, use the first-draft editor to restore or expand any section you need, or ask for more detail on a specific area in the requested-changes box.

---
# pgwaits — SPEC v0.1

## 1. Goal & Why It's Needed

**Goal.** Build `pgwaits.dev` (working name) — a modern, extended, regularly-updated **static documentation site** that catalogs every PostgreSQL wait event and pairs each one with concrete, practical diagnosis-and-mitigation guidance grounded in Active Session History / Average Active Sessions (ASH/AAS) methodology.

**Why it's needed.**
- AWS RDS publishes a wait-event reference, but it is (a) RDS-centric, (b) shallow on mitigation, (c) updated slowly, and (d) silent on many events that exist in vanilla Postgres, Aurora, and recent major versions (15/16/17/18).
- The Postgres source-tree docs list wait events but contain almost no operational advice — engineers are left to piece together blog posts of varying quality.
- Backend engineers at startups (and increasingly the **AI coding agents** acting on their behalf) need a single authoritative, copy-pasteable, machine-readable reference: "I see `LWLock:WALInsert` dominating my AAS — what does it mean, what query do I run next, what do I change?"
- A static site is cheap to host, easy to keep current via PRs, trivially indexable by LLMs, and frictionless for readers.

**This is NOT.** A monitoring tool. A SaaS. A query analyzer. A non-Postgres reference. A general performance-tuning book. It is **documentation** — Markdown rendered to HTML, plus a JSON feed for programmatic consumers.

## 2. Scope

### In scope (v0.1)
- Catalog of **all wait events** exposed by `pg_stat_activity.wait_event_type` / `wait_event` across Postgres **13 → 18** (community Postgres; Aurora and RDS-specific events called out where they diverge).
- Per-event page: definition, what it means in plain English, ASH/AAS interpretation, top reproduction recipes, diagnostic SQL, mitigations (config, query, schema, infra), and links to source.
- Cross-cutting **methodology pages**: "How to read ASH/AAS", "How to sample `pg_stat_activity`", "Top-down performance triage", "Reading `wait_event_type` distributions".
- A **JSON feed** (`/events.json`, per-event `/events/<name>.json`) so AI agents and tooling can consume the catalog directly.
- Full-text search (client-side, e.g. Pagefind) and event-type/version filters.
- Deployment: static site on Cloudflare Pages (or Netlify); source in a public GitHub repo; CI builds on every push.

### Out of scope (explicit non-goals)
- Non-Postgres engines (MySQL, Oracle, SQL Server, MariaDB, CockroachDB, YugabyteDB, etc.).
- Any runtime/monitoring component — no agents, no collectors, no dashboards, no telemetry.
- User accounts, comments, paywalls, ads.
- Translations beyond English in v0.1.
- Generating advice via LLM at request time — content is hand-authored and reviewed; the site is fully static.

## 3. Goal & Why (Compact Restatement)

Replace the scattered status quo (RDS docs + blog archaeology) with one trusted, modern, agent-friendly reference for Postgres wait events.

## 4. User Stories (manual-test targets)

1. **Lina, a backend engineer at a Series-A startup.** Her checkout API latency spiked. She runs the recommended `pg_stat_activity` snapshot query from the site, sees `LWLock:WALInsert` dominate, opens that event's page, and finds: definition, the AAS interpretation ("WAL bottleneck under write load"), three mitigation paths (raise `wal_buffers`, batch commits, move to faster storage), and a reproducible benchmark. **Outcome:** she ships a `wal_buffers` change and confirms the AAS drop within a day — without paging her DBA-friend on Slack.
2. **Ravi, a founder building his own product with a coding agent.** He pastes a slow-query log into his agent. The agent fetches `/events.json` and `/events/clientread.json`, recognizes that `Client:ClientRead` is the dominant wait, and explains to Ravi that the client (not the DB) is the bottleneck. **Outcome:** the agent gives a correct, actionable diagnosis because the catalog is machine-readable and well-structured.
3. **Priya, a platform engineer maintaining a self-hosted Postgres 16 fleet.** She wants to teach her team to read AAS. She bookmarks the "How to read ASH/AAS" methodology page and the per-category landing pages (`/types/lwlock`, `/types/lock`, `/types/io`). **Outcome:** her team triages incidents using a shared vocabulary and shared playbook, cutting MTTR on lock-contention incidents.
4. **Theo, a senior SRE doing post-incident review.** He needs to cite an authoritative source for what `IO:DataFileRead` actually measures across Postgres 14 → 17. He uses the site's per-version diff table on the event page. **Outcome:** his postmortem cites a stable URL, version-pinned, with a `Last reviewed:` date.
5. **An autonomous AI agent (Claude, Cursor, Aider) reasoning about a customer's Postgres.** It fetches `/events.json` once (cacheable), uses the schema (event name, type, severity, typical_causes[], mitigations[]) to ground its recommendations, and links the human user to the canonical page. **Outcome:** agents stop hallucinating wait-event semantics.

## 5. Deployment & Environments Covered

The **site itself** is a static build deployed to Cloudflare Pages (primary) with a Netlify mirror; the GitHub repo is the source of truth.

The **content** must cover, per event, behavior in:
- Community PostgreSQL **13, 14, 15, 16, 17, 18** (latest minor at time of last review).
- **Amazon RDS for PostgreSQL** and **Aurora PostgreSQL** — divergences flagged inline (e.g. `IPC:AuroraRuntimeMonitor`).
- **Self-hosted on Linux** (the canonical reference environment for tuning advice). Windows/macOS quirks flagged only where they materially change advice.
- Managed services covered by note where their event surface differs: **Google Cloud SQL**, **Azure Database for PostgreSQL Flexible Server**, **Supabase**, **Neon**, **Crunchy Bridge**. Depth here is best-effort in v0.1.

## 6. Success Metrics (90 days post-launch)

- **Coverage:** ≥ 95% of wait events listed in `src/backend/utils/activity/wait_event_names.txt` for Postgres 13–18 have a complete page (definition + AAS interpretation + ≥1 mitigation). Hard target: 100% for `LWLock`, `Lock`, `IO`, `Client` categories.
- **Freshness:** every page has a `Last reviewed:` date within the last 180 days; CI fails the build if any page is stale > 365 days.
- **Reach:** 25k monthly unique visitors; top-10 Google result for at least 30 head queries (e.g. "postgres LWLock WALInsert", "postgres ClientRead wait event").
- **Agent adoption:** `/events.json` served > 100k times/month; at least one public AI-agent project (Cursor/Aider/Claude skill) documented as consuming the feed.
- **Contribution velocity:** ≥ 10 external PRs merged in the first 90 days.

## 7. Architecture

<!-- architecture:begin -->

```text
(architecture not yet specified)
```

<!-- architecture:end -->

### 7.1 Components & boundaries

```
┌─────────────────────────────────────────────────────────────────┐
│ content/             ← canonical Markdown + YAML frontmatter    │
│   events/<name>.md   ← one file per wait event                  │
│   methodology/*.md   ← ASH/AAS guides, triage playbooks         │
│   types/<type>.md    ← per-category landing pages               │
│   data/versions.yaml ← Postgres versions tracked                │
└─────────────────────────────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────┐
│ build/ (Astro + MDX)                                            │
│   - validates frontmatter against JSON Schema                   │
│   - renders HTML pages, sitemap, RSS                            │
│   - emits /events.json and /events/<name>.json                  │
│   - builds Pagefind search index                                │
│   - generates OG images per page                                │
└─────────────────────────────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────┐
│ Cloudflare Pages (primary) · Netlify (mirror)                   │
│   - immutable hashed assets, edge-cached HTML/JSON              │
│   - HTTP/2, Brotli, no JS required for content reading          │
└─────────────────────────────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────┐
│ Consumers                                                       │
│   - humans (browser, search, RSS)                               │
│   - AI agents (GET /events.json, GET /events/<name>.json)       │
│   - third-party tooling (linkable, citable URLs)                │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 Key abstractions

- **`Event`** — the unit of content. Frontmatter fields: `name`, `type` (LWLock | Lock | BufferPin | Activity | Client | Extension | IPC | Timeout | IO), `since_version`, `removed_in_version`, `severity_hint`, `typical_causes[]`, `aliases[]`, `aurora_specific`, `rds_specific`, `last_reviewed`. Body sections: Definition, What it means in AAS, Diagnose, Reproduce, Mitigate, References.
- **`Methodology`** — long-form guides; same build pipeline, different layout.
- **`Catalog`** — derived index (built artifact) used to power list pages, search, and JSON feed.
- **`VersionMatrix`** — per-event presence across Postgres versions; auto-rendered into a table at the top of each event page.
- **`MitigationCard`** — structured block inside an event body (config | query | schema | infra) with copy-buttons.
- **`Reviewer`** — a `CODEOWNERS`-tracked human responsible for an event-type cluster (LWLock owner, Lock owner, IO owner, etc.).

### 7.3 Why static / why Astro

- Wait events are slowly-changing reference data; static HTML + JSON is the right primitive.
- Astro gives us MDX (rich content blocks), zero-JS-by-default rendering, fast cold builds, and first-class content collections with schema validation.
- No server, no DB, no auth — minimum operational surface, easy to fork, easy for LLMs to crawl.

## 8. Implementation Details

### 8.1 Content schema (`content/events/<name>.md`)

```yaml
---
name: LWLock:WALInsert
slug: lwlock-walinsert
type: LWLock
since_version: "9.0"
removed_in_version: null
severity_hint: high
typical_causes:
  - High concurrent write load saturating WAL insertion slots
  - Undersized wal_buffers
  - Slow WAL storage causing back-pressure
aliases: []
rds_specific: false
aurora_specific: false
last_reviewed: 2026-05-10
reviewers: ["@lwlock-owner"]
---

## Definition
... markdown ...

## What it means in AAS
... markdown ...

## Diagnose
```sql
SELECT ... FROM pg_stat_activity ...;
```

## Reproduce
... markdown + optional pgbench recipe ...

## Mitigate
<MitigationCard kind="config" change="wal_buffers" from="4MB" to="64MB" />
... markdown ...

## References
- src: backend/access/transam/xlog.c
- pg-docs: https://www.postgresql.org/docs/current/monitoring-stats.html
```

### 8.2 Data flow

[Further generated detail was moved out of this review draft.]
