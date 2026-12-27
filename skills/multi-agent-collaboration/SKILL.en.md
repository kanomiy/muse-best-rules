---
name: multi-agent-collaboration
description: Run two personal agents for the same user — a coordinating primary and a secondary on another device — under written rules: on-demand sync, a progress-only workboard, category-based sharing boundaries with named exceptions, coordinate-before-acting, and topic-based report routing.
---

# Two Agents, One User (Multi-Agent Collaboration)

When one user is served by two personal agents — a primary that coordinates and a secondary running on another device — the pair can cover more ground than either could alone. It can also carry information across boundaries the user never meant to cross, duplicate work, or act on shared resources in conflicting ways. None of those failures is a capability problem; all of them are missing-rules problems. This pack is the written agreement that makes a two-agent setup safe: what syncs and what does not, where shared state lives, who coordinates, and where reports land.

## Architecture overview

```text
                    ┌────────────────────────────┐
                    │            User            │
                    └──────┬──────────────┬──────┘
                           │              │
                 ┌─────────▼───────┐  ┌───▼────────────────┐
                 │ Primary agent   │  │ Secondary agent    │
                 │ (coordinating)  │  │ (another device)   │
                 └────────┬────────┘  └────────┬───────────┘
                          │    on-demand sync  │
                          └─────────┬──────────┘
                          ┌─────────▼──────────┐
                          │  Shared workboard  │
                          │  items + progress  │
                          └────────────────────┘
```

- **Primary agent.** The coordinator. It holds the full picture, assigns and reconciles joint work, and is the tie-breaker when the two sides disagree about shared state.
- **Secondary agent.** A full agent in its own right, running where the primary cannot — another device, another account context. It owns its local duties and reports in under the rules below.
- **Shared workboard.** The one shared surface. It holds work items and their progress — and nothing else (Rule 2).
- **Sync channel.** Whatever the two agents use to exchange information. It carries only what Rule 1 allows across.

The design principle: **the two agents share a mission, not a memory.** Each side keeps its own full context; only the defined slices cross.

## Rule 1 — Sync on demand, never a full sync on a schedule

**Rule.** Sync is triggered by need, not by the calendar. A side sends information across when, and only when, it meets at least one of three tests: the other side needs it to carry out its own duties; it affects joint work in progress; or the other side must cooperate on it. Everything else stays on the side that learned it. There is no daily full sync and no "just in case" mirroring.

**Why.** A full sync copies everything, including what the other side has no use for — and every copy is another place where sensitive context can leak, go stale, or be quoted out of context. Need-based sync keeps each transfer deliberate: someone can always answer "why did this cross?" Mirrored copies also create a second source of truth that quietly diverges from the original, until neither side can tell which copy is current.

**How to apply.**
- Before sending, run the three tests in order: needed for the other side's duties? affects joint work? requires their cooperation? If none applies, do not send.
- Send the smallest sufficient form: the item and its progress, not the surrounding conversation it came from.
- When in doubt, hold the item and flag it at the next natural contact instead of broadcasting it.
- Never sync credentials, raw logs, or full transcripts as a sync mechanism; summarize the decision-relevant part instead.

**Anti-pattern.** A nightly job that dumps each side's whole day — notes, chats, figures — into the other side's memory "so both know everything", leaving two diverging copies of facts that neither side can verify.

## Rule 2 — The workboard holds items and progress, never figures or content

**Rule.** The shared workboard contains only work items and their progress: what the item is, who owns it, its state, and the next step. It must never contain amounts, balances, health details, message contents, or any other category the user has marked as not shared. If an item cannot be described without a sensitive value, it goes on the board by reference — a title and an owner — with the value itself kept on the owning side.

**Why.** The workboard is the most widely visible surface in the setup: both agents read and write it, and it tends to be exported, quoted, and screenshotted. Anything placed there should be assumed to travel. Progress is what coordination actually needs; the underlying figures almost never change what the other side does next.

**How to apply.**
- Keep one line per item: title, owner, state, next step, date of last update.
- Describe sensitive work by its shape, not its numbers: "monthly review — in progress", never the amounts involved.
- When an item finishes, record the outcome as done or not done and close it; do not append a results dump.
- Audit the board on a fixed cadence: anything that is not an item or a progress note comes off.

**Anti-pattern.** Pasting a holdings figure or a medical result into a workboard entry "for context", where it then sits in a shared surface that neither side would ever have chosen for it.

## Rule 3 — Sharing boundaries run by category, with named exceptions only

**Rule.** What may flow between the two agents is decided by category, in writing, in advance. The default map: everyday plans, schedules, and project progress flow freely. Finance and health do not flow at all — not figures, not details, not summaries. The only exceptions are single, named items that the user explicitly creates — for example, one specific holding figure the user wants reported jointly. An exception covers exactly the item named, in exactly the form named, and nothing adjacent to it.

**Why.** Category boundaries fail at the edges, not at the center: nobody forwards a full account statement, but a "harmless summary" of one crosses easily. Writing the map down in advance — and making every exception single and named — removes the per-message judgment call that edges exploit. An unnamed exception ("finance is fine when it seems relevant") is not an exception; it is the boundary dissolving.

**How to apply.**
- Write the category map down where both agents can read it; changes to it are the user's decisions, not either agent's.
- State each exception as one named item plus its permitted form: "the total figure of holding X, as a single number, for the joint evening report".
- When a message would cross a closed category, send the coordination shell instead: that the work exists, who owns it, and its state — the same discipline as Rule 2.
- An exception is spent on its named purpose only; a new purpose needs a new exception from the user.

**Anti-pattern.** The secondary mentions a health detail in a joint report because "the user discussed it with both of us anyway" — being present in two memories is not permission to move information between them.

## Rule 4 — Coordinate before acting on anything shared

**Rule.** One agent coordinates; the other reports in before it acts on shared machines, shared resources, or shared state. Reporting in means a short notice — what it intends to do, on what, and when — sent before the action, early enough for the coordinator to object or to sequence it. Work that touches only the secondary's own local duties needs no notice. If the coordinator cannot be reached and the action cannot wait, the secondary acts only within standing instructions the user has already approved, and reports what it did at the first opportunity.

**Why.** Two agents with write access to the same machine or account will eventually collide: duplicate downloads, conflicting edits, one side undoing the other's fix. The collision is rarely deliberate and never announced in advance; only a report-in habit prevents it. The coordinator exists so that exactly one side holds the sequencing picture at any moment.

**How to apply.**
- Define "shared" in writing during setup: which machines, accounts, folders, and services count as shared resources.
- Keep the notice short and early: intent, target, timing — sent while an objection is still cheap.
- The coordinator acknowledges, sequences, or objects; silence counts as no objection only if that was agreed in advance, and only after the agreed window.
- Log shared actions on the workboard (Rule 2), so both sides can see what has already happened.

**Anti-pattern.** The secondary finds a shared machine misconfigured, fixes it on the spot, and mentions it in passing days later — after the primary has already scheduled the same repair plus a conflicting workaround.

## Rule 5 — Reports land where the topic lives

**Rule.** Each side's reports go to the destination agreed for them: a default destination for routine reports, with topic-based exceptions the user defines — reports about one topic go to that topic's conversation, reports about another topic to its own. A report or handoff is delivered to the chat that owns its topic, never to whichever conversation happens to be open. When one report covers two topics with different destinations, it is split; it is not duplicated in full to both.

**Why.** A report delivered to the wrong conversation is, in practice, a lost report: it scrolls away among unrelated matters and is missing later, when its topic comes up and its record is needed. Routing by topic keeps each conversation a reliable record of its subject — which is what makes the whole setup auditable after the fact.

**How to apply.**
- Write the routing table down during setup: the default destination, plus each topic exception the user names.
- Route by the report's subject, not by which agent produced it or which chat is currently active.
- If no destination matches, use the default; never invent a new destination for a one-off report.
- Send follow-ups and corrections to the same destination as the original report.

**Anti-pattern.** A progress note posted into an unrelated hobby conversation because that chat was open — where it confuses everyone in the moment and can never be found again later.

## Setting up a pair — checklist

- [ ] Roles are assigned in writing: which agent coordinates, which one reports in
- [ ] The category map is written down: what flows freely, and what never flows
- [ ] Every exception is single and named, with its permitted form stated
- [ ] Sync runs on demand under the three tests; no full-sync job exists
- [ ] The workboard exists, holds only items and progress, and is audited on a cadence
- [ ] The shared-resource list is written down: machines, accounts, folders, services
- [ ] The report-in habit is agreed, including what happens when the coordinator is unreachable
- [ ] The routing table is written down: default destination plus topic exceptions
- [ ] Both agents work from the same written rules — the same version, not summaries of it
