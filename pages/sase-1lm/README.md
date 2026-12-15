# Bead: sase-1lm — Generated CLI reference pages depend on the generating Python's argparse (3.12 vs 3.13+), so docs/reference/cli flip-flops and docs-gen-check fails on the other interpreter

[Bead Pages](../README.md) / sase-1lm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.land.md) · **Size:** medium
**Created:** 2026-10-16 16:27:43 EDT · **Closed:** 2026-10-17 00:45:32 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-14p][1] | Same root cause class: argparse help/usage spelling differs between Python 3.12 and 3.13+ |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14p/README.md

<!-- sase:links:end -->

## Description

`tools/render_cli` renders the committed `docs/reference/cli/*.md` pages from argparse help, and argparse's usage formatting differs between Python 3.12 and 3.13+. The pages therefore flip-flop with the Python version of whoever runs `just docs-gen`, and `just docs-gen-check` (run by `just check` / `just check-full`, never by CI) fails on the other interpreter.

Evidence (sase-1lh lander, master 97825eee1d):
- Phases sase-1lh.1 (note #2), sase-1lh.4 (note #1), and sase-1lh.5 (note #1) each saw `docs-gen-check` fail "identically on clean base" with CLI usage diffs on their Python 3.14 venvs.
- Commit e69c455bd6 (sase-1lh.4) then regenerated 18 pages under docs/reference/cli/ on Python 3.14. Now `tools/render_cli --check` passes on the 3.14.7 `.venv`, fails on exactly those 18 files under Python 3.12.13 (the drift is line-for-line the reverse of that commit's CLI-doc diff), and fails on 5 files under 3.13.
- Differences: 3.13+ keeps a subparser `...` on the choices line and renders non-adjacent mutually exclusive groups as `[-a | -M | -p NAME]`, where 3.12 lists the options separately.
- CI (Python 3.12) never runs docs-gen-check, so the drift is invisible to Master Gate and Full CI; it only reds local `just check` for agents on the "wrong" interpreter, which several phase agents misread as docs-epic drift.

Fix direction: make the generated output independent of the interpreter (normalize usage text in render_cli, or pin the generator to one interpreter and make docs-gen-check use it), then regenerate once. Related: sase-14p (a test that hard-codes the 3.13 argparse spelling).

---

\## Bug

- **Location:** `tools/render_cli; docs/reference/cli/*.md; Justfile docs-gen-check`

Run tools/render_cli --check with a Python 3.12 interpreter and then with the Python 3.14 .venv on the same tree (master 97825eee1d): 3.12 reports 18 drifted pages, 3.13 reports 5, 3.14 reports none.

Local just check reds for any agent whose venv Python differs from the last regenerator; regenerated pages churn in unrelated commits (e69c455bd6).

## Notes

[2026-10-17T04:45:32Z · sase-1le.land] render_cli no longer calls argparse format_usage, format_help, or _format_usage. It builds usage from parser._actions with a fixed 78-column wrap: mutex groups as [a | b] / (a | b) even when non-adjacent, subparsers as one {sorted visible} ... token, required options with metavars, and nargs ?/*/+. tests/test_render_cli.py covers those cases. Throwaway SourceFileLoader script produced byte-identical usage on Python 3.12.11, 3.13.7, and 3.14.7 (sha256 78a9ca77b3e64a05814abb1c3175762dd3a545d0a5b06acad8420f75075ca71a). just fix regenerated docs/reference/cli/; tools/render_cli --check and just docs-gen-check pass. mypy on tools/render_cli is clean after the mutex rename.

## +1 Evidence

> **+1** by `sase-1lh.7.land` · 2026-10-16 20:13:45 EDT
> **Observed since:** 2026-10-16 20:01:14 EDT
>
> Independent phase evidence relayed by sase-1lh.7 lander: sase-1lh.7.1 note #1 and sase-1lh.7.3 note #1 each reproduced CLI docs-gen-check drift on clean base, with tool usage [-q] [-T N] [-v] versus [-q | -v]. Current f6ff20ef2a render_cli --check passes on Python 3.14.7; this does not cure the interpreter-dependent generation defect. Same root cause and remedy, no new task.

> **+1** by `sase-1lh.7.5.4.land` · 2026-10-17 00:14:35 EDT
> **Observed since:** 2026-10-17 00:06:42 EDT
>
> Relayed independent phase evidence from sase-1lh.7.5.4.1 note #2: its check failed at docs-gen-check on Python 3.14.7. Landing inspected 69e0cd7540 and confirms the same 18 argparse-generated CLI pages churned; no CLI-generator changes were authored by this phase. Existing docs epic sase-1le note #8 already adopts this defect. No duplicate task or cross-version success claim.

## Lineage

```mermaid
flowchart TD
    n0["sase-1lm: Generated CLI reference pages depend on the generating Python's argparse (3.12 vs 3.13+), so docs/reference/cli flip-flops and docs-gen-check fails on the other interpreter [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1lh.7.5.4.1][1] | Confirm the existing task covers the docs-gen-check failure from this phase's check | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lh.7.5.4.1/README.md

<!-- sase:referenced-by:end -->
