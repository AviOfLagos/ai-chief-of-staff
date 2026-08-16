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

## Check

**Did today ship.** Every piece dated today in the Content Calendar — did it actually publish? Move published pieces to `Published`. A piece marked `Scheduled` that never went out is the single most common silent failure in this system; check the destination rather than trusting the status field.

**Is anything on fire.** Comments, mentions and replies that need a human today — a complaint, a question from a real prospect, a factual correction, anything with momentum. Draft responses for the ones that warrant them.

**Did anything break.** Disconnected channels, failed sends, API errors, lapsed billing on a platform the company depends on. Check the Automation Registry for anything already flagged. If a run has now failed twice, mark it `Broken`, pause it, and say so — a silently broken automation is worse than none, because people stop checking.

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
