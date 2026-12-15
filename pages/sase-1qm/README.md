# Bead: sase-1qm — Host completion refuses an unchanged prepared-completion intent with stale\_worktree\_fingerprint after a passing check

[Bead Pages](../README.md) / sase-1qm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pj.6.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pj.6.1.land.md) · **Size:** large
**Created:** 2026-11-01 13:31:52 EST · **Closed:** 2026-11-12 19:16:44 EST

## Description

\## Bug

- **Location:** `sase-core crates/sase_core/src/continuation/completion_eval.rs (stale_worktree_fingerprint); sase src/sase/monitor/followup_prompt.py`

Proposed by phase sase-1pj.6.1.8 (PROPOSED FOLLOW-UP note #3, 2026-11-01) and filed by the sase-1pj.6.1 land agent.

Repro (observed once, on athena, 2026-11-01):
1. A phase agent ran prepared-completion verification through `sase monitor start -f` (monitor enf0k7gv43fc). ToolRun adb747113d22e2940ce5234246ab2cca (`just check`) succeeded: exit 0, evidence complete, mutated_input=false, dirty 19 -> 19.
2. Host completion then refused intent `file:explicit:37585a8fa70d95de4d42d2e8` with `stale_worktree_fingerprint`.
3. The recovery agent compared every dirty-file hash, the dirty path set, and HEAD in both repositories (main and linked sase-core) against the passing check fingerprints (main adb747113d22e2940ce5234246ab2cca, core 36675320b763570dc3c9150d51007654). All matched. Current `observe_completion_repositories` output also matched the sealed main and sase-core observations exactly, including index trees, modes, content hashes, and protection flags.
4. No source edits were needed. The phase completed only through a fresh final declaration.

The refusal code is in sase-core `crates/sase_core/src/continuation/completion_eval.rs` (stale_worktree_fingerprint). The sase-side recovery surface is `src/sase/monitor/followup_prompt.py`. The root cause is unconfirmed. Candidates are a fingerprint computed over a different repository set or scope than the sealed observation (for example, the cross-repo prepared intent covering both main and sase-core), or a time-of-check difference between seal and host evaluation.


A cross-repository prepared completion that verified green is refused at host time, so the agent must spend another turn on a fresh final declaration. Each failed host completion also wastes a 30-minute check.

## Notes

[2026-11-13T00:16:44Z · sase-1sd.land] Fixed by epic sase-1sd phase .5. Confirmed mechanism: monitor members were created without prev_artifacts_dir, so baseline inheritance captured the starter's authored dirt as pre-existing protected/foreign paths. The host-time protection flags then differed from the sealed intent and refused green checks (a recorded-input replay of 3sefkg2pq2cg went eligible to ineligible on the protection flags alone). Sase commit a49dac15ca threads starter_artifacts_dir through create_monitor_member and adds a lifecycle regression (tests/monitor/test_monitor_member.py). Sase-core 6111b9b5 adds bounded per-component fingerprint mismatch diagnostics, which now reach the recovery receipt and prompt. The fail-closed refusal for real mismatches is unchanged. The older historical refusals lacked retained host-time observations, so their exact components remain unknown. Any future refusal now names its differing component, so a recurrence should be filed as a new bead with that diagnostic.

## Lineage

```mermaid
flowchart TD
    n0["sase-1qm: Host completion refuses an unchanged prepared-completion intent with stale_worktree_fingerprint after a passing check [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cdx][1] | Independently assess high-impact task candidates and current evidence | 1 |
| read-by | [agent:research.3a.cld][2] | Assess validity and impact of candidate task bead for top-10 ranking | 1 |
| read-by | [agent:research.3a.gem][3] | Detailed candidate evaluation for top 10 task beads | 1 |
| read-by | [agent:research.3a.grk][4] | Need CI-green phase closeout plus remaining high-impact candidates and install-canary drafts to judge conflict and priority | 1 |
| read-by | [agent:research.3a.mus][5] | top-10 prioritization research | 1 |
| read-by | [agent:research.4a.cdx][6] | Separate fresh lifecycle defects from tasks already owned by active epics and investigate host safety candidates | 1 |
| read-by | [agent:research.4a.cld][7] | Evaluate candidate task beads for next-7 impact ranking research | 1 |
| read-by | [agent:research.4a.final][8] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.gem][9] | investigate high impact task bead candidate | 2 |
| read-by | [agent:research.4a.grk][10] | Need full details of remaining high-impact unowned task candidates after excluding sase-1ra seeds | 1 |
| read-by | [agent:research.4a.mus][11] | research next-7 ranking: candidate detail | 2 |
| read-by | [agent:sase-1qt.land--4][12] | Refresh current backlog and epic ownership review | 1 |
| read-by | [agent:sase-1sd.land][13] | Judge whether sase-1qm can close after the fingerprint-refusal phase | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.mus/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cld/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md
[13]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md

<!-- sase:referenced-by:end -->
