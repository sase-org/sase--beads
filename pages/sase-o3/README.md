# Bead: sase-o3 — FlagTriage gate preview omits the flag's call sites, so the human deciding Remove/Extend/Keep cannot see where the flag is used

[Bead Pages](../README.md) / sase-o3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-nb.11.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-nb.11.land.md) · **Size:** medium
**Created:** 2026-08-16 22:19:41 EDT · **Closed:** 2026-08-24 13:26:40 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-nb][1] | the closed epic that shipped the FlagTriage gate (phase sase-nb.6) and 'sase flag show''s call-site scan (phase sase-nb.7). The scan this task should reuse already exists; only the gate preview lacks it. |
| related | [bead:sase-pp][2] | 'FlagTriage gate preview omits the flag's call sites'. Same flag-lifecycle surface and likely the same files; a fix here that changes when a flag bead becomes live would change what FlagTriage previews. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nb/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pp/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY: phase bead sase-nb.6 (2026-08-16T22:31:02Z) during epic sase-nb ('Feature flags whose removal is a bead, a deadline, and a gate'); triaged and filed by the sase-nb land agent at close.

PROBLEM: the FlagTriage gate asks the owner to choose Remove / Extend / Keep / Close for a flag whose removal deadline has passed, but its reviewed preview (src/sase/bead/_flag_gate_preview.py::render_flag_triage_preview) renders only the thresholds warning block, the definition's description, the bead description, and optional notes. It never names the code that reads the flag, so the owner answers 'should the enabled branch win?' without seeing how many branches exist or where they are.

The data already exists: src/sase/feature_flags/references.py::find_flag_call_sites locates non-test call sites for a registered flag, and 'sase flag show' already renders them (src/sase/feature_flags/cli.py:47,156,438,488). Only the gate preview is missing them.

WHY IT IS NOT A ONE-LINER (from the proposing bead): the FlagTriage contract byte-compares the rendered preview against the adapter's spec, so the preview cannot scan a mutable working tree at render time -- two renders of the same gate would disagree as soon as a commit lands. The call sites have to be captured into the gate's persisted payload when the gate is created (sase.bead.flag_gate.create_flag_triage_gate / _flag_gate_spec.build_flag_triage_gate_spec), then rendered from that frozen list, the same way every other payload-derived field is.

SCOPE: add a payload-captured call-site list to the flag triage gate spec, render it as a preview section, keep the byte-comparable preview contract and the strict spec validation in src/sase/notification_gates/kind_validation/flag_triage.py intact, and extend the existing gate tests (tests/test_bead/test_flag_gate_preview.py, test_flag_gate.py) to pin the new section. Decide what happens when the scan finds zero call sites -- that is itself a signal worth showing.

## Notes

[2026-08-17T02:20:15Z · sase-nb.11.land] RELATED: sase-nb — the closed epic that shipped the FlagTriage gate (phase sase-nb.6) and 'sase flag show''s call-site scan (phase sase-nb.7). The scan this task should reuse already exists; only the gate preview lacks it.

[2026-08-25T22:02:07Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-nb

## Lineage

```mermaid
flowchart TD
    n0["sase-o3: FlagTriage gate preview omits the flag's call sites, so the human deciding Remove/Extend/Keep cannot see where the flag is used [closed]"]
```
