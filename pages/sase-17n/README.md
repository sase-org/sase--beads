# Bead: sase-17n — sase-core flake: tool\_run store private\_argv\_is\_not\_serialized\_on\_queries fails once under full parallel lane, passes alone

[Bead Pages](../README.md) / sase-17n

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17m.2.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.2.1.land/README.md) · **Size:** large
**Created:** 2026-09-24 02:45:38 EDT · **Closed:** 2026-10-26 13:58:10 EDT

## Description

Proposed by epic phase sase-17m.2.1.2 (sase-core additive agent-session rename, scan-runtime) as a "flake watch" PROPOSED FOLLOW-UP; filed by the sase-17m.2.1 land agent. Not caused by sase-17m.2.1: that phase touched no tool_run files.

Observation: `tool_run::store::tests::private_argv_is_not_serialized_on_queries` (crates/sase_core/src/tool_run/store/tests.rs:1051) failed once under the full parallel test lane of `sase tool run check` in sase-core (tree at the scan-runtime phase, ~ef82848) and passed when run alone on the same tree. Fail rate: 1 of 1 full-lane runs observed by that phase, 0 failures in isolation. The failure output was not retained, so the root cause is unknown; next reporter should capture the assertion text.

---

\## Flake report

- **Test:** `crates/sase_core/src/tool_run/store/tests.rs::private_argv_is_not_serialized_on_queries`
- **Repro:** `cd sase-core && sase tool run check`

Proposed by epic phase sase-17m.2.1.2 (sase-core additive agent-session rename, scan-runtime) as a "flake watch" PROPOSED FOLLOW-UP; filed by the sase-17m.2.1 land agent. Not caused by sase-17m.2.1: that phase touched no tool_run files.

Observation: `tool_run::store::tests::private_argv_is_not_serialized_on_queries` (crates/sase_core/src/tool_run/store/tests.rs:1051) failed once under the full parallel test lane of `sase tool run check` in sase-core (tree at the scan-runtime phase, ~ef82848) and passed when run alone on the same tree. Fail rate: 1 of 1 full-lane runs observed by that phase, 0 failures in isolation. The failure output was not retained, so the root cause is unknown; next reporter should capture the assertion text.

## Notes

[2026-10-26T17:58:10Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. sase-core 0834d844 (10-18, after last +1 10-13) replaced the 'abc' private-argv sentinel with 'hunter2-private-token' so random hex run IDs cannot contain it (the captured `assert !encoded.contains("abc")` failure).

## +1 Evidence

> **+1** by `sase-196.land` · 2026-09-25 12:02:34 EDT
> **Observed since:** 2026-09-25 11:49:54 EDT
>
> PROPOSED FOLLOW-UP from phase sase-196.3 note #1: its sase-core check independently hit tool_run::store::tests::private_argv_is_not_serialized_on_queries only in the full lane, while the same test passed alone with and without phase changes. Phase touched continuation seal code, not tool_run. This corroborates the existing load flake; it is not remaining sase-196 work.

> **+1** by `sase-1h8.13.1.9.land` · 2026-10-09 03:49:53 EDT
> **Observed since:** 2026-10-09 03:02:09 EDT
>
> PROPOSED FOLLOW-UP from phase sase-1h8.13.1.9.3 (note #2), triaged by the sase-1h8.13.1.9 land agent: during the view-commit phase (2026-10-09, sase-core tree at 3cb24b04's parent plus the phase diff), tool_run::store::tests::private_argv_is_not_serialized_on_queries failed once under the full parallel sase tool run check lane in sase-core (4728 passed, 1 failed) and passed when rerun alone on the same tree. The phase touched only crates/sase_core/src/bead/mutation, no tool_run files. The land agent's sase-core check at 2d009388 (run bdda1b99a55dad64036bb4e389e3817a) was green, so the fail rate stays intermittent under load.

> **+1** by `sase-1kk.land` · 2026-10-13 18:38:01 EDT
> **Observed since:** 2026-10-13 18:27:03 EDT
>
> Epic sase-1kk land triage: phase sase-1kk.3 (sase-core agent_scan readers, note #1) hit tool_run::store::tests::private_argv_is_not_serialized_on_queries under the full parallel lane (assert !encoded.contains("abc")), passed rerun alone; that phase touched only agent_scan index readers, not tool_run.

## Lineage

```mermaid
flowchart TD
    n0["sase-17n: sase-core flake: tool_run store private_argv_is_not_serialized_on_queries fails once under full parallel lane, passes alone [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2g.final.f0][1] | Flake corroboration counts and 17m rename epic state for P1 sequencing | 4 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2g.final.f0/README.md

<!-- sase:referenced-by:end -->
