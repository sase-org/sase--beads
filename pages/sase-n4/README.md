# Bead: sase-n4 — Auto-disable LLM providers on usage-limit errors

[Bead Pages](../README.md) / sase-n4

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.03j](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.03j.md) · **Assignee:** `sase-n4.land`
**Created:** 2026-08-16 10:33:22 EDT
**Plan:** [202608/llm\_usage\_limit\_auto\_disable.md](https://github.com/sase-org/sase--plans/blob/main/202608/llm_usage_limit_auto_disable.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/llm_usage_limit_auto_disable.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/llm_usage_limit_auto_disable.md

<!-- sase:links:end -->

## Description

When a sase agent fails because its LLM provider reported a usage/quota limit, sase recognizes that failure, temporarily disables just that provider (honoring the reset time the provider itself reported when one is available), stops wasting retries on it, and tells the user what happened with a rich notification. Defaults work out of the box for every shipped provider, and users can extend or replace the patterns and durations from config.

## Notes

[2026-08-16T18:17:21Z · sase-n4.land] LANDING AUDIT (sase-n4.land, 2026-08-16): reviewed the 602-line linked plan, all four child beads and every note, epic commits 3201e7fd/c9ef6751/1fbc8c0f, current source, and every non-epic commit since 3201e7fd on fetched origin/master. Focused verification after just install passed 175 tests, including all usage-limit suites plus the query-profile, var-integration, and Vim-containment proposals. Completion is still blocked: sase-n4.4 has no commit and its provenance/config/docs are absent; replace_patterns=true with an empty list incorrectly restores built-ins; known-provider retry detection can misattribute Codex output to Claude and does not refresh execution provenance after fallback despite 96b48d0a; Rust storage makes the first-writer dedup check non-atomic; and the fakey test does not exercise the full invocation/retry/notification/error path. Remaining work is captured in validated child epic plan sase_plan_finish_usage_limit_auto_disable.md with parent_bead sase-n4. Follow-up outcomes: config-cache cascade corroborated on sase-mv and active epic sase-j7; Config Center atomic-save flake corroborated on sase-md; notification Models-panel action filed ready as sase-nh; Vim containment family filed ready as sase-ni with RELATED sase-ct; query-profile proposal declined as fixed by 5d0bcf9 and passing; schema-22 var proposal routed to sase-n8, whose 57c71d17 fix now passes while n8.8 owns the published core floor. Do not close sase-n4 until the child epic lands and this audit resumes.

[2026-08-16T23:19:26Z · sase-ns.land] DISCOVERED ISSUE: tests/fakey/test_usage_limit_e2e.py::test_usage_limit_failure_disables_only_fakey_and_preserves_error compares TemporaryProviderDisable timestamps exactly and can fail on float round-trip precision. Observed by epic sase-ns phase bead sase-ns.2 in full-lane monitor w2v4hf403r64 (2026-08-16, just test-cost, 899s): created_at/expires_at compared 1786919941.557259 against 1786919941.5572593 -- a one-ULP difference, not a behavior difference. Re-run on current master 3a22ff04f in isolation (.venv/bin/python -m pytest tests/fakey/test_usage_limit_e2e.py -q -p no:randomly): passed, so it is intermittent rather than deterministic. Recorded here rather than as a task bead because epic sase-n4 owns TemporaryProviderDisable and its serialized created_at/expires_at fields, and its active nested epic sase-n4.5.4 is finishing usage-limit landing integration. Suggested fix: compare the timestamps with a tolerance (or round on the wire) instead of exact float equality. Routed by the sase-ns land agent from a PROPOSED FOLLOW-UP note on sase-ns.2.

[2026-08-16T23:35:55Z · sase-ns.land] DISCOVERED ISSUE (second node, same file): tests/test_llm_provider_usage_limit_disable.py::TestUsageLimitNotification::test_contending_detections_notify_and_increment_exactly_once fails only under the whole-suite parallel lane. Observed by the epic sase-ns land agent in a just test-cost run on master 3a22ff04f + the sase-ns landing fix (4 failed, 31743 passed, 11 skipped, 812s; selection-health record 20260816T231910Z-3a22ff04f67a-1412317-full-run.json). It is NOT new: the same node also failed in the full-lane record 20260816T212656Z-fc1ad39e7cea-3404511-full-run.json, i.e. on commit fc1ad39e7, before epic sase-ns landed anything. Green in isolation (.venv/bin/python -m pytest <node> -q -p no:randomly -> 1 passed) and green under file-scoped contention (SASE_CONTENTION_REPEAT=3 just test-contention tests/test_llm_provider_usage_limit_disable.py -> 15 passed each repeat; the only red node there was test_agy_captured_failure_disables_small_pool_member, which is task sase-nt). Recorded on this epic rather than as a task bead because sase-n4 owns the usage-limit detection/notification counter this test asserts on, and its nested epic sase-n4.5.4 is still landing.

[2026-08-17T02:00:39Z · sase-ns.6.land] DISCOVERED ISSUE: tests/fakey/test_usage_limit_e2e.py::test_usage_limit_failure_disables_only_fakey_and_preserves_error is a full-parallel-lane flake, and every recorded failure post-dates this epic adding the file.

EVIDENCE (durable selection store ~/.sase/test-selection/gh_sase-org__sase/, read while landing epic sase-ns.6 at HEAD 6000a54a1): 6 full-run failure records, all between 2026-08-16T22:47:04Z and 2026-08-17T01:37:59Z, from 5 different workspaces (sase_13, sase_14, sase_16, sase_19, sase_20) at 5 different HEADs (8a769012f, 83e2ceea6, c8b5e962e, 3a22ff04f, 4819a0314) with disjoint changed-file sets. 'just selection-health --fail-on-new-flake' at HEAD 6000a54a1 reports the node as a reproducible flake exceeding tests/reproducible_flake_baseline.txt.

CAUSAL LINK: the file was created 2026-08-16T20:18:45Z by phase sase-n4.5.2 in commit eba0eab73 'fix(llm-provider): pin usage-limit disable and retry to first writer'. There is no failure record before that commit, so this is a new node from this epic that is not deterministic under the full lane, not a pre-existing flake. Child epic sase-n4.5.4 (Finish usage-limit landing integration) is still in progress and is the natural owner.

INDEPENDENT REPORTS: phase sase-ns.6.2 hit it in its own escalated 'just check' (passed immediately in isolation) and phase sase-ns.6.1 recorded it as a PROPOSED FOLLOW-UP. Routed here rather than to a new task bead because this epic owns the file and is still open.

[2026-08-20T13:29:44Z · sase-r8.land] PROPOSAL OUTCOME from artifact-link phases sase-r8.3, sase-r8.4, and sase-r8.6: their concurrent/escalated suites observed the hard-coded Codex reset-date node fail after its fixture instant passed. The issue was already routed here as DISCOVERED ISSUE. Epic commit 5cfbf08dd subsequently sampled one now and passed it through try_disable_provider_until; after mandatory just install, the exact node passes at HEAD 4687d3795. No new task was created because the causally responsible active epic already owns the report and the current tree contains the fix.

[2026-09-14T01:59:37Z · sase-zt.6.5.land] DISCOVERED ISSUE: PROPOSED BY sase-zt.6.5.3 note #6. Current selection-health reports tests/integration/test_provider_drain.py::test_provider_drain_e2e_flag_on_relaunches_stranded_agent from dirty-tree full-lane records; it passed the phase final full test-cost run. No exact task matched. Routed here because this active epic owns provider disabling and relaunch/drain behavior; this is historical gate evidence, not a fresh reproduction.

[2026-09-14T02:05:41Z · sase-zt.6.5.land] NODE-ID UPDATE for the sase-zt.6.5.3 note #6 proposal routed here: the current collectable ID is tests/fakey/test_provider_drain_e2e.py::test_provider_drain_e2e_flag_on_relaunches_stranded_agent.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-n4.1](sase-n4.1.md) | Usage-limit detection core | ✓ closed | medium | 2026-08-16 | 1 | 1 |
| [sase-n4.2](sase-n4.2.md) | Runtime disable and retry precedence | ✓ closed | medium | 2026-08-16 | 1 | 1 |
| [sase-n4.3](sase-n4.3.md) | Rich usage-limit notification | ✓ closed | small | 2026-08-16 | 1 | 1 |
| [sase-n4.4](sase-n4.4.md) | Surface the disable reason and document the feature | ✓ closed | small | 2026-08-16 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-n4: Auto-disable LLM providers on usage-limit errors [in_progress]"]
    n1["sase-n4.1: Usage-limit detection core [closed]"]
    n2["sase-n4.2: Runtime disable and retry precedence [closed]"]
    n3["sase-n4.3: Rich usage-limit notification [closed]"]
    n4["sase-n4.4: Surface the disable reason and document the feature [closed]"]
    n5["sase-n4.5: Finish usage-limit auto-disable correctness and surfaces [in_progress]"]
    n6["sase-n4.5.1: Make first usage-limit disable atomic in sase-core [closed]"]
    n7["sase-n4.5.2: Correct matching, provider attribution, and end-to-end behavior [closed]"]
    n8["sase-n4.5.3: Restore disable provenance and document usage-limit policy [closed]"]
    n9["sase-n4.5.4: Finish usage-limit landing integration [in_progress]"]
    n10["sase-n4.5.4.1: Require the published first-writer core release [in_progress]"]
    n11["sase-n4.5.4.2: Follow Antigravity's current xsmall-only routing [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n5 --> n6
    n5 --> n7
    n5 --> n8
    n5 --> n9
    n9 --> n10
    n9 --> n11
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-n4.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-n4.1/README.md) | [sase-n4.1](sase-n4.1.md) | 1 |
| [bbugyi200.athena.sase-n4.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-n4.2/README.md) | [sase-n4.2](sase-n4.2.md) | 1 |
| [bbugyi200.athena.sase-n4.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-n4.3/README.md) | [sase-n4.3](sase-n4.3.md) | 1 |
| [bbugyi200.athena.sase-n4.5.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-n4.5.1/README.md) | [sase-n4.5.1](sase-n4.5.1.md) | 1 |
| [bbugyi200.athena.sase-n4.5.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-n4.5.2/README.md) | [sase-n4.5.2](sase-n4.5.2.md) | 1 |
| [bbugyi200.athena.sase-n4.5.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-n4.5.3/README.md) | [sase-n4.5.3](sase-n4.5.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3201e7f`](https://github.com/sase-org/sase/commit/3201e7fdb793e9eb0043e08c2c61629eafbfc656) | feat(llm-provider): add usage-limit detection core | [sase-n4.1](sase-n4.1.md) | 2026-08-16 11:18:09 EDT |
| sase | [`c9ef675`](https://github.com/sase-org/sase/commit/c9ef675105258e853f80629628c6826f9ad33fe2) | feat(llm-provider): auto-disable providers on usage-limit errors | [sase-n4.2](sase-n4.2.md) | 2026-08-16 12:24:54 EDT |
| sase | [`1fbc8c0`](https://github.com/sase-org/sase/commit/1fbc8c0f193338b0ac4fb63a435694f8f81cb403) | feat(llm-provider): notify on usage-limit auto-disable | [sase-n4.3](sase-n4.3.md) | 2026-08-16 13:13:37 EDT |
| sase | [`2509e39`](https://github.com/sase-org/sase/commit/2509e3990c17db2a237e57f945357934f9b7ede3) | feat: show provider-disable provenance in Launch Control | [sase-n4.5.3](sase-n4.5.3.md) | 2026-08-16 15:06:05 EDT |
| sase-core | [`sase-core@dc87c8e`](https://github.com/sase-org/sase-core/commit/dc87c8e5faa250b1babc84764493e05233d5a0a8) | feat(provider\_disable): add atomic first-writer disable | [sase-n4.5.1](sase-n4.5.1.md) | 2026-08-16 15:15:23 EDT |
| sase | [`eba0eab`](https://github.com/sase-org/sase/commit/eba0eab736081b34b0d35175912d222a74d87701) | fix(llm-provider): pin usage-limit disable and retry to first writer | [sase-n4.5.2](sase-n4.5.2.md) | 2026-08-16 16:18:45 EDT |
