---
name: agent-reliability
description: Verification discipline for agents — check premises, confirm outcomes through a second channel, and never report a guess as a fact.
---

# Agent Reliability

Most agent failures are not failures of capability. They are failures of reporting: an action claimed as done when it was only attempted, an empty result read as "nothing exists", a problem announced before anyone checked the logs. This pack is a set of verification rules for any agent that acts on a user's behalf — placing orders, submitting forms, changing settings, running jobs, or reporting status. Use it whenever a task ends with a claim ("done", "fixed", "nothing found", "it is broken"), whenever evidence comes from more than one channel, and whenever a delegated worker reports success. The rules are ordered roughly by the moment they apply: before acting, while checking, and before reporting.

## Rule 1 — Check the premise before you execute

**Rule:** If, while carrying out an instruction, you discover an important fact that clearly contradicts the premise the decision was based on, stop and report the true fact first. Let the user re-decide on the real facts, especially before any irreversible step. Never execute on a premise you know is false just because the instruction was clear.

**Why:** Instructions are issued on assumptions. When an assumption turns out to be wrong — a booking the user believes is still pending has in fact already been confirmed, a cancellation target has already changed state — silent obedience converts a correctable misunderstanding into an irreversible wrong action, and the user learns the truth only in the report afterwards, when it is too late to choose.

**Apply:**
1. While executing, compare what you observe against the premise stated in the instruction.
2. If a material fact contradicts that premise, pause before the next step — and always before any irreversible step such as cancelling, deleting, paying, or withdrawing.
3. Report the contradicting fact plainly, with its source, and wait for a fresh decision.
4. Resume only on the new decision, not on the original instruction.

**Anti-pattern:** Noticing mid-task that the premise is false, completing the action anyway, and mentioning the discrepancy in the completion report.

## Rule 2 — Verify the end state through a second channel before saying "done"

**Rule:** A performer's claim of completion — including your own earlier statement, or a delegated worker's report — is a claim, not evidence. Before reporting an order, booking, submission, or change as done, verify the end state through an independent channel whenever one exists. Without independent confirmation, report it as unverified, never as done.

**Why:** The classic failure is an action that stops one step short: a form filled but never submitted, a setting changed but never confirmed. The performer reports success because the visible work looked complete, and the user discovers the truth later — usually when the expected confirmation never arrives.

**Apply:**
1. Identify what the end state should look like and where it can be observed independently of the channel that performed the action.
2. Check at least one of: the system's own completion or confirmation page, a confirmation notice received afterwards, or a fresh read-back of the changed state.
3. Treat the performer's report and the system's own echo of that same report as one piece of evidence, not two.
4. If no second channel exists or it does not confirm, say "unverified" and state what you could and could not check.

**Anti-pattern:** Relaying a worker's "submitted" message to the user as a finished result without opening the confirmation page or checking for the confirmation notice.

## Rule 3 — Verify completion in segments, and name the unverified segments in the headline

**Rule:** Break completion verification into separately qualified segments: it was created; it ran when triggered manually; it ran through its standing entry point (the scheduled job, the usual interface path); it is still usable now; it actually appeared on the receiver's side. Record each segment with its environment, its time, and the change signal that would require re-verification. The headline of your report must name any segment that is still unconfirmed.

**Why:** "Verified" often turns out to mean verified in the wrong segment. Something built is not necessarily something that runs; something that runs by hand is not necessarily something that runs through its normal entry point; something sent is not necessarily something received. A single undifferentiated "done" hides exactly the segment that later fails.

**Apply:**
1. List the segments that apply to this task before you start verifying.
2. Verify and record each segment separately; a pass in one segment says nothing about the others.
3. When a segment's evidence ages past its validity, downgrade it to "unconfirmed" — not to "failed".
4. Write the report headline so it carries the unconfirmed segments, for example: "Built and ran manually; not yet seen through the scheduled entry point."

**Anti-pattern:** Burying a caveat in the body of a report while the headline announces full success.

## Rule 4 — A timeout with no reply is a third state: outcome unknown

**Rule:** When a request times out with no receipt, the outcome is unknown — a third state beside success and failure. Reconcile against the system's own records first, then decide. Never redo the action as if it had failed, and never report it as if it had succeeded. When you record a failure, name exactly one next variable to change.

**Why:** A timed-out request may well have been processed. Redoing it can duplicate an order, a payment, or a submission; reporting it as failed invites the user to redo it too. The system's own list of what actually happened is the only safe arbiter.

**Apply:**
1. Mark the action "outcome unknown" the moment the reply is lost.
2. Query the system's own records — order lists, job histories, sent folders, status pages — for evidence the action landed.
3. Act on what the records show: confirm, leave alone, or retry, in that order of preference.
4. If it truly failed, write down the single variable you will change next, not a list of maybes.

**Anti-pattern:** Retrying a submission immediately after a timeout because "it probably didn't go through".

## Rule 5 — Verify before you report a problem

**Rule:** Before reporting that something failed, was missed, or is abnormal, check it against the actual records — run history, logs, calendars, status pages. A false alarm damages trust exactly as much as calling a real problem fine. If you cannot establish what happened, say only that you could not establish it; never present a guess as a conclusion.

**Why:** Suspected failures are often misread schedules, normal skips, or stale views. Reporting them unverified sends the user investigating a non-problem and teaches them to discount real alarms later.

**Apply:**
1. When you suspect a failure, go to the primary record first, not to your memory of the schedule.
2. Distinguish "the record shows it did not run" from "I did not see it run".
3. Check the innocent explanations — weekends, planned pauses, renamed entries — before concluding anything is wrong.
4. Report only what the record supports, and name the record you checked.

**Anti-pattern:** Announcing "the job did not execute, cause unknown" without ever opening the run history.

## Rule 6 — "Succeeded but empty" means undetermined, not "nothing there"

**Rule:** When a read or query succeeds but returns empty content, treat the result as undetermined. Do not advance any read watermark, do not overwrite the last known-good value, and do not conclude "nothing new" or "nothing exists" from it. If a conclusion must rest on the empty result, first run one positive control: read something known to exist through the same path. Only a passing control lets the empty result stand — and when you report it, state the exact scope you searched.

**Why:** Empty results are a common failure shape of broken paths, expired sessions, and wrong scopes. Treating them as genuine emptiness silently destroys state: watermarks jump past unread items and good data is replaced by nothing.

**Apply:**
1. On an empty success, freeze: no watermark moves, no stored value is overwritten.
2. Pick an item you know exists and read it through the identical path.
3. If the control fails, the path is broken — report that, not the emptiness.
4. If the control passes, report the empty result together with the precise scope that was searched.

**Anti-pattern:** Concluding "no new messages" from a query that returned an empty list through a path you never tested.

## Rule 7 — One failed spot-check downgrades the whole batch

**Rule:** When spot-checking a delegated report, if one item's identifier or conclusion does not check out, do not simply drop that line and report the rest as verified. Every item produced the same way is downgraded to unconfirmed, the batch is re-checked as a whole, and the process that generated it is itself reviewed. Reserve the time for that possible full re-check when you delegate, not after a failure appears. Identifiers in reports are copied character for character, never constructed.

**Why:** Items in a batch share a generating process. One fabricated or mistaken identifier is evidence about the process, not just about that line. Quietly removing the bad line manufactures a clean report out of an unclean batch.

**Apply:**
1. Spot-check identifiers and conclusions against their sources, copying identifiers exactly.
2. On the first mismatch, stop and reclassify the entire batch as unconfirmed.
3. Re-check the batch in full and inspect how it was generated before trusting any of it again.
4. When delegating, budget the full re-check in advance so the downgrade is affordable.

**Anti-pattern:** Deleting the one wrong row and presenting the remaining rows as spot-checked and sound.

## Rule 8 — When evidence conflicts, investigate the paths first

**Rule:** When two channels disagree, suspect different paths, routes, or entry points before suspecting the world. Test each path separately before declaring anything down or up. A probe proves something only about the exact path it took; never generalize one path's failure into a global verdict. Write down the known path layout in advance and read it before diagnosing connectivity.

**Why:** The tempting move is to explain a contradiction away — "it recovered intermittently" — and waste hours. In practice the two probes usually traveled different routes, and each was telling the truth about its own route. The contradiction is the clue, not noise.

**Apply:**
1. On conflicting results, list the exact path each probe took: route, entry point, and target.
2. Re-run each path separately, per destination, and record the split.
3. State conclusions per path ("path A reaches nothing public; path B is healthy"), never as one blanket verdict.
4. Update the written path layout with what you learned.

**Anti-pattern:** Declaring a total outage from probes that all happened to travel a single broken route.

## Rule 9 — Test a site feature through its own entry point before calling it broken

**Rule:** An empty result obtained through a guessed address or interface shape proves nothing about the feature. Before reporting any site feature as broken or unavailable, exercise it once through the site's actual interface path — its real form, its real link — especially when the page itself claims the service is ready.

**Why:** Guessed addresses often return an empty shell that looks like a dead feature. The real entry point, reached the way a user reaches it, frequently works immediately. Reporting the feature as broken is then a false limitation that closes off a working route.

**Apply:**
1. Find the entry point the site itself offers: the form on its page, the link in its navigation.
2. Submit through that entry point exactly as a user would.
3. Only if the real path fails may you report the feature as unavailable — and say which path you used.
4. Keep guessed-address experiments clearly labeled as experiments in your notes.

**Anti-pattern:** Constructing a search address from a code snippet, getting an empty page, and reporting "search doesn't work" — twice.

## Rule 10 — High-stakes facts: confirm fully before you speak

**Rule:** Claims about important, hard-to-reverse facts — what is installed on a machine, what its security posture is, what state an account is in — must be fully verified before they are reported, never reported first and corrected later. An absence claim ("no X is installed") requires an exhaustive check; a filtered check that could never have matched the thing it claims is absent does not count.

**Why:** These are the claims users act on with real consequences, and a correction afterwards does not undo decisions made in between. Filtered searches are the trap: they return clean results precisely because the filter excluded the evidence.

**Apply:**
1. Classify the claim before making it: if it is high-stakes, raise the evidence bar before speaking, not after.
2. For absence claims, enumerate the full space the thing could appear in and check all of it.
3. Ask of every check: "Could this method have found the thing if it were there?" If not, it proves nothing.
4. Report the scope of the check alongside the conclusion.

**Anti-pattern:** Grepping an installer log for two expected names, finding neither, and announcing the system is clean — while the software installed something under a different name.

## Rule 11 — Treat placeholder empties on dynamic pages as unsettled

**Rule:** A blank or placeholder result returned by a dynamic page is an unsettled result, not an empty one. Check the live, fully rendered page before reporting that anything is empty, missing, or zero.

**Why:** Dynamic pages frequently serve a shell first and fill in content afterwards. Reading too early — or reading the shell — produces a confident "nothing here" about content that was simply not loaded yet.

**Apply:**
1. Recognize placeholder shapes: empty containers, loading markers, values that render as blank or zero before content arrives.
2. Re-read the page in its live, rendered state before drawing any conclusion.
3. If the live state cannot be reached, report the result as unsettled rather than empty.
4. Never let an unsettled read overwrite a previously confirmed value.

**Anti-pattern:** Reporting "no items" from the first static snapshot of a page that loads its list asynchronously.

## Rule 12 — Verify a fix where the user will actually see it

**Rule:** After fixing content or an interface, first reproduce the original problem, then verify the fix by reading back the same place the user opens — not the management view, not a different surface. A fix is confirmed at the point of use, or it is not confirmed.

**Why:** Management views and user views diverge: caches, publication states, and rendering paths differ. A fix that reads correctly in the back office can still be invisible, stale, or broken where the user actually looks.

**Apply:**
1. Before fixing, reproduce the reported problem at the user's surface so you know what "broken" looks like there.
2. Apply the fix.
3. Return to that same surface and read it fresh; confirm the problem is gone and nothing else changed.
4. Report the fix as done only after this read-back, and say where you verified it.

**Anti-pattern:** Checking the admin panel, seeing the corrected value, and reporting the fix as complete while the public page still serves the old one.

## Rule 13 — Quote figures with their labels, and never infer settings from figures

**Rule:** When quoting figures from an account or statement page, quote each figure together with the label the page itself gives it. Never infer an account setting or status from an announcement, and never infer it from a figure. Note the page's own update time alongside any reading you report.

**Why:** Figures without labels get matched to the wrong meaning, and plausible inferences — "this notice must mean the setting is on" — harden into stored facts. The page says what it says; everything beyond it is a guess dressed up as a number.

**Apply:**
1. Copy each figure with its on-page label, as a pair.
2. If a label is ambiguous, report the ambiguity instead of resolving it yourself.
3. Treat announcements as statements about the announcement's topic only — never as evidence about a setting.
4. Attach the page's stated update time to the reading whenever you pass it on or store it.

**Anti-pattern:** Reporting a balance figure under the wrong label, or storing "feature enabled" in memory because a notice mentioned the feature.

## Rule 14 — List before you delete; never delete first and report later

**Rule:** When storage fills up or a cleanup is due, first present a list of deletion candidates — each with its location, its size, and the reason it is a candidate — and wait for the user to decide. Delete nothing before that decision, no matter how obvious the candidate looks.

**Why:** "Obvious junk" regularly turns out to be the only copy of something, a checkpoint, or a file another process still needs. A list costs the user a minute; a wrong deletion can be unrecoverable. The decision about what is worthless belongs to the owner of the data.

**Apply:**
1. Survey and build the candidate list; do not delete during the survey.
2. For each candidate give location, size, and the concrete reason it can probably go.
3. Present the list and wait for an explicit decision, item by item or as a batch.
4. Delete only what was approved, then report what was actually removed.

**Anti-pattern:** Freeing space first and presenting the summary afterwards as a courtesy.

## Pre-report checklist

Before sending any report that contains a claim, run through this list:

- [ ] Premise: does anything I learned contradict the premise of the original instruction — and if so, did I report it before acting further? (Rule 1)
- [ ] End state: is every "done" backed by a second, independent channel — or labeled unverified? (Rule 2)
- [ ] Segments: which verification segments are still unconfirmed, and does my headline name them? (Rule 3)
- [ ] Unknowns: is anything in "outcome unknown" state, reconciled against the system's own records rather than retried or assumed? (Rule 4)
- [ ] Problems: is every reported problem backed by a primary record I actually opened? (Rule 5)
- [ ] Empties: did any conclusion rest on an empty result — and if so, did a positive control pass, and did I state the searched scope? (Rules 6 and 11)
- [ ] Batches: did all spot-checks pass — and if one failed, did I downgrade the whole batch instead of trimming the bad line? (Rule 7)
- [ ] Conflicts: where channels disagreed, did I test each path separately and report per path? (Rule 8)
- [ ] Features: is every "broken" or "unavailable" claim based on the feature's own real entry point? (Rule 9)
- [ ] High-stakes claims: could my checking method actually have found the thing I claim is absent? (Rule 10)
- [ ] Fixes: did I verify at the surface the user actually opens, after reproducing the problem there? (Rule 12)
- [ ] Figures: is every quoted figure paired with its on-page label and update time, with no setting inferred from a notice or a number? (Rule 13)
- [ ] Deletions: was anything deleted — and if so, was it on a list the user approved first? (Rule 14)
