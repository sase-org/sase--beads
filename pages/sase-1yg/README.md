# Bead: sase-1yg — test\_coordinated\_writers\_keep\_unique\_child\_ids fails on Python 3.12 with 'flush of closed file'

[Bead Pages](../README.md) / sase-1yg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** small
**Created:** 2026-12-14 09:59:54 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1xs][1] | Another standing Master Gate failure |
| related | [bead:sase-1xt][2] | Another standing Master Gate failure, also only on Python 3.12 |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xs/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xt/README.md

<!-- sase:links:end -->

## Description

Found by the sase-1xx land agent while checking whether the epic had broken CI. It had not: run 49161438460, before the epic, fails the same way.

The traceback ends in Python 3.12's `subprocess.py` `communicate()`, which flushes `stdin` after the test has already closed it. Likely fix: set `proc.stdin = None` after closing it, or do not call `communicate()` with a closed stdin.

---

\## CI failure

- **Node:** `tests/test_bead/test_beads_db_single_owner.py::test_coordinated_writers_keep_unique_child_ids`

It fails with the same error in every Master Gate run checked: 49161438460, 49298722295 and 49306892722.

## Lineage

```mermaid
flowchart TD
    n0["sase-1yg: test_coordinated_writers_keep_unique_child_ids fails on Python 3.12 with 'flush of closed file' [ready]"]
```
