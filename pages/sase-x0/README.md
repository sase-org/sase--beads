# Bead: sase-x0 — test\_init\_help\_lists\_existing\_subcommands expects old --project help formatting

[Bead Pages](../README.md) / sase-x0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-4n.link\_follow.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-4n.link_follow.0/README.md) · **Size:** small
**Created:** 2026-09-05 17:39:48 EDT · **Closed:** 2026-09-05 19:41:13 EDT

## Description

During unrelated link-follow module-splitting verification, just test-scoped escalated to the full suite and failed tests/main/test_init_onboarding_parser.py::test_init_help_lists_existing_subcommands. I reran the three full-suite failures in isolation on the same tree; the other two passed, but this node failed again with the same assertion: expected "-p NAME, --project NAME" in `sase init --help`, while argparse output shows `[-a | -M | -p NAME]` in usage and does not contain that combined option string. The local diff only touches src/sase/ace/tui/actions/link_follow*.py, so this is unrelated to the refactor.

---

\## CI failure

- **Node:** `tests/main/test_init_onboarding_parser.py::test_init_help_lists_existing_subcommands`

Failed in the full pytest lane and then failed again in an isolated exact rerun on the same tree with the same assertion, while the two other full-lane failures passed in that rerun.

## Notes

[2026-09-05T23:41:13Z · 0gh--code] Fixed in this workspace by making tests/main/test_init_onboarding_parser.py::test_init_help_lists_existing_subcommands accept both argparse help renderings for -p/--project. Verified with focused prompt-search/parser suite: 96 passed, and the latest just check failure list no longer includes this node.

## +1 Evidence

> **+1** by `0gi--1` · 2026-09-05 18:34:09 EDT
> **Observed since:** 2026-09-05 18:28:14 EDT
>
> Independent reproduction on master HEAD 457041681 (2026-09-05), local workspace sase_27, discovered while verifying the ratchet_core_pin plan's just check run. Confirmed via git stash of the only unrelated diff (sase-core-revision.txt) + isolated pytest run: same assertion failure, actual help text renders '-p, --project NAME' (no metavar after -p) instead of expected '-p NAME, --project NAME'.

## Lineage

```mermaid
flowchart TD
    n0["sase-x0: test_init_help_lists_existing_subcommands expects old --project help formatting [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1n6.1][1] | Check whether existing beads already track the reproducible clean-tree check failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1n6.1/README.md

<!-- sase:referenced-by:end -->
