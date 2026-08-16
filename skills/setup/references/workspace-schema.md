# Workspace schema

Build these exactly. Every run depends on these property names.

## Page structure

```
🧭 AI Chief of Staff — Operating System
├── 📇 Company Profile          ← the only page that changes between companies
├── 📔 Operating Manual         ← how the system runs; copy from the plugin README
├── ✅ Tasks                    (database)
├── 👥 Contacts & CRM           (database)
├── ⚙️ Automation Registry      (database)
├── 📚 Knowledge Base           (database)
└── 🗓️ Content Calendar         (database)
```

To add a company, duplicate the whole page and rewrite the Company Profile. Nothing else changes.

## 🗓️ Content Calendar

The most load-bearing database. Every content run reads and writes it.

| Property | Type | Notes |
| --- | --- | --- |
| Title | Title | Working name for the piece |
| Hook | Text | The first line. If this does not work, nothing else matters. |
| Channel | Multi-select | The company's channels, per config |
| Pillar | Select | Must match `pillars` in config |
| Status | Select | Idea → Drafting → Awaiting approval → Approved → Scheduled → Published |
| Publish date | Date | |
| Call to action | Text | |
| Asset link | URL | Design file or exported asset |
| Owner | Text | |
| Notes | Text | Rationale — why this piece exists |

Default Pillar options: Education, Proof / case study, Point of view, Product, Company news. Adjust per company, but keep config and database identical.

## ✅ Tasks

| Property | Type | Notes |
| --- | --- | --- |
| Task | Title | Phrased as an action |
| Owner | Person or Text | A named person, never "the team" |
| Due date | Date | Required — a task without a date will not happen |
| Status | Select | Not started → In progress → Blocked → Done |
| Source | Text | Where it came from: meeting, email, run |
| Blocker | Text | |

## 👥 Contacts & CRM

| Property | Type | Notes |
| --- | --- | --- |
| Name | Title | |
| Company | Text | |
| Role | Text | |
| Email | Email | |
| Stage | Select | Lead → Contacted → In conversation → Won → Lost → Dormant |
| Last contact | Date | |
| Next action | Text | |
| Next action date | Date | |
| Source | Text | How they arrived |
| Notes | Text | |

## ⚙️ Automation Registry

Every scheduled run is registered here. If it is not here, nobody will fix it when it breaks.

| Property | Type | Notes |
| --- | --- | --- |
| Automation | Title | |
| Runs | Text | Schedule in plain language and local time |
| Owner | Text | The human responsible |
| Produces | Text | What the operator receives |
| Depends on | Text | Connectors and accounts it needs |
| If it fails | Text | What breaks, and the fallback |
| Status | Select | Live → Paused → Broken → Retired |
| Failures | Number | Pause at two |
| Last checked | Date | |

## 📚 Knowledge Base

The system's long-term memory. Scheduled runs start with no memory of previous runs, so anything worth keeping is written here or lost.

| Property | Type | Notes |
| --- | --- | --- |
| Title | Title | |
| Type | Select | Brand voice, Positioning, Proof point, Learning, Process, Reference |
| Content | Text | |
| Confidence | Select | Confirmed → Assumed → Needs checking |
| Source | Text | |
| Last reviewed | Date | |

Seed it during setup with: brand voice, positioning and wedge, every proof point and case study, and anything the company must never claim. Performance learnings accumulate here week by week — that accumulation is what makes each month better than the last.
