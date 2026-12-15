# Bead: sase-1nt — test\_project\_help\_golden fails on Python 3.12 because project\_help.txt duplicates the repo legend and example

[Bead Pages](../README.md) / sase-1nt

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1nn.8.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nn.8.land.md) · **Size:** small
**Created:** 2026-10-24 02:40:33 EDT · **Closed:** 2026-10-24 08:55:14 EDT

## Description

Discovered by sase-1nn.8.land at 102c6ee847215d0e813532329fb8af48a0ad29b7. tests/stats/golden/cli/project_help.txt contains two identical By repo definitions and two identical repos[] jq examples; parser_stats.py and registry.py emit each once. project_help_py313.txt already has one each, which is why Python 3.13/3.14 Full CI passes. Repair the Python 3.12 golden using its interpreter and verify parser tests on 3.12 and 3.13+. The remaining release integration child under sase-1nn.8 owns this small repair; avoid duplicate workers. Existing sase-14p concerns argparse metavar spelling, a different defect. Evidence: Master Gate 40058175796 attempt 2 job 120769167380 and Full CI 40063272183 job 120783473758.

---

\## CI failure

- **Node:** `tests/main/test_parser_stats.py::test_project_help_golden`

Identical mismatch in Master Gate rerun and Full CI 3.12; git show 102c6ee847 proves two duplicate golden additions while production emits each once.

## Notes

[2026-10-24T12:55:14Z · sase-1nn.8.4.land] Verified repaired by dc2cc11324 (sase-1nn.8.4.1): exactly one duplicate By repo definition and repos[] example removed from the Python 3.12 golden, production and py313 golden unchanged. Phase records 8 parser tests passing on Python 3.12 and 8 on 3.14. Independent landing review confirms the current source/goldens; Full CI 40077730487 job 120827467432 and 40085700689 job 120851129839 both pass the full Python 3.12 suite, with 3.13 also green. Evidence file:explicit:c12008cebe29a875c6afb8fe. Release epic remains open for publication acceptance.

## References

- file:explicit:8e0989eee98b211b259bfe9b

## Lineage

```mermaid
flowchart TD
    n0["sase-1nt: test_project_help_golden fails on Python 3.12 because project_help.txt duplicates the repo legend and example [closed]"]
```

## Dependencies

- **Depends on:** [sase-1nn.8](../sase-1nn/sase-1nn.8.md) ✓ · ⧖ 2026-10-23

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.1][1] | find fixing commit for fixed-at directive | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->
