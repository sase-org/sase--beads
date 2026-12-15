# Bead: sase-147 — Raise the sase-core-rs floor to \>=0.34.63 and admit smoke\_sase\_core\_rs\_tool\_runs to the release-core-floor job

[Bead Pages](../README.md) / sase-147

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-135.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-135.land/README.md) · **Size:** small
**Created:** 2026-09-20 12:17:48 EDT · **Closed:** 2026-09-21 15:04:40 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-10d][1] | Same dependency-floor shape, earlier cohort. sase-10d blocks on cutting a release containing 23f19f0; this one does not, since v0.34.63 already has the tool_run_* bindings. Whichever lands second must re-run tools/ratchet_core_window. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-10d/README.md

<!-- sase:links:end -->

## Description

Epic sase-135 landed 14 `tool_run_*` bindings that `sase` now hard-depends on, but `pyproject.toml` still declares `sase-core-rs>=0.34.48,<0.35.0`. Those bindings first appear in sase-core `44b82c3`, which release `v0.34.63` contains — so unlike the earlier beads of this shape, the containing release already exists; only the declared floor and the CI smoke list lag.

`just check`'s advisory core-floor probe reports this today at master `9a56fc1294`:

\```
[core-floor-probe] stale_actionable: sase-core-rs==0.34.48 is missing 21 capability(s) that exist in a published sase-core release.
[core-floor-probe] tool_run_begin: first appears in sase-core 44b82c3 ...; release v0.34.63 contains it.
\```

(14 of the 21 named capabilities are `tool_run_*`; the rest belong to earlier cohorts.)

Two things remain, in order:

1. Raise the floor to `>=0.34.63` through `tools/ratchet_core_window`. The release workflow already runs this during "Reconcile release metadata" in `.github/workflows/publish.yml`, so this may land on its own at the next sase release — confirm rather than assume.
2. Add `tools/smoke_sase_core_rs_tool_runs` to the release-core-floor smoke list in `.github/workflows/ci.yml` (alongside `smoke_sase_core_rs_telemetry`, `..._at_reference_file_gate`, `..._bead_resolution`, `..._feature_flag_state`, `..._plan_header`, `..._glossary_line_break`). The epic's plan requires the release workflow to run the new smoke once its floor contains the contract, and phase 1 explicitly deferred it because no containing release existed then. The smoke exists and runs today against the local build via `just smoke-tool-runs` (Justfile line 335); only the published-floor job is missing it.

Step 2 must not land before step 1, or the floor smoke will fail against a 0.34.48 wheel that has no `tool_run_*` exports.

This is non-blocking for local and dev gates — the probe is advisory and dev installs build sase-core from the pinned `sase-core-revision.txt` revision — but a PyPI install of sase that resolves `sase-core-rs==0.34.48` pairs the shipped `sase tool` command with a binding that has no ToolRun ledger at all.

Proposed by phase bead sase-135.1 (epic sase-135) as a PROPOSED FOLLOW-UP note, whose stated precondition ("do not add tool_run_* to published-floor REQUIRED_BINDINGS until a containing sase-core release exists") is now satisfied by v0.34.63; filed by the sase-135 land agent on 2026-09-20.

---

\## Bug

- **Location:** `pyproject.toml (sase-core-rs>=0.34.48,<0.35.0) and .github/workflows/ci.yml (release-core-floor smoke list, ~lines 520-525)`

At master 9a56fc1294 run: .venv/bin/python tools/probe_core_floor --advisory --sase-core-dir sase/repos/linked/sase-core (this is the step 'just check' runs after 'SASE validation'). It reports status stale_actionable and names tool_run_begin, tool_run_finish, tool_run_list, tool_run_show, tool_run_reconcile, tool_run_append_event, tool_run_summary, tool_run_store_stats, tool_run_normalize_definition, tool_run_canonicalize_fingerprint, tool_run_unknown_evidence, tool_run_retention_apply, tool_run_retention_preview and tool_run_wire_schema_version as first appearing in 44b82c3 / release v0.34.63.

A PyPI install of sase that resolves the declared floor sase-core-rs==0.34.48 gets a binding with no ToolRun support, so every sase tool list/run/runs/show invocation fails on a missing binding. Local and dev gates are unaffected because they build sase-core from the pinned revision and the probe is advisory.

## Notes

[2026-09-21T19:04:40Z · sase-14n.land] Verified by the sase-14n land agent at master 87c604833. pyproject.toml declares sase-core-rs>=0.34.70,<0.35.0, past the 0.34.63 floor that first ships the 14 tool_run_* bindings. a7dde7dbe adds tools/smoke_sase_core_rs_tool_runs to the release-core-floor smoke list in .github/workflows/ci.yml. The later af6b1f475 only touches tools/probe_core_floor and does not affect that job.

## Lineage

```mermaid
flowchart TD
    n0["sase-147: Raise the sase-core-rs floor to &gt;=0.34.63 and admit smoke_sase_core_rs_tool_runs to the release-core-floor job [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:a8--code][1] | Check whether existing core-floor work covers the unpublished capability gate | 1 |
| read-by | [agent:sase-14n.15.land][2] | Parent epic readiness recheck | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.a8.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md

<!-- sase:referenced-by:end -->
