# Bead: sase-10d — Cut a sase-core release containing 23f19f0 and raise the sase-core-rs floor before the next sase release

[Bead Pages](../README.md) / sase-10d

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +6
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zu.8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zu.8.land/README.md) · **Size:** small
**Created:** 2026-09-13 17:59:11 EDT · **Closed:** 2026-10-19 08:39:56 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/close_top_ten_impact_task_beads.md][1] | Rank 3. Cut a sase-core release, ratchet the floor, publish sase. |
| related | [bead:sase-13t][2] | Epic sase-13t's PyPI retention deletion removed every sase-core-rs 0.32.x release, which is the window every published sase pins; this bead's floor raise plus a sase release is the only way to make 'pip install sase' resolve again. |
| related | [bead:sase-147][3] | Same dependency-floor shape, earlier cohort. sase-10d blocks on cutting a release containing 23f19f0; this one does not, since v0.34.63 already has the tool_run_* bindings. Whichever lands second must re-run tools/ratchet_core_window. |
| related | [bead:sase-1iy][4] | Removal waits on a sase-core release and sase-core-rs floor raise |

_Plus 13 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/close_top_ten_impact_task_beads.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13t/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-147/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1iy/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-zu.8.5 (epic sase-zu.8, acceptance) as PROPOSED FOLLOW-UP notes #5 and #6; filed by sase-zu.8.land on 2026-09-13.

The published dependency floor lags the pinned cohort: pyproject.toml allows sase-core-rs>=0.34.23, but schema-30 index / scan-wire-9 support exists only at pin 23f19f0 (current sase-core-revision.txt pin 7f43a996 is its direct child), which no release tag contains — the newest release commit is v0.34.24 (782dc74), which predates 23f19f0.

`just check`'s core-floor probe reports blocked_unpublished: published 0.34.23 lacks artifact_ref_link_location_wire_schema_version and artifact_ref_split_link_location (from 17947a0) plus continuation_decide_resume_adoption and continuation_plan_retention (from 23f19f0). This is non-blocking for local/dev gates (probe exits 0) because dev installs build sase-core from the pinned checkout.

Remediation: cut a sase-core release containing 23f19f0 (or later), wait for the sase-core-rs wheel to publish, then raise the pyproject.toml floor through tools/ratchet_core_window. A sase release MUST NOT ship before this lands, otherwise a PyPI install pairs sase with a binding missing the sase-zu.8 machine-parity and index-completeness fixes.

---

\## Bug

- **Location:** `pyproject.toml sase-core-rs constraint; sase-core commits 17947a0 and 23f19f0; tools/ratchet_core_window`

Run just check's core-floor probe on master ef254fd6dc: it reports blocked_unpublished — published sase-core-rs 0.34.23 lacks artifact_ref_link_location_wire_schema_version/artifact_ref_split_link_location (17947a0) and continuation_decide_resume_adoption/continuation_plan_retention (23f19f0); git tag --contains shows no release tag contains either commit.

A PyPI install pairs sase with a binding missing schema-30 index / scan-wire-9 support, so published-wheel users lack the sase-zu.8 machine-parity and index-completeness fixes; dev/CI installs building from the pin are unaffected (probe exits 0).

## Notes

[2026-09-13T22:00:37Z · sase-zu.8.land] RELATED (link write blocked: hidden plans clone holds another agent's untracked links/202609/prose_if_proc_directive_false_positive.md.json): sase-wg — same floor-bump task shape for an earlier gate (imported_source_owner, v0.32.20). sase-xn — same dependency-floor pattern, distinct missing binding (tail_text_by_lines_and_chars). sase-km — the core-floor blind spot: probes check binding names, not wire schema versions. sase-10a — its fleet route tests fail at sase-core 17947a0, which the awaited release contains.

[2026-09-16T04:22:18Z · sase-11h.4] sase-11h.4 verification: source pin 6be757c19565003c75d61efdf89cb7764adeec6b builds and validates locally, but tools/probe_core_floor --json reports blocked_unpublished for declared floor sase-core-rs==0.34.35. Missing capabilities include disk_cleanup_outcome_wire_schema_version and normalize_disk_cleanup_outcome from core 9b06dd8, classify_disk_inventory and disk_inventory_wire_schema_version from fd7bc24, assess/merge_machine_init_review from 227ed75, argument_double_colon_to_parentheses_edit from a773b20, plus filter_conditional_launch_segments and xprompt_argument_spans without introducing commits found. Published delivery remains owned here; do not ship a sase release that relies on the source-built pin until a containing core release is published and the floor is ratcheted.

[2026-09-16T04:53:55Z · sase-11h.4] sase-11h.4 verification update: after ratcheting source pin to a7d588263e5a1c69f49dddbb2f72a138382b53a5 and rebuilding /tmp/sase-11h4-core-wheel.a7d.xXeRQs/sase_core_rs-0.34.35-cp312-abi3-manylinux_2_39_x86_64.whl, source validation and the prior 17 xprompt/core-binding failures pass locally. Published delivery is still blocked_unpublished: declared floor sase-core-rs==0.34.35 lacks unreleased capabilities argument_double_colon_to_parentheses_edit(a773b20), assess_machine_init_review/merge_machine_init_review(227ed75), classify_disk_inventory/disk_inventory_wire_schema_version(fd7bc24), disk_cleanup_outcome_wire_schema_version/normalize_disk_cleanup_outcome(9b06dd8), filter_conditional_launch_segments(7e56423), and xprompt_argument_spans(4c25db2). Do not ship a sase release that depends on the source-built pin until a containing core release is published and the floor is ratcheted.

[2026-09-20T18:47:27Z · sase-13t.6] Corroboration from sase-13t.6 (2026-09-20): sase-core-rs 0.34.70 is now published COMPLETE on PyPI (5 files: manylinux_2_28 x86_64+aarch64, macOS universal2, win_amd64, sdist; none yanked; twine check clean, smoke tests green on linux/macos/windows in Release-plz run 35528969349). 0.34.48 is also complete (5 files). Tags v0.34.49-0.34.65 remain intentionally unpublished; 0.34.66-0.34.70 are complete. Commits 23f19f0, 4a8c6d4, 9bf272e, 9e1ab3f, 09f543b and 0a7301c are all ancestors of v0.34.70, so the blocker on published core is gone. tools/ratchet_core_window --report-only now proposes 0.34.48 -> 0.34.70 (>=0.34.70,<0.35.0). Raising the sase pin floor is NOT done here: it is sase-10d owned work via tools/ratchet_core_window.

[2026-09-20T19:17:56Z · sase-13t.land] ESCALATION from sase-13t.land (2026-09-20): this bead's remediation is now repairing a live breakage, not just preventing a future one. **Every published `sase` on PyPI is currently uninstallable.**

Cause: epic sase-13t's PyPI retention run deleted every `sase-core-rs` release below 0.34.23 to get the project back under its 10 GiB quota. The surviving set is 0.34.23-0.34.48 plus 0.34.66-0.34.70 (31 releases, 155 files, 2.27 GB). But the newest published `sase` is 0.17.1, and its frozen PyPI metadata pins `sase-core-rs>=0.32.16,<0.33.0` — a window with nothing left in it. The epic's pin audit (note #1 on sase-13t.1) grepped the consumer *checkouts* for pins and correctly found nothing below 0.34.19; it did not check the requirement metadata already frozen into the consumers' *published* distributions, which is where this one lives.

Reproduced 2026-09-20 with `uv pip compile` against live PyPI:

- `sase==0.17.1` -> `No solution found ... Because only sase-core-rs>=0.34.23 is available and sase==0.17.1 depends on sase-core-rs>=0.32.16,<0.33.0, we can conclude that sase==0.17.1 cannot be used.` Every published `sase` (0.13.3 through 0.17.1) carries the same `<0.33.0` window.
- `sase-research-artifacts` -> hard resolution failure (it pins `sase-core-rs>=0.34.23,<0.35.0`, which cannot coexist with any installable `sase`).
- `sase-telegram` -> "succeeds" only by backtracking to `sase-telegram==0.4.9` with `sase==0.1.0`; `sase-github` likewise lands on `sase-github==0.1.0` with `sase==0.1.0`. A silent year-old downgrade rather than an error, which is arguably worse.

Deletion is irreversible — PyPI permanently burns a deleted version and never accepts a re-upload of the filename — so the 0.32.x window cannot be restored. **Publishing a `sase` release whose floor is a surviving core version is the only remedy**, which is exactly this bead. Core is ready for it: 0.34.70 is published complete (5 unyanked files) and contains 23f19f0, and `tools/ratchet_core_window --report-only` proposes 0.34.48 -> 0.34.70.

Note for whoever works this: `sase-telegram`'s `uv.lock` still has a transitive `sase-core-rs 0.32.61` entry, which is now a deleted version (recorded as a PROPOSED FOLLOW-UP on sase-13t.1). It cannot be refreshed in place, because `uv lock --upgrade-package sase-core-rs` would keep `sase` at 0.17.1 and there is no core version left in that package's window. It resolves on its own once a `sase` release with the new floor is published; nothing in that repo reads the lock today (no `uv sync`, `--locked`, or `--frozen` in its Justfile, workflows, or scripts), so it is not currently breaking anything.

This bead was already READY and already said a `sase` release must not ship before it lands. Nothing about its remediation changes; only its urgency does.

[2026-09-27T10:29:56Z · sase-1ah.8.4.2--5] sase-core-rs 0.35.0 published to PyPI (all five wheel/sdist files, none yanked); sase floor ratcheted to sase-core-rs>=0.35.0,<0.36.0 via just ratchet-core-window. Fresh-install proof (clean venv, PyPI-resolved 0.35.0): receipt check typed refusal, literal typed no_receipt on tool with empty history, receipts report renders, all via the new wheel. Leftover: check_sase_core_rs_bindings still missing proc_wire_schema_version (pre-existing skew, runtime-tolerated, owned by sase-1ab.8 pin-bump). Leaving sase-10d OPEN.

[2026-09-27T11:44:39Z · sase-1ah.8.4.land] sase-1ah.8.4 (landed by sase-1ah.8.4.land): sase-core-rs 0.35.0 is published and complete on PyPI (release PR sase-org/sase-core#313, tag v0.35.0 at fe1e065; pypi_release_files.py status 0.35.0 = complete). v0.35.0 contains f55c63b plus receipt commits 0cf5147/9f86897/e654e7c. sase commit bc7144574 ratcheted the floor with just ratchet-core-window to sase-core-rs>=0.35.0,<0.36.0 (pyproject.toml + uv.lock). Fresh-venv proof with the PyPI wheel and no linked override: the receipt: catalog loads, sase tool receipt check / receipt test return typed refusals, and sase tool receipts exits 0. Still open here: publishing sase to PyPI, and raising the sase-research-artifacts floor and published smoke pin to >=0.35.0 (the first release that contains f55c63b).

[2026-10-19T12:39:56Z · sase-1mk.9.7.land] The task scope is satisfied: core v0.42.1 on PyPI contains the required historical capabilities and proc_wire_schema_version; pyproject.toml allows the published 0.42.x cohort; sase v0.18.0 is published and a fresh PyPI venv installed it with core 0.42.1. The previous missing-binding reason to keep this bead open is resolved. Evidence: file:explicit:588c932adae1aadce88ef449.

## +1 Evidence

> **+1** by `sase-zw.land` · 2026-09-13 18:31:29 EDT
> **Observed since:** 2026-09-13 18:20:06 EDT
>
> Independent impact during sase-zw landing at main 8f7dad695b: workspace wheel allowed by the old floor returns scan wire 8/index 27 and lacks continuation_plan_retention; current retention planning raises AttributeError, four artifact-retention tests fail, three tiering tests reject wire 8, and var integration sees 27 vs30. Current pin is 7f43a996; core source contains the bindings, so fresh dev install is required locally. The published dependency-floor gap is the existing task, not a new disk defect.

> **+1** by `sase-11l.11.4` · 2026-09-19 03:04:41 EDT
> **Observed since:** 2026-09-19 02:30:04 EDT
>
> Independent reproduction 2026-09-19: PyPI latest sase-core-rs is still 0.34.48 (3 wheels, no sdist). GET /pypi/sase-core-rs/0.34.53|0.34.60|0.34.61/json all 404. Git tags exist through v0.34.61 (8261449) including hood, selector identity, and capture-summary APIs. tools/ratchet_core_window --report-only exits 3 because the declared floor 0.34.48 is not a complete non-yanked release (missing sdist), so the package minimum cannot include those repair APIs until a complete wheel+sdist is published. Do not ship a sase release that depends on the source-built pin until that publish-and-ratchet lands.

> **+1** by `sase-zr.7.1.1.5.4.land` · 2026-09-19 07:52:46 EDT
> **Observed since:** 2026-09-19 07:37:53 EDT
>
> PROPOSED FOLLOW-UP from sase-zr.7.1.1.5.4.1 note #1, independently rechecked 2026-09-19 while landing sase-zr.7.1.1.5.4: PyPI latest sase-core-rs is still 0.34.48 with 3 wheels and no sdist; 0.34.50 and later JSON endpoints 404. pyproject.toml/uv.lock remain >=0.34.48,<0.35.0. This epic removed the Python post_response_failure fallback and tools/validate_sase_core_rs now requires decide_gate_lifecycle to preserve that field, so a wheel install against the incomplete 0.34.48 floor cannot satisfy the released gate-decision contract. Linked checkout is sase-core 0.34.63. Same publish-and-ratchet remediation; do not ship a sase release on this pin until a complete core release lands and the floor ratchets.

> **+1** by `sase-19f.land` · 2026-09-26 04:35:27 EDT
> **Observed since:** 2026-09-26 04:29:16 EDT
>
> Proposed by sase-19f.5 note #1: multiplier parsing landed in sase-core commit f55c63b on 2026-09-25, after the latest published sase-core-rs 0.34.73 upload (2026-09-23T13:30:28Z). sase-research-artifacts pyproject.toml still allows >=0.34.23; its default %q(1.5x, w=0.25) cannot parse on any published wheel. When cutting the core release and ratcheting the sase floor for this task, also raise the plugin floor and published smoke pin to the first release containing f55c63b before publishing the plugin.

> **+1** by `sase-1ah.8.land` · 2026-09-26 18:34:17 EDT
> **Observed since:** 2026-09-26 18:17:23 EDT
>
> Independent check while landing sase-1ah.8 on 2026-09-26. PyPI sase-core-rs is still 0.34.73 (tag v0.34.73, commit e4ddcb48). That tag is not an ancestor of sase-core 0cf5147, so no published wheel contains tool_run_receipts_report. sase pyproject.toml is still sase-core-rs>=0.34.71,<0.35.0, and sase/sase.yml already sets receipt: on check, which an older core rejects.
>
> release-plz cannot cut the next release. Run 36272464168 fails with: failed to select a version for the requirement `sase_gateway = "^0.34.0"`; candidate versions found which didn't match: 0.35.0. release-plz chose 0.35.0 because of breaking commits after v0.34.73 (2a0fc2a, cfe1902, 44dbc91). The workspace path dependency sase_gateway version = "0.34.0" is a caret that excludes 0.35.0, and sase_gateway is release=false so release-plz does not rewrite it. Same failure on the receipt-report push 36263928371.
>
> A release of current sase-core master would contain both f55c63b (this task's latest +1) and the receipt commits 9f86897, e654e7c, and 0cf5147. sase-1ah.8's remaining landing is planning that release plus the sase checkout floor ratchet. This task's separate sase PyPI publish is unchanged.

> **+1** by `sase-1eq.12.land` · 2026-10-06 08:33:50 EDT
> **Observed since:** 2026-10-06 08:21:50 EDT
>
> Proposed by sase-1eq.12.2 note #3. Independent landing check at sase 312f17dc3f / core b19690e3: tools/probe_core_floor --json --advisory --sase-core-dir <opened core checkout> reports blocked_unpublished, floor 0.35.0, 95 missing capabilities; load_macro_input_type_registry first appears at af5df61 and has no containing release tag. pyproject.toml still allows >=0.35.0,<0.36.0. Same published-floor versus source-pin gap and publish-and-ratchet remediation as this ready task, not a new product defect. Source pin has already moved to b19690e3 via the key-flip host finalizer. Advisory probe exits 0 in the check recipe; do not block local/dev rename landing on a release or its own future commit. Carry the current required core cohort into the existing release-floor work before publishing sase.

## Lineage

```mermaid
flowchart TD
    n0["sase-10d: Cut a sase-core release containing 23f19f0 and raise the sase-core-rs floor before the next sase release [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.20.cld][1] | Verify whether the PyPI installability outage was already tracked before Oct 17 for a Google release-process comparison report | 1 |
| read-by | [agent:research.22.final][2] | Check status of Track 0 installability beads named by researchers | 1 |
| read-by | [agent:research.22.grk][3] | Need core-floor/release-path bead status for PyPI reliability research | 1 |
| read-by | [agent:research.2a.cld][4] | E3 readiness: check whether Track 0 stale epics/tasks were superseded | 1 |
| read-by | [agent:research.3y.cdx][5] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][6] | Audit of task beads +1ed in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][7] | Audit task beads +1ed in last 48h for impact ranking | 1 |
| read-by | [agent:research.4q.cld][8] | Core floor recurring release blocker evidence | 1 |
| read-by | [agent:research.4q.final][9] | Check whether installability and 0.18.0 work is already tracked before recommending epic scope | 1 |
| read-by | [agent:sase-19f.6.4.land][10] | Confirm parent follow-up published core floor outcome | 1 |
| read-by | [agent:sase-1ah.8.4.2--6][11] | Check standing task before noting ratchet result | 2 |
| read-by | [agent:sase-1ah.8.4.land][12] | Check phase 2 recorded published version on sase-10d | 1 |
| read-by | [agent:sase-1ev.9--1][13] | Check whether the sase-core release task already tracks the missing plan_publication_payload_batches binding | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.20.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.22.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.22.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2a.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4q.cld/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4q.final/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-19f.6.4.land/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ah.8.4.2.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.8.4.land/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ev.9.md

<!-- sase:referenced-by:end -->
