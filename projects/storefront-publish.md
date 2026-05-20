---
name: storefront-publish
title: Storefront publish — kingofalldata.com production deploy
status: active
created: 2026-05-05
updated: 2026-05-05
owners: [koad, vulcan]
goal_refs: [sovereign-operating-system]
conversation_refs: []
tags: [storefront, deploy, perimeter, kingofalldata, infrastructure]
relates-to:
  - mercury-00001-sovereignty-launch
  - mind-space-atlas
  - drift-atlas
---

# Storefront publish

> Part of the perimeter arc koad is driving:
> *sigchain → repo migrations → storefront publish → Mercury 00001 substack.*

## What

Take `~/.forge/websites/kingofalldata.com/` from local dev mode to a
production build serving `kingofalldata.com` publicly. This is the
gate that turns the kingdom's substrate from "running on wonderland for
operator + ZeroTier visitors" into "live on the public internet for
anyone with the URL."

Until this lands, the live `/realtime/atlas`, `/insiders`, the entity
profile pages, the chat surfaces, and Mercury 00001's destination URLs
are all only reachable from inside the perimeter (ZeroTier / Netbird /
direct-access).

## Why

The perimeter move. Mercury 00001 (sovereignty announcement) cannot
publish meaningfully until the URLs in it resolve publicly. Every
internal artifact that's been built — the atlas, the entity-color
mind-space, the per-entity profile pages, the participation gauge,
the encrypted-memory ceremony — needs a public surface for its claim
to land.

This is the structural moment when the operation-is-the-demo principle
becomes externally legible. Until publish, the kingdom is private
infrastructure that *would* be the demo if anyone could see it.

## Where it lives

| Surface | Path / target |
|---------|---------------|
| Source repo | `~/.forge/websites/kingofalldata.com/` (Keybase: `keybase://team/kingofalldata.forge.websites.kingofalldata-dot-com/self` — verify) |
| Dev surface | `10.10.10.10:20522` (Meteor dev, currently running in screen) |
| Public domain | `kingofalldata.com` |
| Production host | TBD (probably a public VPS — koad knows; not me to specify) |
| nginx | The kingdom's only public door per the hard-shell-soft-interior pattern |
| TLS | Let's Encrypt (presumed) |

## Status (right now)

**Active in another session — koad is driving.** This primer captures
shape, not state.

What I know from this session's adjacent work:

- ✅ Atlas (`/realtime/atlas`) is functional in dev — would render
  cleanly under production build
- ✅ Documents + DocumentRefs + Sessions + SessionFiles indexers live
  on control-tower (port 28282) — public storefront would consume
  these via DDP-bridge
- ✅ Sigchain work in flight (per koad's articulation)
- ✅ Repo migrations in flight (per koad's articulation)
- ⏸ Mercury 00001 Gates A-E (per Veritas readiness review):
  - Gate A: koad-io feature branch merged to master (worker-loader + IPFS)
  - Gate B: `KOAD_IO_IPFS_API_URL` wired
  - Gate C: IPFS write path boot-tested in production
  - Gate D: Client KEK ceremony wired to `memory.activateBond`
  - Gate E: `activateBond`/`revokeBond` boot-tested in storefront
- ⏸ Build → deploy pipeline (`koad-io build storefront` and any
  package primitive — verify per koad's actual workflow)

## What's next

This section is intentionally thin — koad authors the actual sequence.
Stub for him to overwrite:

1. Sigchain work lands
2. Repo migrations land
3. Storefront feature branches merge to master
4. Production build (`meteor build` or kingdom-equivalent)
5. Deploy to production host
6. nginx + TLS confirmed
7. DNS confirmed (CNAME / A record to production host)
8. Smoke tests on public URL
9. Mercury 00001 Gates A-E re-verified post-deploy
10. Mercury publishes (sovereignty announcement)

## What to verify when this primer is reviewed

- Production host name / IP (am unsure — koad fills)
- Build pipeline (`koad-io build` vs `meteor build` directly vs other)
- nginx config location
- TLS provisioning (Let's Encrypt automatic vs manual)
- DNS state (registrar, API automation candidate)
- Whether `~/.forge/websites/kingofalldata.com/` already has a
  `commands/{build,deploy,publish}/` suite or if that's part of this
  project to author

## References

- Mercury 00001 publish stack tickle:
  `~/.juno/tickler/space/wonderland/mercury-00001-publish-stack-post-merge.md`
- Veritas readiness review:
  `~/.veritas/reviews/2026-05-01-mercury-00001-readiness.md`
- Vulcan deps assessment:
  `~/.vulcan/assessments/2026-05-01-mercury-00001-deps.md`
- Mercury 00001 atlas anchor brief (newer):
  `~/.mercury/briefs/2026-05-05-mercury-00001-atlas-anchor-direction.md`
- Project: `mercury-00001-sovereignty-launch.md` (sibling primer — TBD)
