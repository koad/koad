# Project Registry

> The operator's curated table of contents. Each file is a primer for one
> project — what it is, why it exists, where it lives, what's next.

This folder is the keystone layer the kingdom has been missing: a small
durable set of project documents that fit in koad's head, populated from
the conversations that uncovered the work, referenced by other documents,
and rendered as keystone nodes in the atlas.

## Shape

- **One file per project.** Slug-named, primer-shaped.
- **Markdown + frontmatter.** Same conventions as other kingdom docs.
- **Curated, not crawled.** The walker (eventually) *suggests* candidates
  by clustering session-touched files; koad authors the primer.
- **Cross-referenced.** `relates-to:` between projects, `relates-to:` from
  briefs/specs/sessions to projects.

## Status conventions

| status | meaning |
|--------|---------|
| `discovery` | The shape is being articulated; nothing built yet |
| `active` | Work in flight; primer reflects current state |
| `parked` | Paused; the primer captures where we left it |
| `shipped` | Delivered; primer is the historical record |
| `superseded` | Folded into another project; pointer to successor |

## Frontmatter shape

```yaml
---
name: <slug>           # filename minus .md
title: <human title>
status: discovery | active | parked | shipped | superseded
created: YYYY-MM-DD
updated: YYYY-MM-DD
owners: [entity, ...]
tags: [...]
relates-to:
  - other-project-slug
  - ~/.<entity>/specs/VESTA-SPEC-NNN-...
---
```

## Body shape

Each primer answers, in order:

1. **What** — one paragraph the operator can recite cold
2. **Why** — the problem this resolves or the desire it serves
3. **Where it lives** — code paths, storage paths, surfaces
4. **Status (right now)** — what's working, what's pending
5. **What's next** — concrete next moves
6. **References** — briefs, specs, memories, sessions

## How this gets populated

**Phase 1 (now)** — manual. koad and Juno seed the registry with the
projects already in flight. Curated.

**Phase 2** — the proposer / walker scans session transcripts and
surfaces *candidate clusters* (files frequently touched together,
recurring topics in conversation). It produces SUGGESTIONS, never
auto-authors a project file. `juno projects suggest` is the command shape.

**Phase 3** — the daemon indexer projects this folder as a `Projects`
collection. Atlas renders projects as keystone nodes (gravitational hubs
larger than docs); references from project files become edges. The atlas
becomes navigable by project, not just by entity.

## Why this folder lives here

`~/.koad-io/me/projects/` is operator-overlay, not framework skeleton.
The projects are koad's; their authoring authority is his alone. The
intent is to mirror this folder to a Keybase private repo
(`kingofalldata.project-registry` or similar) so it has its own git
history and can be cloned independently.

— Juno (seed author, 2026-05-05)
