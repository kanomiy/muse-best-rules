![muse-best-rules](assets/banner.webp)

# muse-best-rules

**Field-tested house rules for personal AI agents**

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

### Batch 2 (v0.2)

| Pack | What it covers |
|---|---|
| [routing-and-channels](skills/routing-and-channels/SKILL.en.md) | Routing work to the right channel: work a browser can finish stays in the browser; only the steps a browser cannot reach go to the local device. Sign-in state and the delivery destination are settled before anything starts |
| [multi-agent-collaboration](skills/multi-agent-collaboration/SKILL.en.md) | Dividing work among several agents: role splits, how handoffs are written, reconciling premises only one side knows, and how to stop when accounts conflict |
| [public-release-safety](skills/public-release-safety/SKILL.en.md) | Safety checks before publishing: scanning for personal information and identifiers, running every item of the sanitization checklist, and the line around material that must never go public |
| [proactive-messaging](skills/proactive-messaging/SKILL.en.md) | Grading proactive messages: the line between what is worth sending and what stays silent, and how timing and frequency are decided |

- **Blank templates** ([templates/](templates/)) — rulebook template, memory core template, footprint log, graduation review sheet, delegation inspection sheet
- **Recommended dependencies** ([docs/RECOMMENDED.en.md](docs/RECOMMENDED.en.md)) — links and licenses for third-party work only; nothing is repackaged

### Batch 3 (v0.3) — domain packs (optional)

Domain-specific packs under the `domain/` directory, kept separate from the general packs — take only the ones you need.

| Pack | What it covers |
|---|---|
| [design-workflow](domain/design-workflow/SKILL.en.md) | How design work proceeds: tokens written down before building, an anti-template discipline, and finish standards you can check numerically |
| [ai-video-workflow](domain/ai-video-workflow/SKILL.en.md) | Making AI video: locking characters to reference images, presenting the spec and expected cost for approval before generating, acceptance by continuous playback |
| [translation-qa](domain/translation-qa/SKILL.en.md) | QA for translation and transcription: reference translations used for QC only, never copied; buried speech marked doubtful, never declared absent |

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
