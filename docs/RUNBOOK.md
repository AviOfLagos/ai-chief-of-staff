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

## The config and the workspace disagree

The config wins. Correct the Company Profile to match, then work out how they diverged — usually someone edited one and not the other.

## Starting over for a company

Duplicate the workspace page, rewrite the Company Profile, run `setup` against a fresh config. Never edit a skill for one company. If a skill needs changing for one company, something belongs in the config that is not there yet — put it there instead.
