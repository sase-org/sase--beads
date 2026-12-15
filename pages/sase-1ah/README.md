# Bead: sase-1ah — E4: Verified completion with fingerprint-bound verdict receipts

[Bead Pages](../README.md) / sase-1ah

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0st](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0st.md) · **Assignee:** `sase-1ah.land`
**Created:** 2026-09-26 07:29:28 EDT
**Plan:** [202609/tool\_e4\_verified\_completion.md](https://github.com/sase-org/sase--plans/blob/main/202609/tool_e4_verified_completion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/tool_e4_verified_completion.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1c8][2] | E4 verdict receipts owns receipt.rs load_triage_facts; dedup must keep receipt verdict provenance byte-identical |

_Plus 14 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/tool_e4_verified_completion.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1c8/README.md

<!-- sase:links:end -->

## Description

A named verification run can mint a short-lived receipt for its exact fingerprint and trustworthy E3 verdict; users and host-owned prepared completion can query that proof, while every tool invocation still executes and any drift or uncertain failure recovers.

## Notes

[2026-09-26T17:35:02Z · sase-1ah.land] LANDING INTERRUPTED on master 3065117500. All seven phase beads and notes reviewed; original E4 commits 0b5fc652b0, 4e85d4bc05, 281147666b, 473871ceea, 9e8a65ad2a, 3065117500 and linked core commits 9f86897/e654e7c reviewed against source. Core pin e1179e65 includes the accept wire; 50 focused Python receipt tests pass with no skips. The later finalizer sidecar-reconciliation commit 7cdde2b32a was reviewed; no direct receipt interface conflict found. Remaining E4 work: opportunity grouping/content comparison is still Python SQLite/Git logic in receipt_report.py despite approved Rust reporting ownership; PyPI latest core wheel 0.34.73 predates receipt bindings while uv.lock selects 0.34.71; no phase note proves the required live athena prepared-completion pass/no-new/drift demonstration or records the 14-day owner check. Child plan sase_plan_e4_landing_remainder.md covers only these gaps; keep this epic open until child lands.

PROPOSED FOLLOW-UP outcomes: .1 #1, .4 #1, .5 #2 stale sase-19x.4 entries are gone; .7 #1 and current just check ToolRun 15ca5e9c55deeb009ade3e8b3ee0340a reproduce five stale sase-19x.9 entries, recorded on active causal epic sase-19x, no duplicate task. .1 #2 apollo has too little corpus and mac is unconfigured; retain athena-only rollout caveat, decline a task absent a rollout target. .2 #2 worker.pid flake is already task sase-15e; added independent +1. .3 #1 full-lane timeout was a prior transport limit, not a confirmed distinct current defect; current check stops at known 19x Symvision before tests. .3 #2 and .5 #1 published-wheel gap is E4 work in child plan. .5 #3 Rust report migration is E4 work in child plan. .6 #1 card_blocks flag drift belongs to active sase-19x and its bead notes; .6 #2 core pin now includes e654e7c. .7 #2 missing local core build is resolved in this workspace; focused tests and receipt CLI work. No sase-1ah epic-symbol entries. No parent bead linked.

[2026-09-27T11:56:58Z · sase-1ah.8.4.land] ANCESTOR LANDING BLOCKED (sase-1ah.8.4.land, 2026-09-27, sase HEAD bc7144574): child epics sase-1ah.8.4 and sase-1ah.8 are now closed and their plan files are marked done. Two of the three gaps from this epic's landing note #1 are resolved: (a) the Rust opportunity report (sase-core 0cf5147, adopted in sase f7886b1a6), and (b) the published receipt-capable wheel (sase-core-rs 0.35.0 complete on PyPI, sase floor >=0.35.0,<0.36.0, fresh-venv proof). Gap (c) is still open. Landing gate 5 / step 7 require one live athena prepared-completion demo that commits the exact verified tree (pass, plus no-new if red), and no bead note proves that happened. sase-1ah.8.3 recorded the 2026-09-26 owner check (next due 2026-10-10) with 'prepared-completion commits: verify-monitor run pending', showed drift only through a fixture test, and closed on the clean-base-tree rule without a covering pass receipt. Today sase tool receipts shows 8 no_new_failures check receipts minted in the last 7 days (all expired, 0 active), but nothing shows a host finalizer consumed one to commit a prepared completion. The blocker for a live pass or no-new demo is just check staying red on active epic sase-1ab's rename drift (DISCOVERED ISSUEs recorded on sase-1ab) and on sase-1b2.7's symvision private import (recorded on sase-1b2). The land agent must either run and record a live accept:no-new or accept:pass prepared completion on athena, or deliberately record that gate as an accepted limitation, before closing sase-1ah. No sase-1ah epic-symbol entries.

[2026-09-27T12:36:08Z · sase-1ab.land] DISCOVERED ISSUE (sase-1ab land agent, sase master 7b20f4c1c): two deterministic receipts-surface failures. (1) tests/test_config_schema_tools.py::test_project_sase_yml_matches_public_schema: jsonschema reports 'Additional properties are not allowed (receipt was unexpected)' for the project sase/sase.yml receipt: key added by 4e85d4bc0 and 306511750 (sase-1ah.7). The public config schema never learned the key. (2) tests/completion/test_kind_coverage.py::test_every_value_slot_is_kinded_choiced_or_hinted names tool/receipt:tool_receipt_tool (sase tool receipt, 281147666, sase-1ah.4) and tool/receipts:tool_receipts_days (473871cee, sase-1ah.5) as uncaptioned completion value slots. Add kinds or value hints in src/sase/completion/kinds.py. The same test's gate/create:turn_status and turn_stop_status slots belong to the turn-rename epic sase-1ab.

[2026-09-28T02:57:16Z · sase-1bf.land] DISCOVERED ISSUE (sase-1bf.land, sase master 965248789b + tale fixes, tool run db269817c4f912574f05104c4e0a6782): tests/test_config_schema_tools.py::test_project_sase_yml_matches_public_schema fails deterministically — sase.yml's tools.check entry (and likely every named tool entry) now carries a "receipt" field (e.g. {"accept": ["pass", "no_new_failures"], "ttl": "2h"}) that the public JSON schema this test validates against does not declare as an allowed property. This field is this epic's receipt-gating work (sase-1ah.6/.8); the public schema was not updated alongside it. Found during sase-1bf's landing full-suite check escalation; unrelated to sase-1bf's managed-tmp/launch-scratch changes, not fixed here. Add "receipt" (accept/ttl shape) to the public tool schema.

[2026-11-16T22:55:41Z · sase-1t3.7.1.land] DISCOVERED ISSUE: Landing audit for sase-1t3.7.1 routes the PROPOSED FOLLOW-UP from phase sase-1t3.7.1.1 note #7 here. That worker reported no_new_incomplete_coverage:sase-core after an all-KNOWN/FLAKY sase check with a dirty pinned sibling. Independently confirmed on sase 7c68d1860c: tools.check in sase/sase.yml has fingerprint.toolchain but no fingerprint.repos; src/sase/tool/observe.py::_observe_repos defaults to only the current project, while src/sase/monitor/no_new_receipt.py::_uncovered_obligations requires each obligated sibling identity. This is a catalog/receipt coverage integration gap in the no-new completion path owned by sase-1ah.6, not provider-tab work. Evaluate explicit current+sase-core coverage (including absent-clone handling and pin ratchet interactions); never weaken the fail-closed coverage check. Task search and last-week sweep found no duplicate: closed sase-182 fixed catalog project identity, a distinct mechanism. No new task created.

[2026-11-30T13:22:25Z · sase-1w1.6.1.land] DISCOVERED ISSUE: no-new prepared completion cannot cover a dirty linked repo. Reported by sase-1w1.6.1.3 (PROPOSED FOLLOW-UP #2, agent sase-1w1.6.1.3--3): the sase check receipt fingerprint had empty fingerprint.repos, so the receipt named only the main project and host completion refused with no_new_incomplete_coverage:sase-core while linked sase-core was dirty; the agent had to fall back to the inline submit path. Refusal is raised by _uncovered_obligations in src/sase/monitor/no_new_receipt.py, introduced by sase-1ah.6 commit 9e8a65ad2a. Remedy options from the reporter: include obligated linked repos in the check fingerprint, or document that dual-repo no-new must use the inline submit fallback. Recorded by the sase-1w1.6.1 land agent; not independently reproduced.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1ah.1](sase-1ah.1.md) | Recheck E3 precision and verification inputs | ✓ closed | medium | 2026-09-26 | 1 | 1 |
| [sase-1ah.2](sase-1ah.2.md) | Add the Rust receipt contract and durable store | ✓ closed | large | 2026-09-26 | 1 | 1 |
| [sase-1ah.3](sase-1ah.3.md) | Pin the released core before catalog adoption | ✓ closed | medium | 2026-09-26 | 1 | 1 |
| [sase-1ah.4](sase-1ah.4.md) | Mint and query receipts on both execution paths | ✓ closed | medium | 2026-09-26 | 1 | 1 |
| [sase-1ah.5](sase-1ah.5.md) | Measure content-equivalent verification repeats | ✓ closed | medium | 2026-09-26 | 1 | 1 |
| [sase-1ah.6](sase-1ah.6.md) | Gate prepared completion on a covering receipt | ✓ closed | large | 2026-09-26 | 1 | 2 |
| [sase-1ah.7](sase-1ah.7.md) | Prove acceptance and remove the beta flag | ✓ closed | medium | 2026-09-26 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1ah: E4: Verified completion with fingerprint-bound verdict receipts [in_progress]"]
    n1["sase-1ah.1: Recheck E3 precision and verification inputs [closed]"]
    n2["sase-1ah.2: Add the Rust receipt contract and durable store [closed]"]
    n3["sase-1ah.3: Pin the released core before catalog adoption [closed]"]
    n4["sase-1ah.4: Mint and query receipts on both execution paths [closed]"]
    n5["sase-1ah.5: Measure content-equivalent verification repeats [closed]"]
    n6["sase-1ah.6: Gate prepared completion on a covering receipt [closed]"]
    n7["sase-1ah.7: Prove acceptance and remove the beta flag [closed]"]
    n8["sase-1ah.8: Complete E4 receipt reporting and live acceptance [closed]"]
    n9["sase-1ah.8.1: Put opportunity facts in the Rust core [closed]"]
    n10["sase-1ah.8.2: Adopt the core report and released wheel [closed]"]
    n11["sase-1ah.8.3: Demonstrate prepared completion and record the owner check [closed]"]
    n12["sase-1ah.8.4: Publish the receipt-capable core wheel and raise the sase floor [closed]"]
    n13["sase-1ah.8.4.1: Let release-plz select the gateway across a minor bump [closed]"]
    n14["sase-1ah.8.4.2: Publish the wheel and raise the sase floor [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n8 --> n9
    n8 --> n10
    n8 --> n11
    n8 --> n12
    n12 --> n13
    n12 --> n14
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n7
    n6 -.-> n7
    n9 -.-> n10
    n10 -.-> n11
    n13 -.-> n14
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1ah.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.1/README.md) | [sase-1ah.1](sase-1ah.1.md) | 1 |
| [bbugyi200.athena.sase-1ah.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ah.2.md) | [sase-1ah.2](sase-1ah.2.md) | 1 |
| [bbugyi200.athena.sase-1ah.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.3/README.md) | [sase-1ah.3](sase-1ah.3.md) | 1 |
| [bbugyi200.athena.sase-1ah.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.4/README.md) | [sase-1ah.4](sase-1ah.4.md) | 1 |
| [bbugyi200.athena.sase-1ah.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.5/README.md) | [sase-1ah.5](sase-1ah.5.md) | 1 |
| [bbugyi200.athena.sase-1ah.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ah.6.md) | [sase-1ah.6](sase-1ah.6.md) | 2 |
| [bbugyi200.athena.sase-1ah.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.7/README.md) | [sase-1ah.7](sase-1ah.7.md) | 1 |
| [bbugyi200.athena.sase-1ah.8.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ah.8.1.md) | [sase-1ah.8.1](sase-1ah.8.1.md) | 1 |
| [bbugyi200.athena.sase-1ah.8.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.8.2/README.md) | [sase-1ah.8.2](sase-1ah.8.2.md) | 1 |
| [bbugyi200.athena.sase-1ah.8.4.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.8.4.1/README.md) | [sase-1ah.8.4.1](sase-1ah.8.4.1.md) | 1 |
| [bbugyi200.athena.sase-1ah.8.4.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ah.8.4.2.md) | [sase-1ah.8.4.2](sase-1ah.8.4.2.md) | 1 |
| [bbugyi200.athena.sase-1ah.8.4.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.8.4.land/README.md) | [sase-1ah.8.4](sase-1ah.8.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0b5fc65`](https://github.com/sase-org/sase/commit/0b5fc652b0933891525879b16e16259969d90052) | feat(tool): add hermetic-baseline lint version probes and KNOWN precision recheck | [sase-1ah.1](sase-1ah.1.md) | 2026-09-26 07:57:48 EDT |
| sase-core | [`sase-core@9f86897`](https://github.com/sase-org/sase-core/commit/9f86897f834e9719c44f5e1669a4bd55d312b99c) | feat(tool-run): add schema-1 receipt contract and durable store | [sase-1ah.2](sase-1ah.2.md) | 2026-09-26 09:12:36 EDT |
| sase | [`4e85d4b`](https://github.com/sase-org/sase/commit/4e85d4bc0553290c9edfd2af1ec22d5922d6c885) | feat(tool): pin receipt-capable core and adopt catalog receipt policy | [sase-1ah.3](sase-1ah.3.md) | 2026-09-26 10:14:58 EDT |
| sase | [`2811476`](https://github.com/sase-org/sase/commit/281147666b7ce353cb46fc1031870e72c9c7cd6d) | feat(tool): add receipt execution CLI with settle adapter and receipt query | [sase-1ah.4](sase-1ah.4.md) | 2026-09-26 10:43:44 EDT |
| sase | [`473871c`](https://github.com/sase-org/sase/commit/473871ceea6b68748793875bca1daef39ca68558) | feat(tool): add receipts opportunity report for content-equivalent repeats | [sase-1ah.5](sase-1ah.5.md) | 2026-09-26 11:08:37 EDT |
| sase | [`9e8a65a`](https://github.com/sase-org/sase/commit/9e8a65ad2a7491680ffbea38ceb011e0f10891e2) | feat(verdict-completion): explicit no-new intent policy with commit-time recheck, typed refusals and verdict provenance (sase-1ah.6) | [sase-1ah.6](sase-1ah.6.md) | 2026-09-26 12:23:28 EDT |
| sase-core | [`sase-core@e654e7c`](https://github.com/sase-org/sase-core/commit/e654e7cc4ae31c0e13e03bead38ba42c4e08c445) | feat(continuation): accept-policy wires for verdict completion (sase-1ah.6) | [sase-1ah.6](sase-1ah.6.md) | 2026-09-26 12:28:31 EDT |
| sase | [`3065117`](https://github.com/sase-org/sase/commit/3065117500eb3c007c6993177803022d3b1ccf7e) | feat(tool): remove tool\_receipts flag and land receipt proof contract | [sase-1ah.7](sase-1ah.7.md) | 2026-09-26 13:09:11 EDT |
| sase-core | [`sase-core@0cf5147`](https://github.com/sase-org/sase-core/commit/0cf51478f9f7c4c0be8f4b0446b9abfd58945c01) | feat(tool-run): add versioned receipts opportunity report in Rust core | [sase-1ah.8.1](sase-1ah.8.1.md) | 2026-09-26 14:49:55 EDT |
| sase | [`f7886b1`](https://github.com/sase-org/sase/commit/f7886b1a64dab09bb7bc85846f6b838dd6b955bc) | feat(tool): adopt Rust core receipts opportunity report (sase-1ah.8.2) | [sase-1ah.8.2](sase-1ah.8.2.md) | 2026-09-26 17:42:59 EDT |
| sase-core | [`sase-core@89ad2e9`](https://github.com/sase-org/sase-core/commit/89ad2e93e61a881acd873da0b3f6bd3e4479f74e) | fix(build): drop version pin on sase\_gateway path dependency | [sase-1ah.8.4.1](sase-1ah.8.4.1.md) | 2026-09-26 18:56:23 EDT |
| sase | [`bc71445`](https://github.com/sase-org/sase/commit/bc71445748c91d038e47f8473ce9d6ace1e20fc0) | chore(core): ratchet sase-core-rs floor to \>=0.35.0,\<0.36.0 | [sase-1ah.8.4.2](sase-1ah.8.4.2.md) | 2026-09-27 07:33:59 EDT |
| sase--plans | [`sase--plans@ac25e18`](https://github.com/sase-org/sase--plans/commit/ac25e1820c4bc41056e02969ba5caba3761b2745) | chore(plans): mark receipt\_capable\_wheel and e4\_landing\_remainder done | [sase-1ah.8.4](sase-1ah.8.4.md) | 2026-09-27 07:57:39 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3z.cld][1] | Map verification-receipt papers to the E4 verified-completion epic for a reading-list report | 1 |
| read-by | [agent:research.3z.final][2] | Verify bead title/status before citing it in consolidated reading-list report | 1 |
| read-by | [agent:research.q.cdx][3] | Verify current E1-E5 completion, shipped functionality, acceptance evidence, and remaining gaps before valuing E6-E8 | 2 |
| read-by | [agent:research.q.cld][4] | Verify whether E4 is complete before re-evaluating E6-E8 | 2 |
| read-by | [agent:research.q.final][5] | Verify E4 closure status disputed across E6-E8 research reports | 1 |
| read-by | [agent:research.q.gem][6] | Verify E4 status | 1 |
| read-by | [agent:research.q.grk][7] | Confirm E1-E5 epic status and remaining work before evaluating E6-E8 | 3 |
| read-by | [agent:research.q.mus][8] | Check E4 epic status for E6-E8 worth evaluation | 2 |
| read-by | [agent:sase-1ah.1][9] | Need parent epic scope | 1 |
| read-by | [agent:sase-1ah.4][10] | epic context | 1 |
| read-by | [agent:sase-1ah.5][11] | Need epic context for opportunity-report phase | 1 |
| read-by | [agent:sase-1ah.7][12] | Need parent epic scope for landing-proof phase | 1 |
| read-by | [agent:sase-1ah.8.4.land][13] | Check parent plan ancestor completeness | 2 |
| read-by | [agent:sase-1w1.6.1.land][14] | Check whether no-new completion coverage of a dirty linked repo belongs to the verified-completion epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3z.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3z.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.cdx/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.final/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.gem/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.grk/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.mus/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.1/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.4/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.5/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.7/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.8.4.land/README.md
[14]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.6.1.land/README.md

<!-- sase:referenced-by:end -->
