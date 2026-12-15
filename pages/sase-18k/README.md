# Bead: sase-18k — test\_ctrl\_e\_moves\_to\_line\_end\_while\_completion\_remains\_open fails: ctrl+e leaves file completion inactive

[Bead Pages](../README.md) / sase-18k

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0rt](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0rt/README.md) · **Size:** large
**Created:** 2026-09-24 19:24:38 EDT · **Closed:** 2026-10-26 13:53:03 EDT

## Description

Found while verifying an unrelated glossary/Services-tab wording change. It fails at
origin/master 33e41c72e (with that change applied; the change touches no prompt-input
code) and at fdc3e3caf with the change stashed to a clean tree, so it does not come from
the change under test.

`tests/ace/tui/widgets/test_prompt_file_completion.py::TestPromptFileCompletion::test_ctrl_e_moves_to_line_end_while_completion_remains_open`
fails at line 445:

    assert ta._file_completion_active is True
    AssertionError: assert False is True

The test presses `ctrl+t` (file completion opens, `_file_completion_active` is True),
then `ctrl+e`, and expects the cursor to move to line end while the completion menu
stays open. After `ctrl+e` completion is no longer active.

Root cause not established. Candidate: 307da2dac ("feat(ace): accept completion menus
with ctrl-f") rewrote the completion accept key handling in
`src/sase/ace/tui/widgets/_prompt_text_area_key_handling.py` and edited ~55 lines of this
same test file, so either the key handler now treats `ctrl+e` as an accept/close, or the
test was only partly migrated. A bisect against 307da2dac^ was attempted but did not
produce a usable result, so treat this as a lead, not a finding.

Not in any existing bead or active epic: sase-18f/sase-17x cover the lint gates and the
command-line feature, sase-184 covers the monitor-section prompt-panel tests, and the
other failing prompt-panel tests are CardPart-shaped (recorded on epic sase-17d).

---

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_prompt_file_completion.py::TestPromptFileCompletion::test_ctrl_e_moves_to_line_end_while_completion_remains_open`

Fails on every run: in the full widgets run, in isolated reruns of the file, and with the working tree stashed to a clean checkout, at both fdc3e3caf and 33e41c72e. It has never passed on a rerun of an unchanged tree.

## Notes

[2026-10-26T17:53:03Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/ace/tui/widgets/test_prompt_file_completion.py::TestPromptFileCompletion::test_ctrl_e_moves_to_line_end_while_completion_remains_open passes on HEAD (1 passed, -p no:randomly); Master Gate fast suite green at HEAD.

## +1 Evidence

> **+1** by `sase-18i.land` · 2026-09-24 22:16:51 EDT
> **Observed since:** 2026-09-24 21:24:57 EDT
>
> Independently reproduced 2026-09-24 on pristine master 4858f20a2 (my working tree stashed; unrelated plan-approval tale diff): the node fails deterministically in the escalated just test-scoped lane and again in a targeted rerun with no local changes. tests/ace/tui/widgets/test_prompt_file_completion.py::TestPromptFileCompletion::test_ctrl_e_moves_to_line_end_while_completion_remains_open.

## Lineage

```mermaid
flowchart TD
    n0["sase-18k: test_ctrl_e_moves_to_line_end_while_completion_remains_open fails: ctrl+e leaves file completion inactive [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0rt][1] | Confirm the filed bead's content is accurate | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0rt/README.md

<!-- sase:referenced-by:end -->
