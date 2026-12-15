# Bead: sase-1na — doctor model-macro scan exits on nested enum placeholders instead of returning JSON

[Bead Pages](../README.md) / sase-1na

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.12g](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.12g/README.md) · **Size:** medium
**Created:** 2026-10-20 10:27:18 EDT · **Closed:** 2026-10-20 13:54:42 EDT

## Description

Confirmed 2026-10-20 during the cross-machine log audit. _model_preset_tokens expands raw parameterized macro content with process_macro_references(content), whose default error path prints and sys.exit(1). The local and registry handlers catch Exception, so SystemExit escapes. The research_swarm template legitimately contains #research/audio(edition={{ audio_edition }}); a static scan must not treat its unbound placeholder as a concrete invalid enum value. Use raise_on_error=True, keep diagnostics JSON-clean, and distinguish parameterized non-presets from invalid concrete presets. Add tests for nested enum placeholders, genuinely invalid concrete model routes, and completion of later checks. Source is unchanged between workspace 1592f4dbc and installed 2648c7cdd. Bounded medium scope with the exact failing call identified.

---

\## Bug

- **Location:** `src/sase/doctor/checks_config_macros.py:_model_preset_tokens; src/sase/macro/processor.py:_abort_expansion`

On athena and apollo at sase 2648c7cdd, run sase doctor -C config.model_macros -j (apollo in zsh -lic). Exit 1 prints research/audio edition expects brief | full, got {{ audio_edition }}, with no JSON. Bare sase doctor -j has the same failure.

The default diagnostics bundle is unusable on both production hosts; subsequent checks never run.

## Notes

[2026-10-20T17:54:42Z · sase-1nf.5] doctor-macros phase: model-macro check expands with raise_on_error, skips parameterized placeholders (skipped_parameterized), warns on concrete broken presets, and registry converts SystemExit to ERROR; 6 new regression tests pass and sase tool run check is green

## +1 Evidence

> **+1** by `9b` · 2026-10-20 12:28:47 EDT
> **Observed since:** 2026-10-20 12:01:55 EDT
>
> Reproduced independently on apollo at about 16:00 UTC 2026-10-20 with the installed sase (Python 3.12.3): sase doctor -C config.model_macros -j exits 1 with the #research/audio edition error and prints no JSON. CI is unaffected because install-smoke and publish only run the scoped -C llm.default check.
>
> **References:** file:explicit:56d4cfee82043e7780893450

## References

- file:explicit:ad1e7ce90193b27acc2942c4
- file:explicit:56d4cfee82043e7780893450

## Lineage

```mermaid
flowchart TD
    n0["sase-1na: doctor model-macro scan exits on nested enum placeholders instead of returning JSON [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:12g][1] | Verify newly recorded repair tasks before marking them ready | 1 |
| read-by | [agent:9b][2] | Check status of follow-up tasks filed by the athena/apollo operational log audit to triage which issues remain open | 1 |
| read-by | [agent:sase-1nf.5][3] | Need acceptance for doctor-macros phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.12g/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.5/README.md

<!-- sase:referenced-by:end -->
