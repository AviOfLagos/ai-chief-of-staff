---
name: daily-sweep
description: >
  This skill should be used at the end of each working day to confirm what shipped,
  catch anything on fire, and pre-flight tomorrow. Triggered on a schedule, or when
  the user says "evening wrap-up", "end of day", "did everything go out", or "run the sweep".
metadata:
  version: "0.1.0"
---

# Daily sweep

The short one. Most days this should take thirty seconds of the operator's attention, and most days the answer is "all clear". Its value is on the day it is not.

Read `config/company.yaml` first.

Then read the Decision Queue and apply any answered rows, per CLAUDE.md. Do this before the checks below — an answered row may change what there is to check.

## Check

**Did today ship.** Every piece dated today in the Content Calendar — did it actually publish? Move published pieces to `Published`. A piece marked `Scheduled` that never went out is the single most common silent failure in this system; check the destination rather than trusting the status field.

**Verify assets, do not trust the status field.** For each piece with `Asset status` = `exported`, resolve `Asset link` (or `asset_path`) against Drive and confirm the file exists, is the right type, and is not empty. Only then set `verified`. If it does not resolve, set `blocked`, write why into `notes_to_designer`, and raise it in the Decision Queue.

Anything sitting at `ready_for_design` past its publish date means no design run was dispatched — that is a `design-run` problem, not a missing file.

This is the same rule as checking the destination rather than the Status column. Both failures are silent, and silent failures are the ones that cost a week.

**Is anything on fire.** Comments, mentions and replies that need a human today — a complaint, a question from a real prospect, a factual correction, anything with momentum. Draft responses for the ones that warrant them.

**Did anything break.** Disconnected channels, failed sends, API errors, lapsed billing on a platform the company depends on.

For each `Live` automation, decide whether it ran cleanly. A run that left no trace — no rows created, no statuses moved, no output — counts as a failure even if nothing errored. Silence is the most common failure mode of a scheduled run and the hardest to notice.

Clean run: set `Failures` to 0 and update `Last verified`.
Failed or silent: increment `Failures` and write what you observed into `Known issues`.
`Failures` reaches 2: set `Status` to `Broken`, pause it, raise it in the Decision Queue, and say so at the top of the output.

**Is tomorrow ready.** Tomorrow's pieces: approved, assets attached, channels connected. Flag anything that will not be ready by morning, tonight, while there is still time to fix it.

**What moved.** From Tasks: closed today, moved but not closed, stalled and why. Anything new that arrived and has not been triaged.

## Output

Under 200 words unless something is wrong.

Structure it as:

- **Shipped** — what went out.
- **Needs you tonight** — only genuinely time-sensitive items. If nothing, say "nothing".
- **Tomorrow** — ready, or the specific gap.
- **Broken** — anything failing, with what it affects.
- **Tomorrow's three priorities.**

If everything is clean, say so in one line and stop. Do not pad a quiet day into a report — the operator learns to skim, and then misses the day that matters.

Write every item needing a human answer to the Decision Queue as its own row. Set `Raised by` to this run, `Raised` to today, `Needed by` to the date after which the decision stops being useful, and `Tier` per the approval tiers. Put the full draft in `Draft` so the decision can be made without opening anything else. Wire `Blocked by` where one decision genuinely gates another.

The prose output is then just: the numbered list, and the queue link.
