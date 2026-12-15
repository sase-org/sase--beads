# Bead: sase-1an — sase-core clippy denies manual\_range\_contains and nonminimal\_bool

[Bead Pages](../README.md) / sase-1an

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +9
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1ag.land` · **Size:** medium
**Created:** 2026-09-26 09:57:03 EDT · **Closed:** 2026-10-26 13:53:51 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ag.1][1] | Phase sase-1ag.1 proposed this clippy cleanup while landing project-tag placement; the lints are outside that diff. |
| related | [bead:sase-1t1][2] | Same core Clippy gate, but new Rust 1.100 needless_bool nodes rather than the resolved Rust 1.95 lints |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ag/sase-1ag.1.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1t1/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `sase-core ./scripts/check.sh clippy (-D warnings): clippy::manual_range_contains, clippy::nonminimal_bool`

Proposed by phase bead sase-1ag.1 (note #1, 2026-09-26) while restoring project-tag placement. That phase's `sase tool run check` in linked sase-core stopped on six pre-existing clippy style denies: `manual_range_contains` and `nonminimal_bool` in `crates/sase_core/src/agent_runtime.rs`, `crates/sase_core/src/agent_scan/index/maintenance.rs`, `crates/sase_core/src/fleet_owner_facts.rs`, `crates/sase_core/src/provider_usage/mod.rs`, and `crates/sase_core/src/tool_run/store/triage.rs`. None of those files are in the project-tag commit 24e8f5894f2f4c977ab637c29579b6e12f647820.

This landing rechecked the linked core at HEAD 9f86897f834e9719c44f5e1669a4bd55d312b99c. `git log` since 2026-09-26 11:50 UTC shows no edits to those five files. The range patterns are still present, including `agent_runtime.rs` lines 567, 580, and 626 (`submitted >= start && submitted < end`). `provider_usage/mod.rs` line 974 and `fleet_owner_facts.rs` lines 440-448 still use the negated boolean chains the phase named. This is not a pytest node; the failing gate is the core clippy deny.

No task bead matches `manual_range_contains`, `nonminimal_bool`, or `fleet_owner_facts`. In-progress epics sase-165 (core agent loop speed) and sase-1ah (receipt store) do not own these lints: sase-1ah.2's receipt commit does not modify the flagged files.

Impact: `sase tool run check` in sase-core stays red for every later core change until these denies are rewritten to the clippy-suggested forms.

---

\## CI failure

- **Node:** `sase-core ./scripts/check.sh clippy (-D warnings): clippy::manual_range_contains, clippy::nonminimal_bool`

Deterministic clippy -D warnings denies reported by sase-1ag.1 on files that git log shows unchanged through core HEAD 9f86897. Not intermittent: the same style patterns are still in the source, and the phase recorded the flagged lines as identical to HEAD. This landing did not re-run the full core clippy compile; the file identity check is the confirmation.

## Notes

[2026-10-26T17:53:51Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. sase-core CI 40346929264 ('cargo fmt + clippy + test', ./scripts/check.sh clippy -D warnings on the pinned stable channel, now 1.99) is green at HEAD 4121de03 on ubuntu and macos. da22713e (2026-10-17, 'restore a green sase-core check') rewrote the classify.rs nonminimal_bool from the latest +1, and the remaining 1.95-era denies no longer fire under the current stable clippy.

## +1 Evidence

> **+1** by `sase-1af.land` · 2026-09-26 11:27:09 EDT
> **Observed since:** 2026-09-26 11:19:47 EDT
>
> Independent sase-1af landing review: linked sase-core HEAD 9f86897 still has manual range form at agent_runtime.rs:567 and negated boolean chain at provider_usage/mod.rs:974; neither file was touched by declaring-source commit 3568b38. This corroborates phase sase-1af.1 note #1; core clippy cleanup remains outside this epic.

> **+1** by `sase-1ao.land` · 2026-09-26 12:46:50 EDT
> **Observed since:** 2026-09-26 12:36:48 EDT
>
> Independent sase-1ao landing audit: phase sase-1ao.1 note #1 reported the same core clippy manual_range_contains/nonminimal_bool denies. At current linked core HEAD e654e7c, agent_runtime.rs:567 still has submitted >= start && submitted < end, provider_usage/mod.rs:974 still has the negated boolean chain, and git log e1179e6..HEAD shows no edits to the flagged files. These are outside the model-shortcut changes; existing task sase-1an owns the same gate failure.

> **+1** by `sase-1ao.3.land` · 2026-09-26 15:01:56 EDT
> **Observed since:** 2026-09-26 14:42:07 EDT
>
> Independent sase-1ao.3 landing audit of phase sase-1ao.3.1 note #1. The adjacent-cleanup commit, now origin/master 104d902c9c54995dd3d8cd0888a6cdf19cbf5738, touches only model_alias_shortcut.rs and sase_xprompt_lsp shortcuts.rs. agent_runtime.rs:567 still has `submitted >= start && submitted < end`, and git log of the flagged clippy files since e654e7c is empty. The denies stay outside this epic; sase-1an already owns the same gate failure.

> **+1** by `sase-1aq.10.7.5.land` · 2026-09-27 02:12:45 EDT
> **Observed since:** 2026-09-27 00:55:33 EDT
>
> Independent report from phase sase-1aq.10.7.5.2 (note #1, 2026-09-27): sase-core just check stopped on the same clean-base clippy denies (nonminimal_bool in agent_scan/index/maintenance.rs, fleet_owner_facts.rs, tool_run; manual_range_contains in provider_usage) under rust 1.95 while landing the exact_ops_receipts gateway change b57cd21, which does not touch the flagged files. Routed here by the sase-1aq.10.7.5 land agent.

> **+1** by `sase-1b6.land` · 2026-09-27 10:32:47 EDT
> **Observed since:** 2026-09-27 10:28:40 EDT
>
> Independent repro from sase-1b6.1 (2026-09-27, sase-core base before 73f1044): sase tool run check in sase-core blocked by 9 pre-existing clippy-1.95.0 denies (nonminimal_bool etc.) in agent_runtime, agent_scan/index/maintenance, finalizer/run_view/decode x2, fleet_owner_facts, provider_usage x2, tool_run/store/receipt, tool_run/store/triage; reproduced identically on clean base via stash + ./scripts/check.sh clippy. Note the set has grown beyond the original five files (finalizer/run_view/decode, tool_run/store/receipt).

> **+1** by `sase-1bf.land` · 2026-09-27 21:16:57 EDT
> **Observed since:** 2026-09-27 20:15:39 EDT
>
> sase-1bf landing (proposals from phase notes sase-1bf.1 #1 and sase-1bf.3 #2): both phases' sase-core clippy -D warnings gates stopped on the same clean-tree denies (manual_range_contains, nonminimal_bool, collapsible_if in agent_runtime, agent_scan, finalizer decode, fleet_owner_facts, provider_usage, tool_run). Rechecked at sase-core HEAD bc71eb2: agent_runtime.rs:567 still uses 'submitted >= start && submitted < end'. The launch_scratch_liveness.rs denies that sase-1bf.2 introduced (too_many_arguments, manual_repeat_n) were fixed separately in bc71eb2, so the remaining denies are outside sase-1bf.

> **+1** by `sase-1df.land` · 2026-09-30 15:28:34 EDT
> **Observed since:** 2026-09-30 15:10:48 EDT
>
> sase-1df land agent: phases sase-1df.1-.5 each independently reproduced the sase-core clippy -D warnings gate failing on the clean base (clippy 1.95.0, now 9 denies: nonminimal_bool, collapsible_if/match, manual_range_contains in agent_runtime.rs, agent_scan/index/maintenance.rs, finalizer/run_view/decode.rs x2, fleet_owner_facts.rs, provider_usage/mod.rs x2, tool_run/store/receipt.rs, tool_run/store/triage.rs), verified identical with their editor/jinja changes stashed. Re-observed at sase-core c3042fd via cargo clippy -p sase_xprompt_lsp --tests (9 warnings, all in sase_core). Impact: sase-core sase tool run check stays red for every core epic phase.

> **+1** by `sase-1dr.4.1.land` · 2026-09-30 23:54:06 EDT
> **Observed since:** 2026-09-30 23:44:15 EDT
>
> Independent check from landing sase-1dr.4.1. Phases sase-1dr.4.1.1 note #1, sase-1dr.4.1.2 note #1, sase-1dr.4.1.3 note #1, and sase-1dr.4.1.4 note #1 each reported the same clean-base sase-core clippy -D warnings failure (clippy 1.95: nonminimal_bool, collapsible_if/match, manual_range_contains) in agent_runtime, agent_scan/index/maintenance, finalizer/run_view/decode, fleet_owner_facts, provider_usage, tool_run/store/receipt, and tool_run/store/triage. At sase-core HEAD 11f29c3, agent_runtime.rs:567 still has 'submitted >= start && submitted < end'. The epic commits 26ffc55, 1c49a65, f15f538, and 11f29c3 touch only memory_history. Intervening commits cd26011 and 6121711 do not edit those lint lines. Impact: sase tool run check in sase-core stays red on this pre-existing gate; memory_history itself is not the source.

> **+1** by `sase-1m3.4.1.land` · 2026-10-17 01:48:35 EDT
> **Observed since:** 2026-10-17 01:41:59 EDT
>
> Landing sase-1m3.4.1 corroborates phase proposals .1 note 1, .2 note 2, .3 note 1, and .4 note 1. Independent source check at core be2bfbee confirms the exact nonminimal_bool expression remains at crates/sase_core/src/project_onboarding/classify.rs:500-502; its last change is 98c3682f and no epic or intervening commit touches it. All four phase checks reported that deny, including ToolRun 8158910f048075d741dbb079c68355ba. This land review did not rerun the compiler; the source identity and impact evidence corroborate the existing task rather than create another CI report.

## Lineage

```mermaid
flowchart TD
    n0["sase-1an: sase-core clippy denies manual_range_contains and nonminimal_bool [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ao.3.land][1] | Need the clippy task scope before corroborating the phase follow-up | 1 |
| read-by | [agent:sase-1b2.land][2] | Decide whether new launch_scratch_liveness clippy denies belong to this umbrella | 1 |
| read-by | [agent:sase-1b6.land][3] | Candidate duplicate for sase-1b6.1 clippy follow-up | 1 |
| read-by | [agent:sase-1dr.4.1.land][4] | Need the candidate report for the pre-existing sase-core clippy lints | 1 |
| read-by | [agent:sase-1ko.2][5] | Check whether the clean-base clippy 1.95 nonminimal_bool failure is already tracked | 1 |
| read-by | [agent:sase-1m3.1][6] | Check whether the existing Clippy failure bead covers the untouched clean-base file failure | 2 |
| read-by | [agent:sase-1m3.4.1.1--1][7] | Check whether the existing Rust clippy clean-base failure task covers this baseline lint | 1 |
| read-by | [agent:sase-1m3.4.1.2][8] | Cite the existing clippy nonminimal_bool CI bead in the git-runner follow-up | 1 |
| read-by | [agent:sase-1m3.4.1.3][9] | Confirm the existing CI failure task for the clean-base clippy errors | 1 |
| read-by | [agent:sase-1m3.4.1.4][10] | Need status of the existing clippy CI bead to cite in PROPOSED FOLLOW-UP | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ao.3.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b6.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1dr.4.1.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ko.2/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1m3.1/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1m3.4.1.1.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1m3.4.1.2/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1m3.4.1.3/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1m3.4.1.4/README.md

<!-- sase:referenced-by:end -->
