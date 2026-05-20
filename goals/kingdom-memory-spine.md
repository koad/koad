---
name: kingdom-memory-spine
title: A durable memory spine connecting goals, projects, sessions, and flights
status: active
horizon: 20k
owners: [koad]
project_refs: [session-indexer, session-harvester, drift-atlas, orphan-healing-arc, postgres-substrate, daemon-plus-control-tower, control-tower-postgres]
tags: [memory, sessions, projects, goals, daemon, control-tower]
success:
  - Work launched from the cockpit carries goal/project ancestry into sessions, dispatches, flights, and landings.
  - Sessions and documents are searchable as context bubbles rather than orphaned transcripts.
  - Drift and orphan reports shrink because new work lands attached to durable containers.
relates-to:
  - session-indexer
  - session-harvester
  - drift-atlas
  - orphan-healing-arc
  - daemon-plus-control-tower
---

# Kingdom Memory Spine

## What becoming true looks like

Every meaningful unit of work knows why it exists. Goals and projects are durable containers; conversations and flights are traversable episodes beneath them.

## Why it matters

Without ancestry, the kingdom accumulates brilliant fragments that are hard to resume. The memory spine lets koad and the team re-enter work by purpose, not by remembering which session produced which artifact.

## Current evidence / current gap

Project primers, session archives, drift indexing, and daemon projections already exist. The missing loop is launching from a goal/project and preserving that ancestry through the harness and dispatch path.

## Projects serving it

- `session-indexer`
- `session-harvester`
- `drift-atlas`
- `orphan-healing-arc`
- `postgres-substrate`
- `daemon-plus-control-tower`
- `control-tower-postgres`

## Next concrete moves

- Project `Goals` beside `Projects` in the daemon.
- Browse and launch both from daemon-interface.
- Inject a bounded throne context bubble from the selected container.

## References

- `/home/koad/.juno/briefs/2026-05-19-throne-goals-projects-v1-implementation-checklist.md`
