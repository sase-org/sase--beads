# Bead: sase-174 — test\_no\_ref\_prefix\_dispatch fails: jump engine dispatches on ref: prefix in \_link\_follow\_targets.py and artifacts\_navigation.py

[Bead Pages](../README.md) / sase-174

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-170.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-170.land/README.md) · **Size:** small
**Created:** 2026-09-23 15:35:31 EDT · **Closed:** 2026-10-26 13:52:41 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16t][1] | Closed epic whose phase sase-16t.8 (e3c2a7788) introduced the offending ref: dispatch; its note #3 relays this failure |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16t/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/ace/tui/artifacts_contract/test_no_ref_prefix_dispatch.py::test_behavioral_modules_do_not_dispatch_on_ref_prefix`

Deterministic contract failure on master `1230ed8da`. It fails in the full scoped lane and
alone (`pytest -n0` on the single node), with the working tree's sase-170 landing edits
unrelated to the flagged files.

Offenders (behavioral `ref:` pane-id prefix dispatch that the Artifacts contract forbids):

- `src/sase/ace/tui/actions/_link_follow_targets.py:165` — `if not pane_id.startswith("ref:"):`
- `src/sase/ace/tui/actions/artifacts_navigation.py:112` — `target_pane.startswith("ref:")`
- `src/sase/ace/tui/actions/artifacts_navigation.py:146` — `pane_key.startswith("ref:")`

Both were introduced by `e3c2a7788` (sase-16t.8, "one engine for every jump"). The
sase-16y land agent relayed this as a DISCOVERED ISSUE on sase-16t (note #3) three
minutes after sase-16t had already closed, and the sase-16t landing commit `813f42a53`
repaired the sibling `link_trail` and `query_profile_reference` failures but not this one,
so nobody owns it now.

Fix: route these branches through the declared Artifacts tab contract API
(`_artifact_tab_contract.py` / `_artifact_tab_model.py` helpers that already parse the
`ref:<kind>` encoding) instead of string-prefix dispatch. Only extend `_ALLOWLIST` if a
line is genuinely identity parsing rather than pane dispatch, with a comment saying why.

---

\## CI failure

- **Node:** `tests/ace/tui/artifacts_contract/test_no_ref_prefix_dispatch.py::test_behavioral_modules_do_not_dispatch_on_ref_prefix`

Static source scan; fails identically in the full lane and alone on an unchanged tree because three committed lines match the forbidden ref: dispatch regex.

## Notes

[2026-10-26T17:52:41Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/ace/tui/artifacts_contract/test_no_ref_prefix_dispatch.py passes on HEAD (part of the 2 passed in a focused run); the ref: prefix dispatch offenders are gone.

## +1 Evidence

> **+1** by `sase-171.land` · 2026-09-23 16:56:19 EDT
> **Observed since:** 2026-09-23 15:35:46 EDT
>
> Independent reproduction by sase-171.land at master 983965361: tests/ace/tui/artifacts_contract/test_no_ref_prefix_dispatch.py::test_behavioral_modules_do_not_dispatch_on_ref_prefix fails in the escalated full test-scoped lane and in isolation on a pristine tree (git stash); unrelated to sase-171 files.

> **+1** by `sase-16z.9.land` · 2026-09-23 17:58:00 EDT
> **Observed since:** 2026-09-23 17:47:53 EDT
>
> Reproduced by sase-16z.9 land agent at master ee6f7c064 (reported by sase-16z.9.3): offenders include actions/artifacts_navigation.py and the _link_follow_targets.py module.

> **+1** by `sase-17m.3.1.land` · 2026-09-24 11:37:04 EDT
> **Observed since:** 2026-09-24 10:51:12 EDT
>
> Independent repro by sase-17m.3.1 land agent at master 77e0cfb6c (2026-09-24): full just test lane (sase tool run test 09a0fb945e88) fails tests/ace/tui/artifacts_contract/test_no_ref_prefix_dispatch.py::test_behavioral_modules_do_not_dispatch_on_ref_prefix with offenders actions/artifacts_navigation.py + _link_follow_targets.py; also fails on the pre-epic tree bb81b993a^, so unrelated to the agent-session rename.

> **+1** by `sase-18i.land` · 2026-09-24 22:17:23 EDT
> **Observed since:** 2026-09-24 21:24:57 EDT
>
> Independently reproduced 2026-09-24 on pristine master 4858f20a2 (my working tree stashed; unrelated plan-approval tale diff): the node fails deterministically in the escalated just test-scoped lane and again in a targeted rerun with no local changes. tests/ace/tui/artifacts_contract/test_no_ref_prefix_dispatch.py::test_behavioral_modules_do_not_dispatch_on_ref_prefix.

## Lineage

```mermaid
flowchart TD
    n0["sase-174: test_no_ref_prefix_dispatch fails: jump engine dispatches on ref: prefix in _link_follow_targets.py and artifacts_navigation.py [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1n6.5.1.5.2.1.1--1][1] | Cite the existing no_ref_prefix_dispatch tracker in a PROPOSED FOLLOW-UP | 1 |
| read-by | [agent:sase-1nf.10.1.1][2] | Cite existing beads for baseline check failures before closing retry-policy | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1n6.5.1.5.2.1.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.1/README.md

<!-- sase:referenced-by:end -->
