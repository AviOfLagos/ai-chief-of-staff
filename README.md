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

## Sharing this with someone else

Three ways, depending on who they are.

**Send them the `.plugin` file.** They click install. No git, no terminal, nothing technical. Best for an operator who just needs to run it.

**Point them at the repo.** They clone it, and Claude Code reads `CLAUDE.md` automatically. Best for a developer, or if you want to track changes over time.

**Publish it to a plugin marketplace** if your organisation runs one, so it appears alongside your other internal plugins.

In all three cases their setup is the same: install or clone, connect their own accounts through OAuth, run the `setup` skill. There are no API keys, no environment variables and no secrets anywhere in this repo — every connector authenticates per-user in the app. That is why it is safe to share openly, including outside your organisation.

What they will *also* need, separately from this repo: their own duplicate of the *AI Chief of Staff — Operating System* workspace page. This plugin is the worker; that page is the record. One without the other does nothing.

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
skills/                      setup + the five runs
docs/RUNBOOK.md              when things break
```

## Principles

Inherited from the workspace, and not overridable:

1. Free tier first.
2. No-code before low-code before code.
3. One source of truth per thing.
4. Nothing sends without approval.
5. If a manual task happens more than twice, automate it — and register it.
6. Language convention is set per company and applied without exception.
