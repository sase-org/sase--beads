# Bead: sase-1ps — test\_pushed\_and\_popped\_screens\_release\_their\_views times out in the broad lane but passes on identical source

[Bead Pages](../README.md) / sase-1ps

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ou.6.land--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md) · **Size:** large
**Created:** 2026-10-29 16:39:50 EDT

## Description

Relayed by sase-1ou.6.land--2 from sase-1ou.6.1 note #4. In check d25f8e01bb088e19fb5eee04ec5f2c79 (Python 3.14.7 / Textual 8.0.1, broad lane with one worker), tests/pager/test_view_leak.py::test_pushed_and_popped_screens_release_their_views failed waiting 5.0 seconds for all PagerView weakrefs to die. Triage classified it KNOWN using independent witness 01564beb93f5085605d33a22bce43f1f. The check source was base 89c40e30b004255e71f678dfe5b90f5741afca02 plus five Files-navigation files.

The lander reconstructed that exact tracked source from git archive, overlaid all five dirty files from 2e68053dab, and verified their SHA256 hashes against both before/after ToolRun fingerprints. The failing node passed in isolation on this same source: 1 passed in 20.17s (test call 1.35s). Current master 2e68053dab also passes all three view-leak tests. This establishes one broad-lane failure and one isolated same-source pass; the long-run failure rate is unknown. The reconstructed source uses a separate process and the lander venv, not the original broad-suite process state.

Investigate retained PagerView references and teardown ordering under the broad lane. Do not increase the 5s timeout or weaken the lifetime assertions. Root cause is unproven, so size large. PagerView does not inherit SectionViewMixin and the Files repair changed no pager code. All-status exact/related searches and the recent-task sweep found no matching report. Reviewed active-epic inventory and the plausible GC epic sase-1nf.14.1; no credible causal link was established, including no evidence for assuming sase-j7 process-global state leakage.

---

\## Flake report

- **Test:** `tests/pager/test_view_leak.py::test_pushed_and_popped_screens_release_their_views`
- **Repro:** `sase tool run check (broad lane); isolated: .venv/bin/python -m pytest -q tests/pager/test_view_leak.py::test_pushed_and_popped_screens_release_their_views`

Relayed by sase-1ou.6.land--2 from sase-1ou.6.1 note #4. In check d25f8e01bb088e19fb5eee04ec5f2c79 (Python 3.14.7 / Textual 8.0.1, broad lane with one worker), tests/pager/test_view_leak.py::test_pushed_and_popped_screens_release_their_views failed waiting 5.0 seconds for all PagerView weakrefs to die. Triage classified it KNOWN using independent witness 01564beb93f5085605d33a22bce43f1f. The check source was base 89c40e30b004255e71f678dfe5b90f5741afca02 plus five Files-navigation files.

The lander reconstructed that exact tracked source from git archive, overlaid all five dirty files from 2e68053dab, and verified their SHA256 hashes against both before/after ToolRun fingerprints. The failing node passed in isolation on this same source: 1 passed in 20.17s (test call 1.35s). Current master 2e68053dab also passes all three view-leak tests. This establishes one broad-lane failure and one isolated same-source pass; the long-run failure rate is unknown. The reconstructed source uses a separate process and the lander venv, not the original broad-suite process state.

Investigate retained PagerView references and teardown ordering under the broad lane. Do not increase the 5s timeout or weaken the lifetime assertions. Root cause is unproven, so size large. PagerView does not inherit SectionViewMixin and the Files repair changed no pager code. All-status exact/related searches and the recent-task sweep found no matching report. Reviewed active-epic inventory and the plausible GC epic sase-1nf.14.1; no credible causal link was established, including no evidence for assuming sase-j7 process-global state leakage.

## Notes

[2026-11-19T20:05:55Z · sase-1tc.5.1.land] Relayed follow-up from sase-1tc.5.1.2 proposal #5: check 203b10da45bc5567b16d396fbb323c64 failed test_pushed_and_popped_screens_release_their_views under the broad lane, then the phase reports an isolated pass on the unchanged tree. This corroborates the exact existing flake scope. Added a note, not +1, because that run already names sase-1ps as a possible owner. No additional task needed.
Evidence: file:explicit:d35dea9eedbf5dc21c83df1d.

## References

- file:explicit:fc9bf5b7e1fe28b8aee89a16

## Lineage

```mermaid
flowchart TD
    n0["sase-1ps: test_pushed_and_popped_screens_release_their_views times out in the broad lane but passes on identical source [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.6.land--3][1] | Evaluate unowned recurring pager timeout as successor seed after excluding capacity epic-owned 1ov | 3 |
| read-by | [agent:sase-1tc.5.1.2][2] | Check whether owner suggestions from my check run track the pre-existing failures | 1 |
| read-by | [agent:sase-1tc.5.1.land][3] | Need duplicate scopes, closure reasons, and existing reproduction evidence for proposed follow-ups | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.land/README.md

<!-- sase:referenced-by:end -->
