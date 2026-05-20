---
name: mind-space-atlas
title: Mind-space Atlas — `/realtime/atlas`
status: active
created: 2026-05-05
updated: 2026-05-05
owners: [juno, vulcan, muse]
goal_refs: [sovereign-operating-system, kingdom-memory-spine]
conversation_refs: []
tags: [atlas, demo, storefront, mind-space, sovereignty-demo]
relates-to:
  - drift-atlas
  - control-tower-postgres
  - session-indexer-and-resume
  - mercury-00001-sovereignty-launch
---

# Mind-space Atlas

## What

A live 3D force-directed visualization of the kingdom's documents and
their references at `kingofalldata.com/realtime/atlas`. Each markdown
file is a node, each `relates-to` / `related-specs` / `depends-on` /
`supersedes` link is an edge. Color by entity, size by inbound-ref
count, click-to-focus camera, slow auto-orbit, legend with click-to-
gravitate by entity, drag-to-pin layout, side panel showing metadata
+ inbound/outbound ref counts + session-touch counts.

koad's name for it: **mind-space.** Not a graph — the kingdom's
thinking made navigable. *"Each click is show me this entity's mind."*

## Why

Two reasons:
1. **It's the strongest substrate-first demo we've ever produced.**
   Visitors don't need to read about why files-on-disk + reference
   graphs + sovereign infrastructure — they SEE it. Cloud-fragmented
   services structurally cannot render this view; nothing about them
   is a navigable structure.
2. **It's a working tool for the operator.** Click an entity, see
   their footprint. Click a node, get the full metadata. Filter by
   gravity to focus a sub-conversation. The same artifact serves
   external visitor and internal operator.

## Where it lives

| Surface | Path |
|---------|------|
| Daemon indexer | `~/.forge/control-tower/src/server/indexers/documents.js` + `sessions.js` |
| Daemon collections | `Documents`, `DocumentRefs`, `Sessions`, `SessionFiles` (in-memory, MONGO_URL=false) |
| Bridge | `~/.forge/packages/koad-io-bridge/server/bridge.js` (DDP wiring server↔daemon) + `client/collections.js` |
| Storefront route | `~/.forge/websites/kingofalldata.com/src/client/realtime/atlas/{templates.html, logic.js, styles.css}` |
| Self-hosted lib | `~/.forge/websites/kingofalldata.com/src/public/lib/3d-force-graph.min.js` (UMD bundle, no SaaS) |
| Public URL | `kingofalldata.com/realtime/atlas` |

## Status (right now)

Working features:
- Document nodes, reference edges, entity color, inbound-ref sizing
- Session nodes (toggle currently in graph, planned for side-panel-only)
- Click-to-focus camera (1200ms transition, becomes new orbit center)
- Always-settling simulation (cooldownTicks=Infinity, alphaDecay=0.001)
- Slow auto-orbit (autoRotateSpeed=0.1, OrbitControls)
- Legend with click-to-gravitate (selected entity 2x pull to center)
- Juno selected by default on first render
- Drag-to-pin (onNodeDragEnd sets fx/fy/fz)
- Right-side slide-out sidebar with metadata + counts
- 2x outward initial zoom for breathing room
- Strict link filtering (no orphan-node crashes during DDP sync)
- Debounced rerender (300ms coalesce during initial sync)

Pending:
- Sessions out of map → side-panel-only (per Aegis YELLOW direction)
- Projects (this registry) as keystone nodes
- Muse Phase 3 visual polish (outfit palettes, kind geometry, mobile)
- Save-layout persistence (so sculpted views survive refresh)
- Atlas mention in Mercury 00001 (brief filed)

## What's next

**Near-term (paired with koad):**
1. Muse Phase 3 brief: outfit palettes for entity color (replace hash),
   kind-specific geometry (sphere/cube/octahedron per kind), mobile
   fallback, side-panel polish, copy on the page.
2. Sessions-out-of-map refactor — sessions move to a "conversations
   that touched this" panel beneath the document metadata.
3. Projects-as-keystone — when this registry is populated, projects
   become big keystone nodes in the atlas; documents orbit the projects
   they belong to.

**Packaging (later — graduation):**
4. Extract atlas to a reusable Meteor package at
   `~/.forge/packages/atlas/` so other kingdoms can drop it onto their
   own daemon and storefront.
5. After atlas package proves out, candidate for graduation to
   `~/.koad-io/packages/atlas/` if it's generic enough (per
   project_framework_skeleton — kindergarten-minimum gate).

**Shape evolution:**
6. Save-layout (per-node `fx/fy/fz` persisted to a daemon collection,
   so the atlas remembers the layout koad sculpts).
7. Multi-select legend (cmd-click two entities → both gravitate).
8. Filter by kind (kind chips above legend).
9. Stale-glow (red tint on docs with `status:active` + mtime > 14d).
10. Atlas-as-substack-hero — link from Mercury 00001 + screenshot embed
    in the X thread.

## References

- Brief that initiated it: `~/.juno/briefs/2026-05-05-realtime-atlas-3d-graph.md`
- Sessions extension: `~/.juno/briefs/2026-05-05-sessions-indexer-and-atlas-extension.md`
- Aegis check: `~/.aegis/assessments/2026-05-05-projects-primitive-mirror-check.md`
- Mercury 00001 atlas anchor: `~/.mercury/briefs/2026-05-05-mercury-00001-atlas-anchor-direction.md`
- Memory: `project_drift_atlas.md`, `feedback_dispatch_to_live_daemon_path.md`
