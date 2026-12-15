# Bead: sase-13x — Consolidate the duplicate console-script resolvers (chop runner, mobile gateway, service host) into one shared helper

[Bead Pages](../README.md) / sase-13x

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0o1--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0o1.md) · **Size:** large
**Created:** 2026-09-20 11:34:39 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-11w][1] | Same failure class (bare console-script names at spawn seams); its sase-telegram fix touches the resolve_console_script copy this task would consolidate |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-11w/README.md

<!-- sase:links:end -->

## Description

Tech-debt follow-up from the service-host console-script resolution tale: four near-identical PATH/interpreter-sibling resolvers now exist.

---

\## Feature proposal

Fold the duplicate "resolve a bare console-script name" logic into one shared helper so a
future plugin-script fix lands in one place instead of four.

Today the same PATH-then-interpreter-sibling fallback exists as separate implementations:

- `src/sase/axe/chop_script_runner.py` `discover_chop_script` (search dirs -> interpreter
  sibling -> PATH; returns `Path | None`)
- `src/sase/integrations/mobile_gateway.py` `_resolve_gateway_command` (PATH ->
  `_python_environment_command`, with Rust-target fallbacks)
- `src/sase/service/executable.py` `resolve_launcher_argv` (PATH -> interpreter sibling,
  returns argv plus a diagnostic; added by plan
  `202609/service_host_console_script_resolution.md`)
- sase-telegram `src/sase_telegram/executables.py` `resolve_console_script` (a separate
  repo, so it needs a released core API or a deliberate keep-separate decision)

Note the lookup order differs: `discover_chop_script` is sibling-first, the gateway and
service host are PATH-first. Any consolidation must either preserve each caller's order or
make the change of order explicit and safe (PATH-first is purely additive; sibling-first
can change which executable a name resolves to).

Acceptance sketch: one helper in a neutral module with injected `which_fn` / interpreter
(the style of `sase/uv_tool/detect.py`), each in-repo caller migrated with its existing
tests passing unchanged, and a recorded decision on the sase-telegram copy.


The service-host fix (telegram_receiver crash-looping on `[Errno 2] ... 'sase_job_tg_inbound'`)
had to stay a small, reviewable tale. The resolvers have different signatures
(`search_dirs`, Rust-target fallbacks, argv vs `Path` results, differing lookup order), so
folding them together in that change would have made it unreviewable and risked changing
which executable already-working launchers resolve to. The plan explicitly directed filing
this as a follow-up.

## Lineage

```mermaid
flowchart TD
    n0["sase-13x: Consolidate the duplicate console-script resolvers (chop runner, mobile gateway, service host) into one shared helper [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6p.plan--code][1] | Check overlap with shared-helper families | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6p.plan.md

<!-- sase:referenced-by:end -->
