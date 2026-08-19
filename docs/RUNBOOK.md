# Runbook

What breaks, how to tell, and what to do. Check the Automation Registry first — it names the owner, the schedule, and known issues.

## A scheduled run did not fire

Check that the scheduled task still exists and is enabled. Then check it was created with the remote scheduled-task tools rather than the local cron tools — anything scheduled with the local ones dies when the session that created it ends, and fails silently forever after.

Then check the cron expression. Cron is UTC; the config stores local time. A run that fires an hour early or late is almost always a timezone conversion error, or a daylight-saving transition nobody re-checked.

## Content is marked Scheduled but never published

The most common silent failure in the system, and it usually means a disconnected channel.

Schedulers drop connections without warning — a password change, a revoked token, a platform-side auth expiry. The notification often goes to an address nobody reads. Reconnect the channel, then re-queue anything that silently failed.

Prevention: `daily-desk` verifies channel connection before relying on it. If that check is being skipped, the run is not doing its job.

## Analytics are missing or frozen

If numbers stop moving on a date rather than declining gradually, suspect billing rather than performance. Lapsed subscriptions and failed cards kill API access quietly, and any circuit breaker built to stop the resulting alarm noise will also hide the underlying problem.

Check the platform account's billing status before investigating anything else. Restoring billing does not always restore the missing period — data lost during the outage is usually gone, so record the gap in the Knowledge Base rather than pretending the period was flat.

## An account gets restricted or suspended

Stop all automated activity on that account immediately. Add it to `risk_flags` in the config, verbatim, with the date.

Appeal through the platform's own process. Do not create a replacement account — that compounds the original violation and generally ends the appeal.

Once restored, treat the account as permanently more fragile: lower volume, zero automation, human-sent engagement only. A second strike on a previously suspended account is usually terminal.

## An automation has failed twice

Set its Registry status to `Broken` and pause the scheduled task. Do not leave it half-working.

A silently broken automation is worse than no automation, because people stop checking the thing it was supposed to cover. Fix it properly or retire it.

## The approval list is being ignored

Not a technical failure — a design failure. The list is too long, arrives at the wrong time, or is asking for decisions the operator does not care about.

Cut detail, never decisions. Move more items to Tier 0 so they stop appearing at all. Check the timing against when the operator actually reads things.

## Output stopped sounding like the company

The Knowledge Base has drifted or was never properly seeded.

Check that voice entries exist and are current. Then check whether `weekly-read` is actually writing learnings back — if the operator has been rewriting drafts and nobody recorded what they changed, every week starts from the same wrong place.

Re-seed voice from recent approved posts rather than from the original brief. What the company actually publishes beats what it once said it would.

## The same decision keeps getting raised

The queue is being written to but never read back. Check that runs are actually querying the Decision Queue as their second action, and that answered rows are getting `Applied` ticked.

An answered row with `Applied` unticked will be executed again on the next run. An unticked row that was already acted on is the one genuine double-execution risk in the system — if you see duplicate work, look here first.

## Rows are answered but nothing happens

Check `Needed by`. A row past its date is stale by design and runs will not act on it — they report it as expired instead. That is correct behaviour, not a bug: a decision made about last Tuesday's post should not fire next month.

Also check `Blocked by`. A row whose blocker is still `⏳ Pending` waits, correctly.

## Assets stuck at ready_for_design

No design run was dispatched. The design agent does not self-trigger and does not poll — it only acts on a run instruction, so a briefed calendar sits untouched forever until `design-run` sends one.

If there is no design agent at all, `design_agent.enabled` should be false, and `weekly-plan` fills templates itself rather than briefing. Briefing into a void is the failure this status catches.

## Rows keep coming back blocked

Almost always a missing field the agent will not invent — most often `metric_value` on a stat card. The agent blocks rather than guessing a number, which is correct and not a bug.

Fix it in the calendar, set the row to `revise`, and dispatch only that row. `design-run` step 3 is supposed to catch these before dispatch; if the same field keeps reaching the agent, that pre-flight check is being skipped.

## Assets marked Ready but nothing publishes

`Asset link` is a folder link, a Canva edit link, or a dead link. The `Ready` → `Verified` step exists precisely to catch this: a run resolves the link against Drive before trusting it.

If pieces are going out with `Ready` and never `Verified`, the verification step is being skipped, and you will find out at publish time instead.

## The config and the workspace disagree

The config wins. Correct the Company Profile to match, then work out how they diverged — usually someone edited one and not the other.

## Starting over for a company

Duplicate the workspace page, rewrite the Company Profile, run `setup` against a fresh config. Never edit a skill for one company. If a skill needs changing for one company, something belongs in the config that is not there yet — put it there instead.
