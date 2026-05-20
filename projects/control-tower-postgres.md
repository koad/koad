---
name: control-tower-postgres
title: Control-tower as Postgres control plane + audit trail
status: discovery
created: 2026-05-05
updated: 2026-05-05
owners: [juno, vulcan, vesta]
goal_refs: [kingdom-memory-spine]
conversation_refs: []
tags: [control-tower, postgres, daemon, audit, control-plane, architecture]
relates-to:
  - drift-atlas
  - mind-space-atlas
  - kingdom-keystone-projects
---

# Control-tower as Postgres control plane

## What

Architectural direction articulated this session for what
`~/.forge/control-tower/` becomes once the kindergarten transition
happens: a Postgres-backed **control plane and audit trail** that
subscribes to `~/.koad-io/daemon/` (the kindergarten projection) via
DDP and persists everything that flows through it.

The split:
- **Daemon** (`~/.koad-io/daemon/`) — kindergarten, volatile, in-memory,
  hot-reload, the live filesystem projection. Restarts clean. Any new
  operator gets this.
- **Control-tower** (`~/.forge/control-tower/`) — Postgres-backed,
  durable, historical. Subscribes to daemon collections via DDP, writes
  through to Postgres. Powers historical queries + audit + the
  storefront's history views.

Postgres lives at `~/.forge/control-tower/database/` (user-owned
cluster, port 28432). Already running — `juno_drift` is its first
tenant database. Future tenants: `control_tower` (audit), `kingdom`
(unified read-only views).

## Why

The kindergarten daemon is volatile by design. Restart = fresh state.
Fine for a new operator; not fine for kingofalldata.com which deserves
durable lookups and operational accountability. Operation-is-the-demo
breaks if "what did Vulcan ship last week" stops working when the
daemon reboots Tuesday.

Aegis-checked direction earlier today named this as the right shape —
**control-tower is a CONSUMER of the daemon, not a fork.** Same
relationship as the storefront has to the daemon, just with persistence
behind it.

## Where it lives

| Surface | Path / state |
|---------|--------------|
| Postgres | `~/.forge/control-tower/database/` (cluster), port 28432 |
| Current databases | `juno_drift` (drift atlas) |
| Future databases | `control_tower` (audit history), maybe `kingdom_views` |
| Future bridge | `~/.forge/control-tower/src/server/postgres-bridge/` (TBD) |
| Future query surface | Meteor.methods on control-tower exposing historical queries to storefront |

## Status (right now)

- ✅ Postgres cluster running, user-owned (matches sovereignty pattern)
- ✅ `juno_drift` populated as first tenant
- ✅ Control-tower currently runs as the live daemon (legacy of pre-split)
- ⏸ Not yet a daemon-DDP-consumer — still authoritative for live state
- ⏸ Kindergarten transition (move runtime to `~/.koad-io/daemon/`) not started
- ⏸ Audit-trail tables (emissions history, flight history, sigchain mirror) not designed

## What's next

**Sequencing matters here.** koad's current perimeter arc is sigchain →
repo migrations → storefront publish → Mercury 00001. The control-tower
pivot should not interrupt that. Likely sequence after perimeter arc
lands:

1. **Daemon kindergarten parity check** — `~/.koad-io/daemon/` boots
   clean, has the indexers it needs (passengers, documents, sessions,
   bonds, keys), can run alone.
2. **Cut over** — stop control-tower-as-daemon, start
   `~/.koad-io/daemon/` as the live daemon on 28282. Verify desktop +
   storefront + dark-passenger continue working.
3. **Control-tower becomes consumer** — its src/server/ refactors to
   `DDP.connect` to the daemon, subscribe to the rich indexer
   collections, write-through to Postgres.
4. **Audit-trail schemas** — design `emissions_history`, `flight_history`,
   `sigchain_archive`, etc. Start with what the storefront needs for
   "what happened last week" queries.
5. **Meteor.methods** — expose historical queries to storefront via
   methods, not direct Postgres. Storefront subscribes to live (daemon)
   AND queries historical (control-tower).
6. **pg_cron / LISTEN-NOTIFY** — when patterns warrant.

## References

- Memory: `project_daemon_graduation_model.md` (rewrote 2026-05-05 to
  reflect the new direction)
- Memory: `project_daemon_no_state_db.md` (the kindergarten constraint)
- Memory: `feedback_dispatch_to_live_daemon_path.md` (the operational
  reality — control-tower IS port 28282 today)
- Aegis assessment: `~/.aegis/assessments/2026-05-05-projects-primitive-mirror-check.md`
  (mentions the same architectural posture in passing)
- Reference work: TheCodingGopher's "I replaced my entire tech stack
  with Postgres" — pgvector, pg_cron, full-text, LISTEN/NOTIFY,
  unlogged tables, PostgREST
