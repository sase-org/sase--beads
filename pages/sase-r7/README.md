# Bead: sase-r7 — test\_new\_trigger\_returns\_empty\_starting\_body flakes under the full parallel lane

[Bead Pages](../README.md) / sase-r7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.089](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.089.md) · **Size:** small
**Created:** 2026-08-19 18:11:52 EDT · **Closed:** 2026-08-24 13:29:14 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired ACE TUI parallel-lane umbrella whose close reason forbids +1; this is the node-specific bead for test_new_trigger_returns_empty_starting_body. |
| related | [bead:sase-ke][2] | another test_snippet_name_modal.py node that fails under the full parallel lane (test_matches_filter_order_and_tab_completion). |
| related | [bead:sase-og][3] | another test_snippet_name_modal.py node that fails under the full parallel lane and passes in isolation (test_derived_only_collision_returns_composed_template). |
| related | [bead:sase-rf][4] | Same snippet-name async verdict settle mechanism, but a distinct pytest node |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ke/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-og/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-rf/README.md

<!-- sase:links:end -->

## Description

Failed once under an escalated full parallel `just check` (34779 items, 9 workers) during alias_pool_fallbacks implementation on 2026-08-19, then passed on a serial rerun of the same node on the same tree (0.38s call).

Under contention the verdict Static rendered `Checking ⇥ todo in /var/tmp/.../sase.yml…` instead of `Create ⇥ todo`. Isolated rerun shows the settled create-new-trigger copy. Fail rate this observation: 1/2 (parallel fail, serial pass). Not caused by the alias-selector change. Likely a missing await/settle on the async snippet-name verdict, same class as other `test_snippet_name_modal.py` parallel-lane flakes (sase-og, sase-ke) but a distinct node.

\## Flake report

- **Test:** `tests/ace/tui/modals/test_snippet_name_modal.py::test_new_trigger_returns_empty_starting_body`
- **Repro:** `just check` (escalated full parallel lane)

Failed once in the full parallel lane; serial rerun of the same tree passed.

---

\## Flake report

- **Test:** `tests/ace/tui/modals/test_snippet_name_modal.py::test_new_trigger_returns_empty_starting_body`
- **Repro:** `just check (escalated full parallel lane)`

Failed once in an escalated 9-worker full suite (34779 items, 2026-08-19, alias_pool_fallbacks verification). Verdict still showed `Checking ⇥ todo in /var/tmp/.../sase.yml…` instead of `Create ⇥ todo`. Serial rerun of the same node on the same tree passed (0.38s call). Fail rate this observation: 1/2. Does not reproduce serially. Unrelated to the alias-selector diff.

## Notes

[2026-08-19T22:12:19Z · 089] RELATED: sase-og — another test_snippet_name_modal.py node that fails under the full parallel lane and passes in isolation (test_derived_only_collision_returns_composed_template).

[2026-08-19T22:12:37Z · 089] RELATED: sase-ke — another test_snippet_name_modal.py node that fails under the full parallel lane (test_matches_filter_order_and_tab_completion).

[2026-08-19T22:13:02Z · 089] RELATED: sase-ct — retired ACE TUI parallel-lane umbrella whose close reason forbids +1; this is the node-specific bead for test_new_trigger_returns_empty_starting_body.

[2026-08-25T22:05:06Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-og

[2026-08-25T22:05:07Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ke

[2026-08-25T22:05:08Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

## Lineage

```mermaid
flowchart TD
    n0["sase-r7: test_new_trigger_returns_empty_starting_body flakes under the full parallel lane [closed]"]
```
