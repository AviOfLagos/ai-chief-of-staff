# Changelog

No version numbers, deliberately. `plugin.json` has no `version` field, which means installs pin to the commit SHA and every push to `main` is picked up as an update. Git history is the version. Entries here are dated so humans can read what changed.

Develop on branches; merging to `main` is releasing.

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
