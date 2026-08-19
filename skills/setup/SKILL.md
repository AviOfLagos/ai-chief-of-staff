---
name: setup
description: >
  This skill should be used the first time the AI Chief of Staff runs for a company,
  or when the user says "set up the chief of staff", "onboard a new company",
  "configure this for my company", "add another company", or when any run finds
  config/company.yaml missing or still containing [fill in] values.
metadata:
  version: "0.1.0"
---

# Setup

Onboard one company. At the end, the system runs on its own schedule and the operator has approved one supervised dry run.

Work through the six stages in order. Do not skip ahead — later stages depend on earlier answers.

## Stage 1 — Find or create the workspace

Ask whether the company already has an *AI Chief of Staff — Operating System* page in the workspace tool.

**If yes:** get the URL. Read it and its child databases. Record every database URL for the config.

**If no:** create it. It needs a Company Profile page, an Operating Manual page, and six databases: Tasks, Contacts & CRM, Automation Registry, Knowledge Base, Content Calendar, Decision Queue. Schemas are in `references/workspace-schema.md` — build them exactly, because every run depends on those property names.

Never build a parallel structure alongside an existing one. One source of truth per thing.

## Stage 2 — Interview the operator

Ask with AskUserQuestion, grouped, a few at a time. Do not ask everything at once and do not ask anything the workspace already answers — read first, then ask only for the gaps.

**Identity.** What the company does in one sentence. What it actually sells. Website. Stage: pre-launch, launched or scaling. Time zone. Currency.

**Audience.** Who buys — role, size, demographic. The problem it solves for them. What triggers someone to buy. Where those people actually spend attention. Who is explicitly *not* the customer.

**Positioning.** The one thing this company owns that competitors do not, and the evidence for it. Named competitors. Claims that cannot be substantiated and must never appear.

**Voice.** Tone in three words. Words the company uses. Words it never uses. Spelling convention. Any account whose tone is a good model.

**Channels.** Which platforms, which handles, and — critically — *a distinct purpose per channel*. If two channels have the same purpose, push back: cross-posting the same thing everywhere is why most content programmes fail. Cadence per channel. Which publish through a scheduler and which are manual.

**Rhythm and approval.** Who approves. Where the approval list should be delivered. What times the runs should fire, in local time.

**Design.** Is a design agent working this calendar? If yes, get the three locations it needs — calendar source, asset input folder, publish target — and record them under `design_agent`. If no, set `design_agent.enabled` to false and the weekly plan fills templates itself. Do not leave this ambiguous: briefing into a void and filling templates twice are both silent failures.

**Risk.** Any account with a prior suspension, strike, or appeal. Any regulatory constraint. Anything the operator is nervous about. Record these verbatim in `risk_flags` — every run reads them.

Where the operator does not know an answer, write `[unknown — ask client]` rather than inventing one, and list it back at the end as an open question.

## Stage 3 — Research what the operator did not supply

Before writing the config, fill gaps from public sources:

- Read the company's website and public profiles.
- Search for the company by name. **If it returns nothing, that is a finding** — report it. Invisibility in search is a strategy input, not a footnote.
- Check whether the site renders server-side. A client-side-only site is invisible to search engines and AI assistants; flag it as a fixable technical issue.
- Research the named competitors: what they claim, where they post, what they do not cover.
- Identify the content gap the company can own.

Present findings to the operator for correction before proceeding. Never write researched material into the config as fact without confirmation.

## Stage 4 — Write the config and mirror it to the workspace

Write `config/company.yaml` from the interview and research. Then update the Company Profile page in the workspace so both match.

The config file and the Company Profile must never diverge. If they do, the config wins and the Profile gets corrected.

## Stage 5 — Verify the plumbing

Check each of these and report a pass or fail per line. Do not assume anything works because it is configured.

- Which connectors are actually live — mailbox, calendar, workspace, files, design tool.
- Whether the scheduler has the stated channels **currently connected**. Channels disconnect silently; a disconnected channel means content is queued into nothing.
- Whether the scheduler's plan covers the number of channels required.
- Whether any platform API the company relies on is in good standing — expired billing and lapsed subscriptions kill metrics quietly.
- Whether `design_agent.publish_target` exists and is writable, when a design agent is enabled. Files with nowhere to land are worse than no files.
- Whether analytics can be read at all. If not, set `metrics.analytics_source` to `screenshots` and tell the operator what to send and when.

Report failures plainly. A run that publishes into a disconnected channel is worse than no run.

## Stage 6 — Schedule, register, and dry run

**Schedule.** Create one scheduled task per enabled run. Conversion rules and the exact trigger prompt format are in `references/scheduling.md` — follow it precisely, because each firing starts a fresh session with no memory of this conversation.

**Register.** Add every scheduled run to the Automation Registry with its owner, schedule, what it produces, and what breaks if it fails. An automation that is not registered does not exist and nobody will fix it.

**Prove the loop.** Write one throwaway row into the Decision Queue, have the operator answer it, and confirm a run reads the answer back and ticks `Applied`. Until that round trip works the system can only talk, not listen — and every other check is beside the point.

**Dry run.** Run `weekly-plan` once, live, with the operator present. Walk them through the approval list. Fix what is wrong. Only then let the schedule take over.

## Finishing

Report back:

- What was configured, in plain language.
- What passed and what failed in Stage 5.
- The open questions still marked `[unknown — ask client]`.
- What the operator's week now looks like, in minutes.
- The single highest-value thing to fix first.

Then tell them how to change things later: edit `config/company.yaml`, or ask for a change in conversation. Nothing else in the plugin should ever need editing for one company.
