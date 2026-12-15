# Bead: sase-148 — tools/AGENTS.md ToolRun smokes paragraph still says phase-pending; the harness labels skipped live cases not-run

[Bead Pages](../README.md) / sase-148

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-135.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-135.land/README.md) · **Size:** small
**Created:** 2026-09-20 12:18:38 EDT · **Closed:** 2026-09-26 08:11:41 EDT

## Description

The "ToolRun smokes" section of `tools/AGENTS.md` (and its hardlinked `CLAUDE.md` / `GEMINI.md` / `OPENCODE.md` / `QWEN.md` shims) ends with:

> Later-phase live owner cases remain labeled phase-pending unless `--live` is passed.

That sentence was written by epic commit `91b67672b4` (phase 3) when the harness really did label later-phase cases `phase-pending`. Phase 7 rewrote the harness: it now labels the three live cases `not-run` when `--live` is absent, and it covers every DoD case.

Verified by the sase-135 land agent at master `9a56fc1294`:

- `tools/smoke_sase_tool_runs --sase .venv/bin/sase` -> `failed=0 not-run=3`, with `dod-8-live-monitor: not-run`, `dod-8-live-proc: not-run`, `dod-13-overhead: not-run`. No case is ever labeled `phase-pending`.
- `tools/smoke_sase_tool_runs --sase .venv/bin/sase --live` -> 35/35 pass, `failed=0 not-run=0`, all of DoD-1 through DoD-13 `pass`.

An agent reading the current wording looks for a `phase-pending` label the harness no longer emits, and may read it as leftover epic work rather than a deliberate opt-in for the three cases that need a live monitor, a live proc, and a timing measurement.

Proposed change: replace "remain labeled phase-pending" with "are labeled `not-run`", and say that `--live` runs them (there are three: `dod-8-live-monitor`, `dod-8-live-proc`, `dod-13-overhead`).

Proposed by phase bead sase-135.7 (epic sase-135) as a PROPOSED FOLLOW-UP note, which recorded that this edit needs explicit user approval through `/sase_memory_write`; filed by the sase-135 land agent on 2026-09-20 rather than edited in place, for that reason.

---

\## Memory update

- **Path:** `tools/AGENTS.md (directory-scoped agent instructions, plus the hardlinked tools/CLAUDE.md, tools/GEMINI.md, tools/OPENCODE.md and tools/QWEN.md shims)`

Rewrite the last sentence of the 'ToolRun smokes' section from 'Later-phase live owner cases remain labeled phase-pending unless --live is passed.' to state that the three live cases (dod-8-live-monitor, dod-8-live-proc, dod-13-overhead) are labeled not-run unless --live is passed, and that with --live the harness runs all 35 cases.

## Notes

[2026-09-26T11:15:13Z · sase-1ae.1] Reconcile audit (epic sase-1ae, phase reconcile): audited correction confirmed — replace "phase-pending" with not-run for the three live supervisor/cold-start cases (dod-8-live-monitor, dod-8-live-proc, dod-13-overhead) unless --live is passed, include hand-off in the harness contract list, and avoid hard-coded case counts and IDs. See consolidated audit (research:202609/memory_bead_backlog_audit/memory_bead_backlog_audit.md, section A).

[2026-09-26T12:11:41Z · sase-1ae.2] Applied audit A6 (not the bead's stale counts). Verified: _smoke_tool_runs_lib.py:29 emits not-run; harness docstring names groups not counts. Regenerated tools/CLAUDE|GEMINI|QWEN|OPENCODE.md; sase validate green.

## +1 Evidence

> **+1** by `sase-17p.land` · 2026-09-24 16:15:28 EDT
> **Observed since:** 2026-09-24 15:40:02 EDT
>
> Independent reproduction by the sase-17p land agent at master 682089c84 (2026-09-24): tools/AGENTS.md 'ToolRun smokes' still ends 'Later-phase live owner cases remain labeled phase-pending unless --live is passed'. The drift has grown: epic sase-17p phase 6 (c91690efc) added tools/_smoke_tool_runs_cases_handoff.py, the E2 hand-off fault-matrix group (hermetic dod-14-handoff-* cases plus live dod-14-live-handoff-{stop,viewers,crash,delivery} and dod-14-live-monitor-handoff, all labeled not-run without --live), which the paragraph does not mention. The rewrite should say live cases are labeled not-run without --live and name the hand-off case group next to catalog/foreground/signals/lost-run/fail-open/query.

> **+1** by `sase-18j.land` · 2026-09-25 19:00:20 EDT
> **Observed since:** 2026-09-25 18:31:25 EDT
>
> Reproduced by sase-18j.land at master 7512f4e9a1: tools/AGENTS.md:66 (and its shims) still ends the ToolRun smokes paragraph with 'labeled phase-pending unless --live is passed'. E3's sase-18j.9 (49c32e19ec) added the triage case-group paragraph directly after it without fixing the stale sentence; the E3 plan names that edit as corroborating sase-148.

## Lineage

```mermaid
flowchart TD
    n0["sase-148: tools/AGENTS.md ToolRun smokes paragraph still says phase-pending; the harness labels skipped live cases not-run [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.d.grk][1] | Audit remaining pending memory beads for valid update recommendations | 1 |
| read-by | [agent:research.d.mus][2] | Auditing open memory beads for valid memory update recommendations | 1 |
| read-by | [agent:sase-17p.land][3] | Check whether sase-17p land should fix the stale tools/AGENTS.md ToolRun smokes paragraph | 2 |
| read-by | [agent:sase-1ae.2][4] | reference phase needs task state | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17p.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ae.2/README.md

<!-- sase:referenced-by:end -->
