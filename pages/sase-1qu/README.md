# Bead: sase-1qu — test\_update\_shortcut\_dispatch\_performs\_no\_disk\_or\_subprocess\_work fails cold: patches Path.read\_text before the keymap defaults cache is warm

[Bead Pages](../README.md) / sase-1qu

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1qt.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md) · **Size:** small
**Created:** 2026-11-02 06:55:12 EST · **Closed:** 2026-11-17 11:03:54 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | Adjacent process-global test-state class; this is a hidden warm-cache dependency rather than a leak |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

Proposed by the sase-1qt landing tale coder (sase-1qt.land--code, 2026-11-01; recorded in sase-1qt epic note #3 LIMITS) and triaged by the relaunched sase-1qt land agent on 2026-11-02. Not caused by sase-1qt.

`tests/ace/tui/test_log_panel_keymap.py::test_update_shortcut_dispatch_performs_no_disk_or_subprocess_work` fails when it runs cold in a fresh process (for example alone, or first on an xdist worker). It monkeypatches `Path.read_text`, `Path.write_text`, `subprocess.run`/`Popen` and the update/agents-sync status getters to raise, then calls `action_update_sase_shortcut()`. In a cold process, the keymap defaults cache has not been populated yet, so dispatch reads keymap defaults from disk through the patched `Path.read_text` and the test fails. Inside the broader suite another test warms the cache first, so it passes. The coder verified the identical failure on the unmodified tree (sase `d26baecb05`), so it predates the epic's edits.

Likely fix (test isolation, keep the assertion): warm the keymap defaults and any other load-once config the dispatch path legitimately needs before installing the patches, or give the test an explicit warmed fixture. The test's real claim is that keypress dispatch performs no disk or subprocess work after startup; it should not depend on another test having warmed the cache. Check whether dispatch reads anything per keypress (that would be a real product bug).

Related: the epic sase-j7 class (process-global state shared between tests). This is the inverse shape: a hidden dependency on a warm global cache, not a leak. Not routed there because j7's scope is leak detection and mechanism fixes for leaking state.

---

\## CI failure

- **Node:** `tests/ace/tui/test_log_panel_keymap.py::test_update_shortcut_dispatch_performs_no_disk_or_subprocess_work`

Deterministic: fails every time it runs cold in isolation (verified on the unmodified tree at d26baecb05 by the sase-1qt tale coder), and passes only when an earlier test in the same process has warmed the keymap defaults cache.

## Notes

[2026-11-17T16:03:54Z · 1dg] Backlog triage: fixed by 45bcf6fe39 (2026-11-04), which warms load_keymap_registry before patching Path.read_text; the node passes cold in isolation at HEAD.

## Lineage

```mermaid
flowchart TD
    n0["sase-1qu: test_update_shortcut_dispatch_performs_no_disk_or_subprocess_work fails cold: patches Path.read_text before the keymap defaults cache is warm [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:18t][1] | Compare existing keymap and broad test failure reports with the current verification failures | 1 |
| read-by | [agent:research.30.grk][2] | Need leftover high-priority seeds named by epic 5 and the unapproved epic 6 draft | 1 |
| read-by | [agent:research.3a.gem][3] | Detailed candidate evaluation for top 10 task beads | 1 |
| read-by | [agent:research.3a.grk][4] | Need remaining candidate details, umbrella j0 state, leftover 1i5.9 release phase, and 1qu leftover from j7 | 1 |
| read-by | [agent:sase-1qt.land--4][5] | Assess the newly opened cold-isolation test task against epic 6 selection | 1 |
| read-by | [agent:sase-1ra.5][6] | need full | 2 |
| read-by | [agent:sase-1rd.3][7] | Identify whether an existing bead already tracks the baseline monkeypatch audit failure | 1 |
| read-by | [agent:sase-1rg.land][8] | Need the candidate report for the monkeypatch.undo isolation-guard failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.18t/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.5/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rd.3/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rg.land/README.md

<!-- sase:referenced-by:end -->
