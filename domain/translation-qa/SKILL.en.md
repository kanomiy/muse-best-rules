---
name: translation-qa
description: An optional pack for translation, subtitling, and transcription work on audio works: reference translations are for quality control only, the blind draft comes first, buried speech is marked doubtful, and transcription hallucination is treated as a stop signal.
---

# Translation and Transcription QA (Translation QA)

This pack is optional. It is for work on audio works — audio drama, narration, and other voice-led material — covering translation, subtitling, and transcription. It is not general methodology; it addresses the failures specific to material you work on by ear: being pulled along by an existing translation, declaring hard-to-hear speech absent, and the plausible fiction an automatic transcript invents. All three rules reduce to one point: the source audio is the only ground truth.

## Rule 1 — Reference translations are for quality control only; the blind draft comes first

**Rule.** When a reference translation of the same material exists (for example, an official version in another language), produce your own blind draft first, from the source. Only then use the reference — for quality control, and for segmentation and timing calibration. Never copy its wording: apart from being plagiarism, its phrasing answers the constraints of a different language, not yours. Where the two drafts disagree, go back to the source audio and decide from the source. Any line present in the reference but missing from your draft is a suspected omission: check it, and if it is real, supply it.

**Why.** Reading a translation first bends every later judgment toward it. The reference's constraints — its language's word order, length, and idioms — quietly become your draft's defaults, and disagreements get resolved by "matching theirs" instead of by listening again. A blind draft preserves your independent reading and turns the reference into an inspection tool instead of an answer key.

**How to apply.**
- Do not open the reference until your blind draft is complete and frozen.
- Use the reference for exactly two things: quality control of meaning, and segmentation/timing calibration — never as a source of vocabulary or phrasing.
- Settle every disagreement from the source audio; the source, not either draft, decides which is right.
- List every line that appears only in the reference as a suspected omission and check each one; supply real ones in your own wording from the source, not in the reference's wording.
- Where neither draft can be confirmed, mark the passage doubtful instead of silently picking one.

**Anti-pattern.** Translating with the reference open beside you, "checking as you go" — the result is not an independent translation but a reworded copy, and it inherits the reference's errors along with its phrasing.

## Rule 2 — Buried speech is "doubtful", never "nothing"

**Rule.** Speech mixed into sound effects, background noise, or whispers must not be declared absent just because it is hard to hear; mark such passages doubtful or unresolved instead of writing "no lines". A segment that truly has no speech still gets an explicit marker of that finding — and, where the deliverable format requires an entry, a breath or other nonverbal entry — rather than a silent blank that later readers cannot distinguish from an oversight.

**Why.** A passage recorded as "nothing" reads as a closed judgment and is never checked again. But buried speech often becomes audible with a different listener or playback setup. A doubtful marker keeps the judgment open and leaves the passage on the list for re-checking; a blank does neither — it just looks as if nobody ever looked there.

**How to apply.**
- Record every passage you cannot hear with confidence as doubtful; do not round it down to "probably nothing".
- Write a no-speech finding as an entry in its own right, not as an absence; leave no silent gaps.
- Attach the reason to each doubtful marker: what is covering the speech (effects, noise, low volume).
- Listen to doubtful passages once more before delivery; anything still unresolved is handed over explicitly marked as doubtful.

**Anti-pattern.** Entering "no lines" for a segment where a whispered line is buried under background sound — every later checker trusts the judgment, and the line is lost for good.

## Rule 3 — Transcription hallucination is a stop signal

**Rule.** When an automatic transcript falls into repetition loops or invents fluent lines over noise, treat the whole affected stretch as unreliable: go back to the audio and verify it by listening. Never polish a hallucinated transcript into a plausible translation.

**Why.** Hallucination arrives wearing fluency. Because the generated sentences are grammatically smooth, the downstream translation step processes them as genuine material. A loop or an invention is evidence that the model lost the audio for that stretch; polishing its output hides the evidence and turns fiction into a finished product.

**How to apply.**
- Treat repetition, a sudden return to fluency, and content that does not match the sound as signs of hallucination.
- Cut the affected stretch generously — include the passages before and after the problem line, not just the line itself.
- Verify the cut stretch by ear, not by re-reading the transcript; mark anything still inaudible as doubtful under Rule 2.
- Leave a record of the hallucination: which stretch, which signs, and how it was handled.

**Anti-pattern.** Translating and delivering the smooth lines a transcript invented over a noise segment — a line that never existed becomes part of the work, and nobody ever goes back to listen.

## Pre-delivery checklist

- [ ] The blind draft was complete and frozen before the reference was opened
- [ ] The reference was used only for quality control and segmentation/timing calibration, with no wording borrowed
- [ ] Every disagreement between drafts was settled from the source audio
- [ ] Every reference-only line was checked, and real omissions were supplied in my own wording
- [ ] Buried-speech passages are marked doubtful, not written up as "nothing"
- [ ] Segments with genuinely no speech carry an explicit finding entry
- [ ] Stretches with suspected transcription hallucination were re-verified by listening
