# Scheduling

## Which tool to use

Create scheduled runs with the **scheduled task tools on the Claude Code Remote MCP server** (`create_trigger`, `list_triggers`, `update_trigger`, `delete_trigger`). Load them with ToolSearch if they are deferred.

**Never use the local cron tools** (`CronCreate`, `CronList`, `CronDelete`). Those run an in-process scheduler inside the current session, so anything scheduled with them dies when the session ends and the run silently never fires.

Call them "scheduled tasks" when talking to the operator — never "triggers", "routines" or "cron jobs".

## Converting local time to the cron expression

Cron expressions are evaluated in **UTC**. The config stores local times against `company.timezone`. Convert before creating.

Work out the offset currently in effect, subtract it, and — if the conversion crosses midnight — shift the day fields too.

Worked example, `Africa/Lagos` (UTC+1):

| Config | Local | UTC cron |
| --- | --- | --- |
| `weekly_plan: monday 06:00` | Mon 06:00 | `0 5 * * 1` |
| `daily_desk: weekdays 07:00` | Mon–Fri 07:00 | `0 6 * * 1-5` |
| `daily_sweep: weekdays 17:00` | Mon–Fri 17:00 | `0 16 * * 1-5` |
| `weekly_read: friday 16:00` | Fri 16:00 | `0 15 * * 5` |
| `monthly_report: day 1, 09:00` | 1st, 09:00 | `0 8 1 * *` |

Watch the midnight-crossing case: `weekdays 00:30` in UTC+1 is `30 23 * * 0-4`, not `30 23 * * 1-5` — the day shifts back too.

Where a company observes daylight saving, note in the Automation Registry that the schedule needs re-checking at each transition.

## Writing the trigger prompt

**Each firing starts a completely fresh session with no memory of the setup conversation.** The prompt must therefore be a complete standalone instruction. Assume the receiving session knows nothing.

Every trigger prompt must name: the skill to run, where the config lives, the company, and the approval surface.

Template:

```
Run the `<skill-name>` skill of the AI Chief of Staff plugin for <Company Name>.

Read config/company.yaml first for all company context — positioning, audience,
voice, channels, pillars, risk flags and workspace locations. Read the Knowledge
Base in the workspace for accumulated learnings before drafting anything.

Deliver the output as one numbered approval list to <approval surface>.

Nothing publishes or sends without approval.
```

## After creating

Record in the Automation Registry, per run: the schedule in plain language and local time, the UTC cron actually created, the owner, what the operator receives, what it depends on, and what breaks if it fails.

Then confirm to the operator in local time, never UTC. "Your weekly plan will arrive Monday at 6am" — not the cron expression.

## Maintenance

- If a run fails twice, set its Registry status to Broken and pause the scheduled task. A silently broken automation is worse than none, because people stop checking.
- When the operator's rhythm changes, update `config/company.yaml` and then update the scheduled task. Never let the two diverge.
- Use `update_trigger` to change an existing schedule rather than deleting and recreating — it preserves the run history.
