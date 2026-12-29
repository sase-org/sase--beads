# Bead: sase-276 — chezmoi: doctl\_login\_test.sh hangs when just check runs from a terminal

[Bead Pages](../README.md) / sase-276

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md) · **Size:** xsmall
**Created:** 2026-12-29 09:11:02 EST

## Description

Proposed by phase bead sase-26s.1.6 (note 1). The sase-26s.1 land agent confirmed the cause in the source.

run_doctl_login calls `bash "$SCRIPT" "$@"` without redirecting stdin when USE_INPUT is not 1 (line 170). From a terminal, the script under test then finds a real one and waits for a token to be typed.

Fix: add `< /dev/null` to that call. The tests that send input already pipe it in.

---

\## Bug

- **Location:** `chezmoi repo: tests/bash/doctl_login_test.sh:170 (run_doctl_login)`

In the chezmoi repo, run `just test-bash` from a terminal. test_no_token_without_terminal_never_prompts waits forever for token input. With stdin closed, the suite passes.

just check and just test-bash never finish for a person or an agent that has a terminal attached.

## Lineage

```mermaid
flowchart TD
    n0["sase-276: chezmoi: doctl_login_test.sh hangs when just check runs from a terminal [open]"]
```
