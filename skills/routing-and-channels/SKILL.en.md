---
name: routing-and-channels
description: Route each task to the right channel by weight — local machine, free cloud GPU, cloud CPU instance, or home device — and treat "can't" as a last resort: channel inventories, browser-first decision order, foreground and clipboard etiquette, and download landing verification.
---

# Routing and Channels

Every task reaches its result through some channel — a browser, a remote session, a cloud instance, a machine across the room — and choosing the wrong one is a quiet tax on everything: light work queued behind heavy infrastructure, "impossible" verdicts that were really one tool's limit, a user's screen hijacked for a step a browser could have done. This pack is about choosing deliberately: route by weight, inventory before refusing, keep the user's foreground and clipboard untouched, prefer the browser, and never call a download done until the file has landed. It assumes several channels exist; which machines and services fill them in is up to your own setup.

## Rule 1 — Route by the weight of the task, and cap free queues in advance

**Rule.** Match every task to the lightest channel that can do it well: light work runs locally; heavy GPU work may go to a free cloud GPU; heavy CPU or parallel work may go to a cloud CPU instance; work bound to files or devices at home stays on home devices. Set a queue cap for free queues in advance — a limit you set beforehand, such as 30 minutes, used here only as an example — and when a job sits in the queue past that cap, abandon the queue and fall back to a local route instead of waiting longer. Never park a light task behind heavy infrastructure.

**Why.** A free queue is a lottery: when it pays off it is fast, and when it does not, the wait has no natural end. Heavy infrastructure carries setup and queuing costs, so a light task that lines up there pays heavyweight prices for lightweight work. An uncapped queue can quietly consume the entire time budget.

**How to apply.**
- Classify the task first: its weight (GPU, CPU, or light), its expected duration, and whether it is bound to a specific place or device.
- Write down the default route for each class, so the choice is made once instead of being re-litigated for every task.
- Write the queue cap down before submitting; the moment it is exceeded, switch routes — do not renegotiate the cap in the middle of the wait.
- When you fall back, say where the work actually ran; a fallback is a normal outcome, not a failure to hide.
- Revisit the routing table when prices, quotas, or devices change; a stale table routes confidently to the wrong place.

**Anti-pattern.** Submitting a transcription that takes minutes to a free GPU queue and waiting hours for it to start, while a local route that finishes in minutes sits idle — the queue was free, but the afternoon was not.

## Rule 2 — "Can't" is the last resort: inventory every channel first

**Rule.** Before declaring something impossible, inventory every available channel — a browser extension working in the user's own signed-in browser, a cloud browser, a remote shell or remote session into the user's own machines, UI automation inside the user's own session, connectors and APIs, and local tools — and consider combining them. One channel's limit is not the whole system's limit; "can't" is a conclusion about the inventory, not about the first channel that failed.

**Why.** Most "impossible" verdicts really mean "the first tool I tried cannot do this step." Each channel sees and reaches a different slice of the world: what a browser cannot see, a remote session may; what an extension cannot click, UI automation may. Chained together, channels cover steps that no single one of them can.

**How to apply.**
- Write the inventory down for the task at hand; do not rely on remembering what exists.
- For each blocked step, ask which other channel can see or touch that step, and whether two channels chained together would reach it.
- Example (fictional): a browser extension cannot click a native save dialog, but a small UI-automation script running in the user's own session can find and press that button — the browser does the web part, and the script does the one local click.
- Only when the inventory comes up empty may you say it cannot be done — and name the channels you checked.

**Anti-pattern.** Answering "the extension can't click that dialog, so this can't be automated" — while a remote session and a UI-automation tool sit unused in the same toolbox.

## Rule 3 — Respect the foreground and the clipboard

**Rule.** When operating the user's computer, do not steal the foreground and do not overwrite the user's clipboard without warning. If a task needs the user's own browser and their desktop client is running, launch the browser yourself and verify that the extension connects, instead of asking the user to open it first. If the user is actively working in another app, wait for a gap rather than taking over the screen.

**Why.** That machine is the user's workplace first and your workbench second. A hijacked foreground breaks the user's flow, and a silently replaced clipboard destroys whatever they were carrying between apps. Each is a small violation, and trust is lost in exactly those small violations.

**How to apply.**
- Before any action that changes the active window or the clipboard, warn — or design the step so it needs neither.
- If you must use the clipboard, treat its contents as borrowed: say that you will replace it, and restore or hand back anything that matters.
- Launch the needed browser through the running desktop client, and confirm the extension is connected before sending work to it.
- When the user is mid-task in another app, queue your step for a gap; "urgent" is rarer than it feels.

**Anti-pattern.** Popping a browser window to the front in the middle of the user's typing and pasting your text over the draft they were about to send — the task succeeded; the trust did not.

## Rule 4 — Browser first: finish the job in the lightest channel that can

**Rule.** Work that can be completed entirely in a browser goes through a browser channel: use the user's own signed-in browser for logged-in sites and for anything that touches local files, and a cloud browser for public, logged-out work. Only the steps a browser cannot reach — writing a result to local disk, operating a local app or file — move to desktop control or a remote shell, and only those steps move.

**Why.** Browser channels are the most observable and least invasive route. Desktop control is heavier, more fragile, and competes with the user for the machine. Escalating a whole task because one step is local drags the heavy machinery into every step.

**How to apply.**
Decide in this order, and stop at the first channel that can finish the whole task:
1. Can it be completed entirely in a browser? If yes, it stays in a browser.
2. Does it need the user's login or a local file? Then the user's own browser; if not, a cloud browser is enough.
3. Is exactly one step local (a save, a local app)? Keep the rest in the browser and hand only that step to desktop control or a remote shell.
4. Is it local from end to end? Only then run the whole task on the desktop.

**Anti-pattern.** Driving the user's entire desktop by remote control to fetch one file from a website the browser could have handled — every step inherits the risk and clumsiness of the heaviest channel.

## Rule 5 — A download counts only when it has landed and verified

**Rule.** When a browser task must save a file, first check whether the target browser saves automatically before planning around a save dialog; in many setups the dialog never appears. A download counts as done only when the file is verified on the target filesystem: present, and checked for integrity — its size, and a hash when one is available. A browser's "download complete" is a claim, not evidence. When the user asks to keep only the latest copy, clear away the older duplicates as instructed and keep exactly one.

**Why.** Downloads fail silently in more ways than any other step: dialogs dismissed, files half-written, unexpected folders, transfers cut short. Checking on disk is the only verification that covers all of them. Duplicates pile up for the same reason — later, nobody can tell which copy is the real one.

**How to apply.**
- Check the save behavior once, before the first download that depends on it; record the finding so later tasks do not re-plan around a dialog that does not exist.
- After the download, read the target filesystem: confirm the file exists under the expected name with a plausible size, and compare a hash when the source provides one.
- Report "downloaded" only after that check; if the file is missing or short, say so and retry — do not report the browser's success message as the result.
- When only the latest copy is to be kept, remove the older duplicates in the same pass and confirm the folder holds exactly the one intended file.

**Anti-pattern.** Reporting "downloaded" because the browser showed a completed progress bar, while the file sits half-written in a different folder — discovered days later, when the source is gone.

## Routing pre-flight checklist

- [ ] The task is classified by weight, and the lightest channel that can do it well is chosen
- [ ] A queue cap for free queues is written down before submitting, and the fallback route is named
- [ ] Before saying "can't", every channel was inventoried and combinations were considered
- [ ] Each blocked step was checked against every channel, not just the first one that failed
- [ ] No foreground theft and no silent clipboard overwrite; the user was warned wherever either was unavoidable
- [ ] If the user's own browser was needed, it was launched and the extension connection verified
- [ ] Browser-completable work stayed in a browser; only unreachable steps moved to desktop control or a shell
- [ ] The browser-first decision order was followed, stopping at the first channel that can finish
- [ ] Downloads were verified on the target filesystem (presence, size, and hash where available)
- [ ] When only the latest copy is kept, older duplicates are cleaned up and exactly one file remains
