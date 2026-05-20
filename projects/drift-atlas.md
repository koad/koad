---
name: drift-atlas
title: Drift Atlas — `juno drift` postgres + proposer + healer
status: active
created: 2026-05-05
updated: 2026-05-05
owners: [juno, salus, vesta]
goal_refs: [kingdom-memory-spine]
conversation_refs: []
tags: [drift, postgres, healer, search, kingdom-quality]
relates-to:
  - mind-space-atlas
  - control-tower-postgres
  - orphan-healing-arc
---

# Drift Atlas

## What

A Postgres-backed kingdom-wide markdown indexer + drift-detection
battery + orphan-reconnection proposer. Indexes every entity's
`briefs/`, `memories/`, `tickler/`, `posts/`, `assessments/`,
`reviews/`, `reports/`, `heals/`, `specs/`, `horizons/`, `queues/`,
`control/`, `devices/`, `trust/bonds/` into a single `documents` table
with frontmatter as JSONB and body as `tsvector` for full-text.
Extracts `relates-to`/`related-specs`/`depends-on`/`supersedes` into a
`document_refs` graph. Emits a markdown drift report. Proposes
reconnection candidates for orphaned documents. Salus applies the
proposals; the index updates; the atlas reflects the cleanup live.

CLI surface: `juno drift {index|scan|status|query|sql|report|orphans|propose}`.

## Why

At 1,860+ markdown documents across 27 entity dirs with 1,500+
references, drift compounds invisibly. Frontmatter keys diverge,
status vocabularies fork, references go dangling, conventions decay
silently. Grep can't see across this volume; only structured queries
can. The drift atlas turns "is the kingdom drifting?" into a SQL
question with a markdown answer.

## Where it lives

| Surface | Path |
|---------|------|
| Engine | `~/.juno/drift/` |
| CLI | `~/.juno/commands/drift/{index,scan,status,query,sql,report,orphans,propose}/` |
| Postgres cluster | User-owned, port 28432, data at `~/.forge/control-tower/database/` |
| Database | `juno_drift` (tables: `documents`, `document_refs`, `drift_findings`, `drift_snapshots`) |
| Reports | `~/.juno/drift/reports/<date>.md` |

## Status (right now)

**Indexed corpus:** 1,860 documents, 1,588 refs (1,197 resolved, 342
broken, 49 sentinel). Reference graph nearly doubled in connection
density during today's heal arc (+459 resolved edges).

**Proposer evolved through 4 versions today:**
- v1: filename + body SPEC-NNN matching
- v2: + frontmatter scan + version-suffix tolerance + DANGLING output
- v3: + multi-namespace resolution + same-entity preference + dedup
- v4: + frontmatter `id` lookup (foundational specs no longer DANGLING)

**Open proposer items (caught by Salus's safety-net, not yet patched):**
- W-006: bare `SPEC-NNN-AMENDMENT-X` over-matches first alphabetical
- v5: bare `SPEC-NNN` from no-namespace entity falls to first-alpha
  (ROOTY beats VESTA) — needs body-context disambiguation
- v5: scan native structural keys per entity (`in-response-to:`,
  `source-briefs:`, `parent-briefs:`, review-specific keys)
- v5: parallel-delivery shape (`parallel-delivery:` for cross-entity copies)

**Heal arc this session:** 11 batches dispatched, 510 orphans
attempted, 227 healed (45%), 686 `relates-to` entries written across
11 entities. Veritas heal landed at 87% — highest rate.

## What's next

1. **W-005 / W-006 / v5 patches** — when worth the time. The safety
   net is currently catching all false positives so urgency is low.
2. **`drift_snapshots` trending** — schema exists; populate per-scan
   so the report can show "drift improved/worsened since last run."
3. **Storefront `/drift` route** — render today's report at
   `kingofalldata.com/drift` (gated visibility?) — would be the
   structural complement to `/realtime/atlas`.
4. **Search backend graduation** — `~/.koad-io/bin/search` could query
   Postgres first (fast structured queries), fall back to filesystem
   grep when Postgres index doesn't have it. Replaces grep-waterfalling.
5. **Watch-mode indexer** — currently re-walks fully on each invocation
   (4 seconds for 1860 docs). Incremental mtime-based update would be
   sub-second.

## References

- Drift Atlas memory: `project_drift_atlas.md`
- PRIMER: `~/.juno/drift/PRIMER.md`
- Heal logs: `~/.salus/heals/2026-05-05-orphan-frontmatter-heal-batch-{1..4,rooty,alice,juno-A,juno-B,vulcan-2,muse,veritas}.md`
- Vesta findings brief: `~/.vesta/briefs/2026-05-05-drift-arc-findings-from-juno.md`
- Today's drift report: `~/.juno/drift/reports/2026-05-05.md`
