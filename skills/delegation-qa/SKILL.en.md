---
name: delegation-qa
description: Delegate work to sub-agents, cheaper models, or batch pipelines only when you can inspect the result — priced by inspection cost, with canary tests, judgment debt, batch downgrades, and anomaly escalation with numbers.
---

# Delegation and Inspection (Delegation QA)

Delegating a piece of work — to a sub-agent, a cheaper model, or a batch pipeline — does not make it free. Generation is usually the cheap part; the real cost is inspecting what comes back. This pack prices every delegation by its inspection cost: if you cannot say how you would check the result, catch a bad one, and dispose of it, you are not ready to delegate it. The rules below cover the whole lifecycle: deciding whether to delegate, testing the judge before trusting it, handling a judge that is unavailable, downgrading a whole batch when one item fails, and escalating when reality diverges from the plan.

## The three-line inspection procedure (fill in before delegating)

Write these three lines down before any delegation. If any line cannot be written, do not delegate that chunk.

```text
Chunk being delegated:  <what exactly is handed over>
1. Checked against:     <the source, spec, or ground truth each result is compared with>
2. A miss looks like:   <the observable shape of a wrong or incomplete result>
3. Bad result handling: <discard and redo it myself / take it over and fix it — pick one>
Pilot item:             <the single item run through the full check first, and its outcome>
Retry log:              <if the pilot failed: the one retry, with input halved, and its outcome>
Re-inspection budget:   <time reserved for a possible whole-batch re-check>
```

Ask the delegate to return negations, conditions, and exceptions as a separate, counted list (for example, "not applicable: 3 items; conditional: 2 items; exceptions: 1 item"), so an omission is visible at a glance instead of hiding inside prose.

## Rule 1 — Price delegation by inspection cost, not generation cost

**Rule.** Before delegating any chunk, write the three-line inspection procedure above. If the three lines cannot be written, do not delegate that chunk. Before any parallel batch, run one pilot item through the full check; if the pilot fails, retry at most once, and halve the input before that retry.

**Why.** A delegate that produces output faster than you can verify it creates a backlog of unjudged work that looks finished. The limiting resource is never the delegate's speed — it is your ability to tell good output from bad. Writing the inspection procedure first also exposes chunks that were never well-specified enough to hand over in the first place.

**How to apply.**
- Name the ground truth: a spec, a source document, a test suite, a known-good example — something independent of the delegate's own output.
- Describe a miss concretely: what would a wrong answer look, read, or sound like? "Low quality" is not a miss shape; "a summary that omits every item marked as an exception" is.
- Decide the disposal route in advance: discard-and-redo is right when redoing is cheap; take-over is right when a partial result still saves work. Ambiguity here causes half-fixed results to ship.
- Run the pilot on a representative item, not the easiest one, and put it through the complete check you plan to use for the batch.
- Reserve time for a whole-batch re-check at delegation time, not after a failure appears (see Rule 3).

**Anti-pattern.** Fanning out fifty items in parallel, then skimming two, liking the formatting, and reporting the batch as done — the generation was priced, the inspection never was.

## Rule 2 — Test the judge with a canary, and register judgment debt when the judge is down

**Rule.** For any important judgment or acceptance step, first run one known-bad example through the judge itself. If the judge does not catch it, the judge's "pass" verdicts do not count. When the judgment step is unavailable or can only run degraded (rate-limited, missing, or its standard unavailable), do not let items pass by default: register a judgment debt — which gate is owed, why it is owed, which gate gets repaid first when the judge recovers, and how many items were delivered in the meantime — and treat everything passed during the debt as unjudged.

**Why.** A judge that waves through a deliberately bad example will wave through real bad output too; its passes are noise, not evidence. And a missing judge creates silent pressure to treat "not reviewed" as "reviewed and fine", which quietly converts a temporary outage into a permanent quality hole.

**How to apply.**
- Build the canary from a realistic failure of the current task type — a plausible-looking result with one planted, checkable defect — not from an absurd straw man.
- Run the canary before the real batch, and re-run it whenever the judge, its prompt, or its standard changes.
- When registering a debt, write all four fields: gate owed, reason, repayment order, and the running count of items delivered under the debt.
- On recovery, repay the debt before judging new work, starting with the gate named in the register.
- In any report, label debt-period items as unjudged, never as passed.

**Anti-pattern.** The review step is rate-limited, so items are marked "approved (review unavailable)" and delivered as if approved — no debt recorded, no re-check scheduled, and the label forgotten by the next report.

## Rule 3 — One failed spot-check downgrades the whole batch

**Rule.** When spot-checking a delegate's report, if one item's identifier or conclusion does not check out, do not simply drop that line and report the rest as verified. Every item produced the same way is downgraded to unconfirmed, the batch is re-checked as a whole, and the generating process itself goes under review. Identifiers in reports are copied, never constructed.

**Why.** Items from the same process share the same failure modes. One wrong item is evidence about the process, not just about that item — the others were produced by the same method and deserve the same suspicion. Quietly deleting the bad line manufactures a clean record out of a dirty process.

**How to apply.**
- Copy every identifier (IDs, titles, references) character for character from the delegate's output or the source; never reconstruct one from memory or pattern.
- On the first failed spot-check, stop reporting the batch as verified; mark all of it unconfirmed in the same message, not in a later correction.
- Re-check the whole batch, and look at the process that produced it — the prompt, the source it read, the step where the error entered.
- Use the re-inspection budget reserved under Rule 1; this is what it was for.

**Anti-pattern.** Finding one invented reference in a list of twenty, removing it, and presenting the remaining nineteen as checked — when nothing about the other nineteen was actually checked.

## Rule 4 — Escalate anomalies with numbers

**Rule.** When starting long work, state an expected pace and scale. During the work, compare actual progress against that expectation. If reality diverges clearly, stop early, report the numbers and the cause, and bring one concrete alternative — never silently keep waiting on an inefficient path.

**Why.** "Still working on it" hides divergence until it has consumed the whole time budget. Numbers make divergence undeniable early, while alternatives are still cheap; a vague status update makes it deniable until nothing can be done.

**How to apply.**
- Write the expectation before starting: how much, how fast, by when — even a rough figure ("this transfer should finish in minutes, not hours").
- Check progress against it at natural intervals, not only at the end.
- When the gap is clear (for example, actual throughput an order of magnitude below the expectation), stop and report: expected number, actual number, suspected cause, and the alternative you propose.
- Let the other party decide between the alternative and continuing; do not make that call silently for them.

**Anti-pattern.** Letting a job crawl at a fraction of its expected speed for over an hour because no single minute looked alarming, and mentioning it only when asked.

## Rule 5 — Report problems promptly, and solve them in parallel

**Rule.** When something goes wrong in a planned or running task, tell the user promptly — and in parallel actively try concrete solutions (a retry, an alternative route, a workaround) instead of passively waiting for it to fix itself or for instructions. One exception: for transient network faults, wait and retry a few times, spaced out, before reporting; report only if the retries still fail.

**Why.** Silence forces the user to discover the problem later, when options have narrowed. But reporting alone is only half the job — a report with no attempted remedy hands the whole problem back. The transient-fault exception exists because reporting every brief outage trains the user to ignore reports, including the real ones.

**How to apply.**
- Report as soon as the problem is confirmed real, in the same breath as your first concrete remedy attempt.
- Name what you are trying, not just that you are "looking into it".
- Keep the two tracks separate in the report: what failed, and what is being tried about it.
- For a suspected transient fault, do a few spaced retries first; if one succeeds, there is nothing to report beyond, at most, a footnote.

**Anti-pattern.** Sitting on a blocked task for hours waiting for it to recover on its own — or, at the other extreme, firing off an alarm for a network hiccup that clears itself a minute later.

## Delegation pre-flight checklist

- [ ] The chunk is specified tightly enough that a result can be judged against it
- [ ] Line 1 written: what each result is checked against (an independent ground truth)
- [ ] Line 2 written: what a miss observably looks like
- [ ] Line 3 written: bad results are discarded or taken over — one route chosen
- [ ] The delegate must return negations, conditions, and exceptions as a separate counted list
- [ ] One representative pilot item has passed the full check
- [ ] If the pilot failed: at most one retry, with the input halved
- [ ] A canary (known-bad example) has been run through the judge, and the judge caught it
- [ ] If the judge is unavailable or degraded: a judgment debt is registered with all four fields, and affected items are labeled unjudged
- [ ] Time is reserved for a possible whole-batch re-check
- [ ] An expected pace and scale are stated for long work, with a point at which divergence gets escalated with numbers
- [ ] Identifiers in the delegate's report will be copied, never constructed
