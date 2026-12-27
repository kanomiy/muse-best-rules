![muse-best-rules](assets/banner.webp)

# muse-best-rules

**Field-tested house rules for personal AI agents** — a curated set of operating rules, routines, and checklists that grew out of one long-running collaboration between a human and their personal agent.

[日本語版](README.md) / [中文全文](README.zh.md)

## About the name "best"

Maybe these are not the best rules. But we hope they help your Muse become the most capable partner you have — for solving problems, and for getting the best out of Muse itself.

Every rule in this repository earned its place the same way:

1. Something went wrong in real, day-to-day operation — a false completion report, a scheduled job stuck for hours on an approval prompt nobody saw, a memory entry compressed until its reason was lost.
2. The failure was reviewed, and a rule was written to prevent that exact failure mode.
3. The human confirmed the rule before it entered the rulebook. Rules adopted from external agent communities and public methodologies went through the same confirmation gate and are marked as adopted, not original.
4. A rule that fires but never changes behavior gets its entry line fixed first; if that fails, it is demoted. A rule survives only while it keeps preventing its failure.

If a rule here has no failure story behind it, it does not belong here.

## What's inside

### Batch 1 (v0.1)

| Pack | What it covers |
|---|---|
| [agent-reliability](skills/agent-reliability/SKILL.en.md) | Premise checks, segmented completion verification, "succeeded but empty" handling, batch downgrade on a failed spot-check, verifying before reporting either success or failure |
| [scheduled-jobs](skills/scheduled-jobs/SKILL.en.md) | Unattended work: collecting approvals before sleep hours, trial runs after logic changes, fixed-shape commands, silent jobs that still leave an expiring footprint, hole-free watermarks, shadow runs with pre-written graduation conditions |
| [memory-architecture](skills/memory-architecture/SKILL.en.md) | Layered long-term memory (core + scene files + index), quality-driven maintenance, keeping the "why" through compression, judging lessons by their denominator, the learning-candidate adoption process |
| [delegation-qa](skills/delegation-qa/SKILL.en.md) | Delegation priced by inspection cost, the three-line inspection procedure, pilot-first batching, judge canaries and judgment debt, anomaly escalation with numbers |

Each pack ships in three full versions, in this order: `SKILL.md` (Japanese, the default file, loadable as an agent skill), `SKILL.en.md` (full English version), and `SKILL.zh.md` (full Chinese version). The three versions are kept in sync; a change to one is a change to all.

### Coming in later batches

- **v0.2** — channel routing, multi-agent collaboration, public-release safety, proactive messaging, plus blank templates (rulebook template, memory core template, footprint log, graduation review sheet, delegation inspection sheet)
- **v0.3** — domain packs under `domain/`: design workflow, AI video workflow, translation & transcription QA

## How to use

- **As skills**: copy a pack's folder into your agent's skills directory. Each `SKILL.md` is self-contained.
- **As a rulebook**: lift individual rules into your own `AGENTS.md` or equivalent. Rules are written to stand alone; each states what it forbids as plainly as what it requires.
- **As templates**: adapt the checklists and record formats. Thresholds and times are parameters — set them for your own household or team.

## Provenance

Rules are of three kinds, and the packs say which is which:

- **Original** — written from this collaboration's own failures and reviews.
- **Adopted** — introduced from external agent communities or public methodologies, then confirmed by the human and rewritten to fit before adoption.
- **Third-party** — not included. Skills and frameworks by others are never repackaged here; a later batch will add a recommended-dependencies page with links and licenses only.

## Privacy

This repository is a distilled, sanitized derivative of a private rulebook. It contains no real names, addresses, employers, accounts, amounts, device or network details, and no case material that could identify the household behind it. Every example is generic or fictional; only the failure *shape* — the part worth learning from — is kept. A sanitization checklist lives in [docs/SANITIZATION.md](docs/SANITIZATION.md) and is re-run in full before every release.

## License

MIT. See [LICENSE](LICENSE).
