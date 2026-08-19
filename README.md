# AI Chief of Staff

Runs the content, comms and growth operations of a small company on a schedule.

Company-agnostic and niche-agnostic. One config file changes per company; nothing else does.

## The idea

Most attempts at this fail in one of two ways. Either they are a pile of prompts someone has to remember to paste — so they run for three weeks and stop. Or they are wired together in an automation platform — so there are fifteen brittle pipes and the person holding it has to debug something they did not build.

This is neither.

The work is **five scheduled runs**. Each one is a single thinking session that covers several jobs at once, because those jobs share context. Research, keyword work, calendar planning and repurposing are not four workflows — they are one Monday morning, and splitting them across four pipes makes each one worse.

There is nothing to maintain. No automation platform, no scripts, no webhooks.

## Two halves

| | Where | What it is |
| --- | --- | --- |
| **The record** | Notion + Drive | Tasks, contacts, automations, knowledge, content calendar. Persists. |
| **The worker** | This plugin | Reads the record, does the work, writes back. |

The record already exists as a Notion template — *AI Chief of Staff — Operating System*. This plugin does not replace it. It operates it.

That matters because every scheduled run starts as a fresh session with no memory of the last one. The workspace is the memory. Skimp on it and the system never gets smarter.

## The five runs

| Run | When | What it swallows |
| --- | --- | --- |
| `weekly-plan` | Start of week | Competitor research, market and keyword research, owned-data mining, the week's calendar, repurposing, creative briefs, all copy drafted, assets populated |
| `daily-desk` | Each working morning | Inbox triage and drafted replies, today's content, engagement shortlist with drafted comments, account discovery, overdue items |
| `daily-sweep` | Each working evening | Did it ship, anything on fire, anything broken, tomorrow pre-flighted |
| `weekly-read` | End of week | Performance analysis, the four standing review questions, learnings written back to the Knowledge Base |
| `monthly-report` | Monthly | The stakeholder report that answers "was this worth it?" |
| `design-run` | On demand | Dispatches briefed rows to the design agent and reconciles the manifest back |

Every run reads the **Decision Queue** before doing anything and writes its approval items back into it as rows. That queue is the two-way channel: runs ask there, the operator answers there, and the next run reads the answer back and ticks it off. Without it a run writes into the workspace and nothing reads the reply out, so the same decision gets raised forever.

Asset production hands off through the Content Calendar on a status ladder, with each side writing only its own steps. The design agent does not self-trigger — `design-run` sends it a batch and reads its manifest back. It will block a row rather than invent a metric or generate an image, which is the behaviour you want. Full contract in `docs/DESIGN-AGENT.md`.

Plus `setup`, which onboards a company and schedules the rest.

## Setup

1. **Install the plugin.**
2. **Connect the accounts.** Mailbox, calendar, workspace, files, design tool. Each connects through OAuth in the app — there are no API keys to paste and no secrets in this repo, so it can be shared freely.
3. **Run the `setup` skill.** It interviews you, researches what you did not supply, writes the config, mirrors it into the workspace, verifies the plumbing, creates the scheduled tasks, and walks you through one supervised dry run.

Nothing runs unattended until that dry run is approved.

## Adding another company

Duplicate the workspace page, rewrite the Company Profile, and run `setup` again against a fresh config.

Nothing in `skills/` changes. If you ever find yourself editing a skill for one company, something belongs in the config that is not there yet.

Per-company configs are gitignored deliberately — `config/company.yaml` (blank) and `config/company.example.yaml` (fictional) are the only ones tracked. A real config carries positioning, risk flags and workspace URLs; it belongs in that company's workspace, not in a shared repo.

## Installing

This repo is its own marketplace, so installing is two steps and updates come for free afterwards.

```bash
/plugin marketplace add avioflagos/ai-chief-of-staff
/plugin install ai-chief-of-staff@avioflagos
```

In the Cowork desktop app the same thing is done through the plugin browser: **Discover** → add the marketplace → install.

Then: connect your own accounts, and run the `setup` skill.

There are no API keys, no environment variables and no secrets anywhere in this repo — every connector authenticates per user in the app. That is why it is safe to share openly, including outside the organisation.

One thing this repo does not contain and you will also need: your own duplicate of the *AI Chief of Staff — Operating System* workspace page. This plugin is the worker; that page is the record. Either alone does nothing.

## Updates

`plugin.json` deliberately has **no `version` field**. That makes installs pin to the commit SHA rather than a version number, so every push to `main` is detected as a new version — no manual bump, no republishing.

Two things to know:

**Auto-update is off by default for third-party marketplaces.** Each user turns it on once: `/plugin` → **Marketplaces** → select this marketplace → enable auto-update. Without it they run `/plugin marketplace update avioflagos` when they want the latest.

**Updates never apply mid-session.** Claude Code checks in the background shortly after startup, but a running session keeps whatever loaded at start. New versions come in on `/reload-plugins` or the next restart. So "automatic" means *arrives without being asked for*, not *changes under you while working* — which is the behaviour you want for something that posts publicly.

Because every commit to `main` ships, develop on branches and treat merging as releasing. `CHANGELOG.md` is dated rather than versioned for the same reason.

## Publishing

`docs/PUBLISHING.md` is the runbook for pushing this repo and making it findable — preflight checks, the exact repo description and topic list, and how to verify the marketplace actually resolves for other people.

## Contributing

Issues and pull requests welcome. `CHANGELOG.md` records what changed and when.

Anything company-specific belongs in a config, never in a skill. If a change would only make sense for one company, it is a config field that does not exist yet — add the field instead.

## What stays human

By design, not by limitation:

- **Approval.** Nothing sends, posts or spends without it. Three tiers — invisible and reversible work just happens; routine external work is batch-approved; high-consequence work is always asked individually.
- **Engagement.** The system finds the opportunities and drafts the comments. A human sends them. Automated commenting and following breaches platform terms, throttles accounts, and reads as exactly what it is.
- **Relationships.** Partnerships, DMs, being a real person in the room.
- **Video.** Scripts, captions, hooks and covers are prepared; a human records and uploads.

Realistically the system takes about 80% of the labour. The remaining 20% is the part that was always the actual value.

## Honest limits

- **Social analytics have no clean free API.** Default is that the operator supplies screenshots weekly. Two minutes, versus a week of plumbing that breaks.
- **Social listening is partial.** Public search and competitor followings, not a listening suite.
- **Direct messages are not reachable.**
- **Free-tier schedulers cap channel counts.** Check before promising a channel.

Every run reports what it could not see rather than quietly producing a worse answer.

## Contents

```
.claude-plugin/plugin.json   manifest
CLAUDE.md                    behaviour contract — principles, approval tiers, safety rules
CONNECTORS.md                which tool categories this expects
config/company.yaml          THE ONLY per-company file
config/company.example.yaml  a completed example
skills/                      setup, the five runs, design-run
docs/RUNBOOK.md              when things break
docs/DESIGN-AGENT.md         the design side of the asset handoff
docs/PUBLISHING.md           how to push this repo and make it findable
LICENSE                      MIT
CHANGELOG.md                 what changed, dated
```

## Principles

Inherited from the workspace, and not overridable:

1. Free tier first.
2. No-code before low-code before code.
3. One source of truth per thing.
4. Nothing sends without approval.
5. If a manual task happens more than twice, automate it — and register it.
6. Language convention is set per company and applied without exception.
