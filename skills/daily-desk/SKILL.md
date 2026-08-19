---
name: daily-desk
description: >
  This skill should be used each working morning to clear the desk before the day starts —
  inbox triage with drafted replies, the day's content, and the engagement shortlist.
  Triggered on a schedule, or when the user says "run the desk", "morning brief",
  "what's on today", or "triage my inbox".
metadata:
  version: "0.1.0"
---

# Daily desk

Everything the operator needs to start the day, in one place, answerable in one reply. Target: under ten minutes of their attention.

Read `config/company.yaml` and the Knowledge Base first.

Then read the Decision Queue and apply any answered rows, per CLAUDE.md. Do this before the checks below — an answered row may change what there is to check.

## 1. Inbox

Read the mailbox at `tools.mailbox`. Ignore automated mail, receipts and newsletters unless they contain something actionable.

Categorise every human email: partnership, press, customer, supplier, recruitment, admin, noise. For each one that needs a reply, draft it — in the company's voice, using `voice.email_signoff`, at the length the message deserves.

Flag anything that is Tier 2 under the approval tiers: money, partnerships, press, legal, anything naming a person, anything during a live incident. These get presented individually, never batched.

Extract any commitment made in an email thread into the Tasks database with an owner and a due date. A commitment without an owner is a wish.

**Draft only. Nothing sends.**

## 2. Today's content

Pull today's pieces from the Content Calendar.

- Confirm each has an approved asset and final copy.
- Confirm the destination channel is actually connected at the scheduler. Channels disconnect silently and queued content then goes nowhere.
- Flag anything scheduled for today that is still unapproved.
- For manual-publish channels, hand over a ready-to-post package: file, caption, hashtags, cover frame, and the posting window.

**Verify assets, do not trust the status field.** For each piece with `Asset status` = `exported`, resolve `Asset link` (or `asset_path`) against Drive and confirm the file exists, is the right type, and is not empty. Only then set `verified`. If it does not resolve, set `blocked`, write why into `notes_to_designer`, and raise it in the Decision Queue.

Anything sitting at `ready_for_design` past its publish date means no design run was dispatched — that is a `design-run` problem, not a missing file.

This is the same rule as checking the destination rather than the Status column. Both failures are silent, and silent failures are the ones that cost a week.

## 3. Engagement shortlist

The highest-value fifteen minutes of the operator's day, and it must stay human.

Scan the accounts, hashtags, communities and competitors the audience pays attention to. Surface **ten to fifteen** genuinely worthwhile opportunities — a post where this company has something real to add, a question it can answer, a moment worth acknowledging.

For each: the link, one line on why it matters, and a drafted comment in the company's voice.

Discard anything where the only available comment is generic. A bland comment is worse than silence.

**Never post, follow, like or DM automatically.** Produce the list; the operator sends them as themselves. This is a hard rule and it is not adjustable — automated engagement breaches platform terms, throttles accounts, and reads as bot behaviour. It is also how accounts get suspended.

## 4. Account discovery

Note accounts worth following, tiered:

- **Tier 1** — major players: large organisers, publications, partners, buyers.
- **Tier 2** — emerging creators, micro-influencers, active practitioners.
- **Tier 3** — highly engaged individuals already in the orbit.

Flag any that look like genuine partnership or business-development opportunities and add them to Contacts & CRM at stage `Lead`.

## 5. Anything overdue

From Tasks: anything past its due date, with the owner named and the number of days. Be blunt about what is slipping. From Contacts & CRM: follow-ups now due.

## Output

One numbered list, in this order:

1. **Decisions needed** — Tier 2 items, individually, each with a recommendation.
2. **Email** — drafted replies to approve, numbered.
3. **Today's content** — status, plus anything blocked.
4. **Engagement** — the shortlist with drafted comments.
5. **Follow, and worth watching** — new accounts, tiered.
6. **Slipping** — overdue tasks and due follow-ups.

Then, in one line: what could not be checked today and why.

Keep it tight. If it takes more than ten minutes to read, cut detail, not decisions.

Write every item needing a human answer to the Decision Queue as its own row. Set `Raised by` to this run, `Raised` to today, `Needed by` to the date after which the decision stops being useful, and `Tier` per the approval tiers. Put the full draft in `Draft` so the decision can be made without opening anything else. Wire `Blocked by` where one decision genuinely gates another.

The prose output is then just: the numbered list, and the queue link.
