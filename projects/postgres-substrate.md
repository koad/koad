---
name: postgres-substrate
title: Postgres substrate — kingdom's structured query layer
status: active
created: 2026-05-05
updated: 2026-05-05
owners: [juno, vulcan]
goal_refs: [kingdom-memory-spine]
conversation_refs: []
tags: [postgres, substrate, infrastructure, query-layer, sovereignty]
relates-to:
  - drift-atlas
  - control-tower-postgres
  - mind-space-atlas
  - session-indexer
---

# Postgres substrate

> Started as an experiment this afternoon; already feeding production
> tooling; about to publish to the live site.

## What

A user-owned PostgreSQL 15 cluster running locally, bound to ZeroTier +
localhost only (same hard-shell-soft-interior pattern as the daemon).
Data lives entirely in `~/.forge/control-tower/database/` under koad's
own user — not the system `postgres` user. Binaries from apt; cluster
init via `initdb` as koad; lifecycle via `pg_ctl`. Sovereign
end-to-end: `apt install postgresql` for the binaries, the data
belongs to the operator.

This is the kingdom's first structured-query layer. Filesystem +
markdown is the canonical substrate; Postgres is the projection +
query plane atop it.

## Why

The kingdom has thousands of markdown documents, hundreds of session
transcripts, dozens of entities, growing daily. Filesystem is the
authority; grep + sin handle the obvious queries. But several classes
of question can't be asked of the filesystem:

- **Cross-cutting structured queries:** "Every brief tagged
  `priority: high` that mentions 'postgres' touched in the last 30
  days, across all entities."
- **Reference graph queries:** "Documents with no inbound resolved
  refs (orphans), sorted by entity and kind."
- **Aggregations:** "Top 10 most-cited specs across the kingdom."
- **Historical lookups:** "What did Vulcan ship last week?" — requires
  durable storage outside the daemon's volatile in-memory.
- **Full-text + frontmatter joined:** "Specs in draft status whose
  body mentions 'sigchain' AND whose `entities` array contains
  'rooty'."

Each of these is one-line SQL with the right indexes. None of them
are tractable via grep at our corpus scale.

## Where it lives

| Surface | State |
|---------|-------|
| Cluster binaries | `/usr/lib/postgresql/15/bin/` (Debian package) |
| Cluster data | `~/.forge/control-tower/database/` (user-owned) |
| Cluster port | `28432` (ZT-bound + localhost) |
| Default Debian cluster | `5432` — exists, separate, ignored |
| Connection (CLI) | `psql -h /home/koad/.forge/control-tower -p 28432 -U koad -d <db>` |
| Lifecycle | `pg_ctl -D ~/.forge/control-tower/database {start,stop,status}` |

## Status (right now)

**Tenants:**
- `juno_drift` — populated, live, queried by `juno drift` CLI +
  proposer + Salus heal arc. ~1,860 documents, ~1,588 references.

**Active consumers:**
- `juno drift {index,scan,status,query,sql,report,orphans,propose}`
- `~/.juno/drift/walker.js` (kingdom-wide indexer)
- `~/.juno/drift/scan.sh` (drift battery)
- `~/.juno/drift/propose.sh` v4 (orphan reconnection proposer)
- Salus's batched heal flights (resolved 459+ edges today)

**Adjacent:**
- Control-tower currently runs its own daemon-style operations
  separately; not yet a Postgres consumer (per
  `control-tower-postgres` primer's discovery direction)

**Currently NOT consuming Postgres:**
- The atlas (`/realtime/atlas`) — reads daemon's in-memory
  Documents/DocumentRefs collections via DDP
- The storefront (any public-facing route) — reads daemon directly
- Sessions indexer — projects to in-memory daemon collections only

## What's next

The trajectory koad named: *"started an experiment, now publish from
it to live site."* The Postgres substrate is moving from
internal-tooling-only to live-site-feeding. Concrete next moves:

1. **Drift report on storefront.** Render the daily `juno drift scan`
   markdown at `kingofalldata.com/drift` (or under a
   gated/operator-only path first). Demonstrates real kingdom
   maintenance discipline; companion to the atlas. **Single Meteor
   route + one Meteor.method calling psql.**
2. **Atlas history view.** Atlas currently shows live state. A
   history layer (e.g. `?at=2026-04-30` URL parameter) would render
   the reference graph as it stood on a past date. Postgres has the
   data; storefront just needs the time-axis UI.
3. **Search backend graduation.** `~/.koad-io/bin/search` queries
   Postgres first (instant structured + full-text), falls back to
   filesystem grep when the index doesn't have it. Operator workflow
   improvement; potentially graduates to the framework.
4. **Sessions persistence.** Move `Sessions` + `SessionFiles` from
   daemon volatile into Postgres so the session corpus survives
   restarts and grows queryable across years.
5. **Audit trail for control-tower pivot.** Per
   `control-tower-postgres`, when control-tower becomes a daemon-DDP
   consumer, it persists everything that flows through to Postgres
   — emissions, flights, sessions, bonds. Postgres becomes the
   kingdom's audit substrate.
6. **Extension surfaces** (when they earn it): `pg_trgm` for fuzzy
   text, `pg_cron` for scheduled indexer sweeps, `LISTEN/NOTIFY` for
   reactive triggers bridging into DDP, `pgvector` for semantic
   search across briefs/specs.

## Why this is its own primer

Multiple projects consume the substrate; the substrate itself has
trajectory worth tracking. Drift atlas is one tenant. Control-tower
pivot is a future tenant. Storefront historical views is another.
Search backend graduation is another. The substrate primer answers
*"what is the cluster, where is it, who can use it"* in one place,
without spreading that detail across every consumer's primer.

It's parallel-shape with `session-indexer` — both are foundational
layers consumed by other projects.

## Sovereignty notes

- **Data lives in `~/`**, not `/var/lib/postgresql/`. Backup is `cp -r`
  + commit; no sudo required.
- **No SaaS dependency.** Cluster runs locally; no cloud Postgres.
- **No external network bind.** `listen_addresses = '10.10.10.10,127.0.0.1'`
  in `postgresql.conf`. nginx is the kingdom's only public door.
- **The Debian default cluster on 5432 is left running but unused.**
  Provides a no-op fallback if needed; no kingdom data lives there.
- **Reference inspiration:** TheCodingGopher's *"I replaced my entire
  tech stack with Postgres"* — pgvector, pg_cron, full-text,
  LISTEN/NOTIFY, unlogged tables, PostgREST. We're using the pattern;
  not all extensions yet.

## References

- Drift atlas project: `drift-atlas.md` (first tenant)
- Control-tower direction: `control-tower-postgres.md` (future tenant)
- Memory: `project_drift_atlas.md`
- Memory: `project_daemon_graduation_model.md` (volatile vs durable
  split — the architectural rationale for Postgres existing)
