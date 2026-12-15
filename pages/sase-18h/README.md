# Bead: sase-18h — Document that just check skips toobig

[Bead Pages](../README.md) / sase-18h

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0rp--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0rp.md) · **Size:** xsmall
**Created:** 2026-09-24 19:02:57 EDT · **Closed:** 2026-09-26 08:10:03 EDT

## Description

\## Memory update

- **Path:** `lint_and_test.md`

`just check` and `just check-full` run every whole-repo lint gate except `toobig`; CI enforces `toobig` through `just lint`, while the `toobig_split` routine owns file splits. This was identified while implementing approved plan:202609/drop_toobig_from_check.md.

---

\## Memory update

- **Path:** `lint_and_test.md`

State that just check and just check-full skip the toobig line-count gate; CI enforces it via just lint, and the toobig_split routine owns splits.

## Notes

[2026-09-26T12:10:03Z · sase-1ae.2] Edited sase/memory/lint_and_test.md recipe comments and Two-Speed Verification per research:202609/memory_bead_backlog_audit/memory_bead_backlog_audit.md A1. Verified against Justfile:724-728,741-761. sase memory init regenerated; sase validate green.

## References

- [plan:202609/drop\_toobig\_from\_check.md](https://github.com/sase-org/sase--plans/blob/main/202609/drop_toobig_from_check.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-18h: Document that just check skips toobig [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.d.grk][1] | Audit remaining pending memory beads for valid update recommendations | 1 |
| read-by | [agent:research.d.mus][2] | Auditing open memory beads for valid memory update recommendations | 1 |
| read-by | [agent:sase-18j.10.land][3] | Need whether the open toobig-documentation task covers the executor.py line-limit failure | 1 |
| read-by | [agent:sase-1ae.2][4] | reference phase needs task state | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18j.10.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ae.2/README.md

<!-- sase:referenced-by:end -->
