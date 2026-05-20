---
name: kingdom-keystone-projects
title: Project registry — keystone primitive (this folder)
status: discovery
created: 2026-05-05
updated: 2026-05-05
owners: [juno, koad, vesta]
goal_refs: [sovereign-operating-system, kingdom-memory-spine]
conversation_refs: []
tags: [meta, project-registry, keystone, atlas-keystone, mind-inventory]
relates-to:
  - mind-space-atlas
  - drift-atlas
  - control-tower-postgres
---

# Kingdom Keystone Projects

> The meta-project: this folder itself.

## What

A curated, operator-authored registry of projects in flight or
historically shipped. Each project gets one markdown primer
(this folder) — title, status, what, why, where it lives, what's
next, references.

The registry serves three roles:
1. **Operator inventory** — koad's table of contents for moving pieces
   that won't fit in working memory.
2. **Atlas keystone** — projects become large gravity-well nodes in
   `/realtime/atlas`; documents orbit the project they belong to.
3. **Conversation anchor** — sessions reference projects; future
   `juno projects suggest` walker correlates session-touched files
   into candidate clusters and surfaces them as proposed projects;
   koad authors the file (sovereign authoring discipline).

## Why

koad's articulation: *"my mind is not satasfied with my own inventory
of moving pieces."* The kingdom has 100+ briefs scattered across 11+
entity dirs. Each brief is signal but the operator can't fit the
inventory in his head. The registry is the consolidation layer — small,
durable, curated, ~10-30 active projects max at any time.

Aegis-checked direction earlier today: this is **not** a new framework
primitive (don't import false generality). It's an operator-overlay
layer that mirrors to a Keybase private repo, authored by koad.

## Where it lives

| Surface | Status |
|---------|--------|
| Local folder | `~/.koad-io/me/projects/` (this directory) |
| Future Keybase mirror | `keybase://team/kingofalldata.project-registry/self` (TBD — koad creates) |
| Future atlas integration | `Projects` collection projected by daemon indexer (after Keybase mirror exists) |
| Future CLI | `juno projects {list, show, suggest, link}` |

## Status (right now)

Today: stood up the local folder, seeded with PRIMER.md and 5
project files (this one + mind-space-atlas + drift-atlas +
control-tower-postgres + orphan-healing-arc). Curated, not crawled.

Pending:
- koad reviews the seed, accepts/edits the shape
- Keybase team `kingofalldata.project-registry` (or whatever name koad
  picks) — koad creates the team
- `git init` + first commit + remote wired to Keybase
- Migrate `~/.juno/horizons/` content as additional project primers
  (per koad's earlier articulation; structure A/B/C still unpicked
  per Aegis YELLOW gate)
- Atlas refactor: projects become keystone nodes; sessions move from
  graph to side-panel
- Walker: `juno projects suggest` from session-touched-file clusters

## What's next

1. **You read the seed primers and tell me what's missing or wrong.**
   The registry is yours to shape. I authored it as a starting point.
2. **Pick the Keybase team name.** `kingofalldata.project-registry`
   feels right; alternatives welcome.
3. **`git init` + `git remote add origin keybase://team/<name>/self`**
   — when satisfied with the shape.
4. **Migrate horizons.** koad's earlier articulation was that
   `~/.juno/horizons/` content moves here. The structure question
   (A flat / B nested / C altitude-rooted) is still your call. My
   lean: A (flat, frontmatter-driven `horizon:` field), so the same
   file can live at different altitudes over its lifetime without
   moving.
5. **Atlas refactor** — once this folder has files and a Keybase
   mirror, the daemon indexer projects them as a `Projects`
   collection. Atlas renders them as keystone nodes. Sessions move
   from graph nodes to side-panel listings (per Aegis-cleared
   "sessions out of map" direction).
6. **Walker** — phase 2. `juno projects suggest` reads session
   transcripts, clusters frequently-touched-together files, surfaces
   as candidate projects. Never auto-writes (Aegis's sovereign gate).

## References

- Aegis assessment: `~/.aegis/assessments/2026-05-05-projects-primitive-mirror-check.md`
  (the YELLOW that shaped this direction)
- Today's articulation: koad's own message at the keystone-pivot
  point of the session
- Memory: `project_user_vs_kingdom_layer.md` (operator overlay vs
  framework skeleton)
