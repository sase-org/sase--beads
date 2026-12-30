# Bead: sase-28i — test\_publication\_without\_target\_warns\_but\_keeps\_primary\_successful fails in a checkout with untrusted local commands

[Bead Pages](../README.md) / sase-28i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.fleet-4p--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.fleet-4p.md) · **Size:** large
**Created:** 2026-12-29 22:39:14 EST

## Description

`tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful` fails every time on apollo in a checkout whose local commands are not trusted. It passes in the Master Gate.

The assertion looks for "skipped for repository '<checkout>'" but the captured warning starts with "Local commands in <checkout>/sase/sase.yml were skipped (no-acknowledgment)". The likely cause is that the test reads the first warning and an untrusted checkout emits this one first. That was not confirmed.

Seen at unmodified master 94034e7910, in a full run and twice alone. Found while checking bead fleet-4p.

---

\## Bug

- **Location:** `tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful`

In a sase checkout that has not been acknowledged with sase config trust allow, run .venv/bin/python -m pytest <that test>. The assertion on the warning text fails.

## Lineage

```mermaid
flowchart TD
    n0["sase-28i: test_publication_without_target_warns_but_keeps_primary_successful fails in a checkout with untrusted local commands [open]"]
```
