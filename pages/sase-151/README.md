# Bead: sase-151 — test\_selected\_gate\_shell\_output\_png\_snapshot fails: gate output lines never render

[Bead Pages](../README.md) / sase-151

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.1c` · **Size:** large
**Created:** 2026-09-21 02:28:01 EDT · **Closed:** 2026-10-26 13:51:50 EDT

## Description

Visual snapshot test tests/ace/tui/visual/test_ace_png_snapshots_agents_family_panel_gate.py::test_selected_gate_shell_output_png_snapshot fails at assert_page_svg_contains(page, 'gate output line 01') after scrolling #agent-prompt-scroll to y=16 and visual idle. The settling gate shell ('Run deployment preview' renders; its long output with 'gate output line 01'/'truncated' never appears in the exported SVG). Found while implementing the approved Agents-tilde-neighbor removal plan (202609/remove_agents_tilde_neighbor_keymap.md); the failure blocks full just fix-tui-screenshots runs because the maintenance runner refuses all golden writes when the child pytest exits nonzero.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_family_panel_gate.py::test_selected_gate_shell_output_png_snapshot`

Fails 3/3 on the working tree AND 1/1 on a pristine stash of the same master commit 42acc2979 (verified via git stash baseline), so it is independent of the neighbor-removal changes. Two sibling failures in the same full run (waiting zoom modal timeout, context lanes drift) passed on targeted rerun, but this node fails standalone (.venv/bin/python -m pytest -m visual, 8s call, direct assertion failure, not a timeout).

## Notes

[2026-09-23T01:26:43Z · sase-169.land] OBSERVATION: test_selected_gate_shell_output_png_snapshot passed at master 4be75a3d4. Evidence from sase-169.land at master 4be75a3d4 (workspace sase_16): targeted 'just fix-tui-screenshots --check' over the family_panel_gate, retry_e2e, axe, axe_descriptions, axe_layout, axe_runs, help_panel, launch_context_bar, and link_rail visual files was check clean (46 passed; created=0 updated=0 unchanged=45; run a328c3a1b342458abcb240ee525d363a). The sase-169.5 full update run 6b13b4b5b89a4e01ad1b6cebaa6adffd also recorded skipped=[] with no test_failed node. Re-verify under load before closing.

[2026-09-27T10:34:23Z · sase-1ab.9] Renamed identifiers (epic sase-1ab): gate output PNG goldens now render GATE TURN kind headers under SESSION TURNS; "gate shell" wording is stale.

[2026-09-27T11:20:44Z · sase-1ab.9--1] sase-1ab.9 audit-deploy rename note: "gate shell" reads "gate turn" in current source (TUI headers GATE TURN, SESSION TURNS); tests/gate_shell/ is retired, gate tests now live under tests/gate_turn/ (e.g. test_model_turn.py). This snapshot node name is pre-rename.

[2026-10-26T17:51:50Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The node was renamed by the sase-1ab gate-shell to gate-turn rename and is now test_ace_png_snapshots_agents_agent_session_panel_gate.py::test_selected_gate_turn_output_png_snapshot. It passes on HEAD with the same 'gate output line 01' assertion and PNG compare (TZ=UTC -m visual, 1 passed), and the full visual check was clean on 2026-10-24.

## +1 Evidence

> **+1** by `sase-11y.10.1.7.land` · 2026-09-21 05:48:26 EDT
> **Observed since:** 2026-09-21 05:41:28 EDT
>
> Independent reproduction from epic sase-11y.10.1.7 phase sase-11y.10.1.7.6 (docs-surfaces; PROPOSED FOLLOW-UP note #1, 2026-09-21T09:26Z): test_selected_gate_shell_output_png_snapshot failed on a clean tree during a full just fix-tui-screenshots run (972 pass, 0 goldens changed, this node the lone failure; gate output scroll assertion). Master at the time was 2328b07ab, i.e. after 42acc2979, so the failure persists across the service-host-sunset commits and is unrelated to them. Routed here by the sase-11y.10.1.7 land agent.

> **+1** by `sase-14n.land` · 2026-09-21 14:33:31 EDT
> **Observed since:** 2026-09-21 13:33:31 EDT
>
> Independent reproduction plus a bisect by the sase-14n land agent on athena (2026-09-21). The node is the only failure in a full just test-visual at master 87c604833 (969 passed, 1 failed), and it also fails in a targeted just test-visual of the file. git bisect run between ec7dbbfdf (good) and 87c604833 (bad), running the single node with -m '' in a detached worktree, names 4255afbb0 'fix(usage): count built-in size-alias pools as provider references' as the first bad commit. Every later probe also fails, including 13467a570, which pins usage-refresh fallback and proc observer off in the PNG harness and so did not cure this node. Likely lead: 4255afbb0 makes Muse usage-eligible, so a host-dependent usage-refresh surface changes the Agents layout and the fixed scroll_to(y=16) no longer lands on the gate output. This is unrelated to epic sase-14n.

> **+1** by `sase-14y.land` · 2026-09-21 19:51:09 EDT
> **Observed since:** 2026-09-21 19:45:25 EDT
>
> Proposed by sase-14y.2 (notes #1 and #7, 2026-09-21): gate-scroll assertion 'gate output line 01' failed identically on the pristine tree; the takeover agent could not bank this golden after a full fix-tui-screenshots run plus 2 solo retries at master ~dd1d49bf5. Routed by sase-14y land agent.

> **+1** by `1h.f0.f0.f0.w2--1` · 2026-09-22 11:40:45 EDT
> **Observed since:** 2026-09-22 10:46:56 EDT
>
> Independent reproduction 2026-09-22 on master 1404010b1 while implementing the approved Agents status row polish plan (202609/agents_status_row_polish.md): node fails standalone (1/1 targeted) and in full runs (6 failed incl. this node), and fails identically with all tracked polish changes stashed, so it is independent of the status-row work. Viewport probe shows the output section's lines render blank in exported SVG while 'truncated' marker paints; prompt.content text contains all 23 lines. Blocks full just fix-tui-screenshots (runner refuses all golden writes on nonzero child exit).

## Lineage

```mermaid
flowchart TD
    n0["sase-151: test_selected_gate_shell_output_png_snapshot fails: gate output lines never render [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1h.f0.f0.f0.w2--1][1] | Need the candidate gate-shell visual failure report before corroborating | 1 |
| read-by | [agent:sase-1ab.9--1][2] | audit-deploy: need bead body to note renamed turn identifiers | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1h.f0.f0.f0.w2.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.9.md

<!-- sase:referenced-by:end -->
