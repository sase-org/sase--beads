# Bead: sase-1vz — test\_header\_resolver\_late\_read\_does\_not\_poison\_leak\_snapshot fails on sibling xdist temp leftovers

[Bead Pages](../README.md) / sase-1vz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-av.test\_recovery\_claims.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-av.test_recovery_claims.0/README.md) · **Size:** medium
**Created:** 2026-11-28 07:20:25 EST · **Closed:** 2026-11-28 08:22:18 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1vl][1] | Same leak-detector nested-pytest file and loaded-lane class; sase-1vl is 60s timeouts on different nodes, this is a sibling xdist temp leftover failing ret==0 |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vl/README.md

<!-- sase:links:end -->

## Description

The nested pytest for this node passed both inner tests (2 passed in 2.37s) during `sase tool run check` run `07efa9e8ef7c8b771f7451912f203341`. The outer node then failed `assert result.ret == 0` because the suite temp-leak guard saw a sibling xdist worker leftover:

\```
The test suite left new entries in a watched temp directory:
  /var/tmp/sase-cf079551 (1 new):
    - release-watch-abandon-ghbvnu2a
\```

That `release-watch-abandon-*` directory is not produced by the header-worker tests this node runs. The nested subprocess inherits the parent suite's watched temp root, so another worker's unmanaged temp entry fails this node even when its own tests are green.

Isolated rerun on the same tree: 1 passed in 9.02s.

Not a duplicate of sase-1vl (60s nested-pytest timeouts on different nodes) or sase-t6 (thread-count snapshot on a different node). Same file and loaded-lane nested-pytest class; related, different mechanism.

The recovery-claims split that triggered this check did not touch leak-detector or header-worker code.

---

\## Flake report

- **Test:** `tests/test_global_state_leak_detector.py::test_header_resolver_late_read_does_not_poison_leak_snapshot`
- **Repro:** `sase tool run check (scoped xdist lane); isolated: .venv/bin/pytest tests/test_global_state_leak_detector.py::test_header_resolver_late_read_does_not_poison_leak_snapshot -q`

1 loaded-lane fail in ToolRun 07efa9e8ef7c8b771f7451912f203341 (inner 2 passed, outer ret!=0 from temp-leak guard seeing release-watch-abandon-*); 1/1 isolated pass on the same tree. Not reproduced serially.

## Notes

[2026-11-28T13:22:18Z · sase-1vy.land] Caused by epic sase-1vy phase .1 and fixed by its land agent. The epic-added nested run in tests/_global_state_leak_detector_integration.py::test_header_resolver_late_read_does_not_poison_leak_snapshot uses --rootdir <repo> on a real repo test file. So it loads the repo conftest, and its session temp-leak guard watches the outer suite's private TMPDIR, which sibling xdist workers write to concurrently. The test now sets SASE_TMP_LEAK_GUARD_DISABLED=1 for the nested session, the documented convention for nested sessions sharing the outer TMPDIR (tests/tool/test_nested_stage_recording.py). The outer suite's own guard still covers that root. Red/green proof: TMPDIR redirected with SASE_PYTEST_TMP_REDIRECTED=1 while a background loop creates release-watch-abandon-* entries. Without the fix the inner run showed 2 passed and the outer node FAILED (the reported shape); with the fix, 1 passed. tests/test_global_state_leak_detector.py + config teardown + header worker: 53 passed. sase tool run check 9f2a71c8 green.

## Lineage

```mermaid
flowchart TD
    n0["sase-1vz: test_header_resolver_late_read_does_not_poison_leak_snapshot fails on sibling xdist temp leftovers [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1vy.land][1] | Verify close status after landing closes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.land/README.md

<!-- sase:referenced-by:end -->
