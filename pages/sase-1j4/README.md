# Bead: sase-1j4 — test\_identical\_contents\_in\_two\_checkout\_paths flakes when detached git maintenance removes .git/objects/maintenance.lock mid-copytree

[Bead Pages](../README.md) / sase-1j4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1io.7.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1io.7.land.md) · **Size:** small
**Created:** 2026-10-09 14:36:51 EDT · **Closed:** 2026-10-19 08:39:24 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1kr][1] | Adjacent git-lock flake: maintenance.lock during copytree, not index.lock recovery |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kr/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/tool/test_observe.py::test_identical_contents_in_two_checkout_paths`
- **Repro:** `.venv/bin/python -m pytest -n 8 tests/tool/test_observe.py (CI: Master Gate shard 8 on git 2.55)`

Proposed by phase sase-1io.7.5 (PROPOSED FOLLOW-UP note 4) and filed by its land agent sase-1io.7.land.

Fail: Master Gate run 37965408063 at 63a8f7a62e, job 'test (8)' (113938600260, Python 3.12, git 2.55 on GitHub-hosted ubuntu-24.04):

    shutil.Error: [('.../test_identical_contents_in_two0/left/.git/objects/maintenance.lock',
      '.../right/.git/objects/maintenance.lock',
      "[Errno 2] No such file or directory: '.../left/.git/objects/maintenance.lock'")]

Pass: sase-1io.7.5 ran the test locally and it passed on the same tree. The next tip Master Gate runs (37972037950, 37972110667) were green. Fail rate: 1 failure in the ~6 Master Gate runs observed on 2026-10-09.

Root cause (high confidence): `_git_init` in tests/tool/test_observe.py makes commits. Recent git versions run auto-maintenance detached in the background after a commit, and that background process creates and then removes `.git/objects/maintenance.lock`. `shutil.copytree(left, right)` lists the directory, then tries to copy a lock file that has already been deleted, and raises shutil.Error. Under xdist load the window widens.

Fix direction: stop the background maintenance in the fixture repo (for example `git config maintenance.auto false` and `gc.auto 0` in `_git_init`, or `GIT_CONFIG_*` env), or copy with `ignore=shutil.ignore_patterns("*.lock")`. Prefer disabling maintenance so no other copy in the file races the same way. Never add a retry.

## Notes

[2026-10-18T15:08:46Z · sase-1mk.5] Root cause confirmed with GIT_TRACE2_EVENT: every git commit forks `git maintenance run --auto --quiet --detach`. Fixed in phase sase-1mk.5 by writing [maintenance] auto=false and [gc] auto=0 into the session git config in tests/conftest.py, covering every test-created repo, plus a regression test in tests/sdd/test_git_identity_fixture.py. The observe tool has no copy path of its own (the only copytree is the test), so no product change.

[2026-10-19T12:39:24Z · sase-1mk.9.7.land] Fixed by phase sase-1mk.5; 56,425 checks passed and nine -n 8 stress runs were stable. Release Full CI 39229885153 and Master Gate 39237716543 passed. Evidence: file:explicit:588c932adae1aadce88ef449.

## +1 Evidence

> **+1** by `sase-1lh.7.5.4.3.3.4.4.land--1` · 2026-10-18 08:20:38 EDT
> **Observed since:** 2026-10-18 08:12:38 EDT
>
> Independent Full CI sighting on FIXED_SHA ae9f044bb39c22ab5702031b1507249e29a2d4da during portable-release watch hvbc3h025p89.
>
> FAIL: Full CI 39104985574 job 117611242206 Python 3.14
> https://github.com/sase-org/sase/actions/runs/39104985574/job/117611242206
> FAILED tests/tool/test_observe.py::test_identical_contents_in_two_checkout_paths
> shutil.Error copying left/.git/objects/maintenance.lock to right/.git/objects/maintenance.lock: [Errno 2] No such file or directory (lock vanished mid-copytree).
>
> PASS on the same SHA: later Full CI 39112297316 and 39120426524 Python 3.14 succeeded; earlier Full CI 39092843619 and 39097854068 also succeeded. Matches the existing git-auto-maintenance lock race. Not caused by the portable openat pin. Existing sase-1j4 remains the owner.

## Lineage

```mermaid
flowchart TD
    n0["sase-1j4: test_identical_contents_in_two_checkout_paths flakes when detached git maintenance removes .git/objects/maintenance.lock mid-copytree [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1mk.5][1] | Root-causing this flake for phase sase-1mk.5 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.5/README.md

<!-- sase:referenced-by:end -->
