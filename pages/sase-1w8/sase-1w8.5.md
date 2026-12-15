# Bead: sase-1w8.5 — Composer opener that fills placeholders across the stack

[Bead Pages](../README.md) / [sase-1w8](README.md) / sase-1w8.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1it](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1it.md) · **Assignee:** `sase-1w8.5` · **Size:** medium
**Created:** 2026-12-01 17:10:30 EST · **Closed:** 2026-12-01 21:25:28 EST
**Plan:** [202612/composer\_placeholder\_fill.md](https://github.com/sase-org/sase--plans/blob/main/202612/composer_placeholder_fill.md)

## Description

composer-fill: add the g< / Ctrl+G < opener (per opener_key). It is availability-gated on live raw tags, opens the panel in fill mode over every agent pane, ignores the collect_raw_placeholders submit gate, and applies through the panel-apply write-back. Adds an end-to-end stash workflow test, docs, help, and the optional glossary edit.

## Notes

[2026-12-02T01:57:47Z · sase-1w8.5] composer-fill: g</Ctrl+G < opens Prompt Inputs fill mode over every agent pane; apply writes back via shared apply_placeholder_values_and_notify; collect_raw_placeholders ignored; named-key less_than_sign canonicalized; targeted fill/g-prefix/help tests passed; just check via prepared completion

[2026-12-02T02:09:28Z · sase-1w8.5--1] composer-fill lint repair: dropped private _canonical_g_prefix_key import from the text-area host dispatcher (dispatch already canonicalizes); privatized unused placeholder_apply_toast; just _lint-symvision green; fill/apply/launch tests passed

[2026-12-02T02:25:28Z · sase-1w8.5--mon-0] Closed by explicit `sase stitch create -B close` after create_commit landed 458090dfcd ("feat(tui): add g< opener to fill composer placeholders"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-1w8.5` if more work remains.

## Dependencies

- **Depends on:** [sase-1w8.4](sase-1w8.4.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w8.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w8.5.md) | [sase-1w8.5](sase-1w8.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`458090d`](https://github.com/sase-org/sase/commit/458090dfcd3c0bd720a1a06e323332a8f100413a) | feat(tui): add g\< opener to fill composer placeholders | [sase-1w8.5](sase-1w8.5.md) | 2026-12-01 21:24:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w8.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.land/README.md

<!-- sase:referenced-by:end -->
