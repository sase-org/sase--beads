# Bead: sase-qu — Retire ref\_sync\_gesture

[Bead Pages](../README.md) / sase-qu

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `ref_sync_gesture`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.07i](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.07i.md) · **Size:** small
**Created:** 2026-08-19 08:22:53 EDT · **Closed:** 2026-10-10 08:56:00 EDT

## Flag

- **Key:** `ref_sync_gesture`
- **Remove by date:** `2026-11-17`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Description

A second ':' typed immediately after '@<kind>:' with an empty payload is consumed and refreshes that kind's backing sidecar (clone-if-missing or force-pull past the freshness TTL, else a catalog rescan), then reopens the '@' payload menu with newly-arrived rows badged.

---

\## Feature flag `ref_sync_gesture` · sunset

- **On:** A second ':' typed immediately after '@<kind>:' with an empty payload is consumed and refreshes that kind's backing sidecar (clone-if-missing or force-pull past the freshness TTL, else a catalog rescan), then reopens the '@' payload menu with newly-arrived rows badged.
- **Off:** The second ':' inserts literally and no sync is ever triggered; today's behavior.

**Remove when:** The gesture has shipped for two minor releases with no report of a colon consumed when the user meant to type one.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-21T15:00:52Z · sase-ru.6] Observation checkpoint 2026-08-21T14:59:55Z (phase sase-ru.6).

Releases: latest published GitHub release is v0.16.0 (tag 1e355887f, 2026-08-07T05:53:10Z). Tree at HEAD d5b101ab2eaded2bde57daf572dbe0e556eb2da0 is still version 0.16.0 (`v0.16.0-1210-gd5b101ab2`). v0.17.0 is not published; open release-please PR https://github.com/sase-org/sase/pull/284 (OPEN, created 2026-08-07T13:57:12Z, updated 2026-08-21T14:45:25Z) drafts 0.17.0 and already lists 12df170f9. v0.18.0 does not exist.

Ship vs v0.16: gesture landed 2026-08-19 09:15:01 -0400 as 12df170f9 (`feat(ace): add the @<kind>:: ref-sync gesture to the prompt payload menu`). `_artifact_ref_sync.py` is absent from tag v0.16.0; `git grep ref_sync_gesture v0.16.0` is empty. First minor that will contain the gesture is v0.17.0 once that PR (or a successor) merges. The closeout plan's "v0.16 and v0.17 windows" over-counts v0.16; authored remove_when is two shipping minors with no accidental-colon report. Flag thresholds remain 2026-11-17 / 0.18.0 (due_state live; not extended).

Incident search at 2026-08-21T14:59:55Z found no accidental second-colon consumption, incorrect kind selection, stale rows, failed sidecar refresh, or input-path stalls: GitHub issues had no matches (issues enabled; only historical test issue #241); bead search of colon/gesture/ref-sync/stale-row/sidecar-refresh found only this epic, sase-qu, and unrelated closed work; `sase notify list -q` for colon/ref_sync/gesture/"artifact ref" was empty; no post-12df170f9 commits touch the gesture implementation or its focused tests.

Gesture exercise (not a release substitute) on HEAD d5b101ab2, sase 0.16.0: 55 passed in 3.05s in tests/test_artifact_ref_sync.py, tests/ace/tui/widgets/test_artifact_ref_sync_{trigger,flow,panel}.py, tests/test_sdd_store_kind_clone_fresh.py covering clone-if-missing, TTL-expired force-pull (fresh=True/strict=True), catalog rescan, offline/failure recovery, unknown kinds, nonempty payloads (`@file:default:`), non-insert modes (normal/visual/feedback), and rapid repeated input (in-flight no-op + consumed second colon). Sunset default On; Off still inserts literal `::`. tools/check_feature_flags exit 1 solely for out-of-scope orphan bead sase-rc (artifact_links); ref_sync_gesture is intact.

Verdict: two-minor incident-free window is not observable. Do not retire. Do not close sase-qu. Re-check after v0.17.0 and v0.18.0 are published GitHub releases.

[2026-08-21T16:34:41Z · sase-ru.6] Observation checkpoint 2026-08-21T16:33:40Z (phase sase-ru.6; wait-time re-check after 2026-08-21T14:59:55Z).

Releases: latest published GitHub release is still v0.16.0 (tag 1e355887f664dd0015e0036723e991ab473eb7e5, 2026-08-07T05:52:56Z). Tree at HEAD 68f82cef629779f1c32b09afc7cc68c73cbdf4de is still version 0.16.0 (`v0.16.0-1221-g68f82cef6`). v0.17.0 is not published; open release-please PR https://github.com/sase-org/sase/pull/284 (OPEN, created 2026-08-07T13:57:12Z, updated 2026-08-21T16:27:39Z, MERGEABLE, not draft) drafts 0.17.0 and its changelog already lists 12df170. `gh release view v0.17.0` and `gh release view v0.18.0` both return "release not found".

Ship vs v0.16: gesture landed 2026-08-19 09:15:01 -0400 as 12df170f9f97d5b79815a5ce1d8e87e82ebc23b5 (`feat(ace): add the @<kind>:: ref-sync gesture to the prompt payload menu`). `_artifact_ref_sync.py` is absent from tag v0.16.0; `git merge-base --is-ancestor 12df170f9 v0.16.0` is false; `git grep ref_sync_gesture v0.16.0` is empty. 12df170f9 is an ancestor of HEAD. First minor that will contain the gesture is v0.17.0 once that PR (or a successor) merges. Authored remove_when remains two shipping minors with no accidental-colon report. Flag thresholds remain 2026-11-17 / 0.18.0 (due_state live, 88d remaining; not extended). Sunset default On; effective On via ENV:SASE_FEATURE_FLAGS.

Incident search at 2026-08-21T16:33:40Z found no accidental second-colon consumption, incorrect kind selection, stale rows, failed sidecar refresh, or input-path stalls: GitHub issues enabled (open_issues count is PRs); `gh issue list --state open` empty; `gh search issues` for colon/ref_sync/gesture empty; Discussions search empty; bead search of colon/gesture/ref-sync/stale-row/sidecar found only this epic, sase-qu, and unrelated closed work; `sase notify list -q` for colon/ref_sync/gesture/"artifact ref" was empty; no post-12df170f9 commits touch the gesture implementation or its focused tests.

Gesture exercise (not a release substitute) on HEAD 68f82cef6, sase 0.16.0: 55 passed in 2.71s in tests/test_artifact_ref_sync.py, tests/ace/tui/widgets/test_artifact_ref_sync_{trigger,flow,panel}.py, tests/test_sdd_store_kind_clone_fresh.py covering clone-if-missing, TTL-expired force-pull (fresh=True/strict=True), catalog rescan, offline/failure recovery, unknown kinds, nonempty payloads (`@file:default:`), non-insert modes (normal/visual/feedback), and rapid repeated input (in-flight no-op + consumed second colon). Off still inserts literal `::`. tools/check_feature_flags reports only out-of-scope orphan bead sase-rc (artifact_links); ref_sync_gesture registry, call site, and bead are intact.

Verdict: two-minor incident-free window is still not observable. Do not retire. Do not close sase-qu. Re-check after v0.17.0 and v0.18.0 are published GitHub releases.

[2026-08-22T04:39:31Z · sase-ru.6--1] Observation checkpoint 2026-08-22T04:38:31Z (phase sase-ru.6; 12h wait for v0.17.0 timed out).

Releases: latest published GitHub release is still v0.16.0 (tag 1e355887f, 2026-08-07T05:53:10Z). Workspace HEAD 68f82cef629779f1c32b09afc7cc68c73cbdf4de is still version 0.16.0 (`v0.16.0-1221-g68f82cef6`). `gh release view v0.17.0` and `gh release view v0.18.0` both return "release not found". Open release-please PR https://github.com/sase-org/sase/pull/284 remains OPEN, MERGEABLE, not draft (created 2026-08-07T13:57:12Z, updated 2026-08-22T04:06:43Z); changelog still lists 12df170.

Ship vs v0.16: gesture 12df170f9 is an ancestor of HEAD, not of tag v0.16.0. First minor that will contain the gesture is still v0.17.0 once that PR (or a successor) merges. Flag thresholds remain 2026-11-17 / 0.18.0 (due_state live; not extended). Sunset default On; effective On via ENV:SASE_FEATURE_FLAGS.

Incident search at 2026-08-22T04:38:31Z found no accidental second-colon consumption or responsiveness regression: `gh issue list --state open` empty; `gh search issues` for colon/ref_sync/gesture empty; bead search of colon/gesture/ref-sync found only this epic, sase-qu, and unrelated closed work; `sase notify list -q` for colon/ref_sync/gesture/"artifact ref" found no matching incidents.

Verdict: two-minor incident-free window is still not observable. Do not retire. Do not close sase-qu. Re-check after v0.17.0 and v0.18.0 are published GitHub releases.

[2026-08-22T04:43:33Z · sase-ru.6--2] Observation checkpoint 2026-08-22T04:42:32Z (phase sase-ru.6; wait for v0.17.0 failed immediately, exit 2).

Monitor cm3gwf4cpphf did not wait: command was passed as `sh -c while ...` (Syntax error: "do" unexpected) because sase monitor already wraps with sh -c. Elapsed 0.4s. Re-checked releases anyway.

Releases: latest published GitHub release is still v0.16.0 (2026-08-07T05:53:10Z). Workspace HEAD 68f82cef629779f1c32b09afc7cc68c73cbdf4de is still version 0.16.0 (`v0.16.0-1221-g68f82cef6`). `gh release view v0.17.0` and `gh release view v0.18.0` both return "release not found". Open release-please PR https://github.com/sase-org/sase/pull/284 remains OPEN, MERGEABLE, not draft (created 2026-08-07T13:57:12Z, updated 2026-08-22T04:06:43Z).

Ship vs v0.16 unchanged: first minor that will contain the gesture is still v0.17.0. Flag thresholds remain 2026-11-17 / 0.18.0 (due_state live, 87d remaining; not extended). Sunset default On; effective On via ENV:SASE_FEATURE_FLAGS.

Incident search at 2026-08-22T04:42:32Z found no accidental second-colon consumption or responsiveness regression: `gh issue list --state open` empty; `gh search issues` for colon/ref_sync/gesture empty; bead search of colon/gesture/ref-sync found only this epic, sase-qu, and unrelated closed work; `sase notify list -q` for colon/ref_sync/gesture/"artifact ref" found no matching incidents.

Verdict: two-minor incident-free window is still not observable. Do not retire. Do not close sase-qu. Re-check after v0.17.0 and v0.18.0 are published GitHub releases.

[2026-10-10T12:56:00Z · sase-1jc.7] Epic sase-1jc authorizes retiring ref_sync_gesture, superseding the two-release gate. Removed the registry definition and the trigger guard; the @<kind>:: refresh gesture is now unconditional with empty-payload/mode/in-flight semantics intact. Verified: artifact_ref_sync trigger/flow/panel suites green.

## Lineage

```mermaid
flowchart TD
    n0["sase-qu: Retire ref_sync_gesture [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0ze--code][1] | Feature-flags lint reports these closed flag beads still have surviving registry definitions | 1 |
| read-by | [agent:sase-1j6.10.5--1][2] | Check whether existing beads already track the feature-flag lint failures | 1 |
| read-by | [agent:sase-1jc.12][3] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ze.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j6.10.5.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
