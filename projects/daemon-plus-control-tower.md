---
name: daemon-plus-control-tower
title: Daemon as base, control-tower as bolt-on (eat our own dog food)
status: ready
created: 2026-05-06
updated: 2026-05-06
owners: [juno, vulcan, vesta]
goal_refs: [kingdom-memory-spine]
conversation_refs: []
tags: [control-tower, daemon, architecture, sovereignty, divergence-fix]
relates-to:
  - control-tower-postgres
  - mind-space-atlas
  - drift-atlas
---

# Daemon as base, control-tower as bolt-on

## What

Reorient the live runtime so `~/.koad-io/daemon/` is the **base** and
`~/.forge/control-tower/` is a **bolt-on consumer** sitting on top of it
via DDP. Today the relationship is inverted: control-tower is the live
daemon at port 28282, and `~/.koad-io/daemon/` is an "architectural
reference" that quietly diverges every time someone edits the wrong path.

The fix is structural, not procedural: stop having two source-of-truth
trees. One daemon, one runtime, one place to edit. Anything Postgres-y
or audit-shaped lives in a control-tower bolt-on that subscribes to the
daemon, never replaces it.

## Why

This problem is not theoretical. It bit again 2026-05-06 during the
post-rekey storefront work: edits to `~/.koad-io/daemon/src/` did not
hot-reload because the live daemon at port 28282 was running from
`~/.forge/control-tower/src/`. Same indexer file existed in both trees
with no enforcement that they stayed in sync. The kindergarten path
silently rotted. This is the THIRD time the divergence has caused real
work to land in the wrong place.

The framework's whole pitch is "the operation is the demo." If our own
operators can't keep the framework's own daemon from forking off into a
private business overlay, no new operator will either. We are not
eating our own dog food. Fix that, and the framework's claim
("kindergarten boots clean for any new operator") becomes provable
because **we ourselves are running it**.

## The shape

```
~/.koad-io/daemon/              ← BASE. Live runtime. Port 28282. Hot-reload.
                                   Filesystem indexers, MCP, emissions,
                                   triggers, identity submission. Volatile.
                                   Any new operator gets this. No business
                                   in here.

~/.forge/control-tower/         ← BOLT-ON. Postgres-backed audit + history.
                                   DDP-subscribes to daemon collections,
                                   writes through to Postgres. Provides
                                   historical queries. Storefront
                                   subscribes to daemon for live AND
                                   queries control-tower for history.
                                   Restartable independently. Optional.
```

The cutover is not a refactor — it's a runtime swap:

1. Bring `~/.koad-io/daemon/` to feature parity with whatever
   control-tower-as-daemon currently provides.
2. Stop control-tower's daemon process. Start the kindergarten daemon
   on port 28282.
3. Refactor control-tower's `src/server/` to DDP.connect to the daemon
   and write through to Postgres. Drop its own filesystem indexers.

## Why this fixes the divergence

There is no longer a "live path" different from the "kindergarten
path." Any edit to `~/.koad-io/daemon/src/` is automatically the live
edit. Any new operator runs the same daemon we do. Control-tower is
clearly opt-in — it adds Postgres + audit when you want them, doesn't
hide a second daemon under the hood.

## What's in the daemon today (kindergarten path)

`~/.koad-io/daemon/src/server/` already has:
- `indexers/entity-scanner.js`
- `indexers/flight-scanner.js`
- `indexers/triggers-scanner.js`
- `indexers/workers-scanner.js`
- `indexers/session-scanner.js`
- `merkle.js`
- `api.js` (SPEC-150 head submission, declarations, emissions)
- All the standard daemon endpoints

What it lacks vs control-tower (audit pass needed):
- Postgres connection / write-through (intentionally — that's the bolt-on)
- Whatever control-tower-specific indexers exist that aren't in kindergarten
- Whatever extra API endpoints control-tower added

## Sequencing

This gates on the perimeter arc (sigchain → repo migrations →
storefront publish → Mercury 00001). After perimeter:

1. **Audit pass** — diff `~/.koad-io/daemon/src/` vs
   `~/.forge/control-tower/src/`. Find every divergence. For each:
   - Belongs in daemon (filesystem-projecting): land in
     `~/.koad-io/daemon/src/`.
   - Belongs in control-tower (Postgres / audit / history): land in
     `~/.forge/control-tower/src/` AS A CONSUMER, not a duplicate.
2. **Boot test** — kindergarten daemon boots clean, all indexers fire,
   storefront connects, MCP tools work. Verify on a fresh-feeling state.
3. **Cutover** — stop control-tower-as-daemon, start kindergarten
   daemon on port 28282. Verify storefront, desktop, dark-passenger,
   harness sessions all continue working.
4. **Refactor control-tower to consumer** — DDP.connect to daemon,
   subscribe, write-through to Postgres. Test independent restartability.
5. **Document the bolt-on pattern** — Vesta writes a SPEC for "consumer
   apps that DDP-subscribe to the kindergarten daemon and add
   persistence." Becomes the template for future bolt-ons.
6. **Update memories** — `feedback_dispatch_to_live_daemon_path.md`
   inverts: control-tower is no longer "the live path"; daemon is.

## What's NOT in scope

- Building the audit-trail Postgres schemas. That's the
  control-tower-postgres project. This project is just about restoring
  the daemon as base.
- Touching the storefront. It already speaks DDP to whatever's at port
  28282 — the cutover is invisible to it.
- Eliminating control-tower. Control-tower stays — it just stops being
  the daemon and becomes a Postgres bolt-on consumer.

## Operational discipline (during transition)

Until cutover lands:
- Edits go to BOTH `~/.koad-io/daemon/src/` AND
  `~/.forge/control-tower/src/` for any file shared between the two.
- Brief assessments name BOTH paths when they touch indexer/api code.
- The kindergarten path edit is the spec; the control-tower edit is the
  operational mirror.

After cutover:
- Edits go to `~/.koad-io/daemon/src/` ONLY for daemon work.
- Control-tower edits are for Postgres / audit / consumer logic only.

## References

- Existing project: `~/.koad-io/me/projects/control-tower-postgres.md`
  (the future-tense version of this; this project makes it present-tense)
- Memory: `feedback_dispatch_to_live_daemon_path.md` (the operational
  workaround that this project retires)
- Memory: `project_daemon_evolution_space.md` (the original kindergarten
  premise — already correct, just not enforced)
- Memory: `project_daemon_graduation_model.md` (the relationship pattern)
- 2026-05-06 incident: post-rekey storefront work edited kindergarten
  path, no hot-reload, had to re-edit control-tower path. Catalyst for
  this project being filed as `ready` instead of `discovery`.
