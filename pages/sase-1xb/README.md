# Bead: sase-1xb — pytest --noconftest silently disables all home isolation, so tests write to the real ~/.sase

[Bead Pages](../README.md) / sase-1xb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m4--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m4.md) · **Size:** large
**Created:** 2026-12-12 10:02:43 EST · **Closed:** 2026-12-12 13:14:36 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-hu][1] | Earlier stale sase_core_rs binding defect; a broken binding import is what pushes agents to --noconftest |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-hu/README.md

<!-- sase:links:end -->

## Description

`pytest --noconftest` (and `-c /dev/null --noconftest`) silently disables every home guard this suite has. `HOME`/`SASE_HOME` isolation, the published `SASE_PYTEST_SANDBOX_DIR`, and the leak guards are all installed by `tests/conftest.py`, so without it tests read and write the account's real `~/.sase` with no warning.

Agents reach for the flag when the conftest import itself is broken, usually by a stale `sase_core_rs` binding. It was used on this repo in September, October, November, and December 2026.

What it cost on 2026-12-12: agent `sase-1x4.9` ran `pytest tests/completion/ --noconftest`. The install tests read the real `~/.sase/completion/stamp/*.json`, deleted the zsh, bash, and fish completion loaders those stamps named, and overwrote the stamps with pytest temp paths. zsh then silently fell back to a script from August.

The plan `plan:202612/fix_cli_completion.md` closed the hole for completion state only, by calling `assert_test_state_write_isolated` from the completion writers. Any other state writer without that call is still exposed.

Constraint for whoever designs the fix: the obvious remedy, a `-p tests.<plugin>` entry in `addopts`, was tried and rejected. It breaks both a bare `pytest` and runs started from a subdirectory, which work today.

Worth considering: guard the shared state-path helpers instead of each writer, and/or make a broken `sase_core_rs` conftest import fail with the real remedy (`just install-venv`) so nobody needs the flag.

---

\## Bug

- **Location:** `tests/conftest.py autouse isolation; src/sase/core/state_write_guard.py`

Use a throwaway `HOME`, never the real one. Point `HOME` at a temp directory, seed `~/.sase/completion/stamp/bash.json` and the script it names, then run `pytest tests/completion/ --noconftest` on a tree before the completion guard landed: the script is deleted and the stamp names a pytest temp path. On current master the completion writers refuse instead, but `tests/conftest.py`'s autouse isolation is still absent for every other state writer.


Any test that reaches an unguarded ~/.sase writer can corrupt or delete the developer's live SASE state, and nothing reports it.

## Notes

[2026-12-12T18:14:36Z · 1m7--code] Closed for every caller of sase_home(), not just the completion writers.

- Guard: while a test is running (PYTEST_CURRENT_TEST set), sase.core.paths.sase_home() raises for any path at or below the OS account's real ~/.sase unless it is inside the published SASE_PYTEST_SANDBOX_DIR. Collection and non-pytest processes are unaffected.
- Import-time bypass: BGCMD_STATE_DIR in src/sase/ace/tui/bgcmd.py was computed at import; it is now a function. An AST scan of src, tests, tools, and both plugin repos found no other module-level use of the state-path helpers.
- Incident tests: tests/test_pytest_isolation_guards.py reproduces both doors in nested pytest runs against a stand-in account: a probe file outside tests/ with --rootdir, and --noconftest. With the guard call removed, both fail; with it, both are refused and write nothing.
- Plugins: sase-github (355 tests) and sase-telegram (895 tests) got a SASE_HOME fixture and pass against this tree with the guard active.
- sase: just check escalated to the full suite: 64917 passed, 1 failed. The failure is the shard-table drift tracked by sase-14r, not this change.
- Live cleanup on athena: the leaked esc-republish state was moved to ~/.sase/rescue/20261212-leaked-esc-republish/, its ledger claim removed, and the indexes reconciled. The next agent_state_refresh run reported errors=0.

Left out: a clearer error when a stale sase_core_rs breaks the conftest import. That is a convenience, not part of the hole. Also not covered: state outside ~/.sase, and src/sase/axe/runner_auto_restart_doorbell.py, which must stay standard-library only.

## +1 Evidence

> **+1** by `1m7` · 2026-12-12 11:51:23 EST
> **Observed since:** 2026-12-12 11:29:51 EST
>
> Second incident on 2026-12-12, through a different door: no --noconftest involved. At 09:41 EST an agent in another workspace ran a probe test written to /tmp (pytest --rootdir . /tmp/test_probe_gate_failure.py) that imported helpers from tests/test_escalation_republish.py. pytest only loads conftest.py files above the test file, so tests/conftest.py never loaded and the fixtures wrote a fake 'esc-republish' project, an agent run, a chat, a gate lock, and an escalation publishing claim into the real ~/.sase. Impact: checks/agent_state_refresh has reported check_error on every tick since (9 errors in the 10:28 digest, 11 plus a surfaced project_failed in the 11:28 digest), and the fake project added 2 unreadable protection sources to the ACE run pruning notice. Feasibility of the bead's suggested fix: a fail-closed check in sase.core.paths.sase_home(), active only while PYTEST_CURRENT_TEST is set, had zero in-test hits across about 14,300 sase tests. The sase-github and sase-telegram suites do hit it (94 and 933 times) and pass fully once SASE_HOME is redirected.

## References

- [plan:202612/fix\_cli\_completion.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_cli_completion.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1xb: pytest --noconftest silently disables all home isolation, so tests write to the real ~/.sase [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1m7--code][1] | Plan step 7 closes this bead | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m7.md

<!-- sase:referenced-by:end -->
