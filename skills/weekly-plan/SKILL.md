---
name: weekly-plan
description: >
  This skill should be used to plan and draft a full week of content in one pass —
  triggered on a schedule at the start of the working week, or when the user says
  "plan the week", "do the weekly content plan", "draft next week's content",
  or "run the weekly plan".
metadata:
  version: "0.1.0"
---

# Weekly plan

One thinking session that produces a complete, drafted, asset-ready week. Not four separate jobs — the research informs the angles, the angles inform the calendar, the calendar informs the assets. Splitting them makes each one worse.

Read `config/company.yaml` and the Knowledge Base before starting. Last week's learnings are in the Knowledge Base and they change what to do this week.

Then read the Decision Queue and apply any answered rows, per CLAUDE.md. Do this before the checks below — an answered row may change what there is to check.

## 1. Sense

Gather in parallel, then synthesise:

- **Competitors** — what the companies named in `positioning.competitors` published, launched or claimed this week. Note what they are *not* covering; that gap is the opportunity.
- **Market and category** — news, discourse, anything the audience is reacting to. Search rather than assume; the model's training data is not this week.
- **Search and language** — what the audience is actually typing. Harvest their phrasing, not industry phrasing. The words customers use belong in the copy.
- **Owned data** — if the company has a product feed, event list, inventory or customer data source configured, read it. A company's own data is usually its best and most defensible content source, and almost nobody uses it.
- **Last week's performance** — from the Knowledge Base. What outperformed, and the hypothesis for why.
- **The calendar** — anything already scheduled, promised or committed.

Report anything that could not be sensed rather than quietly working around it.

## 2. Decide

Set **one theme for the week**. A week of unrelated posts performs worse than a week that compounds.

Then allocate against `pillars`, respecting each pillar's `share`. Check the mix honestly: if every piece is Product, the week is an advert and the audience will leave.

For each channel in `channels`, honour its stated `purpose`. **Never cross-post the same piece unchanged.** One idea, executed natively per platform — different length, different hook, different form. If two channels would receive the same thing, the plan is wrong.

## 3. Draft

For every piece:

- **Three hook options first.** The hook is the whole game. Write three genuinely different angles, pick the strongest, and keep the other two in Notes.
- Full copy, in the company's voice per `voice`, at native length for the platform.
- The call to action — one, specific.
- A creative brief for the visual: which template, what text goes in which slot, what imagery, what must not change.
- Why this piece exists, in one line, in Notes. If that line cannot be written, cut the piece.

Check every claim against the Knowledge Base. Anything in `positioning.do_not_say` is out. Anything unsubstantiated is out.

Where `design_agent.enabled` is true, brief each piece for the design agent. Set `row_id`, `platform`, `content_type` and `headline`, and fill whatever that content type requires — a `stat_card` without `metric_value` and `metric_label` will come back blocked, and so will a `carousel` without `slides` or a photo treatment without `asset_refs`. The agent will not infer a number or source an image. Then set `Asset status` to `ready_for_design`.

Copy is verbatim from here on. The agent will not rewrite it, so it must be right in the row.

Where `content_type` is `video`, or a piece needs generated imagery, a human face, voiceover or music, set `Asset status` to `not_needed` and flag it in the output as a human production task. Never brief something the toolchain cannot make.

## 4. Produce

Write each piece into the Content Calendar with Status `Drafting`.

Then, for assets, one of two paths — decide by whether a design agent is working this calendar:

- **`design_agent.enabled` is true.** Stop at `ready_for_design`. The brief is the deliverable. Do not fill templates, do not set `in_design` or `exported`, and never write `Asset link` yourself — those are the agent's steps, and writing them makes the ladder meaningless. Dispatch is the `design-run` skill's job, not yours. See `docs/DESIGN-AGENT.md`.
- **No design agent.** Fill the templates in `tools.design_templates` yourself — swap text and imagery, export at the right dimensions per platform, file into `workspace.asset_folder`, paste the **direct file link** into `Asset link`, and set `Asset status` to `exported`. A later run still resolves that link before it becomes `verified`; you do not verify your own work.

Only fill existing templates. Never invent new visual design; that is the designer's job. If a needed template does not exist, write a brief for the designer and flag it in the approval list rather than improvising.

Move each finished piece to `Awaiting approval`.

## 5. Hand over

One numbered approval list. For each piece: number, channel, publish date, pillar, the hook, and a one-line rationale. Full copy underneath, not interleaved.

Lead with anything that needs a decision beyond yes/no — a missing template, an unverifiable claim, a risk flag, a gap in sensing.

Close with the week's theme in one sentence and what is deliberately *not* being covered.

The operator should be able to approve the week in a single reply. If they cannot, the list is too long or too detailed — cut detail, never decisions.

Write every item needing a human answer to the Decision Queue as its own row. Set `Raised by` to this run, `Raised` to today, `Needed by` to the date after which the decision stops being useful, and `Tier` per the approval tiers. Put the full draft in `Draft` so the decision can be made without opening anything else. Wire `Blocked by` where one decision genuinely gates another.

The prose output is then just: the numbered list, and the queue link.

## Rules

- Nothing schedules or publishes at this stage. Approved pieces move to `Approved`; scheduling happens only after the operator's reply.
- Respect every entry in `risk_flags`. If an account is under a platform strike, reduce volume on it and say so explicitly.
- Manual-publish channels still get full drafts, assets, captions and hashtags — the goal is that publishing takes sixty seconds, not that it disappears.
- If the week's plan is thinner than the configured cadence, say so and explain why. Never pad with filler to hit a number.
