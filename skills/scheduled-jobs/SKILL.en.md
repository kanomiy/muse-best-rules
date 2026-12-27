---
name: scheduled-jobs
description: Rules for designing, changing, and running unattended scheduled agent jobs that stay silent when healthy and never stall on surprises.
---

# Scheduled Jobs: Running Unattended Without Surprises

Use this skill whenever an agent creates, modifies, or operates a recurring or unattended job: nightly checks, periodic reports, incremental syncs, watchdogs, reminders. Unattended work fails differently from interactive work — nobody is watching, approvals cannot be answered, and a silent run is easily mistaken for a successful one. These rules exist so that a job can run for weeks while its owner sleeps, and still be trusted in the morning.

Two parameters recur throughout. Set them once, in writing, per household or team: **approval cutoff** — a time before the user's sleep hours, agreed in advance, by which all approval requests for that night must be collected; and **repair lead time** — how long fixing a typical failure would take, used to compute when a past conclusion stops being trustworthy.

---

## 1. Collect approvals before rest hours — including the uncertain ones

**Rule.** Every approval a night-time job might need must be collected, together, before the approval cutoff. If it is unknown whether a run will need approval, treat that as needing approval: find out in advance.

**Why.** A job that blocks on an approval prompt while its owner sleeps does not pause politely — it sits stalled for hours and the work silently does not happen.

**How.**
1. Before the first night run, enumerate every operation the job performs and which of them can raise an approval prompt.
2. Trial-run the job while the user is awake (see rule 3) and gather every prompt it raises into one batch.
3. Present the batch before the cutoff, with a short explanation of what each approval allows.
4. For any operation whose approval behavior is still unknown, either trial it, replace it with a pre-approved fixed script (rule 4), or remove it from the night run.

**Anti-pattern.** Letting the first night run discover its own approval prompts, or assuming "it probably won't need approval" without checking.

## 2. Explain before any credential or sign-in prompt appears

**Rule.** When an unattended job finds a login session expired and its next step will trigger a credential-fill or re-authentication prompt, it must first send the user a short explanation, and only then trigger the prompt.

**Why.** An unexplained approval prompt is easy to mis-tap, dismiss, or leave unanswered because the user cannot tell what it is for or whether it is legitimate.

**How.** The explanation, sent before the prompt appears, states three things: which site or service it concerns, why credentials are needed again (for example, the saved session expired), and what the user should choose on the prompt that follows. Keep it to a few lines; send it through the normal conversation channel, not buried in a log.

**Anti-pattern.** Letting a credential prompt appear with no prior explanation, or explaining it only afterwards.

## 3. Trial-run after every logic change

**Rule.** After any change to an unattended job's logic, run it once the same day, while the user is awake, before its next formal run.

**Why.** A logic change can introduce new operations, new prompts, and new failure modes. The first formal — usually night-time — run must never be the run that discovers them.

**How.**
1. Finish the change, then immediately execute one full trial run in the same conditions the formal run will face (same entry point, same scripts, same targets).
2. Watch specifically for new approval prompts, new external side effects, and output shape changes.
3. Fix what the trial surfaces, and re-trial if the fix changed logic again.
4. Only then let the job return to its unattended schedule.

**Anti-pattern.** Editing a job's logic in the evening and letting the scheduled night run be the test.

## 4. Use fixed-shape commands

**Rule.** Unattended jobs should run through fixed helper scripts with fixed targets and an unchanging command shape. Improvised, one-off command lines do not belong in unattended work.

**Why.** On many platforms, each new command shape raises a fresh human approval. An improvising job therefore generates a stream of prompts — and stalls on the first one nobody answers.

**How.**
1. Move each recurring operation into a small named script with a stable interface; the job calls the script, never a hand-built command line.
2. Keep the set of targets fixed; adding a target is a logic change and triggers rule 3.
3. Before a new job goes unattended, do a supervised run and clear all of its prompts in one sitting (rule 1), so its steady state is prompt-free.

**Anti-pattern.** A scheduled job that assembles novel shell commands, URLs, or queries on each run.

## 5. Silent jobs still leave a footprint — with an expiry

**Rule.** A job whose contract is "report only on anomaly, stay silent otherwise" must still write one line per run to its run record: what it actually checked, a three-way conclusion, and the absolute time that conclusion expires.

**Why.** Silence is ambiguous: it can mean "checked, all fine", "found something and deliberately left it", or "could not check at all". Without a footprint, last week's "fine" gets carried forward forever as if it were still true.

**How.** Record each run in this format:

```
<timestamp> | scope: <what was actually checked> | result: checked-clear / found-deferred / could-not-check | valid-until: <timestamp> | note: <one line, optional>
```

- Compute `valid-until` backwards: *the moment someone will next rely on this result, minus the repair lead time* — never as a multiple of the job's interval.
- After `valid-until`, any reader must treat the old conclusion as **unconfirmed**, never as "still normal".
- If the same anomaly recurs but the required action has not changed, log a count instead of re-alerting.

**Anti-pattern.** A silent job with no run record, or a "last checked OK" note with no expiry that is quoted weeks later as current fact.

## 6. Split "unconfirmed" by change type on alternative paths

**Rule.** When a check runs through an alternative path that cannot see the primary source, "no change found" only counts for the kinds of change that path can actually detect.

**Why.** A fallback view may reliably show additions while being nearly blind to edits, deletions, or text inside images. Treating its silence as proof of "nothing changed" manufactures false confidence exactly where the blind spots are.

**How.**
1. Keep three separate cells per check: **unconfirmed**, **known gap**, **confirmed silent**. A gap is reported once, when its cell changes — not on every run.
2. Split heartbeat or status entries by change type, and attach a positive control to each type: a known item of that type the path must be able to see.
3. Anything the alternative path does pick up proves only that it existed at that moment, not that it is still there now.

**Anti-pattern.** One undifferentiated "no changes" conclusion drawn from a path that cannot see whole categories of change.

## 7. Advance watermarks only over hole-free intervals

**Rule.** An incremental reader's watermark advances only over the contiguous interval it actually opened and judged. Holes are recorded beside the watermark, never skipped over.

**Why.** Advancing to the highest ID seen silently swallows everything in the gaps — items that were listed but never read get marked as done and are never revisited.

**How.**
1. Record the watermark as the end of the hole-free interval actually processed, plus a list of hole ranges, if any.
2. A read that exactly fills its page or batch limit is suspected truncation, not completion; fetch more before concluding.
3. A "nothing new" conclusion may only cover the interval actually opened.
4. When comparing two runs, compare only the intersection of the two opened intervals; a hole moving position is neither an increase nor a decrease.

**Anti-pattern.** Setting the watermark to the maximum ID observed, or declaring "caught up" after a read that hit its limit exactly.

## 8. Shadow-run new procedures, with graduation conditions fixed in advance

**Rule.** A new procedure first runs in shadow: it records its results, but formal judgments still follow the old procedure. The conditions for graduating the new procedure — and the deadline — are written down before the shadow starts.

**Why.** Switching straight to a new procedure makes its early mistakes authoritative. Running it in shadow forever, with no exit test, is the opposite failure: two systems, no decision.

**How.**
1. Before starting, write the graduation deadline as "a date or a case count, whichever comes first", and the graduation conditions below.
2. Classify every divergence between old and new into exactly three buckets: new is right / old is right / undecided. Never force-classify an undecided case.
3. Graduation requires all three: (a) no new *types* of divergence are appearing; (b) agreeing cases are spot-checked too — agreement can mean both share the same wrong premise; (c) no case type the formal run would meet remains untested.
4. An extension must state, in one sentence, the future event that will settle the question. If that sentence cannot be written, grade the procedure "cannot judge" and remove it from the trial list.
5. After graduation, keep a reverse-shadow period in which the old procedure runs in shadow; roll back only if a new divergence type appears.
6. Count shadow cost in review passes, not in elapsed time.

**Anti-pattern.** Promoting a new procedure because "it looked fine for a while", with no pre-written test for what "fine" means.

## 9. Name jobs by a fixed convention; IDs never change

**Rule.** Recurring jobs get titles in one fixed format; one-off reminders get a visibly different format. Internal IDs are stable keys: renaming changes the title only, never the ID.

**Why.** When every job follows the same title shape, a list of jobs can be scanned at a glance and recurring work is never confused with a one-off reminder. Stable IDs keep schedules, logs, and references intact across renames.

**How.** Use this template:

```
Recurring job title:  Job · <category> · <what it does> · <when it runs>
One-off reminder:     Reminder · <category> · <what it is> · <full date and time>
ID (never changes):   <category>-<topic>-<action>   (lowercase, hyphenated)
```

Categories are a small fixed set chosen by the user (for example: mail, health, media, life). The "when it runs" part of a recurring title is written as it runs (for example "daily", "Mondays", "hourly"); a one-off reminder always carries its full date.

**Anti-pattern.** Free-form job titles, one-off reminders disguised as recurring jobs, or "fixing" a job by deleting it and recreating it under a new ID.

## 10. After a restart, audit interruptions before resuming

**Rule.** When the runtime environment restarts or is replaced, audit scheduled jobs, sub-tasks, and background processes for work the restart interrupted — and verify before repeating anything.

**Why.** A restart can kill a job halfway through an external action. Blindly re-running it can duplicate a side effect that had, in fact, already succeeded.

**How.**
1. List what was running or due during the interruption window.
2. For each interrupted item with an external side effect, check the target system's own state first: did the action already take effect?
3. Resume or redo only what verification shows did not happen. Never raise fresh approval prompts unattended during recovery (see rules 1–2).
4. If nothing was interrupted, stay silent.

**Anti-pattern.** Treating a restart as a clean slate and re-executing every interrupted job from the top.

## 11. Fixed reporting format for recurring reports

**Rule.** Once a recurring report's format is agreed, keep its wording and structure fixed. Each edition changes the data, not the phrasing.

**Why.** A stable format lets the reader spot the one thing that changed — the numbers — instead of re-parsing new prose every time. It also makes a missing or malformed edition obvious.

**How.**
1. Fix the template when the report is created: same sections, same order, same labels every time.
2. Change the wording only in two cases: the thing being reported was already done before this run (say so, in the agreed variant), or something is anomalous (deviate, and make the deviation visible).
3. Treat any format change as a deliberate edit to the template, not as improvisation during a run.

**Anti-pattern.** Rewriting a daily report's phrasing daily, so that no two editions can be compared line by line.

---

## Pre-launch checklist for any new unattended job

- [ ] Purpose, scope, and schedule written down; title and ID follow the naming template (rule 9)
- [ ] Every operation enumerated; approval prompts identified and batched for collection before the approval cutoff (rule 1)
- [ ] All operations run through fixed scripts with fixed targets (rule 4)
- [ ] One supervised trial run completed while the user is awake; prompts and side effects observed (rule 3)
- [ ] Sign-in expiry handled: explanation message drafted and ordered before any prompt (rule 2)
- [ ] Silence contract defined, and the footprint line (scope, three-way result, expiry) is written every run (rule 5)
- [ ] Incremental reads, if any, advance the watermark hole-free; page-limit reads treated as suspected truncation (rule 7)
- [ ] Fallback or alternative check paths, if any, have their blind change types listed and split out (rule 6)
- [ ] If the job introduces a new procedure, shadow plan and graduation conditions are written before it starts (rule 8)
- [ ] Restart behavior defined: what gets audited, and how already-completed side effects are detected (rule 10)
- [ ] Recurring report, if any, has a fixed template (rule 11)
