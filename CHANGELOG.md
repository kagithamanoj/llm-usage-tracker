# Changelog

All notable changes to llm-usage-tracker are documented here.

## [0.2.0] - 2026-12-17

### Added

- `budget` command that warns when cumulative spend passes a threshold, with an exit code usable as a CI or cron guardrail
- Per-day cost breakdown in report output (UTC), in both text and JSON
- Pricing entries for xAI Grok and DeepSeek models
- CSV export for the report command (`--format csv`)
- `top-labels` view grouping cost by the label field
- `@tracked(provider, model)` decorator that records a wrapped call automatically
- README screenshot of real `llm-usage report` output

## [0.1.0] - 2026-09-30

Initial release: package code, tests, and CI.
