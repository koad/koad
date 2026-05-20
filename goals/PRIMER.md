# Goal Registry

> Durable desired outcomes for the sovereign. Goals describe what should become true; projects are the work vehicles serving them.

## Shape

- One markdown file per goal, slug-named.
- Frontmatter is the indexable contract for daemon and throne.
- Bodies stay human: what true looks like, why it matters, current gap, projects, next moves, references.

## Status conventions

| status | meaning |
|--------|---------|
| `proposed` | Worth naming; not yet active |
| `active` | Currently shaping prioritization and work |
| `parked` | Valid but intentionally paused |
| `achieved` | Outcome is true enough to preserve as record |
| `superseded` | Replaced by another goal |

## Horizon conventions

| horizon | meaning |
|---------|---------|
| `runway` | immediate operational outcome |
| `10k` | project-level outcome |
| `20k` | area-of-focus outcome |
| `30k` | one-to-two-year kingdom direction |
| `40k` | long arc vision |
| `50k` | life purpose / north star |

## Frontmatter shape

```yaml
---
name: <slug>
title: <human title>
status: proposed | active | parked | achieved | superseded
horizon: runway | 10k | 20k | 30k | 40k | 50k
owners: [koad]
project_refs: [<project-slug>, ...]
tags: [...]
success:
  - observable condition
relates-to: [...]
---
```
