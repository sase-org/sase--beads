# Bead: sase-18c — Hidden subcommands (monitor \_supervise, tool \_adopt) still show as '==SUPPRESS==' rows in group --help

[Bead Pages](../README.md) / sase-18c

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17p.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17p.land/README.md) · **Size:** small
**Created:** 2026-09-24 16:17:50 EDT

## Description

Found by the sase-17p land agent (2026-09-24, master 682089c84, Python 3.14 venv).

Hidden internal subcommands registered with `subparsers.add_parser(NAME,
help=argparse.SUPPRESS)` are still listed in their group's help, with the literal
placeholder text:

    $ sase monitor --help
      {list,show,resume,start,stop}
        _supervise          ==SUPPRESS==
    $ sase tool --help
      {list,run,runs,show,stop,wait}
        _adopt              ==SUPPRESS==

The explicit `metavar=` on the subparsers action keeps them out of the usage line and the
`{...}` choice list, but argparse still creates a `_ChoicesPseudoAction` row for every
`add_parser(..., help=...)` call and renders `==SUPPRESS==` as its help text. The
existing tests only assert the usage line and the `{...}` string (see
tests/main/test_parser_monitor.py::test_monitor_group_help_lists_sorted_visible_subcommands
and tests/main/test_parser_tool.py::test_tool_help_advertises_implemented_verbs), so
they miss the row.

Fix: one shared parser helper that registers a hidden subcommand without a help row.
Either omit `help=` and drop the pseudo action from the subparsers action's
`_choices_actions`, or filter SUPPRESS rows in the shared help formatter. Use it for
`monitor _supervise` and `tool _adopt`, and audit the other `help=argparse.SUPPRESS`
add_parser calls. Extend both help tests to assert that no `==SUPPRESS==` text and no
hidden verb appear anywhere in the group help.

---

\## Bug

- **Location:** `src/sase/main/parser_monitor.py (_supervise add_parser); src/sase/main/parser_tool.py (_adopt add_parser)`

Run 'sase monitor --help' or 'sase tool --help' and look at the subcommand rows: '_supervise ==SUPPRESS==' / '_adopt ==SUPPRESS==' are listed.

Cosmetic but user-facing: every group help advertises internal worker entry points and a raw argparse sentinel string.

## +1 Evidence

> **+1** by `sase-1jx.land` · 2026-10-12 14:48:18 EDT
> **Observed since:** 2026-10-12 14:21:29 EDT
>
> Independent repro by sase-1jx land agent on master 101c853939: 'sase project --help' lists activate/archive/close/deactivate legacy aliases as '==SUPPRESS==' rows (parser_project.py SUPPRESS loop from f47815df31, sase-5w.1). Same root cause as monitor _supervise / tool _adopt; the shared hidden-subcommand helper should also cover parser_project.py's hidden legacy aliases.

## Lineage

```mermaid
flowchart TD
    n0["sase-18c: Hidden subcommands (monitor _supervise, tool _adopt) still show as '==SUPPRESS==' rows in group --help [ready]"]
```
