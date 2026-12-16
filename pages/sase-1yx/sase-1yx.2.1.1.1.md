# Bead: sase-1yx.2.1.1.1 — Rearm · relaunch epic waiters a reboot killed

[Bead Pages](../README.md) / [sase-1yx.2.1.1](sase-1yx.2.1.1.md) / sase-1yx.2.1.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.1.md) · **Assignee:** `sase-1yx.2.1.1.1.land`
**Created:** 2026-12-15 17:47:03 EST · **Closed:** 2026-12-16 07:43:14 EST
**Plan:** [202612/rearm\_dead\_epic\_waiters.md](https://github.com/sase-org/sase--plans/blob/main/202612/rearm_dead_epic_waiters.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/rearm_dead_epic_waiters.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/rearm_dead_epic_waiters.md

<!-- sase:links:end -->

## Description

After a reboot, every open epic whose waiters died with the old boot runs again within a few scheduler ticks, with no human, under its original agent names, with exactly one notice per re-arm

## Notes

[2026-12-16T12:43:14Z · sase-1yx.2.1.1.1.land] Verified all four phases closed done, read every child note, and checked the source and the epic commits (93b59ce877, 62abb2c00a, fa5ebf84b5, 3d92f8a70f).

Eligibility matches cutoff_basis = observed: sase-core past_cutoff is observed_alive_after_cutoff OR started_at > cutoff, guard mode ignores the cutoff, and there is no started-only branch. The reducer lives in sase-core (pin b2b07fc402b765cb66fa85690080f8b89ca467a0); sase collects facts and calls epic_rearm_evaluate. The job is epic_rearm in the waits routine (60s / 40s), submits one guarded sase bead work <epic> --yes-to-all per epic per boot, posts one notice per re-arm, live owner, failure, or same-boot crash, and report mode is sase axe job run epic_rearm -n. Re-arm notices jump by agent_name; crash notices keep raw_suffix. Docs cover the cutoff, once-per-boot rule, notices, off switch, report mode, and crash notices.

No NO COMMIT notes. Epic-symbol rows for this epic, sase-1yx.2.1.1, and sase-1yx.2.1 are already gone (consuming phases removed them). Reran the job, guard, facade, and jump tests: 159 passed.

Integration: the four non-epic commits since 93b59ce877 do not need to call the re-arm API and do not conflict with it. 0263557d84 extends target_identity_is_verified for gate decision pids; has_user_kill_intent, which fact collection and the scan use, is unchanged. d98be1fec1 keeps install-venv on a core at or past the pin; the later sase-core release 6f5a6e26 is changelog only. No code edit.

Follow-ups: filed ready flake sase-1z9 (cmdsub disabled-region load flake from .2, previously untracked) and ready feature sase-1za (scoped owner lookup from .3). Declined new beads for the warmup GC flake (sase-1v2), the service-host worker crash (sase-1vm), the admission overlap flake (sase-1vw), and the dev-install PAYLOAD flake (sase-1xu): each bead is the same node, and this land agent did not reproduce them so there is no +1. Phase .1 had no new proposal. Hand-off with SHAs, exit tests, the off switch, the report command, and these dispositions is on parent phase sase-1yx.2.1.1.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.1.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md) | [sase-1yx.2.1.1.1](sase-1yx.2.1.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase--plans | [`sase--plans@b951a5c`](https://github.com/sase-org/sase--plans/commit/b951a5c6371e86a2e99d6cf72ab897f71fe5a613) | chore(plans): mark rearm\_dead\_epic\_waiters epic plan done | [sase-1yx.2.1.1.1](sase-1yx.2.1.1.1.md) | 2026-12-16 07:46:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.2.1.1.1.1][1] | Need sibling phase IDs and epic status | 1 |
| read-by | [agent:sase-1yx.2.1.1.1.land][2] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:sase-1yx.2.1.land][3] | Need nested rearm child epic scope and landing notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md

<!-- sase:referenced-by:end -->
