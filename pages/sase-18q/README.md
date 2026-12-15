# Bead: sase-18q — just check fails at lint (mypy): tools/sase\_core\_wheel\_cache \_identity\_lock and acquired\_lock typing (2 errors)

[Bead Pages](../README.md) / sase-18q

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-18i.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-18i.land.md) · **Size:** small
**Created:** 2026-09-24 22:18:14 EDT · **Closed:** 2026-10-26 13:53:10 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-iw][1] | sase-iw added the extensionless-tools mypy gate (typecheck_extensionless_tools) that reports this error |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-iw/README.md

<!-- sase:links:end -->

## Description

`just check` (sase tool run check) fails at `lint (mypy)` on a tree whose diff does not touch `tools/`. The first mypy command (`mypy` over `src`) passes ("no issues found in 4966 source files"); the second (`tools/typecheck_extensionless_tools --mypy .venv/bin/mypy`) reports two errors in one file:

\```
tools/sase_core_wheel_cache:433: error: Argument 1 to "contextmanager" has incompatible type "def _identity_lock(cache_root: Path, identity: CacheIdentity, *, timeout_seconds: float) -> object"; expected "def (cache_root: Path, identity: CacheIdentity, *, timeout_seconds: float) -> Iterator[Never]"  [arg-type]
tools/sase_core_wheel_cache:604: error: Need type annotation for "acquired_lock"  [var-annotated]
\```

Likely root cause: `_identity_lock` is annotated `-> object` but is wrapped with `@contextmanager`, which needs an `Iterator`/`Generator` return annotation; the missing annotation on `acquired_lock` at line 604 follows from it. `tools/sase_core_wheel_cache` was last touched by adebe400d ("cache xprompt lsp build artifacts").

Impact: mypy is the first lint gate that `just check` runs after ruff, so this masks every later gate (test waits, symvision, SASE validation, and the scoped test lane) for every agent until it is fixed. Found while verifying an unrelated plan-approval tale at master 4858f20a2. Rerun with `sase tool run check` or directly: `.venv/bin/python tools/typecheck_extensionless_tools --mypy .venv/bin/mypy`.

---

\## CI failure

- **Node:** `lint (mypy): tools/sase_core_wheel_cache:433,604`

Deterministic static type errors in a file no local change touches: mypy reports the same two errors on every run of tools/typecheck_extensionless_tools, and the src mypy pass is clean.

## Notes

[2026-10-26T17:53:10Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tools/sase_core_wheel_cache:434 _identity_lock is now annotated '-> Iterator[bool]' under @contextlib.contextmanager, so both reported mypy errors are gone, and lint (mypy incl. typecheck_extensionless_tools) is green in Master Gate 40335100398 at HEAD.

## +1 Evidence

> **+1** by `sase-18g.land` · 2026-09-24 23:09:42 EDT
> **Observed since:** 2026-09-24 21:28:45 EDT
>
> Independent repro by sase-18g.land: sase tool run -k check at eb6407355 fails lint (mypy) with the same two tools/sase_core_wheel_cache errors (lines 433 and 604); also proposed by sase-18g.3 note #3 on a clean base.

## Lineage

```mermaid
flowchart TD
    n0["sase-18q: just check fails at lint (mypy): tools/sase_core_wheel_cache _identity_lock and acquired_lock typing (2 errors) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17m.4.1.land][1] | Check whether current mypy failure duplicates wheel-cache typing report | 1 |
| read-by | [agent:sase-1le.20.1.11][2] | Need to confirm whether the existing mypy failure task tracks these extensionless tool errors | 1 |
| read-by | [agent:sase-1le.20.1.7][3] | Need to confirm whether an existing task tracks the clean-base extensionless-tool typecheck failure | 1 |
| read-by | [agent:sase-1le.20.1.8][4] | Check whether the existing mypy task has the same root cause as the tool errors found by just check | 1 |
| read-by | [agent:sase-1le.20.1.9][5] | Identify the existing tracker for clean-base extensionless-tools mypy failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.4.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1le.20.1.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1le.20.1.7/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1le.20.1.8/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1le.20.1.9/README.md

<!-- sase:referenced-by:end -->
