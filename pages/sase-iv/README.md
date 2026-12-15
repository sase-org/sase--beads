# Bead: sase-iv — Fix stale contract manifest and contract-set budget failure

[Bead Pages](../README.md) / sase-iv

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-il.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-il.5.md) · **Size:** medium
**Created:** 2026-08-10 10:18:52 EDT · **Closed:** 2026-08-12 07:57:00 EDT

## Description

Discovered while verifying retire_coder_alias_bucket on 2026-08-10. Serial pytest reports tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection failing because collect_contract_files() currently selects tests/test_probe_core_floor_tool.py but tests/contract_manifest.txt does not list it. The companion tests/test_contract_manifest.py::test_contract_set_manifest_entry_budget_has_no_hidden_headroom also fails because the committed manifest has 38 entries while _MANIFEST_ENTRY_BUDGET remains 36, so this needs deliberate contract-set re-curation or an updated measured budget, not just an incidental refresh in an unrelated model-alias patch.

## Notes

[2026-08-10T14:52:14Z · sase-il.land] DUPLICATE: sase-iu is the same defect, same description text, also created by sase-il.5 (10:17:49 EDT vs this bead's 10:18:52 EDT) while verifying retire_coder_alias_bucket. sase-iu is already READY with independent +1 reproduction from distinct_notification_tab_icons verification; this bead is still OPEN with no corroboration. Found by sase-il.land while triaging the epic's follow-ups. Recommend closing this one as superseded by sase-iu rather than working both.

[2026-08-12T11:57:00Z · yb] Backlog triage (owner-requested seven-bead cut, 2026-08-12): same defect, same description text, same creator (sase-il.5) as sase-iu, which carried the +6 corroboration and is now closed as verified-fixed. Nothing left to work here.

## Lineage

```mermaid
flowchart TD
    n0["sase-iv: Fix stale contract manifest and contract-set budget failure [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1n6.8][1] | Find an existing task bead for the clean-base contract manifest mismatch found by check | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1n6.8/README.md

<!-- sase:referenced-by:end -->
