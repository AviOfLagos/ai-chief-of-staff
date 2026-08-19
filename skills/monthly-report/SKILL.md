---
name: monthly-report
description: >
  This skill should be used to produce the monthly stakeholder report — the document
  that justifies the work to whoever is paying for it. Triggered on a schedule, or when
  the user says "monthly report", "write the client report", "monthly performance summary",
  or "put together the stakeholder update".
metadata:
  version: "0.1.0"
---

# Monthly report

The document that answers the only question a stakeholder actually asks: *was this worth it?*

Written for whoever is named in `metrics.reporting_to`. Read `config/company.yaml`, the Knowledge Base, and the last four weekly reads before starting.

Then read the Decision Queue and apply any answered rows, per CLAUDE.md. Do this before the checks below — an answered row may change what there is to check.

## Know the reader

A founder, a client and a marketing director each want different things. Before writing, establish which:

- **Founder or owner** — did this produce customers, and what does the next month cost?
- **Client** — what did I get for my money, in terms I can repeat to my own boss?
- **Marketing lead** — what did we learn, and what is the strategic adjustment?

Where the audience is unclear, write for the founder. It is the least forgiving reader and the version that survives translation.

## Structure

**1. The month in three sentences.** What was attempted, what happened, what changes. A reader who stops here should still be correctly informed.

**2. The numbers.** `metrics.north_star` first, with direction and honest context. Secondary metrics beneath. Compare against the previous month and, where available, the trend across the quarter.

Give every number a meaning. "Reach up 40%" is a fact; "reach up 40%, driven almost entirely by two posts about pricing, which suggests the audience wants transparency more than education" is an insight. Stakeholders pay for the second one.

**3. What worked.** Two or three specific pieces, with the actual numbers and the reason. Quote the hooks — stakeholders remember lines, not charts.

**4. What did not.** Include this. A report with no failures is not trusted, and the credibility earned here is what buys latitude next month. Say what was tried, what happened, and what was concluded.

**5. What we learned.** Drawn from the Knowledge Base entries added this month. This is the compounding asset — the argument that month six will beat month one.

**6. What happens next month.** Specific and already decided, not aspirational. Three to five things, each traceable to something in sections three to five.

**7. What we need.** Blockers, decisions, budget, access, or information required from the stakeholder. Be direct. Unasked-for things do not arrive.

## Rules

- **Never fabricate or estimate a metric.** Where data is missing, say so, say why, and say what it would take to fix. Stakeholders forgive gaps; they do not forgive numbers that turn out to be invented.
- Lead with outcomes, not activity. "We published 34 posts" is a timesheet. Volume belongs in an appendix if anywhere.
- Attribute honestly. If a spike came from one external event rather than the strategy, say so.
- Apply `voice.spelling` and the company's tone.
- Keep the main document to two pages. Detail goes in an appendix.

## Output

Produce the report as a document in `workspace.drive_folder`, then deliver the file to the operator along with a short summary in the conversation.

**This is a Tier 2 output.** It goes to the operator for review and it does not go to the stakeholder until they approve and send it. Draft the covering email too, but do not send it.

Finish by telling the operator the one thing in the report most likely to be challenged, and how to answer it.

Write every item needing a human answer to the Decision Queue as its own row. Set `Raised by` to this run, `Raised` to today, `Needed by` to the date after which the decision stops being useful, and `Tier` per the approval tiers. Put the full draft in `Draft` so the decision can be made without opening anything else. Wire `Blocked by` where one decision genuinely gates another.

The prose output is then just: the numbered list, and the queue link.
