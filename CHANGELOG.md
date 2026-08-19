# Changelog

No version numbers, deliberately. `plugin.json` has no `version` field, which means installs pin to the commit SHA and every push to `main` is picked up as an update. Git history is the version. Entries here are dated so humans can read what changed.

Develop on branches; merging to `main` is releasing.

## 2026-08-18

**The two-way channel.** Every run previously wrote into the workspace and nothing read the operator's answer back out, so an approval had nowhere to land and the next run — starting with no memory — never learned it had been answered. That was the bug.

- `CLAUDE.md` gains **Second action in every session: read the Decision Queue**, with the execute-once rules: never run a row twice, never treat `⏳ Pending` as consent, never act on a row past `Needed by`.
- Output discipline rewritten — runs now write approval items as queue rows carrying a deep link, the full draft inline and a `Needed by` date. Prose is a summary of the queue, never a substitute.
- All five runs read the queue before their own checks and write their items back to it.
- New `notify` config block, and a `CLAUDE.md` section on when to notify — and the rule never to notify about a clean day.

**Asset handoff.** The Content Calendar now carries a status ladder — `Not needed` → `Briefed` → `In design` → `Ready` → `Verified` / `Missing` — with each side writing only its own steps. `docs/DESIGN-AGENT.md` holds the design side of the contract. `weekly-plan` briefs; `daily-desk` and `daily-sweep` resolve `Asset link` against Drive before believing it.

`weekly-plan` §4 previously told the run to populate assets itself, which contradicted the new briefing step. It now branches explicitly on whether a design agent is in play.

**Two-strike rule made mechanical.** `Failures` on the Automation Registry is now incremented by `daily-sweep`, and a run that left no trace counts as a failure even when nothing errored. Silence is the most common failure mode of a scheduled run.

**Setup** builds six databases rather than five, and proves the decision round trip before anything is scheduled.

Still open: no video tool is wired, so `Asset type: Video` is a flag rather than a task; and no Slack channel is reachable from the runs, so `notify.channel: slack` cannot be used until one exists.

## 2026-08-18 (design agent)

Wired a real design agent into the system, replacing the placeholder contract.

- **New `design-run` skill.** The design agent does not self-trigger and does not poll, so a briefed calendar sat untouched forever. `design-run` selects a batch, pre-flights it, emits the run instruction, and reconciles the returned manifest.
- **Adopted the agent's own status vocabulary** — `not_needed`, `ready_for_design`, `in_design`, `needs_review`, `revise`, `exported`, `blocked`, `verified` — so nothing needs translating at the boundary. The agent still never sets `verified`.
- **Content Calendar gains the columns the agent actually reads**: `row_id`, `platform`, `content_type`, `headline`, `body`, `slides`, `metric_value` / `metric_label`, `asset_refs`, `duration_seconds`, `kicker`, `template`, `ground`, `cta`, `filename_override`, `notes_to_designer`, `asset_path`. Only built when `design_agent.enabled`.
- **New `design_agent` config block** — calendar source, asset input, publish target, batch cap, brand assets, design system.
- `weekly-plan` now briefs in the agent's vocabulary and fills the fields that would otherwise block a row. `daily-desk` and `daily-sweep` verify `exported` → `verified`.

The limits are load-bearing, not caveats: no video, no audio, no generated imagery, no Figma write, no stock sourcing, batch cap of 12. A missing metric blocks a row rather than producing a plausible number, and copy is verbatim from the calendar — the agent will not rewrite it.

## 2026-08-18 (later)

Added `LICENSE` — both manifests declared MIT but no licence file existed, which makes the declaration unenforceable and puts anyone reusing the code in an awkward position.

Added `docs/PUBLISHING.md`: preflight checks, repo description and the topic list, both paths for creating the repo, and a verification step that treats "someone else can install it" as the definition of published.

## 2026-08-17

**Distribution.** The repo is now its own marketplace — `.claude-plugin/marketplace.json` lists the plugin with `source: "./"`. Users add the marketplace once and get updates from then on.

**Removed the `version` field** from `plugin.json` so installs SHA-pin and auto-detect new commits, rather than waiting for a manual version bump.

**Per-company configs excluded from the package.** `config/*.yaml` is gitignored apart from the blank template and the fictional example. A real config carries positioning, risk flags and workspace URLs and must not travel in a shared repo.

## 2026-08-16

Initial build.

- `CLAUDE.md` — behaviour contract. Operating principles, the six rules, three approval tiers, hard safety rules, the sensing map, output discipline.
- `config/company.yaml` — the single per-company file, plus a completed fictional example.
- Six skills: `setup` and the five runs — `weekly-plan`, `daily-desk`, `daily-sweep`, `weekly-read`, `monthly-report`.
- `setup` references: workspace schema for the five databases, and scheduling with local-to-UTC conversion.
- `CONNECTORS.md`, `docs/RUNBOOK.md`, `README.md`.
