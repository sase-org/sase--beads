# Bead: sase-16q — lint\_and\_test.md: drop the stale 'prepared-completion -f monitors still use raw just check' caveat now that verify monitors wrap in sase tool run

[Bead Pages](../README.md) / sase-16q

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-16h.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16h.land/README.md) · **Size:** xsmall
**Created:** 2026-09-22 20:02:42 EDT · **Closed:** 2026-09-23 19:18:54 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16r][1] | Pending edit to the same lint_and_test.md note (different caveat); coordinate so edits do not collide |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16r/README.md

<!-- sase:links:end -->

## Description

Found by the sase-16h land agent. Epic sase-16h phase monitor-wrap (6167ec42c) made a verify monitor's plain `-- just check` / `-- just check-full` upgrade to the named `sase tool run` in the proc argv only, leaving monitor_command raw, so prepared-completion `-f` monitors are now recorded ToolRuns too. The skill source src/sase/xprompts/skills/sase_monitor.md was updated to say so, but sase/memory/lint_and_test.md (section 'Run Verification Through sase tool run') still says 'Inside a verify monitor, wrap the command: `-- sase tool run check-full`. Prepared-completion `-f` monitors still use the raw `just check` / `just check-full` command, whose exact-command contract is separate.' That contradicts the skill and docs/monitors.md. The approved sase-16h plan did not name this lint_and_test.md sentence, so the land agent did not edit it.

---

\## Memory update

- **Path:** `lint_and_test.md`

Replace the two sentences with: 'Inside a verify monitor, plain `-- just check-full` is upgraded to the named run automatically (`-- sase tool run check-full` works identically); prepared-completion `-f` monitors are recorded the same way while their recorded command stays the raw one for the exact-command contract.' Then run sase memory init.

## Notes

[2026-09-23T23:18:54Z · sase-177.land] Applied by epic sase-177 phase wait-guidance (sase-177.4, commit 7c41709a7): lint_and_test.md 'Run Verification Through sase tool run' now carries the replacement sentence verbatim; memory regenerated. Verified by sase-177.land.

## Lineage

```mermaid
flowchart TD
    n0["sase-16q: lint_and_test.md: drop the stale 'prepared-completion -f monitors still use raw just check' caveat now that verify monitors wrap in sase tool run [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.d.cld][1] | Audit memory bead sase-16r: check the related lint_and_test.md bead's outcome | 1 |
| read-by | [agent:sase-177.4][2] | Need sase-16q replacement text for wait-guidance phase | 1 |
| read-by | [agent:sase-177.land][3] | Landing sase-177: check status of related beads named in plan Landing section | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.land/README.md

<!-- sase:referenced-by:end -->
