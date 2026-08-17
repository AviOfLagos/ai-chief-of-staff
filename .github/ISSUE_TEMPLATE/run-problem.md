---
name: A run misbehaved
about: A scheduled run produced the wrong thing, failed, or did not fire
labels: bug
---

**Which run?**
`weekly-plan` / `daily-desk` / `daily-sweep` / `weekly-read` / `monthly-report` / `setup`

**What happened**


**What you expected instead**


**Did it fire at all?**
If not, check first: was the scheduled task created with the remote scheduled-task tools rather than the local cron tools? Anything created with the local ones dies when its session ends.

**Config context** — do NOT paste your whole config, it contains positioning and workspace URLs. Just the relevant bits:

- Company stage (pre-launch / launched / scaling):
- Channels configured:
- Any relevant `risk_flags`:
- Analytics source (screenshots / scheduler export / api):

**Anything in the Automation Registry?**
Status, failure count, known issues for that run.
