# Bead: sase-cv — Full-suite run leaks a var/tmp/\<managed-root\>/opencode temp dir past the leak guard

[Bead Pages](../README.md) / sase-cv

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-cu](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-cu/README.md)
**Created:** 2026-07-31 19:27:32 EDT · **Closed:** 2026-08-01 08:17:26 EDT

## Description

While verifying the fix for sase-cu (flaky test_artifact_file_modal_copy_palette_formats_marked_sets_and_skips), I ran the full 'just test' / 'just check' suite three times in a row to confirm my fix held under xdist contention. The system-temp-leakage guard (tests/_tmp_leak_guard.py) failed 2 of the 3 runs with an identical report:

  /var/tmp/sase-<hash> (1 new):
    - opencode

This "opencode" directory is not in FOREIGN_ENTRY_PATTERNS (tests/_tmp_leak_guard.py), so the guard correctly flags it as suite-caused leakage. The real `opencode` CLI (a node-based binary) is present on PATH in this dev/agent environment (~/.config/nvm/versions/node/v22.14.0/bin/opencode), which is a strong hint: some test that touches sase's opencode provider integration (see src/sase/llm_provider/opencode.py, src/sase/llm_provider/_subprocess_opencode.py, or one of tests/test_llm_provider_opencode.py, tests/test_qwen_opencode_integration_polish.py, tests/test_xprompt_model_completion.py, tests/test_model_picker_options.py, tests/test_model_picker_aliases.py, tests/ace/tui/widgets/test_agent_list_provider_emoji_badges.py, tests/llm_provider/test_subprocess_parse_diagnostics.py) is not fully mocking subprocess execution and lets the real `opencode` binary run, which then writes its own cache/data directory into $TMPDIR (redirected to the sase-managed sandboxed root during pytest runs).

I did not chase down the exact call site — this is unrelated to the clipboard-modal fix I was assigned (sase-cu) and is genuinely distinct follow-up work. Worth bisecting with a PATH-stripped opencode shim (similar to the xclip/xsel/wl-copy logging-shim approach used in sase/repos/plans/202606/fix_x11_clipboard_test_leak.md) to find and mock the real call site.

## Lineage

```mermaid
flowchart TD
    n0["sase-cv: Full-suite run leaks a var/tmp/&lt;managed-root&gt;/opencode temp dir past the leak guard [closed]"]
```
