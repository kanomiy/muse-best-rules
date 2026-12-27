---
name: public-release-safety
description: Gate anything published externally — posts, videos, store assets, public documents — with a source inventory that keeps private material out by default, and a final check of the exact artifact the audience will receive.
---

# Public Release Safety

Publishing is the one direction information cannot be recalled from. Material built from the user's own files carries a specific risk: the most convenient source is usually the most private one — a test photo from a personal library, a clip shot at home, a sample file that happens to be open. This pack is the gate that material passes before it goes out. It works together with the search-based sweep in [docs/SANITIZATION.md](../../docs/SANITIZATION.md), which covers the text of a release; this pack covers the assets themselves.

## Rule 1 — Inventory every asset's source before anything is published

**Rule.** Before anything is published externally, list every asset that will appear in it and where each one came from. Anything carrying personal privacy — the user's or their family's images or footage, footage of the home, private test samples, or anything drawn from a private library — is never used without the user's explicit permission for that specific use, however handy the source is. Publication uses only privacy-free material: scenery, product interfaces, openly published assets, or material the user provided specifically for publication.

**Why.** Privacy failures in published material are almost never deliberate; they are convenience failures. The private sample was already open, already the right size, already on the clipboard. A source inventory forces the question "where did this come from?" to be asked while the answer can still change the outcome. And permission, when it exists, is for a named use — it is not a general license to reuse a person's material anywhere.

**How to apply.**
- Build the inventory from the final artifact, asset by asset: every image, clip, screenshot, quote, and file.
- Record each asset's source in one line: created for this release / openly published asset / provided by the user for this use / from a private library.
- Anything from a private library is out by default; it comes back in only with the user's explicit permission naming that asset and that publication.
- If an asset's source cannot be established, treat the asset as private.
- Prefer substitutes that carry the same information without the privacy: the product's interface instead of a photo of it in the home, scenery instead of a family snapshot.

**Anti-pattern.** A demo video assembled from the user's own test samples because they were already on disk — including a shot of the family pet filmed at home — published without anyone ever deciding that this material should be public.

## Rule 2 — Check the exact artifact that goes out, not the working files

**Rule.** Immediately before publication, run a final check on the exact artifact the audience will receive — the rendered video, the composed post, the uploaded asset, the final document — not on the scripts, drafts, or source files it was made from. The check covers both content (does anything private appear, measured against Rule 1's inventory?) and form (is this the right version, complete, with nothing substituted at the last step?). If the artifact changes after the check, it is checked again.

**Why.** The last step is where substitutions happen: an export picks the wrong take, an upload dialog attaches the neighboring file, a platform preview crops differently than expected. Checking the working files certifies a version the audience may never see, while the version they do see went out unexamined. The audience receives the artifact, so the artifact is what gets checked.

**How to apply.**
- Open the artifact itself: play the video end to end, read the post as rendered, view the document as exported.
- Compare it against Rule 1's inventory: every asset present is on the list, and nothing on the list is missing.
- Check the whole artifact, not a sample of it — private material hides in middle frames and final seconds, not in thumbnails.
- Re-check after any regeneration, re-export, or re-upload, however small the change was supposed to be.

**Anti-pattern.** Reviewing the script and the source folder, approving both, and then publishing an export that silently used a different take — the private clip included — because the export itself was never looked at.

## Release checklist

- [ ] Every asset in the artifact is inventoried, with its source recorded in one line
- [ ] No private-library material is present without the user's explicit permission for that asset and that use
- [ ] Assets whose source cannot be established are treated as private and excluded
- [ ] The final artifact itself — as the audience will see it — has been checked end to end
- [ ] Any change after the check triggered a re-check of the new artifact
- [ ] The text sweep in docs/SANITIZATION.md has been run for this release
