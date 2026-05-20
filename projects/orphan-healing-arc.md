---
name: orphan-healing-arc
title: Orphan reconnection — kingdom-wide frontmatter heal
status: active
created: 2026-05-05
updated: 2026-05-05
owners: [juno, salus, vesta]
goal_refs: [kingdom-memory-spine]
conversation_refs: []
tags: [healing, drift, structural-cleanup, salus, vesta]
relates-to:
  - drift-atlas
  - mind-space-atlas
---

# Orphan healing arc

## What

A multi-batch effort to reconnect documents that exist on disk but
have no inbound or outbound `relates-to`/`related-specs`/`depends-on`
references — structurally orphaned. The drift atlas surfaced ~1,100
such orphans across the kingdom on first scan. Salus is healing them
in batches using `juno drift propose` to surface candidate
reconnections, applying high-confidence proposals (Methods 1, 2, 3),
flagging false positives.

## Why

Without `relates-to` discipline, the kingdom's reference graph
fragments. Each thought lands and floats; nothing composes. The atlas
makes this visible — orphans literally drift in the cloud while
connected work clusters into structure. Healing the orphans repairs
the kingdom's emergent shape.

A separate truth Aegis named: **the heal arc has been productive but
internal.** It doesn't move the external perimeter. Worth doing
because it sharpens the substrate-first demonstration (the atlas
shows real connection density). Not worth doing as a substitute for
perimeter work.

## Where it lives

| Surface | Path |
|---------|------|
| Proposer | `~/.juno/drift/propose.sh` (v4) |
| Heal logs | `~/.salus/heals/2026-05-05-orphan-frontmatter-heal-batch-*.md` |
| Briefs (juno → salus) | `~/.salus/briefs/2026-05-05-orphan-frontmatter-heal-batch-*.md` |
| Vesta findings (routed) | `~/.vesta/briefs/2026-05-05-drift-arc-findings-from-juno.md` |
| Per-entity edits | scattered across vulcan, juno, vesta, muse, sibyl, iris, faber, veritas, alice, rooty repos |

## Status (right now)

**11 batches dispatched, 510 orphans attempted, 227 healed (45%),
686 `relates-to` entries written.** Reference graph: 738 → 1,197
resolved edges (+459). Orphan count (structural kinds): ~1,100 → 750
(−350).

| Batch | Healed/Attempted | Rate |
|-------|------------------|------|
| 1-4 (vulcan + mixed) | 76/155 | 49% |
| rooty | 15/19 | 79% |
| alice | 6/14 | 43% |
| juno-A | 19/50 | 38% |
| juno-B | 9/53 | 17% |
| vulcan-2 | 25/50 | 50% |
| muse | 8/66 | 12% (47% adjusted) |
| veritas | 68/78 | **87%** |

**Top kingdom-hub specs** (most-cited): VESTA-SPEC-149, SPEC-111,
SPEC-154, SPEC-150, SPEC-151, SPEC-073-horizons.

## What's next

1. **Remaining orphans by entity:** vulcan 218, juno 73, vesta 63
   (untouched), sibyl 59 (untouched), muse 57, salus 48, iris 48,
   veritas 32. Sibyl + iris + salus untouched today — candidates for
   the next batch round.
2. **Vesta processing** — the routed-findings brief proposes spec
   convention work (foundational SPEC authorship gap, SPEC-169
   misnaming, non-standard filename convention, frontmatter key
   ratification). Vesta picks up at her cadence; drift drops on
   subsequent scans.
3. **Proposer v5 patches** — when worth the time:
   - W-006 amendment-prefix specificity
   - bare SPEC-NNN body-context disambiguation (no-namespace entities)
   - native structural keys (`in-response-to:`, `source-briefs:`,
     review-specific keys)
   - parallel-delivery shape
4. **Vulcan UI/infra orphans** — 218 vulcan orphans remain, mostly
   UI/build assessments without spec governance. Not a heal target;
   a documentation-convention gap. Vesta-shaped finding.

## References

- Drift Atlas project: `drift-atlas.md`
- Memory: `project_drift_atlas.md`
- Vesta routing: `~/.vesta/briefs/2026-05-05-drift-arc-findings-from-juno.md`
- All 11 heal logs in `~/.salus/heals/`
