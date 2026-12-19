# Bead: sase-20v.1 — Mirror Bob task notes and images into SASE beads

[Bead Pages](../README.md) / [sase-20v](README.md) / sase-20v.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-20v](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20v.md) · **Assignee:** `sase-20v.1.land`
**Created:** 2026-12-19 08:37:44 EST · **Closed:** 2026-12-19 15:25:03 EST
**Plan:** [202612/bob\_bead\_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_bead_notes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_bead_notes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_bead_notes.md

<!-- sase:links:end -->

## Description

Each new Bob bead preserves every task note and gives readers access to its images at the bead repository's visibility.

## Notes

[2026-12-19T17:35:15Z · sase-20w.land] DISCOVERED ISSUE: Proposed by sase-20w.3 (note #2, ToolRun 39b9ceae2e078b4c7d82270dc56fba33): sase-bob tests/test_sase_api.py::test_a_draft_with_attachments_creates_one_note_with_manifest (added by sase-20v.1.5 commit c315f98) fails against current sase-core because created.initial_note strips trailing newline ('...image-1.png' != '...image-1.png\n'); also src/bob_sase/store.py from c315f98 is at 63% branch coverage.

[2026-12-19T18:39:48Z · sase-21g.land] DISCOVERED ISSUE: Follow-up from sase-21g.3 #1 independently confirms the trailing newline failure already reported by sase-20w.3 on test_a_draft_with_attachments_creates_one_note_with_manifest. Resolved in 8f0f5f2. The fixture now matches _initial_bead_note's newline join without a trailing newline and the store's trimmed text. I verified it passes against host 58138de7af in both the normal suite and the missing-macro control. No additional task needed.

[2026-12-19T18:51:19Z · sase-20v.1.land] LANDING AUDIT & FOLLOW-UP TRIAGE (sase-20v.1.land): Verified all 6 phases (bob-cli 10006588, sase-core 2e0a4fa2, sase 08978cd447, sase-bob 2b6739a/c315f98/8f0f5f2), post-epic commits (no conflicts), symvision clean (0 epic symbols), and epic notes #1-#2 resolved in 8f0f5f2 (ToolRun eb83dbfe532fa3c3ae5c6ee6ae03b8ed: test_a_draft_with_attachments_creates_one_note_with_manifest passes, store.py at 96% branch coverage). No NO COMMIT notes. Triaged all 7 child PROPOSED FOLLOW-UP notes via /sase_new_task: (1) sase-20v.1.1 #1 (bob-cli youtube collapsible_if + BOB_YOUTUBE_API_KEY) -> causally owned by active epic bob-cli-113, appended DISCOVERED ISSUE corroboration on bob-cli-113 after reproducing docs-check on ae07da57, declined new task; (2) sase-20v.1.2 #1 (13 sase-core federation_worker SUN_LEN tests) -> duplicate of sase-20t, recorded +1 after verifying tempfile::tempdir() on 76866ad8, declined new task; (3) sase-20v.1.3 #1 (16 GIT_EDITOR=false rebase tests) -> duplicate of sase-200, recorded +1 after verifying all four sites on 58138de7af, declined new task; (4-7) sase-20v.1.4 #1 and sase-20v.1.5 #1-#3 (sase-bob 7 research_swarm_unavailable unit failures) -> duplicates of sase-20u, reproduced 7/7 in ToolRun eb83dbfe532fa3c3ae5c6ee6ae03b8ed and recorded +1 on sase-20u, declined new tasks. Remaining epic work uncovered (proposing medium tale): (A) fix non-PNG image mirroring mismatch (draft.py hardcodes image-N.png while sase prepare_task_image_import normalizes extensions like .jpg/.gif/.webp, causing store.py _check_wire to permanently reject non-PNG images as image_refused) plus remote-embed position alignment, pre-upload digest check, and adopted count accuracy; (B) classify TaskImageValidationError/TaskImageStoreError cleanly in HostUploader and move sase.* imports out of store.py into sase_api.py with a public confirm helper in sase.bead.attachments; (C) document public_images=existing in sase-bob default_config.yml, config.schema.json, and README.md plus stale docstrings; (D) add missing Section 6 source-backed E2E proofs (two distinct text notes, image-only width-alias note with zero open reqs, non-PNG JPEG upload, rendered public bead page URL + anonymous byte match + CLI roster/fetch, private bead with another public output store + no public URL on rendered page + authorized second reader with fresh cache + unknown/refused/stale no-public-write, replayed ticks); (E) record sase-20v return, close sase-20v.1, run just symvision, mark plan:202612/bob_bead_notes.md done, and settle sase-20v.

[2026-12-19T20:25:03Z · sase-20v.1.land--code] Landing gaps closed: MIME-named images, skip remote/data embeds, adopted-after-recovery, digest-hold before upload, public confirm_prepared_task_image, HostUploader permanent SASE errors, public_ok documents attached images. sase tool run check passed in sase and sase-bob; named just e2e privacy/timing/crash/redo/plans/research passed.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-20v.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20v.1.land.md) | [sase-20v.1](sase-20v.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`411b27c`](https://github.com/sase-org/sase/commit/411b27cac684c97748d3778d62738e1f41e76179) | feat(bead): expose confirm\_prepared\_task\_image for host uploads | [sase-20v.1](sase-20v.1.md) | 2026-12-19 15:30:12 EST |
| sase-bob | [`sase-bob@960159a`](https://github.com/bobs-org/sase-bob/commit/960159a2587989682be2aae456709b2689a15afc) | feat(dispatch): name images by MIME and finish privacy proofs | [sase-20v.1](sase-20v.1.md) | 2026-12-19 15:33:18 EST |
| sase--plans | [`sase--plans@ce2bd52`](https://github.com/sase-org/sase--plans/commit/ce2bd5252cf946e231bdf63d49f550811150a507) | chore(plans): mark bob\_bead\_notes epic and landing plans done | [sase-20v.1](sase-20v.1.md) | 2026-12-19 15:35:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20v.1.2][1] | Need parent epic scope | 2 |
| read-by | [agent:sase-20v.1.3][2] | Check parent epic notes and context | 1 |
| read-by | [agent:sase-20v.1.4][3] | Need parent epic scope, phases, and remaining work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.4/README.md

<!-- sase:referenced-by:end -->
