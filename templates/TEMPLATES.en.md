# Templates

Blank templates for the documents actually in use. Each template shows only the skeleton; replace the <placeholders> with your own household's or team's content.

## D01 — Operations-manual (rulebook) template

The skeleton of a rulebook: sections of rules, each rule written in the five-part format, so its reason, scope, and expiry survive later compression.

```text
<Rulebook title>
## <Section name>
### Rule <n> — <the conclusion, in one line>
- Conclusion:  <what to do, or what never to do>
- Reason:      <why; the failure this rule exists to prevent>
- Scope:       <where, when, and to what it applies>
- Expiry / failure condition:  <the condition under which this rule stops holding>
- Source:      <written from own experience / adopted from <source>; confirmed on <date>>
```

## D02 — Memory core-file template

The always-loaded core file: only the facts that must never be lost, plus the index that points to everything else.

```text
# Core memory — <whose memory this is>
## Always-keep zone
- <identity, household core, hard boundaries — one line each: the conclusion bundled with its reason>
## Categorized index
| Scene file | Path | Read it when |
|---|---|---|
| <work> | <path> | <the task touches work or schedules> |
| <daily life> | <path> | <the task touches home, family, or pets> |
| <new scene> | <path> | <add a row whenever a new scene file is created> |
Rule of the house: the core holds conclusions and pointers only; detail lives in the scene files and is never duplicated here.
```

## D03 — Scene-file set template

One file per life area, so a task loads only the scenes it touches.

```text
<area>.md — one file per life area; a starter set:
  work.md  daily-life.md  health.md  hobbies.md  gaming.md
  media.md  creative.md  finance.md  tech.md  communication.md
Inside each file: conclusions first, each carrying its reason, scope, and expiry or failure condition.
Naming: lowercase kebab-case, one area per file; create a file only when an area first needs one, and add it to the core index in the same edit.
```

## D04 — Scheduled-job naming & registry template

Titles carry the schedule at a glance; IDs are stable keys that never change.

```text
Title, recurring:  Job · <Category> · <Specific content> · <When it runs, written as it runs — daily 09:01 / Mondays 10:24 / hourly>
Title, one-off:     Reminder · <Category> · <Specific content> · <Full date and time>
Stable ID:          <category-topic-action, lowercase kebab-case>
Registry:           | ID | Title | Schedule | Entry point (script) | Last changed |
Rename rule:        a rename changes the title only — never the ID.
```

## D05 — Silent-job footprint log template

A job that stays silent when all is well still leaves one line per run — with an expiry on its own conclusion.

```text
| Ran at | Scope actually checked | Conclusion (exactly one of three) | This conclusion expires at |
|---|---|---|---|
| <date and time> | <what was actually opened and judged> | checked, nothing found / found, deliberately not acted on / could not check | <absolute time> |
Expiry rule: the moment this result will next be relied on, minus the time a repair would take — never a multiple of the run interval.
Watermark: advances only over the hole-free interval actually opened; holes are recorded as ranges beside it.
A read that exactly fills its limit is suspected truncation, not completion; a "nothing new" claim covers only the interval actually opened.
```

## D06 — Shadow-run graduation review sheet

A new procedure runs in shadow first; the graduation conditions are fixed before the shadow starts, never negotiated afterwards.

```text
Procedure on trial: <name>        Procedure in force: <name>        Shadow started: <date>
Graduation deadline (fixed in advance): <a date or a case count, whichever comes first>
Graduation conditions — all three required:
  1. No new divergence types are appearing
  2. The agreeing cases are spot-checked too (both procedures may share the same wrong premise)
  3. No case type the formal run would meet is still untested
Divergence tally:  | Case | New procedure right | Old procedure right | Undecided |
                   | <case> | <count> | <count> | <count> |
Extension, in one sentence — the future event that will settle it: <one sentence; if it cannot be written, grade "cannot judge" and close the trial>
After graduation: the old procedure runs in reverse shadow until <date>; roll back only if a new divergence type appears.
```

## D07 — Delegation inspection three-line sheet

Filled in before any delegation; if one line cannot be written, the chunk is not delegated.

```text
Chunk being delegated:  <what exactly is handed over>
1. Checked against:     <the source, spec, or ground truth each result is compared with>
2. A miss looks like:   <the observable shape of a wrong or incomplete result>
3. Bad result handling: <discard and redo it myself / take it over and fix it — pick one>
Pilot item:             <the single item run through the full check first, and its outcome>
Retry log:              <if the pilot failed: the one retry, with input halved, and its outcome>
Re-inspection budget:   <time reserved for a possible whole-batch re-check>
```

## D08 — Segmented completion-verification sheet

A completion claim is verified segment by segment, and the headline itself carries whatever is still unverified.

```text
Claim under verification: <the "done" being claimed>
| Segment | Verified | Environment | Time | Signal that invalidates it |
|---|---|---|---|---|
| Built / created (management plane) | <yes / no> | <environment> | <time> | <change signal> |
| Ran manually | <yes / no> | <environment> | <time> | <change signal> |
| Ran through its standing entry point | <yes / no> | <environment> | <time> | <change signal> |
| Still usable now | <yes / no> | <environment> | <time> | <change signal> |
| Actually appeared on the receiver's side | <yes / no> | <environment> | <time> | <change signal> |
Headline (must name every unverified segment): <headline>
A request that times out with no reply is a third state — outcome unknown: reconcile against the system's own list first; never redo it as a failure or report it as a success.
```

## D09 — Learning-candidate registry

A promising practice found outside is recorded as a candidate, and becomes a rule only after confirmation.

```text
| # | Source | Proposed wording | Landing spot | Status | Adopted on |
|---|---|---|---|---|---|
| 1 | <community post / article / published workflow> | <the rule as proposed> | <file and section> | candidate / confirmed / declined | <date or —> |
Declined candidates are recorded as declined and are never re-proposed.
Adoption count so far: <n>
```

D10 — the pre-release sanitization checklist — is not duplicated here; it lives at [docs/SANITIZATION.md](../docs/SANITIZATION.md) and is re-run in full before every release.
