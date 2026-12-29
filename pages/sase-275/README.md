# Bead: sase-275 — release\_cut tag tests leave release-cut-\* temp dirs, so the leak guard fails just check

[Bead Pages](../README.md) / sase-275

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-e9.submission.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-e9.submission.0/README.md) · **Size:** small
**Created:** 2026-12-29 05:31:45 EST

## Description

`just check` fails in the `test (scoped)` stage whenever the selection includes
`tests/test_release_cut.py`, although every test passes. The temp-leak guard reports:

    The test suite left new entries in a watched temp directory:
      /var/tmp/sase-... (2 new):
        - release-cut-1eilgq5p
        - release-cut-khynlj0i

**Root cause.** `_publish` in `tools/release_cut` writes the release notes under
`tempfile.mkdtemp(prefix="release-cut-")` and keeps them on purpose, because a failed
draft step needs them again. Two tests run `_publish` in-process without redirecting
`tempfile`, so each leaves one directory in the suite's scratch root:

- `test_tag_publishes_a_rehearsed_commit`
- `test_a_failure_after_the_tag_names_what_is_left`

**Seen in** ToolRun 3ddb5f7dc5243bd74d9b46241a422580 (10825 passed, exit 1).

**Reproduced** on a clean worktree of abc5f0cee3: running `tests/test_release_cut.py`
and `tests/test_release_cut_finish.py` leaves two `release-cut-*` directories in TMPDIR.
Bare pytest still exits 0 because the guard is inert unless `tools/run_pytest`
redirected TMPDIR. The tool and tests came in with c07ab403f0.

**Suggested fix.** Point `tempfile.tempdir` (or TMPDIR) at `tmp_path` in the `world`
fixture. Keep the tool's behaviour, and do not add `release-cut-*` to the guard's
ignore list.

---

\## CI failure

- **Node:** `tests/test_release_cut.py::test_tag_publishes_a_rehearsed_commit`

Each of the two tests leaves exactly one directory on every run, including on a clean worktree of abc5f0cee3.

## Lineage

```mermaid
flowchart TD
    n0["sase-275: release_cut tag tests leave release-cut-* temp dirs, so the leak guard fails just check [open]"]
```
