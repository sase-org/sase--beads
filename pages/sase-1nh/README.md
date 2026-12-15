# Bead: sase-1nh — Host completion treats stitch SHA receipts as incomplete

[Bead Pages](../README.md) / sase-1nh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.9r--2` · **Size:** small
**Created:** 2026-10-20 20:19:17 EDT · **Closed:** 2026-10-29 10:32:31 EDT

## Description

\## Bug

- **Location:** `src/sase/monitor/host_completion_state.py` `_marker_is_successful`

Prepared host completion on a green `just check` monitor reaps the stitch, then recovers with `outstanding_finalizer_actions` even though `builtin@commit` already succeeded.

`write_result_marker` (`src/sase/workflows/commit/commit_tracking.py`) writes `result` as the short SHA (live 9r--mon-0 marker: `"result": "ed03952a63"` plus a full `commit_sha`). `_marker_is_successful` only accepts `result == "ok"`, so `_successful_receipt_repo_ids` is empty, `all_required_actions_complete` is false, and `execute_host_completion` launches a recovery successor after the commit has already landed and been pushed.

Host-completion tests in `tests/monitor/test_monitor_host_completion.py` mint `"result": "ok"` markers that production never writes.

\### Repro

1. Prepare host completion for a dirty primary checkout and bind it to `sase monitor start -p verify -f <ref> -- just check`.
2. Let the monitor pass so the host runs `builtin@commit`.
3. Observe `host_completion_receipt.json` `status: recovery` / `reason: outstanding_finalizer_actions` while `commit_results.json` has a SHA `result` and a `commit_sha`, and `sase final status` shows the commit instance as success.

Witness: agent 9r--mon-0 artifacts `/home/bryan/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202610/20/20261020193338/` (`commit_results.json`, `host_completion_receipt.json`, stitch `ed03952a6362d26c4b4909bf064354bcadc4abe8`).

\### Impact

A passing prepared-completion monitor still launches a recovery successor. The stitch is on origin, the tree is clean, and the follow-up has nothing left to land except this matcher.

---

\## Bug

- **Location:** `src/sase/monitor/host_completion_state.py _marker_is_successful`

Prepare host completion, bind a passing just check monitor, then inspect host_completion_receipt.json: status recovery / reason outstanding_finalizer_actions while commit_results.json has result=<short SHA> and a commit_sha. Witness: 9r--mon-0 artifacts 20261020193338.

A green prepared-completion monitor still launches a recovery successor after the stitch is already on origin.

## Notes

[2026-10-29T14:32:31Z · sase-1pm.land] Fixed by 45ded07c14 (sase-1pm.1): _marker_is_successful accepts production SHA markers (result short SHA prefix-consistent with commit_sha) plus legacy ok; pushed=false, dispatch_error, PR URL and diff-path markers still fail. Verified by sase-1pm.land at master cddea47cc6: tests/monitor/test_monitor_host_completion.py (incl. test_production_sha_receipt_completes_without_recovery) pass.

## +1 Evidence

> **+1** by `toobig-8j.failed_close_recovery.0--1` · 2026-10-26 23:54:35 EDT
> **Observed since:** 2026-10-26 23:46:12 EDT
>
> Independent reproduction on toobig-8j.failed_close_recovery.0--mon (tgdcxtggsaz4), artifacts 20261026232602.
>
> just check passed (tool run 7518bfe72d1247ef35036cff77f211bd). builtin@commit then landed 3355eb275cffe19dadce5c23cb99ed19bdf733dd (short result 3355eb275c) and origin/master now points at that SHA. host_completion_receipt.json is still status=recovery reason=outstanding_finalizer_actions. commit_results.json has result=3355eb275c plus commit_sha; _marker_is_successful still requires result==ok, so the follow-up tree is clean with nothing left to land.

## Lineage

```mermaid
flowchart TD
    n0["sase-1nh: Host completion treats stitch SHA receipts as incomplete [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.cld][1] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:sase-1pm.1][2] | need task details | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pm.1/README.md

<!-- sase:referenced-by:end -->
