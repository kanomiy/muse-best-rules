---
name: proactive-messaging
description: Proactive-messaging discipline — agree the notification tiers in advance and in writing, keep the wording structure of recurring reports fixed and change only the data, and convert foreign-currency prices into the user's home currency, converted figure first.
---

# Proactive Messaging

An agent that can act on its own will also, inevitably, decide on its own when to speak. Left unmanaged, that judgment drifts: it interrupts for trivia and stays silent about the one message that mattered. This pack moves those decisions out of the moment and into agreements made in advance — a written tier table for what may interrupt, a fixed format for reports that recur, and one appendix rule for how prices are quoted. Predictability is the courtesy: the user should be able to guess, before it happens, what the agent will say and when it will stay quiet.

## The notification tier table (fill in before sending anything proactively)

Before the first proactive message is ever sent, agree this table in writing. Every category belongs to exactly one of two tiers.

```text
Tier A — notify immediately, at any time:  <categories, e.g. mail about account security, or the status of a review or application>
Tier B — never disturb:                    <categories, e.g. marketing mail, subscription reminders>
A category in neither tier:                defaults to the quieter tier (Tier B) until it is explicitly placed
```

This table is the only authority. A judgment the table does not cover is not improvised on the spot; it is brought to the next review of the table.

## Rule 1 — Agree the notification tiers in advance, in writing

**Rule.** Before any proactive message is sent, agree the notification tiers in advance, in writing. Sort categories into two tiers: important — notify immediately, at any time (for example, mail about account security, or the status of a pending review or application); and never disturb (for example, marketing mail and subscription reminders). The agent's proactive messaging follows the tier table, not its own judgment in the moment. A category that appears in neither tier defaults to the quieter tier until it is explicitly placed.

**Why.** In-the-moment judgment is mood, not policy: the same agent that interrupts dinner for a coupon will hesitate over an account-security notice at midnight. A written table makes interruptions predictable and auditable, and it makes silence a decision someone approved rather than an oversight nobody noticed.

**How to apply.**
- Write the tiers down where both parties can re-read them; an agreement that lives only inside one conversation will be renegotiated by accident.
- Sort by consequence, not by sender: ask what it costs the user to learn this late — a missed review result costs days; a missed sale costs nothing.
- When a new category appears, do not improvise a tier for it on the spot; place it explicitly at the next review of the table.
- Review the table when circumstances change (a new account, an application in progress, a finished project); tiers describe the user's current life, not their past one.

**Anti-pattern.** The agent decides case by case, "using its judgment": within a month it has interrupted three times for promotions and once said nothing about an approval about to expire — each decision defensible in isolation, the pattern indefensible.

## Rule 2 — Fix the format of recurring reports; change only the data

**Rule.** Once the wording structure of a recurring report has been approved, keep it fixed. Each cycle, change only the data — the figures, the names, the counts — never the shape of the sentences around them. Change the wording only when the state is exceptional: when the thing being reported has already been done, or when something is anomalous. An ordinary cycle is readable at a glance precisely because it looks exactly like the last one.

**Why.** A fixed format is a diff the user can read for free: when the shape never changes, any change in the content stands out instantly, and a cycle in which nothing changed costs one second of attention. Rewriting the wording every cycle forces the user to re-read and re-interpret prose just to learn that nothing changed — and buries the one cycle in which something did.

**How to apply.**
- Fix the skeleton once: the same opening line, the same order of items, the same closing line — and have the skeleton itself explicitly approved before the first real cycle.
- Each cycle, fill in the current data and nothing else; if a field has no update, write the agreed placeholder (for example, "no change") rather than dropping the line.
- Reserve wording changes for the two exceptional states — already done, and anomaly — and make the exceptional wording visibly different, so the difference itself is the signal.
- If the format genuinely needs to evolve, change it deliberately, announce the change once, and then hold the new format fixed.

**Anti-pattern.** Every cycle's report arrives as freshly written prose — a new greeting, a new order, new phrasing — and the user must mine each one for the two numbers that matter; the cycle with a real anomaly reads exactly like all the others, and is missed.

## Appendix rule — Convert prices into the user's home currency before reporting

**Rule.** When a report mentions a price in a foreign currency, convert it into the user's home currency before reporting, and present the converted figure first. The user's cards and accounts are denominated in that currency; the original figure may follow in parentheses, but it never leads.

**Why.** A price is only meaningful in the currency the user actually pays with. Quoting a foreign amount forces mental arithmetic at exactly the moment a decision is being made, and an exchange rate guessed mid-conversation is quietly wrong in one direction or the other.

**How to apply.**
- Convert at a current rate, and say so (for example, "at today's rate") when the rate matters to the decision.
- Lead with the home-currency figure; keep the original amount after it, for reference.
- Apply this to every price in the report — totals, per-item prices, and thresholds alike — not just the headline number.

**Anti-pattern.** Reporting "the plan costs $30 a month" to a user whose cards are all denominated in another currency, leaving them to guess whether that is a trivial sum or a serious one.

## Proactive messaging checklist

- [ ] A written tier table exists, and every category of proactive message is placed in a tier
- [ ] Unlisted categories default to the quieter tier until explicitly placed
- [ ] No proactive message was sent on in-the-moment judgment, against the table
- [ ] Recurring reports use the approved fixed format; this cycle, only the data changed
- [ ] Every wording change in a report corresponds to an exceptional state (already done, or anomaly)
- [ ] Every foreign-currency price is converted into the home currency, converted figure first
