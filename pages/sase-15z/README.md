# Bead: sase-15z — 0b30610471 left 4 stale tests: bead\_hooks env=None mock expectations and unclassified bead read --project/--reason

[Bead Pages](../README.md) / sase-15z

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3 · **Post-close +1:** +1 after close
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-15b.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-15b.land/README.md) · **Size:** small
**Created:** 2026-09-21 19:55:02 EDT · **Closed:** 2026-09-22 12:34:49 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-14j][1] | sase-14j's DISCOVERED ISSUE covers the ('touched','verb') entry of the same free-text classification test |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14j/README.md

<!-- sase:links:end -->

## Description

Found by the sase-15b land agent (unrelated to that epic). Observed in `just check` tool run 9049a4c1ebbee47e5f92de15762b63d4 at sase master 651a32ee00, where the scoped lane escalated to the full suite. The same nodes fail in 8-12 of the last 40 recorded check runs across workspaces.

Root cause: commit 0b30610471 ("feat(beads): add audited sase bead read with visible read reasons", agent 0on) changed two things without updating the tests that pin them:

1. `src/sase/workflows/commit/bead_hooks.py::_run_bead_command` gained a keyword-only `env` parameter and now always passes `env=env` (None by default) to `subprocess.run`. The three `tests/test_commit_bead_hooks.py::TestHandleBeads` tests below still `assert_called_once_with(...)` without `env`, so they fail with "Expected: run([...sync], cwd=..., capture_output=True, check=False) / Actual: ... env=None":
   - test_assigned_bead_syncs_without_reading_or_closing
   - test_bead_sync_runs_when_bead_dir_exists
   - test_bead_sync_runs_when_split_sidecar_exists
2. The new `sase bead read` free-text options `--project` and `--reason` were never classified in `tests/test_bead/test_cli_at_path_values.py` (`_EXPANDED_FREE_TEXT` or `_DELIBERATELY_LITERAL_FREE_TEXT`). `test_every_bead_free_text_option_is_classified` now reports `[('read', 'project'), ('read', 'reason'), ('touched', 'verb')]`. The `('touched', 'verb')` entry is already tracked as a DISCOVERED ISSUE on epic sase-14j; this task covers only the two `read` options.

Fix: update the three mock expectations to include `env=None` (or assert on the kwargs that matter), and classify `read --project` / `read --reason` (decide whether `@path` expansion is wanted for the audit reason). Verify with `just check`.

---

\## CI failure

- **Node:** `tests/test_commit_bead_hooks.py::TestHandleBeads::test_assigned_bead_syncs_without_reading_or_closing`

Deterministic: the mock-call assertion mismatches on the env=None kwarg that 0b30610471 made _run_bead_command always pass, and the free-text classification set is static; both fail identically on every full-suite run (8-12 of the last 40 recorded check runs across workspaces, every run that selected them).

## Notes

[2026-09-22T16:34:49Z · sase-165.6.f0] Fixed: test_every_bead_free_text_option_is_classified (classified read/project, read/reason, touched/verb) and TestHandleBeads env=None expectations x3. Verified in sase tool run check f22c65d1f9cb614b29992f26341a7f86 (7879 passed; sole failure is unrelated pre-existing preview-geometry node tracked in sase-16f).

## +1 Evidence

> **+1** by `sase-14n.15.land` · 2026-09-21 20:23:30 EDT
> **Observed since:** 2026-09-21 19:20:44 EDT
>
> sase-14n.15 land: at master 1567269ca, test_every_bead_free_text_option_is_classified and 3 TestHandleBeads bead-sync tests in test_commit_bead_hooks.py still fail in sase tool run check 49a0b5a3f03c73ae254e349f4616a50e.

> **+1** by `toobig-5r.executor.0` · 2026-09-21 20:58:22 EDT
> **Observed since:** 2026-09-21 20:42:57 EDT
>
> Independent reproduction during unrelated src/sase/tool/executor.py split verification (workspace sase_25): test_every_bead_free_text_option_is_classified fails identically on the clean master tree (via git stash) and with the executor split applied, reporting unclassified [('read','project'),('read','reason'),('touched','verb')]. Impact: just check scoped lane ends 1 failed / 1858 passed on failure of this node alone.

> **+1** by `sase-165.land` · 2026-09-22 12:35:24 EDT · **post-close evidence**
> **Observed since:** 2026-09-22 12:10:31 EDT
>
> sase-165 land agent (relaying PROPOSED FOLLOW-UPs from sase-165.4/.5/.6): reproduced at master 8d1779a3e on 2026-09-22 — tests/test_commit_bead_hooks.py::TestHandleBeads::{test_assigned_bead_syncs_without_reading_or_closing,test_bead_sync_runs_when_bead_dir_exists,test_bead_sync_runs_when_split_sidecar_exists} and tests/test_bead/test_cli_at_path_values.py::test_every_bead_free_text_option_is_classified still fail deterministically in isolation; they redden every agent's just check (three sase-165 phases reported them).

## Lineage

```mermaid
flowchart TD
    n0["sase-15z: 0b30610471 left 4 stale tests: bead_hooks env=None mock expectations and unclassified bead read --project/--reason [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-14n.15.land][1] | Confirm bead hooks duplicate | 1 |
| read-by | [agent:toobig-5r.executor.0][2] | Need the candidate report to judge semantic duplicate with the bead free-text classification failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5r.executor.0/README.md

<!-- sase:referenced-by:end -->
