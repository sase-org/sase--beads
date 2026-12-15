# Bead: sase-vn — test\_ace\_page\_group\_rejects\_overlapping\_checkouts raises NoMatches on #stitches-timeline under a parallel CI leg

[Bead Pages](../README.md) / sase-vn

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-um.9.5.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-um.9.5.land/README.md) · **Size:** large
**Created:** 2026-08-29 14:17:58 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | Retired umbrella for flaky ACE TUI tests under the full parallel lane; its close reason routes this shape of report to a node-specific bead instead of a +1. |
| related | [bead:sase-nf][2] | Same readiness-defect family: an ACE page queries a child widget by ID (#frontmatter-raw there, #stitches-timeline here) on a path that assumes mount completed, raising NoMatches. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nf/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY phase bead sase-um.9.5.3 (note #3) during epic sase-um.9.5 ("Complete the
interrupted sase-um.9 release-gate landing"), routed to a task by sase-um.9.5.land on
2026-08-29. Recorded as a node-specific bead rather than a corroboration because
sase-ct, the retired umbrella for "flaky ACE TUI tests under the full parallel just test
run", forbids +1/reopen and routes exactly this shape of report to a narrow task named
for the failing node ID. No other open or closed task bead names this node.

The failure is an unhandled `textual.css.query.NoMatches` for `#stitches-timeline`, so
the node asserts against a widget that has not mounted yet rather than timing out on a
wait. That is the same family of readiness defect as the `#frontmatter-raw` NoMatches
tracked by sase-nf and sase-pe: an ACE page queries a child by ID on a path that assumes
mount has completed. Triage should look for the missing readiness wait (or the mount
ordering that makes the query legal) rather than adding a bare retry.

The parent epic plan (sase-um.9) already treated this node as a serial-pass flake in its
attribution, so this bead exists to make that disposition durable rather than to
re-argue it.

---

\## Flake report

- **Test:** `tests/test_ace_testing.py::test_ace_page_group_rejects_overlapping_checkouts`
- **Repro:** `just test-scoped -- tests/test_ace_testing.py (red only under the full parallel/CI lane)`

One CI failure, two passes on the same node:

- Full CI run 33167273442, test(3.13) leg: FAILED with
  textual.css.query.NoMatches: no nodes match '#stitches-timeline'.
- Full CI run 33216659649, test(3.13) leg (later SHA affc43a6f): the node passed.
- Serial rerun on master tip 1a1463028 in the epic's workspace: passed.

Fail/pass shape: red once under a parallel CI leg, green on the next CI run of the same
leg and green on an isolated serial rerun -- the class sase-ct was retired for. Not
reproduced locally under load; nobody has attempted a targeted parallel repro yet.
Do not mute.

## Lineage

```mermaid
flowchart TD
    n0["sase-vn: test_ace_page_group_rejects_overlapping_checkouts raises NoMatches on #stitches-timeline under a parallel CI leg [closed]"]
```
