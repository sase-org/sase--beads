# Bead: sase-1u4 — test\_commit\_publication\_drain\_accounting.py fails run alone: scanner-timeout test's blanket require\_rust\_binding patch poisons git\_lock\_facade

[Bead Pages](../README.md) / sase-1u4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tz.2.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md) · **Size:** small
**Created:** 2026-11-20 07:07:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | Process-global test-leak epic whose notes #91/#93 already recorded this exact git_lock_facade capture mechanism without an owner |
| related | [bead:sase-xo][2] | Separate load-sensitive bounded-drain flake in the sibling agents_sync publication-drain module; do not conflate |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xo/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1tz.2.1.6 note #3. The same failure was also reported by sase-1tz.2.1.2 note #3, sase-1tz.2.1.3 note #3, sase-1tz.2.1.8 note #2 and sase-1tz.2.1.9 note #2, and earlier by sase-1qt.2 notes #2-#3. The sase-1tz.2.1 land agent triaged it on master fb85972f27 (2026-11-20).

\## Reproduction (deterministic)

    .venv/bin/python -m pytest -q tests/agents_sync/test_commit_publication_drain_accounting.py

Running the file alone gives 12 failures, all `PublicationDrainTimedOut: scanner alarm`. `test_cleanup_after_success_does_not_resurrect` is one of them. The file passes when an earlier test in the same process has already imported `sase.core.git_lock_facade`. Earlier triage showed 9 failed / 3 passed when the file ran cold and 12/12 passed when `sase.core.git_lock_facade` was preloaded before `pytest.main`. That is why the full suite usually passes, and why runs that start with this file, or put it first on an xdist worker, fail.

\## Root cause

`test_scanner_timeout_unwinds_drain_and_leaves_request_queued` (added in 4356cffaa1, sase-1pt.6, 2026-10-30) monkeypatches the whole lookup:

    monkeypatch.setattr("sase.core.rust.require_rust_binding", lambda name: timeout_binding)

So every binding name raises `PublicationDrainTimedOut("scanner alarm")`. `src/sase/core/git_lock_facade.py:17` runs `from sase.core.rust import require_rust_binding` at module level. If the facade is first imported while that patch is active (during git-directory resolution inside the test), the facade keeps a reference to the patched lambda. Monkeypatch undo only restores `sase.core.rust.require_rust_binding`, so the facade's copy stays poisoned for the rest of the process. From then on, every git call in that process (`git_lock_retry_delays` -> `git_lock_wire_schema_version`) raises "scanner alarm" before reaching the intended scanner boundary.

\## Fix direction

- In the test, patch only the scanner binding (the attachment-scan binding the test means to time out). Delegate every other name to the real `require_rust_binding`. Alternatively, patch the scanner call site directly.
- Optionally make `git_lock_facade` resolve `sase.core.rust.require_rust_binding` at call time, so a late first import can never capture a test double.
- Keep the scanner-timeout coverage and the `assert outcome.failure_scope == "repository"` assertion that sase-1r8.2 added.
- Add a regression check that runs the file cold, without `git_lock_facade` preloaded. For example, run the node first in a fresh interpreter, or assert that `git_lock_facade.require_rust_binding is sase.core.rust.require_rust_binding` after the test.

\## History

This mechanism was recorded twice as a DISCOVERED ISSUE on epic sase-j7 (notes #91 and #93, from the sase-1qt and sase-1r8 landers), but nobody picked it up. sase-j7's phases all closed in August, before 4356cffaa1 introduced the defect, so that epic did not cause it and is not working on it. sase-xo is a separate, load-sensitive bounded-drain wall-clock flake in a different module.

---

\## CI failure

- **Node:** `tests/agents_sync/test_commit_publication_drain_accounting.py::test_scanner_timeout_unwinds_drain_and_leaves_request_queued`

Deterministic, not intermittent: running tests/agents_sync/test_commit_publication_drain_accounting.py alone on fb85972f27 fails 12 tests every time with PublicationDrainTimedOut: scanner alarm, because the scanner-timeout test's blanket require_rust_binding monkeypatch is captured by git_lock_facade's module-level import when that facade is first imported during the test. It only passes when an earlier test already imported the facade.

## Lineage

```mermaid
flowchart TD
    n0["sase-1u4: test_commit_publication_drain_accounting.py fails run alone: scanner-timeout test's blanket require_rust_binding patch poisons git_lock_facade [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1tz.2.1.land][1] | Verify the new task draft, its fields, and whether the related link landed | 1 |
| read-by | [agent:sase-1tz.land][2] | Epic sase-1tz landing: check whether this bead already tracks the test_timeout_leaves_enough_reserve_for_cleanup flake | 1 |
| read-by | [agent:sase-1w1.4][3] | Triage named this as possible owner of publication drain test failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.4.md

<!-- sase:referenced-by:end -->
