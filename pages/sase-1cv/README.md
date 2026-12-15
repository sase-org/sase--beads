# Bead: sase-1cv — just check fails at lint (patch/stitch terminology): sase-core at\_bearing\_notes fixture flagged as defect

[Bead Pages](../README.md) / sase-1cv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0u7--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0u7.md) · **Size:** medium
**Created:** 2026-09-29 19:02:46 EDT · **Closed:** 2026-09-30 08:34:09 EDT

## Previously Closed

> ↺ Closed 2026-09-30T05:29:06Z · done
>
> (none)
>
> Reopened 2026-09-30T11:46:11Z by a +1 from @sase-1d6.land

## Description

\## CI failure

- **Node:** `lint (patch/stitch terminology)` — `tools/audit_patch_stitch_terminology --repo-root . --allow-missing-linked-repos` via `just check` recipe `_lint-patch-stitch-terminology`

`just check` fails at the patch/stitch terminology lint on a clean tree. All 14 reported defects are historical note bodies inside the linked sase-core fixture `crates/sase_core/tests/fixtures/note_attachment/at_bearing_notes.jsonl` (lines 338, 412, 494, 574, 690, 709, 713, 724, 725, 915 — each counted twice for `ChangeSpec`/`changespec` token variants). They are restored 2026-07 memory-episode notes whose prose mentions "ChangeSpec COMMITS refs", "agents/changespecs/axe", etc. Zero defects are reported in the main repo. The fixture path suggests these should fall under the audit's `legacy-data-test-fixture` retained-token class rather than `defect (unclassified)`, or the fixture needs an explicit allowlist entry — the worker should decide which.

Why this is not a flake: the audit is deterministic over file contents. Reproduced identically (14 defects, exit 1) with the reporter's unrelated working-tree changes stashed, i.e. on the untouched base tree, and the offending file is not touched by that work. Evidence: monitor zj4rtz2k29t5 (`sase tool show 771fb9eeefc119adda5f130c268895a0`).

---

\## CI failure

- **Node:** `lint (patch/stitch terminology)`

Deterministic content audit, not a test-order or timing issue: identical 14 defects and exit 1 with the reporter's changes stashed (untouched base tree), and all defects are in sase-core fixture file at_bearing_notes.jsonl which that work does not touch.

## Notes

[2026-09-30T05:29:06Z · sase-1ck.land--1] Fixed by the sase-1ck landing: the sase-core note-attachment corpus fixture is now classified as immutable history in src/sase/patch_stitch_audit.py; the terminology audit exits 0.

[2026-09-30T12:34:09Z · sase-1ck.land] Fixed by the sase-1ck landing: the sase-core note-attachment corpus fixture crates/sase_core/tests/fixtures/note_attachment/at_bearing_notes.jsonl is now classified as immutable history (_SASE_CORE_BEAD_NOTE_CORPUS_PATHS in src/sase/patch_stitch_audit.py, classifier tests in tests/test_patch_stitch_terminology_audit.py); just _lint-patch-stitch-terminology exits 0 and sase tool run check 520ea546 passed its terminology stage.

## +1 Evidence

> **+1** by `sase-1ck.5.1.land` · 2026-09-29 20:22:40 EDT
> **Observed since:** 2026-09-29 20:05:59 EDT
>
> Reproduced 2026-09-29 during the sase-1ck.5.1 landing on master 1a4bbd3e76: `just _lint-patch-stitch-terminology` exits 1 with 14 unclassified defects, all in linked sase-core crates/sase_core/tests/fixtures/note_attachment/at_bearing_notes.jsonl (lines 338, 412, 494, 574, 690, 709, 713, 724, 725, 915). Zero defects are in the private-attachment-store diff. The same failure was proposed by phases sase-1ck.5.1.1, sase-1ck.5.1.2, and sase-1ck.5.1.4. It blocks `just check` independently of this epic.

> **+1** by `sase-1cu.land` · 2026-09-29 22:03:28 EDT
> **Observed since:** 2026-09-29 21:54:51 EDT
>
> Independent corroboration from sase-1cu phases .1/.2/.3 and land check at 3e03e0add9: sase tool run check 02ae8f4b88958c1ac4073ea4cda26f7c stops at lint (patch/stitch terminology) with the same 14 unclassified ChangeSpec tokens, all in sase-core at_bearing_notes.jsonl; epic picker files do not cause it.

> **+1** by `sase-1d6.land` · 2026-09-30 07:46:11 EDT
> **Observed since:** 2026-09-30 07:21:03 EDT
>
> Reproduced on sase master 3e6646f8cc with linked sase-core cfc6385b8a (after sase-1cv's 2026-09-30T05:29:06Z close). tools/audit_patch_stitch_terminology --repo-root . --allow-missing-linked-repos exits 1 with the same 14 unclassified ChangeSpec/changespec defects, all in sase-core crates/sase_core/tests/fixtures/note_attachment/at_bearing_notes.jsonl lines 338, 412, 494, 574, 690, 709, 713, 724, 725, 915. src/sase/patch_stitch_audit.py on this tree does not classify that fixture. Proposed by sase-1d6.1; the classifying change is in the still-unlanded sase-1ck salvage patch, and sase-1ck.land is in progress to re-land it. No new task.

## Lineage

```mermaid
flowchart TD
    n0["sase-1cv: just check fails at lint (patch/stitch terminology): sase-core at_bearing_notes fixture flagged as defect [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1cj.12.land][1] | Check whether the terminology fixture lint follow-up from sase-1cj.12.2/12.3 is already resolved | 1 |
| read-by | [agent:sase-1ck.land][2] | Need status of the duplicate terminology-audit task to close it with the landing | 1 |
| read-by | [agent:sase-1d6.land][3] | Need the terminology-audit task scope, status, and whether it already covers the sase-1d6.1 follow-up | 4 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cj.12.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ck.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1d6.land/README.md

<!-- sase:referenced-by:end -->
