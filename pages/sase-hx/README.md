# Bead: sase-hx — Artifact-ref known kinds never repopulate after invalidate\_artifact\_ref\_completion\_cache bumps the generation

[Bead Pages](../README.md) / sase-hx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-hp.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-hp.land/README.md) · **Size:** small
**Created:** 2026-08-08 20:20:33 EDT · **Closed:** 2026-08-10 09:08:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1l9][1] | The old task fixes dropped invalidation results; this is an in-flight artifact-kind worker blocking an unrelated codeblock capture, so duplication is not established. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1l9/README.md

<!-- sase:links:end -->

## Description

Proposed by phase beads sase-hp.6 and sase-hp.7 (epic sase-hp) as a PROPOSED FOLLOW-UP, where it was recorded as probable 'renderer/font drift' on a PNG golden. Verified while landing sase-hp: it is not drift, it is a functional regression in the artifact-reference highlighter, and sase-hp did not cause it.

SYMPTOM: 'just test-visual' fails deterministically on clean master (bb07bd865) with exactly one failure, tests/ace/tui/visual/test_ace_png_snapshots_prompt_highlighting.py::test_prompt_artifact_ref_highlight_png_snapshot (1 failed / 569 passed / 1 skipped; 4399/1520532 changed pixels, 4328 material). Comparing .pytest_cache/sase-visual/.../expected.png against actual.png shows the golden is right and the code is wrong: '@plans:202607/design.md' and '@commit:sase@abcdef1' render in the vivid known-kind style in expected and in the subdued unknown-kind style in actual, while '@user:handle' stays subdued in both. Known artifact-reference kinds are simply never applied.

ROOT CAUSE: f164eee9a ('feat(tui): complete filtered ref argument completion', phase sase-ho.4) added a generation guard to src/sase/ace/tui/widgets/_artifact_ref_highlight.py. _warm_current_artifact_ref_known_kinds() captures self._artifact_ref_catalog_generation when it launches the warm worker, and on_worker_state_changed (line ~304) discards the result when result.generation != the current generation. invalidate_artifact_ref_completion_cache() (line ~352) bumps that counter and clears _artifact_ref_known_kinds_by_project, _artifact_ref_kinds_warming, and _artifact_ref_kind_worker_projects -- but it never schedules a replacement warm. So an invalidation that lands while a warm is in flight drops that result permanently and nothing re-warms. The same commit widened invalidation by adding ref source directories to the prompt-catalog token (_prompt_source_token 'ref_files'), which makes the invalidation fire during ordinary startup.

DIRECT EVIDENCE: a throwaway probe test (not committed) that mounts the prompt bar exactly like the failing snapshot test, with the suite's own patch_visual_artifact_ref_kinds stub in place, printed after mount: generation=1, _artifact_ref_known_kinds_by_project={}, _artifact_ref_kinds_warming=set(), _artifact_ref_kind_worker_projects={}. The worker ran to completion and its result was discarded by the guard, with no pending re-warm.

IMPACT: after any xprompt/ref source change invalidates the catalog, artifact references stop being highlighted as known kinds in the ACE prompt bar until some unrelated event re-triggers warming. It also fails 'just test-visual' and 'just check-full' for every agent on master.

SCOPE: make invalidate_artifact_ref_completion_cache() (or the worker-completion path) re-warm after it bumps the generation, so a discarded stale result is always followed by a fresh one, while keeping the staleness protection the guard was added for. Then confirm test_prompt_artifact_ref_highlight_png_snapshot passes against the existing golden -- do not regenerate that golden, since expected.png documents the correct behavior.

## Notes

[2026-08-09T01:01:44Z · sase-hq.land] CORRECTION + STATE UPDATE from epic sase-hq's land agent (master 7b473c789). The expected/actual orientation in this bead's SYMPTOM paragraph was accurate when filed at bb07bd865, but the golden has since been overwritten and the test no longer reproduces the defect.

WHAT CHANGED: (1) aeab1cb9c ('test(tui): update artifact ref highlight snapshot', sase-h8.10.5.land, 20:37 EDT) regenerated tests/ace/tui/visual/snapshots/png/prompt_artifact_ref_highlight_120x40.png against the BUGGY render, so from that commit the golden showed the subdued unknown-kind style and enshrined this regression as expected output. Its message attributes the refresh to 'the current prompt target-state styling', but that is not what changed: the pre-aeab1cb9c golden is byte-identical (sha256 1af6f373...) to the correct render, so target-state styling did not alter this snapshot at all. (2) 7b473c789 (sase-hq.6) then added seed_visual_artifact_ref_kinds() to tests/ace/tui/visual/_ace_prompt_png_snapshot_helpers.py and called it after mount in test_prompt_artifact_ref_highlight_png_snapshot, which writes _artifact_ref_known_kinds_by_project directly and rebuilds the highlight map, restoring the vivid render deterministically. That left master failing with expected=subdued vs actual=vivid -- the same 4399 changed / 4328 material pixels this bead records, with the two images swapped.

WHAT I DID: restored the pre-aeab1cb9c golden with 'git checkout aeab1cb9c^ -- <golden>'; it is byte-identical to the current actual output, and 'just test-visual' is now 570 passed / 1 skipped.

IMPACT ON THIS BEAD: the root cause and scope are unchanged and still unfixed -- invalidate_artifact_ref_completion_cache() still bumps the generation without scheduling a re-warm. But test_prompt_artifact_ref_highlight_png_snapshot no longer detects it, because sase-hq.6's seeding bypasses the warm path entirely. Do NOT treat a green 'just test-visual' as evidence this is fixed. After fixing the production re-warm, remove the seed_visual_artifact_ref_kinds() call from that test (or assert the warm path fills the kinds) so the snapshot guards the real behavior again; the restored golden is the correct expectation to verify against.

## Lineage

```mermaid
flowchart TD
    n0["sase-hx: Artifact-ref known kinds never repopulate after invalidate_artifact_ref_completion_cache bumps the generation [closed]"]
```
