# Bead: sase-15x — Codex usage probe leaks sase-codex-usage-\* tempdirs outside the managed tmp root, tripping the tmp-leak guard

[Bead Pages](../README.md) / sase-15x

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-14y.land` · **Size:** medium
**Created:** 2026-09-21 19:53:30 EDT

## Description

Proposed by sase-14y.2 (PROPOSED FOLLOW-UP note #6, 2026-09-21) and routed by the sase-14y land agent.

`collect_codex_usage` in `src/sase/llm_provider/usage/codex_collector.py:72` creates its
app-server cwd with a raw `tempfile.TemporaryDirectory(prefix="sase-codex-usage-")`, bypassing
`sase.core.paths.get_sase_managed_tmpdir`. When a codex usage probe is still running (or its
cleanup has not run) at test teardown, the `sase-codex-usage-*` dir lands in the system temp
root and the tmp-leak guard (`tests/_tmp_leak_guard.py`) fails intermittently. During the
sase-14y.2 golden refresh this blocked `just fix-tui-screenshots` until goldens were banked with
`SASE_TMP_LEAK_GUARD_DISABLED=1`.

Fix: create the cwd under `get_sase_managed_tmpdir(...)` (and make cleanup robust on every exit
path), then add a regression test.

---

\## Bug

- **Location:** `src/sase/llm_provider/usage/codex_collector.py:72`

Run the visual lane / fix-tui-screenshots on a host with the codex CLI; the tmp-leak guard intermittently reports sase-codex-usage-* dirs left in the system temp root (observed by sase-14y.2 on 2026-09-21).

Intermittently fails the tmp-leak guard and blocks golden banking; forces SASE_TMP_LEAK_GUARD_DISABLED workarounds.

## Lineage

```mermaid
flowchart TD
    n0["sase-15x: Codex usage probe leaks sase-codex-usage-* tempdirs outside the managed tmp root, tripping the tmp-leak guard [ready]"]
```
