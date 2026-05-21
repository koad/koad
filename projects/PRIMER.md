# Project Registry

> The operator's curated table of contents. Each file is a primer for one
> project — what it is, why it exists, where it lives, what's next.

This folder is the keystone layer the kingdom has been missing: a small
durable set of project documents that fit in koad's head, populated from
the conversations that uncovered the work, referenced by other documents,
and rendered as keystone nodes in the atlas.

## Shape

- **One folder per project.** Slug-named. `<slug>/` contains the context bubble.
- **Markdown + frontmatter.** Same conventions as other kingdom docs.
- **Curated, not crawled.** Janus surfaces candidates from the prompt archive; koad promotes them.
- **Atlas-referenced.** Context files use `[[entity:x]]`, `[[brief:x]]`, `[[spec:x]]`, `[[session:x]]` to link live kingdom nodes without duplicating content.

## Folder shape

```
<slug>/
  README.md     ← one-para: what + why + current state
  context.md    ← full bubble; atlas refs throughout
  status.md     ← frontmatter only (see below)
  signals/      ← prompt extracts Janus writes as loops open/close
  sessions.md   ← index of sessions that touched this
  outcomes/     ← landed deliverables
```

Janus maintains and evolves this schema as she uses it. Additional subfolders and fields are hers to add.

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

**Phase 1** — manual seed. koad and Juno convert existing singleton markdowns to folders. Curated.

**Phase 2** — Janus scans the prompt archive, derives project candidates from open/closed loop signals, creates context bubble folders. She writes `signals/` and drafts `README.md`; koad promotes to `active`.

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
