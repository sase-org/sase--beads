# Bead: sase-dc — Stabilize retry E2E PNG snapshots under full-suite contention

[Bead Pages](../README.md) / sase-dc

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +3 · **↺ Reopened:** ↺2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-cz.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-cz.land/README.md)
**Created:** 2026-08-01 09:21:44 EDT · **Closed:** 2026-08-17 05:45:59 EDT

## Previously Closed

> ↺ Closed 2026-08-14T14:45:20Z · canceled
>
> Not among the flakes currently blocking the check-full gate; closing stale flake reports in favor of live ones.
>
> Reopened 2026-08-14T17:05:06Z by a +1 from @sase-lz.land

> ↺ Closed 2026-08-01T13:29:03Z · canceled
>
> Let's let this flake slide for now.
>
> Reopened 2026-08-13T15:10:05Z by a +1 from @sase-kv.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ny][1] | owns the four tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py nodes from the same run. Worth reading: sase-dc's description says those four PASS in the dedicated just test-visual lane and fail only under full-suite conten... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ny/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-cz.5 while landing epic sase-cz. On master dd862b767, the four tests in tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py all pass through the dedicated just test-visual lane, but a four-worker full just check fails test_real_fakey_retry_countdown_png_snapshot, test_real_loader_plan_family_retry_countdown_png_snapshot, and test_real_fakey_running_fallback_png_snapshot after the rest of the suite has exercised shared TUI/renderer state (25,158 tests passed). Reproduce under full-suite contention, inspect .pytest_cache/sase-visual actual/expected/diff/source artifacts, and stabilize fixture convergence or shared-state isolation without accepting flaky goldens.

## Notes

[2026-08-14T14:45:20Z · 013] Triage sweep 2026-08-14 (master 443566f7d, workspace sase_13). Ran 'tools/selection_health --fail-on-new-flake' against the durable store (901 scoped + 922 full-lane records, 30-day retention). It names exactly 12 reproducible flakes exceeding tests/reproducible_flake_baseline.txt, and none of these beads' nodes are among them: not test_agents_slow_tool_calls_fold_levels_png_snapshots (sase-cx), not the four test_ace_png_snapshots_agents_retry_e2e.py nodes (sase-dc), and not the three tests/monitor/test_monitor_supervise.py rows (sase-lk, whose nodes still exist and still collect). sase-cx and sase-dc were single unreproduced full-suite observations from 2026-07-31/08-01. The live gate debt is tracked by sase-jq (5 of the 12 nodes) and sase-lc (the dirty-workspace mechanism). Refile with a +1 carrying a fresh failing record if any of these resurfaces.

[2026-08-17T09:45:59Z · sase-ns.6.6.land--1] CLOSED AS SUPERSEDED BY sase-ny (triage sweep 2026-08-17, workspace sase_12, clean master cf7eeee03 after a from-scratch 'just install').

This bead's premise was that the four tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py nodes PASS in the dedicated 'just test-visual' lane and fail only under full-suite contention, so the fix was framed as fixture convergence or shared-state isolation. That is no longer true, and it was measured rather than inferred:

  .venv/bin/pytest -q -n 0 -m visual <artifacts_split, help_panel, models_panel_navigation, agents_retry_e2e>
  -> 11 failed, 12 passed in 57.56s

Serial (-n 0), dedicated visual lane, nothing else running: all four nodes failed. A deterministic serial failure is the opposite of the contention-only shape this bead exists to chase, so there is no contention defect here to fix.

What they actually are: stale goldens. Material diffs are 0.3235% and 4.5214% of pixels, far above the alpha-aware distance-8 material threshold and shaped like changed chrome/text, not the scattered sub-pixel anti-aliasing that would put them in the retired sase-dl renderer-variance class. That is the identical signature as the seven nodes sase-ny already owns, measured in the same run.

DISPOSITION: sase-ny has been widened to 11 nodes and carries the full evidence, the material-diff numbers, and the same do-not-rebaseline-broadly constraints (closed sase-lo). Do not reopen this bead with a +1 for a golden diff on these nodes; that evidence belongs on sase-ny. Reopen only if a node here is ever shown green in a serial visual run and red under contention, which is the claim this close retires.

## +1 Evidence

> **+1** by `sase-kv.land` · 2026-08-13 11:10:05 EDT
> **Observed since:** 2026-08-13 11:10:05 EDT
>
> ESCALATION, reproduced on a tree that already contains this bead's 2026-08-01 close. Reported by the land agent for epic sase-kv (proposed by phase bead sase-kv.5 at 2026-08-13T14:26:25Z).
>
> This bead was canceled with 'Let's let this flake slide for now' on the premise -- stated in its own description -- that 'the four tests ... all pass through the dedicated just test-visual lane' and fail only under four-worker full-suite contention. That premise no longer holds.
>
> MEASUREMENT 2026-08-13, sase master 7e4ac6d7c, workspace sase_10, DEDICATED lane only:
>   just test-visual tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py
>   run 1 -> 3 failed, 1 passed in 18.31s
>   run 2 -> 3 failed, 1 passed
> No contention, no full suite, no other tests in the process. It fails standalone, twice.
>
> The failing set has also shifted since this bead was written:
>   now failing: test_real_fakey_retry_countdown, test_real_fakey_running_fallback, test_real_fakey_completed_retry_chain
>   then failing: test_real_fakey_retry_countdown, test_real_fakey_running_fallback, test_real_loader_plan_family_retry_countdown
> test_real_loader_plan_family_retry_countdown now passes; test_real_fakey_completed_retry_chain has taken its place.
>
> WHY --sase-update-visual-snapshots CANNOT FIX THIS (the key new datum): the diff is large but not byte-stable across identical runs. .pytest_cache/sase-visual summary.txt for agents_retry_e2e_completed_chain_120x40 reported changed_pixels 62754 (material_diff_ratio 0.041271) on run 1 and 62862 (0.041290) on run 2, same 1482x1026 frame. Re-goldening records one sample of a moving target. That is consistent with phase sase-kv.5's report that these three still failed AFTER a full --sase-update-visual-snapshots refresh.
>
> WHERE THE DIFF IS: entirely inside the agent-detail pane, not the agent tree or any tab strip. diff.png localizes it to the AGENT PROMPT body -- the retry continuation preamble from src/sase/llm_provider/retry_config.py:93 ('Your previous attempt hit a model context limit or transient provider failure...') rendered above the fixture prompt 'Exercise the retry pipeline.' (tests/fakey/harness.py:364) -- plus one short numeric field near the top of that pane. The text re-wraps between runs, which is what produces the ~4% pixel delta.
>
> NOT CAUSED BY EPIC sase-kv, checked three ways: (1) commit 7e4ac6d7c refreshed 213 PNG goldens and none of them are retry/fakey goldens -- these five were last touched by 81e7b02d6 on 2026-08-10, before the epic; (2) the epic changed only the Artifacts sub-tab strip, and text extracted from actual.svg confirms these frames render the Agents pane with Artifacts as an unopened top-level tab, so the new sub-tab icons never draw; (3) PanelTabStrip's new behavior is inert without a non-empty icon or reflow_to_fit=True, neither of which this pane passes.
>
> RELATED: sase-ct is the retired ACE-TUI-flake umbrella and was deliberately not +1'd. Its close-out policy routes contention flakes to narrow new beads, but this is not a contention flake -- the dedicated lane is red on its own, which is the specific condition this bead was created to protect and which has now regressed. Its guidance to re-measure with just test-visual-contention still applies to whoever picks this up.

> **+1** by `sase-lz.land` · 2026-08-14 13:05:06 EDT
> **Observed since:** 2026-08-14 13:05:06 EDT
>
> Reproduced after the 2026-08-14T14:45:20Z close while landing unrelated Models-panel selector work at HEAD afcad43f: [setup] Note: the sase-core checkout is ahead of the published sase-core-rs window in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published window at release time, so no action is needed here.
>
> ┌───────────────────────────────────────────────────────┐
> │                RUNNING: just test-visual              │
> └───────────────────────────────────────────────────────┘
>
> ---------- Running visual pytest subset... ----------
> ============================= test session starts ==============================
> platform linux -- Python 3.14.3, pytest-9.1.1, pluggy-1.6.0
> rootdir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10
> configfile: pyproject.toml
> testpaths: tests
> plugins: cov-7.1.0, asyncio-1.4.0, inline-snapshot-0.35.4, xdist-3.8.0, hypothesis-6.165.3, mock-3.15.1
> asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
> created: 14/14 workers
> 14 workers [674 items]
>
> ........................................................................ [ 10%]
> ........................................................................ [ 21%]
> ........................................................................ [ 32%]
> ........................................................................ [ 42%]
> ........................................................................ [ 53%]
> ........................................................................ [ 64%]
> ........................................................................ [ 74%]
> ........................................................................ [ 85%]
> .......................F................................................ [ 96%]
> ..........................                                               [100%]
>
> ═══════════════════════════════ inline-snapshot ════════════════════════════════
> INFO: inline-snapshot was disabled because you used xdist. This means that tests
> with snapshots will continue to run, but snapshot(x) will only return x and 
> inline-snapshot will not be able to fix snapshots or generate reports.
>
>
> =================================== FAILURES ===================================
> ________________ test_real_fakey_running_fallback_png_snapshot _________________
> [gw1] linux -- Python 3.14.3 /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.venv/bin/python
>
> ace_png_visual = AcePngSnapshotFixture(snapshot_root=PosixPath('/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ac...ts_retry_e2e.py', test_line=165, repo_root=PosixPath('/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10'))
> tmp_path = PosixPath('/var/tmp/sase-02a72d87/pytest-of-bryan/pytest-53/popen-gw1/test_real_fakey_running_fallba0')
> monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7fdcaac7fb60>
>
>     async def test_real_fakey_running_fallback_png_snapshot(
>         ace_png_visual: AcePngSnapshotFixture,
>         tmp_path: Path,
>         monkeypatch: pytest.MonkeyPatch,
>     ) -> None:
>         harness = FakeyRetryHarness(
>             tmp_path,
>             monkeypatch,
>             max_retries=1,
>             wait_times=[0],
>             fallback_model="fakey-small",
>             expose_to_agent_loader=True,
>             artifacts_timestamp="20260706115900",
>             is_home_mode=True,
>         )
>         harness.seed_running_agent(started_at=datetime(2026, 7, 6, 11, 59, 0))
>         fallback = harness.barrier("fallback")
>         harness.use_scenario(
>             monkeypatch,
>             [
>                 retryable_failure("primary unavailable"),
>                 retryable_failure("primary still unavailable"),
>                 {
>                     **successful_attempt("fallback recovered"),
>                     "steps": fallback.steps(),
>                 },
>             ],
>         )
>         patch_startup_loaders(monkeypatch, use_real_agent_loader=True)
>     
>         handle = harness.run_in_background()
>         try:
>             fallback.wait_until_started()
>             state = harness.wait_for_retry_state("running_fallback")
>             assert state.fallback_model == "fakey-small"
>             harness.normalize_visual_timestamps(_VISUAL_NOW)
>             _patch_sentinel_pid_liveness(monkeypatch)
>     
>             async with AcePage(query='"fakey"', patches=patches()) as page:
>                 await _open_agents_tab(page, agent_count=1)
>     
>                 loaded = page.app._agents[0]
>                 assert (
>                     loaded.status,
>                     loaded.retry_count,
>                     loaded.using_fallback,
>                     loaded.fallback_model,
>                 ) == ("RUNNING", 1, True, "fakey-small")
>                 await wait_for_svg_contains(page, "fakey-small")
>                 await wait_for_visual_idle(page)
>                 assert_page_svg_contains(page, "RUNNING")
>                 assert_page_svg_contains(page, "↻1▸fakey")
>                 assert_page_svg_contains(page, "Fallback:")
>                 assert_page_svg_contains(page, "fakey-small")
> >               ace_png_visual.assert_page_png(
>                     page,
>                     "agents_retry_e2e_running_fallback_120x40",
>                     title="ACE real fakey running fallback",
>                 )
>
> /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py:219: 
> _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
> /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/visual/png_diff.py:106: in assert_page_png
>     self.assert_png(
> /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/visual/png_diff.py:128: in assert_png
>     assert_png_matches(
> _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
>
> name = 'agents_retry_e2e_running_fallback_120x40'
> png_bytes = b'\x89PNG\r\n\x1a\n\x00\x00\x00\rIHDR\x00\x00\x05\xca\x00\x00\x04\x02\x08\x06\x00\x00\x00\x9c\xc6\xcb \x00\x02\x92sIDA...\x00\x00\x00\x80\xae\xc7\xde\xe8\xd5\x1a\xbd6i\xe3\xce\xa4\x00\xff?\xef\x97c\'k\xe5+\x83\x00\x00\x00\x00IEND\xaeB`\x82'
> snapshot_root = PosixPath('/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/tests/ace/tui/visual/snapshots/png')
> artifact_root = PosixPath('/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10/.pytest_cache/sase-visual')
> update = False
> node_id = 'tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py::test_real_fakey_running_fallback_png_snapshot'
> source_svg = '<svg class="rich-terminal" viewBox="0 0 1482 1026.0" xmlns="http://www.w3.org/2000/svg">\n    <!-- Generated with Ric....6" y="971.6" textLength="48.8" clip-path="url(#terminal-105214497-line-39)">kill</text>\n    </g>\n    </g>\n</svg>\n'
> max_diff_pixels = None, max_diff_ratio = None, material_diff_threshold = None
> max_material_diff_pixels = None
> test_file = 'tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py'
> test_line = 165
> repo_root = PosixPath('/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_10')
>
>     def assert_png_matches(
>         name: str,
>         png_bytes: bytes,
>         *,
>         snapshot_root: Path,
>         artifact_root: Path,
>         update: bool,
>         node_id: str,
>         source_svg: str | None = None,
>         max_diff_pixels: int | None = None,
>         max_diff_ratio: float | None = None,
>         material_diff_threshold: int | None = None,
>         max_material_diff_pixels: int | None = None,
>         test_file: str | None = None,
>         test_line: int | None = None,
>         repo_root: Path | None = None,
>     ) -> None:
>         """Assert PNG bytes against a committed golden and write diff artifacts."""
>         expected_path = snapshot_path(snapshot_root, name)
>         expected_repo_path = repo_relative(expected_path, repo_root)
>     
>         if update:
>             write_bytes(expected_path, png_bytes)
>             return
>     
>         if not expected_path.exists():
>             artifacts = write_failure_artifacts(
>                 name=name,
>                 artifact_root=artifact_root,
>                 node_id=node_id,
>                 actual=png_bytes,
>                 expected=None,
>                 source_svg=source_svg,
>                 kind="missing_golden",
>                 expected_repo_path=expected_repo_path,
>                 test_file=test_file,
>                 test_line=test_line,
>                 repo_root=repo_root,
>             )
>             raise AssertionError(
>                 "Missing ACE PNG snapshot golden: "
>                 f"{expected_path}\n"
>                 f"Actual PNG written to: {artifacts.actual_path}\n"
>                 f"Summary written to: {artifacts.summary_path}\n"
>                 "Re-run with --sase-update-visual-snapshots to accept this "
>                 "snapshot intentionally."
>             )
>     
>         tolerance = resolve_png_diff_tolerance(
>             max_diff_pixels=max_diff_pixels,
>             max_diff_ratio=max_diff_ratio,
>             material_diff_threshold=material_diff_threshold,
>             max_material_diff_pixels=max_material_diff_pixels,
>         )
>         expected = expected_path.read_bytes()
>         # The pinned local renderer emits deterministic PNG bytes. Avoid decoding,
>         # compositing, diffing, and re-encoding the overwhelmingly common exact
>         # passing case. Byte differences still take the normal pixel-comparison
>         # path, so equivalent encodings and every failure artifact behave exactly
>         # as before.
>         if expected == png_bytes:
>             return
>         summary, diff_png = diff_pngs(
>             expected,
>             png_bytes,
>             material_diff_threshold=tolerance.material_diff_threshold,
>         )
>         if tolerance.is_within(summary):
>             return
>
> … and 12703 more characters
>
> **References:** file:explicit:5f12a335178283c1c1025679, file:explicit:0a0453879e3ebd4c642ed49b, file:explicit:aa72b74bd8513718e20f8ad8, file:explicit:c2348e2af84a2244f66d4a42

> **+1** by `sase-m6.land` · 2026-08-16 19:24:00 EDT
> **Observed since:** 2026-08-16 17:23:28 EDT
>
> Independently reproduced by sase-m6.land while landing epic sase-m6, on master 5703667f0 in workspace sase_12 after 'just install'. Serial (non-contended) 'just test-visual' leaves exactly 4 retry-E2E failures in an otherwise green suite (5 failed / 692 passed / 1 skipped): test_real_fakey_completed_retry_chain, test_real_fakey_retry_countdown, test_real_fakey_running_fallback, test_real_loader_plan_family_retry_countdown. Two of them fail on state, not pixels -- AssertionError: assert ('FAILED', None) == ('RETRYING', 'retrying') and expect_state('agent_count', 1) timed out after 5.0s with last value 0 -- so they reproduce even under '--sase-update-visual-snapshots', which is why a golden refresh cannot clear them. Note for the fixer: I deliberately did NOT regenerate agents_retry_e2e_completed_chain_120x40 or agents_retry_e2e_plan_family_countdown_120x40 during this epic's coordinated golden pass, precisely because baking a golden from an unstable retry state would hide this defect; those two goldens are left at their committed values.

## References

- file:explicit:5f12a335178283c1c1025679
- file:explicit:0a0453879e3ebd4c642ed49b
- file:explicit:aa72b74bd8513718e20f8ad8
- file:explicit:c2348e2af84a2244f66d4a42

## Lineage

```mermaid
flowchart TD
    n0["sase-dc: Stabilize retry E2E PNG snapshots under full-suite contention [closed]"]
```
