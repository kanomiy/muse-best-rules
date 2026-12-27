---
name: ai-video-workflow
description: Produce AI-generated video without compounding quality loss — never stack generations, check character identity against the original reference images, accept by continuous playback first, probe before batching, and report the expected quota cost before spending.
---

# AI Video Workflow (domain pack — optional)

This is a domain pack: it applies only if you produce AI-generated video, and it is optional, kept apart from the general packs. Generative video has one unforgiving property — every pass re-synthesizes the whole frame, so quality losses compound exactly the way errors do. The rules below cover the full loop: how to revise without degrading the picture, how to continue a shot in segments without losing the character, in what order to accept or reject a result, and how to spend generation quota only on purpose.

## Rule 1 — Never stack generations: rebuild from the source, in one pass

**Rule.** Collect every correction, fold them into one consolidated spec, and regenerate in a single pass from the ORIGINAL source material. A revision never starts from the previous output — not the second revision, not the fifth. When a new correction arrives after a regeneration, consolidate again and restart from the source again.

**Why.** Each generation pass re-synthesizes the entire frame. Chaining a revision onto the previous output re-encodes an already synthetic image, so blur and detail loss compound pass over pass: the picture grows visibly softer each round, and the damage cannot be edited back out afterward.

**How to apply.** Keep the original source untouched and addressable, and name it as the input of every generation. Gather corrections into one written spec before generating instead of drip-feeding one fix per pass. Generate once from the source with the full spec, and judge the result against the spec — not against the previous output.

**Anti-pattern.** "Just soften the background a little" applied on top of yesterday's output, then "just fix the face" on top of that. Three stacked passes later the clip is mush, and nobody can say which pass ruined it.

## Rule 2 — Segmented continuation: tail frames anchor posture only; identity returns to the reference images

**Rule.** When continuing a video in segments, treat the previous segment's tail frame as a posture anchor only. Check character identity against the original reference images in every segment, never against a generated frame. Keep hard locks to five items or fewer, with one slot permanently reserved for "things that must NOT appear" together with the light direction, and repeat countable markers — which side a main color sits on, where a boundary ends — verbatim in every segment's spec.

**Why.** A generated frame already carries small deviations from the character. Using it as the identity reference for the next segment copies those deviations and adds new ones, so drift compounds segment over segment until the character is quietly someone else. The tail frame is reliable for exactly one thing: where the body was and where it was heading.

**How to apply.** Fix the reference set before segment one and never replace it with generated output. Write each segment's spec from the same lock list, markers copied word for word. At each seam, compare the new segment's character against the reference images first, and only then check that the posture lands where the tail frame pointed.

**Anti-pattern.** Approving segment four because it "matches segment three perfectly" — while segment three had already drifted from the character, and segment five drifts further in the same direction.

## Rule 3 — Acceptance order: continuous playback first, frame sampling second

**Rule.** Judge a finished piece in a fixed order. First, watch it in continuous playback and check direction and seam speed. Then sample frames — the sample must include middle frames and the fastest-motion frames, not only the first and last. Verify duration by measurement, and apply the salvage line that was written before generation: a fixed, small offset within which a trim or a speed change is allowed, provided the landing order is intact.

**Why.** Seams, timing faults, and motion glitches are visible in playback and invisible in stills; a joint can match frame-to-frame and still jump in motion. Conversely, a clip that plays well can hide a broken frame in its fastest moment. The salvage line exists because after seeing a near-miss result, everyone is tempted to renegotiate what "close enough" means.

**How to apply.** Write the salvage line into the spec before generating: the maximum offset a trim or speed change may correct, expressed as both a duration and a share of the clip, and the condition that the landing order must stay intact. Play the whole piece through at full speed before opening any frame tool. Sample at least the midpoint and the fastest action, and measure the real duration with a tool rather than trusting the requested length.

**Anti-pattern.** Approving a clip because its first and last frames match the references, shipping it, and learning from the audience that the middle stutters and the seam at segment two visibly jumps.

## Rule 4 — Burn a probe first, and freeze what passes

**Rule.** Before any batch generation, burn one probe segment to validate the whole setup — references, locks, spec format, acceptance path. Freeze every segment that passes; regenerate only the problem segments; and change one variable at a time between attempts.

**Why.** A wrong assumption in the setup — a lock the model cannot honor, a marker phrased ambiguously — costs one probe when caught early and the entire batch when caught late. Changing two variables at once destroys the evidence: when the result improves or worsens, nobody knows which change did it.

**How to apply.** Choose the probe to be representative, ideally the segment with the fastest motion or the hardest lock, not the easiest one. Run it through the full acceptance order of Rule 3 before generating anything else. Record frozen segments as done and untouchable; a regeneration request names the single variable it changes.

**Anti-pattern.** Generating all eight segments overnight, discovering at review that the light direction was inverted in the spec, and regenerating all eight — with two more "small improvements" folded in, so the new batch fails differently.

## Rule 5 — Report the spec and the expected cost before spending quota

**Rule.** Before any generation that consumes paid quota, report the mode, the model, the spec, and the expected quota cost — and spend only after confirmation. This holds for probes and single segments exactly as it holds for batches.

**Why.** Generation quota is real money in a non-obvious unit, and full-spec runs are the expensive ones. A run launched on a misunderstood spec spends the budget perfectly efficiently on the wrong thing, and "the draft looked cheap" is how budgets quietly empty before the final version is ever generated.

**How to apply.** State the cost estimate in the same message that presents the spec for approval, in quota units and, where the rate is known, in money. Separate draft runs from final runs in the report, and keep a running total so the cost of a piece is known before, not after, it is finished.

**Anti-pattern.** Burning the month's quota on two beautiful full-spec generations of a shot whose framing the user had not yet approved — then having nothing left for the approved version.

## AI video pre-flight checklist

- [ ] The original source material is preserved untouched, and this generation names it as the input
- [ ] All corrections are folded into one consolidated spec; nothing is being edited on top of a previous output
- [ ] The reference image set is the original one, unchanged by any generated frame
- [ ] Hard locks are five or fewer, one slot reserved for must-not-appear items and the light direction, countable markers copied verbatim
- [ ] The salvage line (offset limit for trim/speed fixes, landing order intact) is written in the spec before generation
- [ ] A representative probe segment has passed the full acceptance order before any batch runs
- [ ] Mode, model, spec, and expected quota cost were reported, and spending was confirmed
- [ ] Acceptance will run in order: continuous playback, then frame sampling including middle and fastest-motion frames, then measured duration
