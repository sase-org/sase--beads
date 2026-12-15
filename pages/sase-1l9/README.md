# Bead: sase-1l9 — test\_prompt\_codeblock\_highlight\_solo\_png\_snapshot dark theme waits on artifact-kind worker under Full CI

[Bead Pages](../README.md) / sase-1l9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1kx.5.3.3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kx.5.3.3.land.md) · **Size:** large
**Created:** 2026-10-15 05:44:58 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-hx][1] | The old task fixes dropped invalidation results; this is an in-flight artifact-kind worker blocking an unrelated codeblock capture, so duplication is not established. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-hx/README.md

<!-- sase:links:end -->

## Description

Discovered independently by the lander for sase-1kx.5.3.3 while reviewing publication phase sase-1kx.5.3.3.2 note #2. Both observed CI runs used be73b6021ac29d8fcad2cb897192bc6455a47e2b, with no source change between fail and pass. The epic changes nine other visual fixture files, not this node or its implementation.

Full CI 38683274240, visual job 116275103654 timed out waiting for render convergence after 30s: stable_frames=0/5, frame_digests=[], pending_debouncers=[], pending_workers=['prompt-artifact-ref-kinds:0'], pending_one_shot_timers=[], pending_animations=[]. The dark parametrization passed in same-SHA Full CI 38698824253 visual job 116305071749 (only single_main_paged and Tool Runs cards failed). The exact display node ID containing spaces and an em dash is preserved in the attached evidence artifact; collect the node before rerunning. sase-hx's stale-generation invalidation root is not established by this pending-worker timeout.

Observed pair: 1 failure / 1 pass in full parallel CI. No isolated serial reproduction is claimed. Root cause unproven, so size large is intentional.

Trace why the artifact-kind warm worker remains pending for a codeblock-only fixture under load. Establish whether this is worker lifecycle, fixture isolation, or environmental I/O, then fix the proven cause without weakening convergence or pixel assertions.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_prompt_highlighting_markdown.py::test_prompt_codeblock_highlight_solo_png_snapshot[textual-dark-prompt_codeblock_highlight_solo_dark_120x40-ACE prompt input \u2014 code highlighting, dark theme]`
- **Repro:** `Full CI full.yml on master (parallel lane)`

Discovered independently by the lander for sase-1kx.5.3.3 while reviewing publication phase sase-1kx.5.3.3.2 note #2. Both observed CI runs used be73b6021ac29d8fcad2cb897192bc6455a47e2b, with no source change between fail and pass. The epic changes nine other visual fixture files, not this node or its implementation.

Full CI 38683274240, visual job 116275103654 timed out waiting for render convergence after 30s: stable_frames=0/5, frame_digests=[], pending_debouncers=[], pending_workers=['prompt-artifact-ref-kinds:0'], pending_one_shot_timers=[], pending_animations=[]. The dark parametrization passed in same-SHA Full CI 38698824253 visual job 116305071749 (only single_main_paged and Tool Runs cards failed). The exact display node ID containing spaces and an em dash is preserved in the attached evidence artifact; collect the node before rerunning. sase-hx's stale-generation invalidation root is not established by this pending-worker timeout.

Observed pair: 1 failure / 1 pass in full parallel CI. No isolated serial reproduction is claimed. Root cause unproven, so size large is intentional.

Trace why the artifact-kind warm worker remains pending for a codeblock-only fixture under load. Establish whether this is worker lifecycle, fixture isolation, or environmental I/O, then fix the proven cause without weakening convergence or pixel assertions.

## References

- file:explicit:9dbb8a7a761400203c1c56f0

## Lineage

```mermaid
flowchart TD
    n0["sase-1l9: test_prompt_codeblock_highlight_solo_png_snapshot dark theme waits on artifact-kind worker under Full CI [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1kx.5.3.3.3.1--2][1] | Check whether timeband_many-versions missing-chrome drift is already tracked | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kx.5.3.3.3.1.md

<!-- sase:referenced-by:end -->
