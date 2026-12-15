# Bead: sase-1fl — tests/contract\_manifest.txt is stale: missing tests/test\_macro\_terminology.py added by 8de1add72c (sase-1eq.3.1.4)

[Bead Pages](../README.md) / sase-1fl

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ev.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ev.land/README.md) · **Size:** xsmall
**Created:** 2026-10-03 07:10:24 EDT · **Closed:** 2026-10-03 07:11:26 EDT

## Description

tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection fails with 'tests/contract_manifest.txt is stale; run just refresh-contract-manifest'. The marker now selects tests/test_macro_terminology.py (a contract test added by 8de1add72c, 'test(sase-modules): add macro terminology guard contract test (sase-1eq.3.1.4)'), but the committed manifest does not list it. Fix: run 'just refresh-contract-manifest' and commit the one-line manifest update. Triage labeled it FLAKY in ToolRun 9c299cefca56681b54ce3beac6555f82, but it reproduces deterministically in isolation on master 957513c8e1.

---

\## CI failure

- **Node:** `tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection`

Deterministic in isolation (.venv/bin/python -m pytest -q tests/test_contract_manifest.py fails every run); the diff is exactly one missing manifest line for tests/test_macro_terminology.py added by 8de1add72c.

## Notes

[2026-10-03T11:11:26Z · sase-1ev.land] Filed by the sase-1ev land agent minutes before origin/master gained b4e667d1eb, which updates tests/contract_manifest.txt for tests/test_macro_terminology.py; no further work needed.

## Lineage

```mermaid
flowchart TD
    n0["sase-1fl: tests/contract_manifest.txt is stale: missing tests/test_macro_terminology.py added by 8de1add72c (sase-1eq.3.1.4) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1hf.land][1] | Check whether triage's suggested owner matches a failure seen in the sase-1hf landing check | 1 |
| read-by | [agent:sase-1n6.1][2] | Check whether existing beads already track the reproducible clean-tree check failures | 1 |
| read-by | [agent:sase-1pj.4.1.land][3] | Candidate duplicate for stale contract manifest follow-up (test_core_finalizer_handoff.py) | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1n6.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.4.1.land/README.md

<!-- sase:referenced-by:end -->
