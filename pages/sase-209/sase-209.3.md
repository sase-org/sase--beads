# Bead: sase-209.3 — Wire TUI relaunch hold lifecycle and update docs

[Bead Pages](../README.md) / [sase-209](README.md) / sase-209.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1od](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1od.md) · **Assignee:** `sase-209.3` · **Size:** medium
**Created:** 2026-12-18 11:28:19 EST · **Closed:** 2026-12-18 17:33:20 EST
**Plan:** [202612/suppress\_stranded\_on\_kill\_and\_edit.md](https://github.com/sase-org/sase--plans/blob/main/202612/suppress_stranded_on_kill_and_edit.md)

## Description

tui-relaunch-hold-lifecycle: wire acquire, transition, rollback, and cleanup across TUI ,x/,X/w relaunch flows and update bead-lifecycle and notification reference docs.

## Notes

[2026-12-18T22:27:41Z · sase-209.3] PROPOSED FOLLOW-UP: Remove inherited stale sase-204.3 epic-symbol rows from Justfile through the normal workspace integration; the required clean-tree check stops at epic-symbol freshness on TaleFollowupModelRoute and validated_tale_followup_model_route, so tests do not run in that check invocation.

[2026-12-18T22:33:20Z · sase-209.3] Closed by explicit `sase stitch create -B close` after create_commit landed 65fd0273c7 ("feat(tui): wire relaunch bead hold lifecycle"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-209.3` if more work remains.

## Dependencies

- **Depends on:** [sase-209.2](sase-209.2.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-209.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-209.3/README.md) | [sase-209.3](sase-209.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`65fd027`](https://github.com/sase-org/sase/commit/65fd0273c7942fed4a6b3dd4cc6eea0fbc043564) | feat(tui): wire relaunch bead hold lifecycle | [sase-209.3](sase-209.3.md) | 2026-12-18 17:32:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.land][1] | Check the relaunch phase evidence before recording reproducible failures | 1 |
| read-by | [agent:sase-209.3][2] | Need the phase scope and design file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-209.3/README.md

<!-- sase:referenced-by:end -->
