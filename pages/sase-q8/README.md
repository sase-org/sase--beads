# Bead: sase-q8 — test\_prompt\_insert\_ctrl\_j\_prefix\_is\_its\_own\_undo\_checkpoint splits one insert into multiple undo checkpoints under the full parallel lane

[Bead Pages](../README.md) / sase-q8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-pw.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-pw.land/README.md) · **Size:** large
**Created:** 2026-08-18 16:59:10 EDT · **Closed:** 2026-08-24 13:29:48 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | in-progress epic fixing the flake class rooted in process-global state leaking between tests. This node fails only under parallel contention, so if the cause turns out to be shared state rather than wall-clock undo coalescing, it belongs... |
| related | [bead:sase-q3][2] | its phase sase-q3.1 (c6bee0051, 'use vim editors for every typed freeform field') is the nearest recent change to the vim-editor family. It touched input_collection_modal.py, secret_vim_text_area.py, and typed_input_form.py only, not vim... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-q3/README.md

<!-- sase:links:end -->

## Description

`test_prompt_insert_ctrl_j_prefix_is_its_own_undo_checkpoint` asserts that a `ctrl+j`
bullet insert plus the characters typed after it form a single undo checkpoint, so one
`u` returns the buffer to `"- item\n- "`. Under the full parallel test lane the undo
instead stepped back a single character, leaving `"- item\n- ne"`.

Discovered while landing epic sase-pw. Passes reliably in isolation and serially; only
the parallel lane has reproduced it, once.

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_prompt_bullet_insert_editing.py::test_prompt_insert_ctrl_j_prefix_is_its_own_undo_checkpoint`
- **Repro:** `just test-scoped  # escalated to the full parallel lane`

**Fail:** 1 failure in the escalated full parallel lane (`just test-scoped`, which escalated
on `core-identity-changed`): 33728 passed, 13 skipped, 1 failed in 332.91s. The failure landed
on xdist worker `gw3`, at master HEAD `00e396be8` plus a 2-line import fix in
`src/sase/main/project_handler.py` (unrelated file, CLI handler only).

**Assertion:**

\```
async with PromptPage("- item", cursor=(0, 6), mode="insert") as page:
    await page.press("ctrl+j", "n", "e", "w", "escape")
    assert page.text == "- item\n- new"      # passed
    await page.press("u")
>   assert page.text == "- item\n- "
E   AssertionError: assert '- item\n- ne' == '- item\n- '
\```

So `u` undid only the final `w` instead of the whole `n`/`e`/`w` insert: the three
keystrokes did not coalesce into one undo checkpoint.

**Pass:** 4 consecutive isolated passes of the node on the same tree, plus the whole
43-test file serially (`-p no:randomly`, 43 passed in 7.68s). Fail rate observed: 1/5
under the parallel lane, 0/5 serially — it reproduces only under parallel contention.

**Hypothesis (unverified):** TextArea undo entries coalesce on a wall-clock threshold, so
under CPU contention the simulated `n`/`e`/`w` presses can straddle that window and split
one insert into multiple undo entries. If that is the cause, the fix belongs in the test
(drive the checkpoint deterministically) rather than in the widget.

**Not caused by the reporter.** Filed by the land agent for epic `sase-pw`
(current project from the VCS xprompt MRU). That epic touches
`sase.current_project`, `sase.ace.tui.project_styles`, the top-bar indicator, project
filter seeds, and `sase project current` — nothing in the prompt bar, vim mode, or undo.
The nearest recent change to the vim-editor area is `c6bee0051`
("use vim editors for every typed freeform field", bead sase-q3.1), but it only touched
`input_collection_modal.py`, `secret_vim_text_area.py`, and `typed_input_form.py` — not
`vim_text_area.py` and not the prompt input — so the link is topical, not causal.

## Notes

[2026-08-18T20:59:37Z · sase-pw.land] RELATED: sase-q3 — its phase sase-q3.1 (c6bee0051, 'use vim editors for every typed freeform field') is the nearest recent change to the vim-editor family. It touched input_collection_modal.py, secret_vim_text_area.py, and typed_input_form.py only, not vim_text_area.py or the prompt input, so it is a topical neighbor rather than a cause — but a fix that reaches shared VimTextArea undo machinery could collide with it.

[2026-08-18T20:59:52Z · sase-pw.land] RELATED: sase-j7 — in-progress epic fixing the flake class rooted in process-global state leaking between tests. This node fails only under parallel contention, so if the cause turns out to be shared state rather than wall-clock undo coalescing, it belongs to that epic's class.

[2026-08-25T22:04:14Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-q3

[2026-08-25T22:04:15Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j7

## Lineage

```mermaid
flowchart TD
    n0["sase-q8: test_prompt_insert_ctrl_j_prefix_is_its_own_undo_checkpoint splits one insert into multiple undo checkpoints under the full parallel lane [closed]"]
```
