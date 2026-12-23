# Bead: sase-23j.1 — Repair master CI, settle the CI REPAIRS gate, and get sase 0.20.0 onto PyPI

[Bead Pages](../README.md) / [sase-23j](README.md) / sase-23j.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23j--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.md) · **Assignee:** `sase-23j.1.land`
**Created:** 2026-12-22 20:28:23 EST
**Plan:** [202612/ship\_sase\_0\_20\_0.md](https://github.com/sase-org/sase--plans/blob/main/202612/ship_sase_0_20_0.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ship_sase_0_20_0.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/ship_sase_0_20_0.md

<!-- sase:links:end -->

## Description

Master Gate is green on a commit holding the CI repairs, the CI REPAIRS gate is answered with that evidence, the existing release phases publish sase 0.20.0 to PyPI with Bryan's separate merge approval, and sase-23j closes only on that public proof.

## Notes

[2026-12-23T01:47:52Z · toobig-cd.repo_handler_common.0] DISCOVERED ISSUE: tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget also failed in check run 198c6824bc1aa07d8a00754e69ac9b3c on master 448bf2ebc8 (11,904,411 bytes vs the 11,896,376 cap), and identically on a clean export of that commit. Per-commit attribution from tools/tui_import_closure --diff: 0a2e780423 adds +10,062 bytes (11,890,072 -> 11,900,134, two new modules) and 007e664bcf adds +4,277 (-> 11,904,411); the other commits since 76402da3e1 add nothing. Triage suggests sase-1ai, which is the separate CPU-time flake.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23j.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23j.1.land/README.md) | [sase-23j.1](sase-23j.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.1][1] | Parent epic notes and context | 1 |
| read-by | [agent:sase-23k.1.land][2] | Find the owner of the startup import budget failure before filing anything | 1 |
| read-by | [agent:sase-23l.1][3] | Check whether it tracks the import budget failure seen in my check | 1 |
| read-by | [agent:sase-23l.4][4] | Check whether the CI repair epic already tracks the import budget | 2 |
| read-by | [agent:toobig-cd.repo_handler_common.0][5] | Check whether the active master-CI repair epic already covers the import budget overrun | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23j.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.1/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.4/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-cd.repo_handler_common.0/README.md

<!-- sase:referenced-by:end -->
