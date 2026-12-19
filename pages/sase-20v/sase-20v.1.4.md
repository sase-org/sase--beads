# Bead: sase-20v.1.4 — Preserve Bob notes and map their images

[Bead Pages](../README.md) / [sase-20v.1](sase-20v.1.md) / sase-20v.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-20v](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20v.md) · **Assignee:** `sase-20v.1.4` · **Size:** medium
**Created:** 2026-12-19 08:37:45 EST · **Closed:** 2026-12-19 10:28:58 EST
**Plan:** [202612/bob\_bead\_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_bead_notes.md)

## Description

snapshot: Extend the typed Bob client and build a safe, ordered snapshot for first drafts and redos in sase-bob, with fixture tests.

## Notes

[2026-12-19T15:28:42Z · sase-20v.1.4] PROPOSED FOLLOW-UP: sase tool run check still fails the seven research_swarm_unavailable unit tests already tracked by sase-20u (draft intake/reclaim, harvest, preview, reactions redo/drop, scan mode visibility) — reproduced on clean sase-bob main with current sase; not caused by this snapshot work.

[2026-12-19T15:28:58Z · sase-20v.1.4] Added opt-in BobClient.request_image and RequestImage models with identity, digest, index, bounds, and payload-redaction checks; shared prepare_bead_projection for bead_draft and bead_redo_draft (notes inside the quote fence, image-N.png labels, content-addressed manifest). Live Drafter still omits notes until dispatch. Fixture tests cover nested, signed, repeated, long, and >12 notes, images, links, and fail-closed export. Lint, mypy, and 90% coverage passed. The seven research_swarm_unavailable unit failures match sase-20u on clean main.

## Dependencies

- **Depends on:** [sase-20v.1.1](sase-20v.1.1.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [sase-20v.1.5](sase-20v.1.5.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-20v.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.4/README.md) | [sase-20v.1.4](sase-20v.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@2b6739a`](https://github.com/bobs-org/sase-bob/commit/2b6739aa285eec0c903ff44b13df9d019fff9552) | feat(draft): preserve Bob notes and map task images in the snapshot | [sase-20v.1.4](sase-20v.1.4.md) | 2026-12-19 10:31:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20v.1.4][1] | Confirm the phase stayed closed after the finalizer keep on the linked repo | 5 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.4/README.md

<!-- sase:referenced-by:end -->
