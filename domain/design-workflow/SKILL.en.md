---
name: design-workflow
description: An optional domain pack for design work — write the design tokens down before building, hold anti-template discipline and checkable numeric craft values, prefer native platform components, and iterate through a mockup-confirmation gate before any build starts.
---

# Design Workflow

This is an optional domain pack. It sits apart from the general methodology packs; adopt it only if it fits your work. What this pack publishes is a way of combining several public design frameworks, plus the discipline for actually holding to them. The frameworks themselves are third-party works and are not repackaged here — links to the sources live on the recommended-dependencies page (docs/RECOMMENDED.md). What is written here is only our own operating discipline: which tokens to adopt, and how to keep them.

Design failures are usually not failures of taste. A value invented on the spot here, a build started without confirmation there, a stock template applied to make something "look the part" — they accumulate. The rules below cut that accumulation off with five stops: token documentation, anti-template discipline, numeric craft values, native components first, and an iteration flow with a confirmation gate.

## Rule 1 — Write the tokens down before building

**Rule.** For every design task, before any building starts, write a design-token document: the token values, each with the rationale for choosing it, and treat that document as law for the whole build. A value invented on the spot mid-build is a defect, not creativity.

**Why.** A design whose tokens are not fixed first drifts a little at every screen. Spacing, corner radius, color, shadow — each decided as a one-off "just this once" — and overall consistency quietly dissolves. With values and reasons written down first, later changes can be debated at exactly one point — which token changes, and why — instead of becoming screen-by-screen improvisation.

**How to apply.**
- In the token document, write the values for color, spacing, corner radius, shadow, typography, and motion, each with a one-line rationale.
- Build the baseline as a neutral foundation with a single accent, thin borders, and shadows only on elements that genuinely float. Set the concrete values for your own subject.
- If a build needs a value the document does not have, do not use it on the spot: revise the token document first, add the rationale, then use it.
- Make confirmation mockups and final deliverables from the same token document. Different values at confirmation time and in production are themselves a defect.
- Keep the token document with the deliverable, and start the next revision from the previous document.

**Anti-pattern.** Picking "roughly this color" from a color picker as each screen is built, until a dozen similar-but-not-identical colors and spacings have multiplied — consistency decided by accumulated accident, not by anyone's judgment.

## Rule 2 — Hold anti-template discipline

**Rule.** Ban the decorations that make a design "look the part" by default. Do not use default gradients, uniform card kits, all-caps eyebrow labels as decoration, meta strings joined by middle dots, or entrance motion applied to every section. Ground visual choices in the subject itself — its topic, its materials, its setting of use. And spend boldness in exactly one place per design.

**Why.** Template decoration produces the same look no matter the subject. A food log, a finance tool, and a child's photos, all given the same gradient and the same row of cards, each becomes "a product page seen somewhere before", and the subject's own character disappears. Boldness is spent in one place so that the subject-specific judgment concentrates there; keeping everything else quiet is what makes that one place work.

**How to apply.**
- Before starting, name one visual cue unique to the subject — a material feel, the place it is used, an emblematic shape — and derive color and form from it.
- When you want a gradient, first test whether a flat color plus texture carries the design. If it does, the gradient is unnecessary.
- Before lining up cards, check whether rules, whitespace, and heading hierarchy alone can organize the information. Cards are the last resort.
- Decide the single place where boldness is spent in advance, and deliberately add no attention-seeking touches anywhere else.
- Use entrance motion only for transitions that mean something. Applying it uniformly to every section is decoration, not information.

**Anti-pattern.** Laying down a purple-to-blue gradient unrelated to the subject, adding an all-caps eyebrow and a middle-dot meta string, and gridding out rounded cards — if swapping the subject changes nothing about the look, that is not design; it is a template being applied.

## Rule 3 — Keep craft values as a checkable numeric list

**Rule.** Hold finishing craft values as a numeric list, not as feel, and check the deliverable against those numbers. The values below are the working values we have adopted, offered as examples: do not adopt the numbers themselves blindly — set them for your own subject. But once set, hold them numerically.

**Why.** "Somehow looks floaty" and "roughly aligned" cannot be checked. Craft quality is decided by the accumulation of small numbers — concentric corners, how shadows are placed — and only numbers let the maker and the checker reach the same judgment. Finishing values that are never written as numbers depend on whoever happens to be looking, and drift at every revision.

**How to apply.**
- Concentric corners: compute inner radius = outer radius − padding − border width. Do not add roundness by eye.
- Give shadows layers, and put them only on elements that genuinely float (dialogs, menus, popovers). Put no shadow on ordinary surfaces.
- Image outlines are 1px, in black or white at 0.1 alpha. Use that line, not a heavy frame, to settle the boundary between a photo and its background.
- Write hover styles only inside a media query limited to hover-capable environments (@media (hover: hover)). Do not carry hover residue into touch environments.
- Inside overlays and modals, stop overscroll from chaining (overscroll-behavior: contain). Scroll that travels through to the background is a defect.
- Match icon stroke weight to the weight of the adjacent text. Working values as a guide: 1.5px against text weight 400, 2.5px against 700, interpolated proportionally in between.

**Anti-pattern.** Specifying the finish in adjectives alone — "a stronger shadow", "a bigger radius" — and checking the result by impression. Where there are no numbers, nothing can be judged good or bad, and the same argument repeats at the next revision.

## Rule 4 — Prefer native platform components

**Rule.** In development, prefer the platform's native and system components — standard menus, buttons, input parts — over hand-rolled equivalents. Hand-rolled work is allowed only for a special purpose or an explicit requirement.

**Why.** A system component is a bundle of behavior, not just a look: the response when pressed, keyboard and assistive-technology support, and edge-case handling per device are all included. A hand-built imitation carries only the appearance; without the behavior it feels off in small details like press elasticity, and floats in the screen as a foreign object. Using standard parts is not cutting corners — it is taking on behavior that has already been verified.

**How to apply.**
- Before starting, check the platform guidelines for whether a standard component exists for the operation you need.
- If a standard component meets the requirement, do not even consider a custom implementation.
- If you do go custom, write down the one reason, and state explicitly whether it is a special purpose or an explicit requirement.
- Do not build imitations that merely look like the standard part. Either use the standard, or own the difference and design it as your own.
- Platform guidelines are themselves third-party documents. Do not republish them; refer to the originals (links are on the recommended-dependencies page).

**Anti-pattern.** Building your own menu for the sake of visual freedom when a standard menu exists, and shipping a part that lacks press feedback and assistive support and reads as foreign on a real device — trading correctness of behavior for freedom of appearance.

## Rule 5 — Iterate through a confirmation gate

**Rule.** Run revisions through a gated flow. First collect the change requests as one batch; then produce a mockup or preview that shows the effect and get it confirmed; do not start building until every item in the batch is confirmed; then build the whole batch at once, on the signal that all of it is confirmed. Any material that was not asked to change stays byte-identical inside the project.

**Why.** Fixing one point at a time and rebuilding as you go means something else moves at every confirmation, and nobody can tell how much of the work is settled. Confirmation on a mockup is cheap; rework after a build is expensive. And if material nobody asked to change is swept into regeneration or re-editing, unrelated degradation and substitution slip in. Drawing the line between what changes and what does not, in advance, is what protects a revision's quality.

**How to apply.**
- When change requests arrive, first gather all of them into one list. Do not start midway; collect until the batch is complete.
- Present the mockup or preview as a check of layout and proportion, with unchanged materials left exactly as they are. Replace materials only when asked.
- Take confirmation per batch, not per item. Create an explicit "everything confirmed" state before moving to the build.
- If a new change request arrives mid-build, do not mix it in on the spot; stack it as the next batch.
- Do not touch material outside the change set. Recompressing, resaving, or converting format also counts as changing it.

**Anti-pattern.** Rebuilding the whole thing every time a single change request is heard, so that unrelated materials shift slightly at every confirmation — with each version the deliverable degrades, and nobody can trace which change entered when.

## Design work checklist

- [ ] Before building, a design-token document exists, with values and rationales side by side
- [ ] Every value in the build comes from the token document; no value was invented on the spot
- [ ] No default gradients, uniform card kits, decorative all-caps eyebrows, middle-dot meta strings, or uniform entrance motion
- [ ] Visual choices are grounded in the subject itself, and boldness is spent in exactly one place
- [ ] The finish has been checked against the numeric list (concentric radius, shadow scope, 1px outlines, hover scoping, overscroll, icon stroke weight)
- [ ] No hand-rolled substitute stands where a standard component suffices; every custom part has its reason written down
- [ ] Change requests were collected as one batch, and the build started only after the whole batch was confirmed on a mockup
- [ ] Material that was not asked to change remains byte-identical to the original
