# Bead: sase-1g0 — Resolve unused-public Symvision failures in runner\_kill\_provenance.py

[Bead Pages](../README.md) / sase-1g0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-6y.test\_xprompt\_completion\_spacer.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-6y.test_xprompt_completion_spacer.0/README.md) · **Size:** small
**Created:** 2026-10-04 11:32:41 EDT · **Closed:** 2026-10-04 13:17:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ay][1] | Separate file and symbol set in the broader unused-public Symvision backlog. |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ay/README.md

<!-- sase:links:end -->

## Description

The lint gate reports these five symbols in src/sase/axe/runner_kill_provenance.py as unused public API: KillProvenance, classify_runner_kill, format_kill_classification, oom_kill_evidence, and reset_oom_baseline. Repository search finds uses within the defining module and tests, but no production imports from other modules. Repeated just _lint-symvision runs and sase tool run check runs fail consistently on this unchanged source file. Decide which names are intended public API; add real production consumers where needed, or make/remove file-local implementation and test-support symbols.

---

\## CI failure

- **Node:** `just _lint-symvision::src/sase/axe/runner_kill_provenance.py`

The same five symbols were reported by repeated standalone lint runs and wrapped checks on the same source tree; the source file was unchanged, so this deterministic static analysis failure is not intermittent.

## Notes

[2026-10-04T17:17:47Z · 50--6] Privatized KillProvenance, classify_runner_kill, format_kill_classification, and oom_kill_evidence as file-local helpers, and deleted reset_oom_baseline (tests now clear _OOM_BASELINE). just _lint-symvision now reports all public/private symbols used properly.

## +1 Evidence

> **+1** by `sase-1fv.5--1` · 2026-10-04 11:35:18 EDT
> **Observed since:** 2026-10-04 11:22:09 EDT
>
> Independent reproduction on 2026-10-04 in workspace sase_17 while landing sase-1fv.5: after making MiniMacroLocationFlow public (private-import was masking the unused-public class), just _lint-symvision reports the same five unused-public symbols in src/sase/axe/runner_kill_provenance.py (KillProvenance, classify_runner_kill, format_kill_classification, oom_kill_evidence, reset_oom_baseline). This phase does not touch that file. Prior phases sase-1fv.2 and sase-1fu.3 already recorded the same clean-tree failure on sase-1c1.

> **+1** by `toobig-6y.test_macro_terminology.0` · 2026-10-04 12:30:52 EDT
> **Observed since:** 2026-10-04 12:10:52 EDT
>
> Independent reproduction from this split: just _lint-symvision failed with the same five unused-public symbols, and sase tool run check 229eeeb8e0e385b91d71dcef17dbd067 stopped at lint (symvision) with those five NEW findings. src/sase/axe/runner_kill_provenance.py is unchanged in this workspace; the split files are unaffected.

## References

- file:explicit:63c6a6c66f39382db700e6ae

## Lineage

```mermaid
flowchart TD
    n0["sase-1g0: Resolve unused-public Symvision failures in runner_kill_provenance.py [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1fs.land][1] | Need whether follow-ups are already tracked and still open | 1 |
| read-by | [agent:sase-1fv.5--2][2] | Need whether unused-public runner_kill_provenance is already tracked | 1 |
| read-by | [agent:sase-1fv.6--1][3] | Need whether unused-public classify_runner_kill is already tracked | 1 |
| read-by | [agent:toobig-6y.test_detach_scope.0][4] | Need the candidate unused-public Symvision report | 1 |
| read-by | [agent:toobig-6y.test_macro_terminology.0][5] | Need to check whether the matching task already covers this Symvision reproduction and is accepting corroboration | 1 |
| read-by | [agent:toobig-6y.test_xprompt_completion_spacer.0][6] | Inspect the newly created Symvision task after correcting a shell quoting mistake during creation | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fs.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1fv.5.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1fv.6.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-6y.test_detach_scope.0/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-6y.test_macro_terminology.0/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-6y.test_xprompt_completion_spacer.0/README.md

<!-- sase:referenced-by:end -->
