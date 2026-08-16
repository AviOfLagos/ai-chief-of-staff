# Connectors

## How tool references work

Plugin files use `~~category` as a placeholder for whatever tool is connected in that category. `~~scheduler` might mean Buffer, Later, Metricool or Publer.

The plugin is tool-agnostic — it describes work in terms of categories rather than products, so it can be shared across companies that use different stacks. The specific tool in use is recorded per company in `config/company.yaml` under `tools`.

## Categories this plugin expects

| Category | Placeholder | Common options | Required? |
| --- | --- | --- | --- |
| Workspace / knowledge base | `~~workspace` | Notion, Coda | Yes — the record lives here |
| Email | `~~mailbox` | Gmail, Outlook | Yes — triage and drafting |
| Calendar | `~~calendar` | Google Calendar, Outlook | Yes |
| Files | `~~files` | Google Drive, Dropbox, OneDrive | Yes — assets and reports |
| Design | `~~design tool` | Canva, Figma | Recommended — template population |
| Social scheduler | `~~scheduler` | Buffer, Later, Metricool, Publer, Hootsuite | Recommended — publishing |
| Team chat | `~~chat` | Slack, Discord, Microsoft Teams, WhatsApp | Optional |

## Notes on the awkward ones

**Design.** Two tools do different jobs. A design tool with real component structure is where a designer *designs*; a template tool with brand templates is where volume gets *produced*. Filling fifteen variations in a design tool built for design is fragile — it depends entirely on whether templates were built with proper components and named layers. The reliable pattern is: designer owns the master templates, the highest-frequency few are mirrored into a template tool, and the system fills those.

**Scheduler.** Free tiers cap channel counts, usually around three. Check before promising a channel. Channels also disconnect silently and without warning — every `daily-desk` run verifies connection before relying on it, because content queued into a disconnected channel goes nowhere and nobody notices for a fortnight.

**Chat.** Some chat platforms have no API at all. Where the team's chat cannot be reached programmatically, the operator becomes the bridge — the approval list is delivered in conversation and pasted across. This works, but it means the workspace, not chat, must hold the actual record. Never let decisions live only in a chat thread the system cannot read.

**Analytics.** There is deliberately no analytics category. Social analytics APIs are either paid, restricted, or both. The default is that the operator supplies screenshots weekly and the system reads them. Upgrade only when a specific limit blocks a specific job.
