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
├── 🗓️ Content Calendar         (database)
└── 🔔 Decision Queue           (database)
```

To add a company, duplicate the whole page and rewrite the Company Profile. Nothing else changes.

## 🔔 Decision Queue

The two-way channel. Runs write questions here; the operator answers here; the next run reads the answers back. Without it every run talks into a void — it writes into the workspace and nothing reads the reply out, so the same decision gets re-raised forever.

| Property | Type | Notes |
| --- | --- | --- |
| Question | Title | One line. What is being asked. |
| Decision | Select | ⏳ Pending → ✅ Yes → ❌ No → ✏️ Changes → ⏸️ Hold |
| Your comment | Text | Read verbatim when Decision is ✏️ Changes |
| Open this | URL | Deep link to the exact page, file or thread. Not a folder. |
| Draft | Text | The full draft inline, so the decision needs nothing else opened |
| Type | Select | Content, Email, Automation, Asset, Strategy, Access |
| Tier | Select | Tier 0, Tier 1, Tier 2 — per the approval tiers |
| Raised by | Text | Which run raised it |
| Raised | Date | |
| Needed by | Date | After this, the row is stale and must not be acted on |
| Applied | Checkbox | Ticked by the run that executed the decision |
| What the run did | Text | Written by the run when it applies the decision |
| Blocked by | Relation (self) | This row waits until those are decided |
| Blocks | Relation (self) | |
| Content piece | Relation | → Content Calendar |
| Task | Relation | → Tasks |

Rules that make it work: never execute a row twice, never execute a ⏳ Pending row, never act on a row past `Needed by`. Silence is not consent.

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
| row_id | Text | Stable and unique. The design agent keys the manifest and every filename to it |
| platform | Select | linkedin / instagram / x / facebook / tiktok / youtube. **One per row** — cross-posting means duplicate rows |
| content_type | Select | static / carousel / story / quote_card / stat_card / animated / video / text_only |
| headline | Text | Verbatim. Under ~140 chars |
| body | Text | Secondary line. Required for stat_card and story |
| slides | Text | Ordered slide texts for a carousel, max 10 |
| metric_value | Text | e.g. `60%`. Required for stat_card — **never inferred** |
| metric_label | Text | e.g. `faster onboarding` |
| asset_refs | Text | Paths inside `design_agent.asset_input` when a real photograph is needed |
| duration_seconds | Number | 5–30. Required for animated |
| kicker | Text | Small uppercase label. Agent generates one if blank |
| template | Text | Names a template. Agent picks by platform + content_type if blank |
| ground | Select | dark / light / accent. Agent varies for rhythm if blank |
| cta | Text | Footer line |
| filename_override | Text | Exact filename including extension. Wins over the convention |
| notes_to_designer | Text | Read, never printed. Where a revision request goes |
| Asset status | Select | not_needed / ready_for_design / in_design / needs_review / revise / exported / blocked / verified |
| asset_path | Text | Written back by the design agent on export |
| Asset link | URL | **Direct file link.** Not a folder, not an edit link |
| Published URL | URL | The live post, once published |
| Destination checked | Checkbox | A run actually resolved the destination, rather than trusting Status |
| Owner | Text | |
| Notes | Text | Rationale — why this piece exists |

Default Pillar options: Education, Proof / case study, Point of view, Product, Company news. Adjust per company, but keep config and database identical.

**The asset handoff is a status ladder, and each side only writes its own steps.** Content runs set `not_needed`, `ready_for_design` and `verified`. The design agent sets `in_design`, `needs_review`, `exported` and `blocked`. The agent never sets `verified` — that word belongs to whichever run actually resolved the file, because otherwise verification is a claim by the party with an interest in the claim.

The vocabulary above is the design agent's own, used verbatim so nothing needs translating at the boundary. Full contract, including what the agent cannot produce and why rows come back `blocked`, is in `docs/DESIGN-AGENT.md`.

Only build these columns when `design_agent.enabled` is true in config. A calendar with no design agent needs `Asset status`, `Asset link` and `Published URL` and nothing else.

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
| Failures | Number | Incremented by `daily-sweep`. A run that left no trace counts as a failure even if nothing errored. At 2: set Status to Broken and pause |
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
