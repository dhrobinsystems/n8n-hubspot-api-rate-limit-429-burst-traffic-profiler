# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-30

### Added
- Initial release of `n8n-hubspot-api-rate-limit-429-burst-traffic-profiler` (`workflow.json`).
- Scheduled (`0 */6 * * *`) and authenticated webhook (`POST /webhook/hubspot-429-profiler-run`) triggers with runtime configuration normalization and threshold validation.
- Resilient ingestion of n8n execution logs (`GET /api/v1/executions`) and HubSpot Private App rate-limit header probes (`GET /crm/v3/objects/contacts?limit=1`) with `continueErrorOutput` fallback handlers.
- Sliding-window burst `429` spike detector, daily `429` and quota utilization evaluator, offender ranking, batch-size/delay tuning, and staggered cron schedule generator.
- Safe dispatch gate defaulting to `dryRun: true` and sanitizing webhook URLs from the final report payload.
- Complete documentation suite (`README.md`, `DISCLAIMER.md`, `LICENSE`, `CHANGELOG.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).