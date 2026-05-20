---
name: session-indexer
title: Session indexer — conversations as kingdom substrate
status: active
created: 2026-05-05
updated: 2026-05-05
owners: [juno, vulcan]
goal_refs: [kingdom-memory-spine]
conversation_refs: []
tags: [sessions, conversations, harness, archive, resume, walker, indexer]
relates-to:
  - mind-space-atlas
  - drift-atlas
  - kingdom-keystone-projects
  - control-tower-postgres
---

# Session indexer

## What

A daemon indexer that watches `~/.forge/archive/sessions/**/*.jsonl`
and `~/.forge/archive/legacy/**/*.jsonl` (every harness session
transcript), projects them into in-memory `Sessions` and `SessionFiles`
collections, exposes them via DDP, and surfaces them in the storefront
sidebar as the conversational layer beneath every kingdom file.

Each session record carries: ID, harness type (`claude-code`,
`opencode`, etc.), entity, started_at, turn count, tool-call count,
first-message summary. Each `SessionFiles` record is a (session,
touched_path) edge with the tool that touched it (Read, Edit, Write,
NotebookEdit, Bash). Click any document in the atlas → side panel
shows every session that touched it. Click a session node → copyable
`claude --resume <id>` to re-enter the conversation that produced
the work.

## Why

Conversations are the kingdom's most ephemeral substrate. The work of
the kingdom *happens in conversation* — sigchain ceremonies, channel
rooms, paired dispatches, debugging arcs, articulations like the
keystone-projects pivot earlier today. Until indexed, those
conversations are write-once log files that nobody can navigate.

Indexing them gives the operator three things:
1. **Provenance.** "Who thought this through, and when?" Click any
   document, see the conversations that produced it.
2. **Resume.** Re-enter past conversations to continue thinking, with
   full prior context. Across harness deaths, machine reboots, time.
3. **Project discovery (downstream).** A walker reads session
   transcripts, clusters frequently-touched-together files, surfaces
   candidate projects to populate `~/.koad-io/me/projects/`. Sessions
   become the substrate from which projects are *recognized*, not
   designed.

Cloud-fragmented services structurally cannot do this — your
conversations live in vendor surfaces, addressable only by their
proprietary IDs, with no resume across products. The kingdom's
filesystem-as-substrate makes navigable conversation memory possible
because the conversations live on disk and the resume command lives
in your bash.

## Where it lives

| Surface | Path |
|---------|------|
| Source archive (modern) | `~/.forge/archive/sessions/<YYYY-MM-DD>/<agent-id>.jsonl` |
| Source archive (legacy) | `~/.forge/archive/legacy/<workbench>/<YYYY-MM-DD>/<uuid>.jsonl` |
| Daemon indexer | `~/.forge/control-tower/src/server/indexers/sessions.js` |
| Mirror (kindergarten target) | `~/.koad-io/daemon/src/server/indexers/sessions.js` |
| Daemon collections | `Sessions`, `SessionFiles` (in-memory, MONGO_URL=false) |
| DDP publishes | `sessions.index`, `sessions.files` |
| Bridge | `~/.forge/packages/koad-io-bridge/server/bridge.js` + `client/collections.js` |
| Storefront null pub | `~/.forge/websites/kingofalldata.com/src/server/daemon-bridge.js` (cursors include Sessions + SessionFiles) |
| Atlas integration | `~/.forge/websites/kingofalldata.com/src/client/realtime/atlas/logic.js` (session nodes namespaced `session:<id>`) |
| Env gate | `KOAD_IO_INDEX_SESSIONS=true` in `~/.koad-io/.env` |

## Status (right now)

- ✅ Indexer running on control-tower, gated by env var
- ✅ 39 sessions indexed at first scan, ~489 file-touch edges
- ✅ Click-to-resume console log emits the `claude --resume <id>` command
- ✅ Atlas renders session nodes (Phase 1 placeholder gray)
- ✅ DDP reactive — drop a new session JSONL, atlas updates within seconds
- ⏸ Sessions still on the atlas map; planned move to side-panel-only
  (per Aegis-cleared "files-only graph" direction + koad articulation)
- ⏸ Resume affordance currently console-only; storefront UI for "click
  to copy resume command" in side panel is Phase 3 (Muse)
- ⏸ opencode `~/.local/share/opencode/opencode.db` not ingested
  (different schema, follow-up — see `project_opencode_cost_capture`)
- ⏸ Walker for project-candidate suggestion not built
- ⏸ Per-document "conversations that touched this" panel not yet a
  proper UI surface in the atlas sidebar (data is there, render is
  basic)

## What's next

**Near-term (after you greenlight):**
1. **Sessions-out-of-map refactor.** Sessions stop being graph nodes;
   move to side-panel "conversations that touched this document"
   listing. Rich card per session: harness, entity, started_at, turn
   count, summary excerpt, copyable `claude --resume <id>`. The atlas
   becomes files-only as you articulated; sessions become connective
   tissue you read about, not navigate as nodes.
2. **opencode session ingestion.** Read `~/.local/share/opencode/opencode.db`
   (per `project_opencode_cost_capture`); project as same `Sessions` /
   `SessionFiles` shape. Now resume affordance works for opencode too.

**Walker (the project-discovery layer):**
3. **`juno projects suggest`** — scan `Sessions` + `SessionFiles`,
   cluster files frequently touched in same sessions, surface as
   candidate projects. Output: a markdown report of N proposed
   project clusters (with title hints from session summaries, owner
   hints from session entities, file lists). koad reviews and
   AUTHORS the project primer file in `~/.koad-io/me/projects/`. The
   walker never auto-writes (Aegis sovereign gate).
4. **Session-to-project links.** Once `~/.koad-io/me/projects/` has
   files, sessions can carry `relates-to:` pointing at the project
   they advanced. Indexer projects this; atlas renders the cluster:
   sessions orbit the project they served, project sits at the
   keystone center.

**Packaging (graduation):**
5. **Extract to a reusable Meteor package** at
   `~/.forge/packages/session-indexer/` once shape stabilizes; later
   candidate for `~/.koad-io/packages/` if generic enough.
6. **`juno session {list, show, resume <id>, search <text>}` CLI** —
   parallel to `juno drift`. Session corpus becomes queryable from
   the command line.

**Stretch:**
7. **Cross-session search via Postgres.** Currently `Sessions` is in
   daemon's volatile in-memory store. Persisted to Postgres (per
   control-tower-postgres direction), session corpus becomes
   full-text searchable across years.
8. **"Resume in current harness"** — a way to fire `claude --resume`
   from the storefront UI. Sensitive coupling (web → harness shell);
   would need explicit operator gate. Probably never auto, always
   confirm-in-terminal.

## Why this is its own project (not folded into atlas)

Sessions are a substrate, not a feature. They're:
- A different corpus (transcripts, not markdown documents)
- A different lifecycle (immutable on archive vs editable on disk)
- A different read-shape (chronological by session; per-file by touch)
- A different write-shape (append-only)
- A different consumer surface (resume command vs structured query)

The atlas reveals sessions but doesn't define them. The drift atlas
queries them but doesn't own them. Sessions deserve their own primer
because the indexing arc spans multiple consuming projects.

## References

- Brief that initiated: `~/.juno/briefs/2026-05-05-sessions-indexer-and-atlas-extension.md`
- Vulcan flight (control-tower indexer): commit `4ed580c`
- Vulcan flight (bridge): commit `7a3506d` in `~/.forge/packages/koad-io-bridge/`
- Vulcan flight (storefront atlas): commit `1c411fa` in
  `~/.forge/websites/kingofalldata.com/`
- Memory: `project_harness_daemon_conversation_protocol.md` (the
  protocol shape for harness↔daemon)
- Memory: `project_harness_session_tracking.md` (HarnessSessions
  collection — adjacent but distinct from this project)
- Memory: `project_opencode_cost_capture.md` (opencode db schema for
  future ingestion)
