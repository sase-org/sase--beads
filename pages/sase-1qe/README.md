# Bead: sase-1qe — Autouse \_isolate\_sase\_home allocates per-test homes with quadratic TempPathFactory.mktemp scans

[Bead Pages](../README.md) / sase-1qe

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1q4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q4.land.md) · **Size:** small
**Created:** 2026-10-31 07:31:23 EDT · **Closed:** 2026-11-17 11:04:46 EST

## Description

Proposed by sase-1q4.3 note #2 (epic sase-1q4, kwonly_core phase, 2026-10-30): the primary
scoped `sase tool run check` spent over two hours inside pytest
`TempPathFactory.mktemp("home")`, whose `popen-gw0` basetemp directory held 27,816
entries at the time.

Root cause (confirmed by reading the code on master 4a4b6fede8):

- `tests/_conftest_environment.py::_isolate_sase_home` is an autouse fixture that calls
  `tmp_path_factory.mktemp("home")` once per test.
- `_pytest/pathlib.py::make_numbered_dir` computes the next suffix with
  `max(map(parse_num, find_suffixes(root, prefix)))`, which lists the whole basetemp
  root on every call.
- So each test pays O(entries in basetemp), and a worker that runs N tests pays O(N^2)
  directory scanning; with ~28k entries per worker every allocation lists ~28k entries.

Suggested remedy: allocate the fake home from a bounded/session-scoped allocator (for
example one session-scoped base dir plus `tempfile.mkdtemp(dir=base)` or a per-worker
counter) so per-test cost is O(1); keep homes outside each test's own `tmp_path`, and
measure `just check` / `just test` runtime before and after.

---

\## Bug

- **Location:** `tests/_conftest_environment.py::_isolate_sase_home`

Proposed by sase-1q4.3 note #2 (epic sase-1q4, kwonly_core phase, 2026-10-30): the primary
scoped `sase tool run check` spent over two hours inside pytest
`TempPathFactory.mktemp("home")`, whose `popen-gw0` basetemp directory held 27,816
entries at the time.

Root cause (confirmed by reading the code on master 4a4b6fede8):

- `tests/_conftest_environment.py::_isolate_sase_home` is an autouse fixture that calls
  `tmp_path_factory.mktemp("home")` once per test.
- `_pytest/pathlib.py::make_numbered_dir` computes the next suffix with
  `max(map(parse_num, find_suffixes(root, prefix)))`, which lists the whole basetemp
  root on every call.
- So each test pays O(entries in basetemp), and a worker that runs N tests pays O(N^2)
  directory scanning; with ~28k entries per worker every allocation lists ~28k entries.

Suggested remedy: allocate the fake home from a bounded/session-scoped allocator (for
example one session-scoped base dir plus `tempfile.mkdtemp(dir=base)` or a per-worker
counter) so per-test cost is O(1); keep homes outside each test's own `tmp_path`, and
measure `just check` / `just test` runtime before and after.


Every pytest worker slows down quadratically with the number of tests it runs; on a long
lane this stretched one agent's scoped check past two hours, and it inflates every
`just check` / CI test lane run on the shared host.

## Notes

[2026-11-17T16:04:46Z · 1dg] Backlog triage: fixed by 394ff93ff5 (2026-11-04, sase-1ra.3), which replaces tmp_path_factory.mktemp("home") with tempfile.mkdtemp under getbasetemp(), removing the quadratic scan.

## Lineage

```mermaid
flowchart TD
    n0["sase-1qe: Autouse _isolate_sase_home allocates per-test homes with quadratic TempPathFactory.mktemp scans [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cdx][1] | Final status and ownership check for the ranked cdx recommendations | 2 |
| read-by | [agent:research.4a.cdx][2] | Evaluate high-impact security, data preservation, capacity, and interaction candidates for independent top-seven report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md

<!-- sase:referenced-by:end -->
