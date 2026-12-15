# Bead: sase-1gd — test\_machine\_bootstrap\_help\_has\_no\_secret\_cli\_value fails: argparse hyphen-wraps command-line and flat\_help leaves 'command- line'

[Bead Pages](../README.md) / sase-1gd

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eq.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md) · **Size:** small
**Created:** 2026-10-04 22:53:17 EDT · **Closed:** 2026-10-26 13:55:09 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1c1][1] | Green-master-CI epic; this deterministic parser help test failure is in the CI suite |
| related | [bead:sase-1eq.5.1.5][2] | Proposing phase: note #6 reproduced it on unmodified origin/master |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1c1/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1eq/sase-1eq.5.1.5.md

<!-- sase:links:end -->

## Description

Fails deterministically at master 404b0e2ac2 under Python 3.14.7, both in isolation and in a batch serial run. The `sase machine bootstrap` description (src/sase/main/parser_machine.py:286) is wrapped by argparse's HelpFormatter, which breaks on hyphens, so `format_help()` emits `never accepted as a command-\nline argument.` (colorized help). `tests/main/parser_help_helpers.py::flat_help` only does `" ".join(text.split())`, which yields `command- line`, so the assertion `"never accepted as a command-line argument" in bootstrap_help` fails. The test, the description text, and `flat_help` have not changed since 2026-09-08/11; the newer argparse wrap behavior exposed a latent helper bug. This is not intermittent.

Likely fix: make `flat_help` rejoin hyphen line breaks and strip ANSI before collapsing whitespace (for example `re.sub(r"-\n\s*", "-", text)`), or assert on a hyphen-free phrase. Audit other `flat_help` callers for the same latent wrap issue.

Proposed by phase sase-1eq.5.1.5 (note #6) and phase sase-1eq.5.1.6 (note #2), both of which reproduced it on clean origin/master. Triaged by the sase-1eq.5.1 land agent, which reproduced it again at 404b0e2ac2.

---

\## CI failure

- **Node:** `tests/main/test_parser_machine.py::test_machine_bootstrap_help_has_no_secret_cli_value`

Fails deterministically at master 404b0e2ac2 under Python 3.14.7, both in isolation and in a batch serial run. The `sase machine bootstrap` description (src/sase/main/parser_machine.py:286) is wrapped by argparse's HelpFormatter, which breaks on hyphens, so `format_help()` emits `never accepted as a command-\nline argument.` (colorized help). `tests/main/parser_help_helpers.py::flat_help` only does `" ".join(text.split())`, which yields `command- line`, so the assertion `"never accepted as a command-line argument" in bootstrap_help` fails. The test, the description text, and `flat_help` have not changed since 2026-09-08/11; the newer argparse wrap behavior exposed a latent helper bug. This is not intermittent.

Likely fix: make `flat_help` rejoin hyphen line breaks and strip ANSI before collapsing whitespace (for example `re.sub(r"-\n\s*", "-", text)`), or assert on a hyphen-free phrase. Audit other `flat_help` callers for the same latent wrap issue.

Proposed by phase sase-1eq.5.1.5 (note #6) and phase sase-1eq.5.1.6 (note #2), both of which reproduced it on clean origin/master. Triaged by the sase-1eq.5.1 land agent, which reproduced it again at 404b0e2ac2.

## Notes

[2026-10-26T17:55:09Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/main/test_parser_machine.py::test_machine_bootstrap_help_has_no_secret_cli_value passes on HEAD under py3.14.7, the interpreter that reproduced it (1 passed).

## Lineage

```mermaid
flowchart TD
    n0["sase-1gd: test_machine_bootstrap_help_has_no_secret_cli_value fails: argparse hyphen-wraps command-line and flat_help leaves 'command- line' [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1eq.5.1.land][1] | Verify new follow-up task links and status after creation | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md

<!-- sase:referenced-by:end -->
