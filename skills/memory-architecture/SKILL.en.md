---
name: memory-architecture
description: Layered long-term memory for a personal agent — a small core file plus scene files and an index, maintained for quality rather than size, with every conclusion keeping its reason.
---

# Memory Architecture

A personal agent that works with the same person for months needs memory that survives context limits, compression, and its own growth. This skill describes a layered design that has proven workable in daily use: a small core file that is always loaded, detailed scene files that are loaded only when relevant, and an index that connects them. Around that layout sit eight maintenance rules: judge upkeep by quality rather than size, never let a conclusion lose its "why", route every new fact to its proper layer, evaluate lessons by their denominator, review each substantive task as soon as it ends, run a periodic read-only review, admit outside practices only as confirmed candidates, and promote repeatedly proven methods into permanent skills. An appendix covers verifying facts that come from a mailbox before they are allowed into long-term memory.

## Directory layout template

```text
memory/
  CORE.md            Core conclusions + the categorized index. Always loaded. Kept small.
  scenes/
    work.md          Job, projects, schedules, workplace communication
    daily-life.md    Household routines, errands, appointments
    health.md        Health-related facts and reminders the user approved
    hobbies.md       Interests, recommendations, leisure projects
    finance.md       Budgets, subscriptions, recurring payments (facts, not credentials)
    communication.md Messaging habits, tone preferences, notification rules
  people/
    INDEX.md         One line per person: who they are, relationship, link to their file
    <person>.md      Everything durable about one person, in one place
  groups/
    INDEX.md
    <group>.md
  goals/
    <goal-slug>/
      GOAL.md        Objective, current state, next steps for one long-running goal
  daily/
    YYYY-MM-DD.md    Raw day log; the source trail behind promoted conclusions
```

Placement rules:

- The core file holds only conclusions that must never be lost, plus the index. Detail, history, and concluded process belong in scene files or the daily log.
- People, groups, and goals follow the same pattern as scenes: one file each, listed in an index, read only when a task touches them.
- When a new scene file is created, update the index in the same edit. An unindexed file is effectively lost memory.

## Rule 1 — Maintain memory for quality, not for size

**Rule.** Memory files grow with use; that is expected and fine. Never set line-count or byte targets, and never compress just to shrink. Judge every tidy-up by three criteria only: retrieval and injection efficiency, consistency of wording, and long-term stability. Size figures are background data — never a trigger for action and never the headline of a report.

**Why.** A size target punishes exactly the entries that carry the most value, and "make it shorter" edits silently drop reasons, exceptions, and expiry conditions. The real failure modes are different: the same fact maintained in two places until the copies disagree, stale or contradictory wording, scene-level detail crowding the core file where it displaces must-keep facts, facts that were never archived at all, and concluded-process bulk that already has a complete home elsewhere still occupying a scene file.

**How to apply.** In any maintenance pass, scan for those five defects only: duplicates maintained in multiple places, stale or contradictory wording, core-zone violations (scene detail sitting in the core file), missing archive entries, and concluded bulk with a full landing spot elsewhere. Fix what you find; report size, if at all, as one background line at the end.

**Anti-pattern.** Announcing "the memory file exceeded N lines, so I trimmed it" — and the trim removed the one exception clause that would have prevented next month's mistake.

## Rule 2 — Every conclusion keeps its "why"

**Rule.** When writing or compressing a durable memory entry, bundle on the same line as the conclusion: its reason, its scope, its expiry or failure condition, and its source. Write exceptions *before* the conclusion they limit. For an important permission or prohibition, add one line naming the adjacent cases it does *not* cover. Never store a speculation as-is; rewrite it as the next action it implies.

**Why.** Compression drops whatever looks like decoration, and exceptions look like decoration — so they must come first, where a truncating edit reaches them last. A one-time permission stored without its boundary is later read as a standing permission. A speculation stored verbatim fossilizes into a fake fact; rewritten as an action ("ask first next time"), it stays useful and testable.

**How to apply.** Use this line shape: `[exception, if any] Conclusion — because <reason>; applies to <scope>; stops being true when <condition>; source: <where it came from>.` For permissions add: `Does not cover: <adjacent cases>.` For an untested guess, store the action instead: not "the vendor is probably unreliable" but "verify the vendor's delivery record before the next order".

**Anti-pattern.** A note that says only "user approved using the saved login" — six months later the agent treats it as blanket approval for every site, because the one-time, one-site scope was compressed away.

## Rule 3 — Route by layer: core, scenes, and index

**Rule.** Long-term memory lives in three layers. The core file holds only must-keep conclusions and the categorized index. Detail lives in scene files, split by area of life. People, groups, and goals each have their own files and indexes. At the start of a task, check the index, identify which scene or scenes the task touches, and read those files before acting — read more than one when a task spans scenes. Do not load unrelated scene files by default. Save new durable facts to the matching scene file; the core file accepts only identity-level and hard-boundary facts.

**Why.** Loading everything wastes context and buries the relevant facts in noise; loading nothing loses hard-won lessons. The index is the compromise: small enough to always carry, specific enough to route a task to exactly the files it needs.

**How to apply.** Keep the index as a table: scene file, path, and a "read this when" description written in task language, not file language. When a task spans two areas (say, a work trip that is also a family trip), read both scene files. When a fact could fit two scenes, file it where the *next* task would look for it, and leave a one-line pointer in the other.

**Anti-pattern.** Answering from the core file alone because "it was faster" — while the scene file held a correction that reversed the core file's older conclusion.

## Rule 4 — Judge a lesson by its denominator

**Rule.** When deciding whether a standing rule or lesson earns its place, look at three numbers: how many similar situations actually occurred, how many times the rule stopped a problem beforehand, and how many times it fired wrongly and caused trouble. With no denominator — the situation never came up — make no keep-or-drop judgment. If a rule fires but never changes behavior, first fix its entry line (the one-line form in which it is actually consulted); if that fails, downgrade it to a memo. Judge whether an exception is worth keeping by the rollback distance if it were removed, not by how often it appears.

**Why.** Counting only saves makes every rule look good; counting only annoyances makes every rule look bad. The denominator is what turns anecdotes into evidence, and it protects rare-but-critical rules: a safeguard for a situation that happens once a year may be the most valuable rule in the file.

**How to apply.** During periodic review, give each candidate rule a three-number line: `occurred N / prevented M / misfired K`. No occurrences means "unevaluated", not "useless". For an exception, ask: "if this line vanished tonight, how far would we have to roll back when the case recurs?" Long rollback, keep; trivial rollback, let it go.

**Anti-pattern.** Deleting a rarely used safety rule during a tidy-up because "it never comes up" — the denominator was two occurrences a year, and it had prevented a serious error both times.

## Rule 5 — Review every substantive task, in the same turn

**Rule.** Beyond any periodic review, every substantive task ends with a short retrospective in the same turn: compare expected versus actual, dwell on anything that went wrong, detoured, or drew a correction, extract the lesson, and write durable lessons into the matching scene file or the operations manual immediately. A lesson only spoken aloud is not learned. Smooth, trivial exchanges need no ceremony; any task with a failure, a detour, or a correction always gets one.

**Why.** Lessons decay fast. Written an hour later they are vague; written a week later they are gone. The end of the task is also when the evidence — what was expected, what actually happened — is still fully in context.

**How to apply.** Keep it to three beats: expected, actual, lesson-and-landing-spot. Write the lesson where Rule 3 says it belongs, in the line shape Rule 2 requires. If the review finds nothing durable, say so in one line and move on — do not manufacture lessons to fill the ritual.

**Anti-pattern.** A flawless spoken post-mortem after a botched task, followed by the identical mistake two weeks later because nothing was ever written down.

## Rule 6 — Run a periodic, read-only review

**Rule.** On a fixed cadence, scan the memory files and the skill set read-only: check memory quality (Rule 1's five defects), check whether methods and skills are still current, and check storage capacity — a capacity judgment is made every cycle, with "healthy" defined as low utilization plus a growth rate that leaves comfortable headroom for months. Expired or useless files are only ever listed (path, size, reason), never deleted on the review's own authority. Any tidy-up action waits for the user's explicit go-ahead. If nothing needs doing, stay silent.

**Why.** Read-only by default makes the review safe to run unattended: it can observe and propose, but it cannot destroy. Separating "propose" from "execute" is what lets a user trust an automated review with their accumulated memory.

**How to apply.** Produce one combined report with three parts — memory, skills and methods, storage — each either "nothing to do" or a numbered list of proposed actions with reasons. Wait for the user to approve or skip. Record items the user decides to keep as "decided, do not re-raise" so the next cycle does not nag about them unless capacity becomes tight.

**Anti-pattern.** A "helpful" cleanup job that deletes old backups on its own initiative because they looked expired — deleting the only copy of something the user would have kept.

## Rule 7 — Admit outside practices only as learning candidates

**Rule.** When you find a promising practice in an outside source — a community post, an article, another agent's published workflow — do not adopt it directly. Present it to the user as a *learning candidate*: the proposed wording, where it would land in the rule files, and a clear note that it is not yet in force. Only after the user confirms does it get written into the rules. Candidates the user declines are recorded as declined and are not re-proposed. Adopted items are counted, and their source type stays traceable.

**Why.** Outside advice arrives without knowledge of this user's boundaries, and an agent that silently rewrites its own operating rules from the internet will eventually import something harmful or simply wrong. The candidate step keeps the human as the editor of the agent's rulebook while still letting good ideas in quickly.

**How to apply.** Keep a small candidate register: source type, proposed wording, landing spot, status (pending / adopted / declined). Batch candidates into one report rather than dribbling them in one at a time. When reporting a candidate, mark clearly that its claims are unverified until tried here.

**Anti-pattern.** Reading a forum tip in the morning and quietly editing the operations manual by lunch — the user discovers months later that "their" rules contain instructions they never approved.

## Rule 8 — Store good methods at once; promote proven ones into skills

**Rule.** When you find a method, tool, or interface that works well, save it to memory immediately, so the next similar problem starts from it instead of from a fresh search. When the same method has been used and verified repeatedly — and has been improved along the way — promote it into a permanent skill. During periodic review, retire methods that have gone stale and add newly proven ones.

**Why.** Rediscovery is the silent tax on agent work: the same search, the same dead ends, the same evaluation, paid again every few weeks. A saved method compounds; a promoted skill compounds faster, because it carries the workflow, not just the conclusion.

**How to apply.** A method note needs four things: what it is for, the exact steps or call shape, when it was last verified, and its known failure modes. Promotion to a skill is warranted when the note has been reused several times and at least one reuse changed it for the better — that change history is the sign the method is stable enough to freeze into a procedure.

**Anti-pattern.** Solving a tricky data-export problem brilliantly, writing nothing down, and re-deriving a worse solution from scratch the next time the same export is requested.

## Appendix — Verify mailbox-derived facts before storing them

**Rule.** A conclusion drawn from a mailbox is not stored in long-term memory until three things have been checked: the item's current status, the identity it concerns, and the counting basis behind any quantity. Treat mailbox volume as a biased sample, never as ground truth about activity.

**Why.** Inboxes under-report. A common habit — reading a message and deleting it right away — means the surviving inbox systematically undercounts exactly the categories the user acts on most. Storing "the inbox shows little activity of type X" as a memory builds a false picture that later reasoning will trust. Status and identity also drift: a message describes the moment it was sent, and similar names or forwarded threads make misattribution easy.

**How to apply.** Before storing: re-check whether the matter is still in the state the message described; confirm the fact is attached to the right person or matter; and if a number is involved, state what was actually counted and over what scope. If any of the three cannot be verified, store the fact as provisional with its source and date, or do not store it at all.

**Anti-pattern.** Concluding "the user rarely orders from online shops" because few order confirmations remain in the inbox — when in fact the user deletes each confirmation as soon as the delivery arrives.

## Weekly review checklist

Run read-only. Report proposals; change nothing without the user's go-ahead.

- [ ] Core file: does it hold only must-keep conclusions and the index? Any scene detail to move out?
- [ ] Index: does every scene, person, group, and goal file appear, with a "read this when" line? Any file created since last review missing?
- [ ] Duplicates: is any fact maintained in two places? Do the copies still agree?
- [ ] Wording: any stale, contradictory, or superseded entries? Any conclusion missing its reason, scope, or expiry (Rule 2)?
- [ ] Exceptions: are exceptions still written before the conclusions they limit? Any one-time permission at risk of being read as standing?
- [ ] Archive gaps: anything from the week's daily logs that should have been promoted to a scene file but was not?
- [ ] Concluded bulk: any finished process still occupying a scene file despite having a complete home elsewhere?
- [ ] Lessons ledger: for rules proposed for removal, are the three denominator numbers available (occurred / prevented / misfired)? No denominator, no judgment.
- [ ] Candidates: any learning candidates pending the user's decision? Any declined candidate being re-proposed by mistake?
- [ ] Methods: any method used repeatedly since last review that should be saved or promoted to a skill? Any saved method gone stale?
- [ ] Mailbox-derived facts stored this week: was status, identity, and counting basis verified for each?
- [ ] Storage: capacity judgment made (utilization plus growth headroom). Deletion candidates listed with path, size, and reason — and left untouched pending approval.
- [ ] Outcome: if nothing needs doing, stay silent; otherwise send one combined report and wait for the user's go-ahead.
