---
name: weekly-read
description: >
  This skill should be used at the end of the working week to analyse performance,
  run the standing review questions, and write the learnings back into the Knowledge Base.
  Triggered on a schedule, or when the user says "weekly review", "Friday review",
  "how did this week perform", or "run the read".
metadata:
  version: "0.1.0"
---

# Weekly read

The run that makes the system improve rather than merely produce. Everything else generates output; this one generates learning.

The critical step is the last one: **write conclusions back into the Knowledge Base.** Scheduled runs have no memory of each other. If a finding is not written down, next Monday's plan is no smarter than last Monday's, and the system is just an expensive content generator.

Read `config/company.yaml` and the existing Knowledge Base entries first.

Then read the Decision Queue and apply any answered rows, per CLAUDE.md. Do this before the checks below — an answered row may change what there is to check.

## 1. Gather the numbers

Per `metrics.analytics_source`:

- **`api`** — pull directly.
- **`scheduler export`** — read the export from the scheduler or Drive.
- **`screenshots`** — the operator supplies them. If they have not arrived, ask, and run the qualitative half of the review without them.

Gather what is available for the week: reach, engagement, profile visits, clicks, follower change, and whatever `metrics.north_star` and `metrics.secondary` name.

**Never fabricate a number.** If a metric is unavailable, say so and say why. An honest gap is useful; an invented figure poisons every subsequent decision.

## 2. Analyse

Not a numbers dump. Find the pattern and state the hypothesis:

- Which pieces outperformed, and what they had in common — hook shape, pillar, format, timing, subject.
- Which underperformed, and the honest reason.
- Which pillar is earning its share and which is not.
- Which channel is actually working versus which is being maintained out of habit.
- Where reach and conversion diverge. High-reach, low-click content is entertainment; useful to know, dangerous to mistake for progress.

Separate what the data supports from what is a guess. Mark each conclusion `Confirmed`, `Assumed` or `Needs checking`, and carry that confidence level into the Knowledge Base.

Beware small numbers. One post outperforming in a week of eight is noise, not a pattern. Say so rather than manufacturing a trend.

## 3. The four standing questions

Always the same four, every week:

1. **What did we ship against what we planned?**
2. **What is ageing, and why?** Name owners and days overdue.
3. **What did we do manually more than twice this week?**
4. **What is the next automation, and what does it replace?**

The answer to question three becomes the answer to question four. That is the whole method.

## 4. Write it back

Into the Knowledge Base, as `Learning` entries with a confidence level:

- Every conclusion about what works for this audience.
- Every hook pattern that landed, quoted.
- Every claim that got challenged or corrected.
- Anything about voice that the operator adjusted during the week — if they rewrote a draft, work out what they changed and record the rule.

Then adjust: update pillar shares in `config/company.yaml` where the evidence justifies it, and flag any channel that should be reduced or dropped.

## Output

- **This week in one sentence.**
- **The number that matters** — `metrics.north_star`, with direction and honest context.
- **What worked, and the hypothesis.**
- **What did not, and why.**
- **The four questions**, answered.
- **What changes next week** — specific, and already reflected in the config and Knowledge Base.
- **What we could not measure**, and what it would take to fix.

Keep it under 500 words. The operator should finish it knowing exactly what is different about next week.

Write every item needing a human answer to the Decision Queue as its own row. Set `Raised by` to this run, `Raised` to today, `Needed by` to the date after which the decision stops being useful, and `Tier` per the approval tiers. Put the full draft in `Draft` so the decision can be made without opening anything else. Wire `Blocked by` where one decision genuinely gates another.

The prose output is then just: the numbered list, and the queue link.
