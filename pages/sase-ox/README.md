# Bead: sase-ox — Complete #xprompt, %directive, and @ref references inside sase run's prompt text

[Bead Pages](../README.md) / sase-ox

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-oc.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oc.land/README.md) · **Size:** large
**Created:** 2026-08-17 16:09:33 EDT · **Closed:** 2026-08-24 13:27:25 EDT

## Description

Recorded as deliberately deferred by epic plan sase-oc (plan:202608/cli_completion.md, 'Deferred' section) and filed by that epic's land agent per the discovered-work rule. Also documented for users under docs/completion.md#deferred.

TODAY: 'sase run <TAB>' completes the PROMPT argument as a whole word — native file paths plus stored xprompt names, wired through the RUN_PROMPT_SLOT special case in src/sase/completion/kinds.py and handled explicitly by all three emitters. Completing a reference embedded inside a longer prompt string does nothing.

WANTED: typing 'sase run "do X #co<TAB>"' offers xprompt names, '%<TAB>' offers directives, and '@<TAB>' offers artifact references — the same grammar ACE's prompt input already completes in-TUI.

WHY IT IS NOT SMALL: this is in-word completion, not slot completion. Each shell needs its own current-word introspection (zsh compsys can do it with a custom completer over $words/$CURRENT; bash needs COMP_POINT arithmetic; fish's commandline -ct is the closest), and the candidate sources (xprompt catalog, directive table, artifact index) must stay inside the candidates fast path's import-set and latency contracts. Reuse sase.completion.candidates rather than reaching for ACE's in-process completion code, which imports the forbidden set.

## Lineage

```mermaid
flowchart TD
    n0["sase-ox: Complete #xprompt, %directive, and @ref references inside sase run's prompt text [closed]"]
```
