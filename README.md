# n8n HubSpot API Rate Limit 429 Burst Traffic Profiler

Ingests HubSpot Private App API telemetry and n8n execution logs to pinpoint which workflows or integrations trigger HTTP `429` burst or daily rate-limit spikes, recommending concrete batching windows, inter-batch delays, and cron staggering schedules.

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

High-volume RevOps and GTM automation stacks often hit HubSpot API throttling not because total daily volume is impossible, but because multiple n8n workflows fire unpaced single-record requests at the same minute or top of the hour. A `429` spike in one noisy enrichment or sync workflow can starve critical lead-routing, billing, or webhook-driven workflows.

| Design Concern | Problem in Naive Setups | How This Profiler Solves It |
| :--- | :--- | :--- |
| **Reliability & Graceful Degradation** | If the n8n REST API or HubSpot quota probe returns a transient error or `429`, a single failed HTTP node aborts the entire diagnostic run. | Both ingestion HTTP nodes use `onError: "continueErrorOutput"` with dedicated fallback handlers so partial telemetry still produces a diagnostic report with explicit `telemetryHealth` status flags. |
| **Idempotency & Safe Side Effects** | Diagnostic runs that fire live Slack webhooks or mutate external state on every schedule tick cause alert fatigue or accidental side effects during testing. | Defaults to `PROFILER_DRY_RUN=true` and routes alert dispatch through a strict `Gate Live Alert Dispatch` IF gate requiring `alertRequired === true`, `dryRun === false`, and a non-empty `slackWebhookUrl`. |
| **Safety Gates** | Misconfigured lookback hours (`<= 0`) or burst windows (`<= 0`) can produce NaN timestamps or empty sliding windows. | `Normalize Runtime Config` and `Validate Config & Thresholds` coerce types deterministically and halt invalid configurations with a structured `invalid_config` error payload. |
| **Observability** | Teams often see an aggregate `429` count in logs without knowing which workflow, node, or endpoint caused a burst or when it peaked. | Computes per-`(workflowId, endpoint)` sliding-window burst counts (`burstWindowSeconds`), peak burst timestamps, daily quota utilization percentage, and ranked offender recommendations. |
| **Schema & Data Integrity** | Header casing varies across HTTP proxies, and n8n execution records vary in structure depending on `includeData` or error shapes. | Normalizes header keys to lowercase, filters events by lookback cutoff (`tsMs >= cutoffMs`), and extracts timestamps/endpoints cleanly with deterministic fallbacks. |
| **Failure Modes** | Simultaneous `0 * * * *` or `0 */6 * * *` crons across multiple workflows collide and trigger short-window `429` storms. | Assigns deterministic staggered cron expressions (`(idx * 7) % 60`), batch sizes, and inter-batch sleep/delay recommendations per offender stream. |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Flow Diagram

```text
[Schedule Trigger (6h)] ----+
                            +--> [Normalize Runtime Config] --> [Validate Config & Thresholds]
[Webhook Trigger (POST)] ---+            | (invalid)                  | (valid)
                                         v                            +--> [Fetch n8n Execution Logs] --+
                                [Format Invalid Config Error]         |       |--(ok)--> [Normalize] --+
                                                                      |       +-->(err)--> [Fallback] -+--> [Merge Telemetry Streams]
                                                                      |                                        |
                                                                      +--> [Probe HubSpot Rate Headers] -+     |
                                                                              |--(ok)--> [Normalize] -----+     |
                                                                              +-->(err)--> [Fallback] ----+-----+
                                                                                                               |
                                                                                                               v
                                                                                               [Profile 429 Bursts & Staggering]
                                                                                                               |
                                                                                                               v
                                                                                                  [Gate Live Alert Dispatch]
                                                                                                    |--(live & alert)--> [Send Slack Spike Alert] --+
                                                                                                    +--(dryRun/no alert)------------------------+--> [Finalize Profiler Report]
```

### Mermaid Architecture Diagram

```mermaid
flowchart TD
  A["Schedule Trigger Every 6h"] --> C["Normalize Runtime Config"]
  B["Webhook Trigger On-Demand Run"] --> C
  C --> D["Validate Config and Thresholds"]
  D -->|"Invalid"| E["Format Invalid Config Error"]
  D -->|"Valid"| F["Fetch n8n Execution Logs"]
  D -->|"Valid"| G["Probe HubSpot Rate Headers"]
  F -->|"Success"| H["Normalize n8n Execution Batch"]
  F -->|"Error"| I["Handle n8n Fetch Error"]
  G -->|"Success"| J["Normalize HubSpot Headers"]
  G -->|"Error"| K["Handle HubSpot Probe Error"]
  H --> L["Merge Telemetry Streams"]
  I --> L
  J --> L
  K --> L
  L --> M["Profile 429 Bursts and Staggering"]
  M --> N["Gate Live Alert Dispatch"]
  N -->|"Alert Required and DryRun False"| O["Send Slack Spike Alert"]
  N -->|"DryRun or No Alert"| P["Finalize Profiler Report"]
  O --> P
```

### Stage-by-Stage Node Breakdown

1. **Triggers (`Schedule Trigger (Every 6h)` & `Webhook Trigger (On-Demand Run)`)**
   - Fires automatically every 6 hours (`0 */6 * * *`) or on-demand via authenticated `POST /webhook/hubspot-429-profiler-run`.
   - Allows operators to trigger targeted profiling runs after deploying workflow changes or outbound campaigns.
2. **Config & Validation (`Normalize Runtime Config`, `Validate Config & Thresholds`, `Format Invalid Config Error`)**
   - Reads optional overrides from webhook body/query (`dryRun`, `testMode`, `lookbackHours`, `burstWindowSeconds`, `burst429Threshold`, `daily429WarnThreshold`, `dailyQuotaWarnPct`, `targetBatchSize`) with environment variable and safe default fallbacks.
   - Enforces `dryRun = true` by default and validates positive numeric thresholds before querying external APIs.
3. **Data Fetching & Normalization (`Fetch n8n Execution Logs`, `Probe HubSpot Rate Headers`, normalizers & fallback handlers)**
   - Queries `GET /executions?includeData=true&limit=<maxExecutionsFetch>` from the n8n REST API using header authentication.
   - Performs a lightweight `GET /crm/v3/objects/contacts?limit=1` with `fullResponse: true` against HubSpot to inspect rate-limit response headers (`x-hubspot-ratelimit-*`) without mutating CRM records.
   - Routes any HTTP/network error to a structured fallback branch so the downstream profiler still runs.
4. **Burst Profiling, Quota Analysis & Recommendation Engine (`Merge Telemetry Streams` & `Profile 429 Bursts & Staggering`)**
   - Merges both streams and filters n8n execution events to the active `lookbackHours` window.
   - Detects HTTP `429` / rate-limit / `THROTTLED` occurrences across node error payloads and execution error objects, extracting `workflowId`, `workflowName`, `nodeName`, `endpoint`, and timestamp.
   - Runs a two-pointer sliding window of width `burstWindowSeconds * 1000` over sorted timestamps per `(workflowId, endpoint)` stream to compute `maxBurst429InWindow` and `peakBurstWindow`.
   - Calculates `dailyQuotaUsedPct` when daily limit/remaining headers are present and assigns batch size, inter-batch delay (`ms`), concurrency cap, and a staggered cron expression (`(idx * 7) % 60`) for each offender stream.
5. **Dispatch Gate & Final Report (`Gate Live Alert Dispatch`, `Send Slack Spike Alert`, `Finalize Profiler Report`)**
   - Evaluates whether a live Slack alert should be sent. When `dryRun` is `true` (the default), no external alert request is sent and `liveAlertsDispatched` remains `false`.
   - Strips `slackWebhookUrl` from the final JSON output so sensitive webhook URLs are not echoed in downstream responses or logs.

---

## Prerequisites & Required Scopes / Credentials

### n8n & Runtime Prerequisites
- **n8n Version:** Self-hosted or cloud n8n instance supporting `n8n-nodes-base.httpRequest` v4.2+, `n8n-nodes-base.code` v2, `n8n-nodes-base.if` v2.2+, and `n8n-nodes-base.merge` v3.
- **n8n REST API Access:** Enable the n8n REST API on your instance and generate an API key (`X-N8N-API-KEY`) with read access to executions (`executions:read` / standard API key permissions).
- **Environment Variable Access (Optional):** If reading `$env.PROFILER_*` or `$env.N8N_API_BASE_URL` inside Code/Set nodes, ensure your n8n environment allows `$env` access (or set explicit values in `Normalize Runtime Config` / incoming webhook payload).

### HubSpot Private App Scopes
- Create a dedicated read-only profiling Private App in HubSpot (do not reuse write-heavy integration tokens).
- Required scope for the lightweight header probe:
  - `crm.objects.contacts.read` (used solely with `limit=1` to read response rate-limit headers).

### Credentials Configured in n8n
- `YOUR_N8N_API_CREDENTIAL` (`httpHeaderAuth`): Header Name `X-N8N-API-KEY`, Header Value `<your_n8n_api_key>`.
- `YOUR_HUBSPOT_PRIVATE_APP_CREDENTIAL` (`httpHeaderAuth`): Header Name `Authorization`, Header Value `Bearer <your_hubspot_private_app_token>`.
- `YOUR_WEBHOOK_AUTH_CREDENTIAL` (`httpHeaderAuth`): Header authentication protecting the on-demand webhook endpoint.

### Pre-Run Checklist
- [ ] Confirm `PROFILER_DRY_RUN=true` for initial staging and validation runs.
- [ ] Verify n8n execution retention/pruning settings cover your desired `PROFILER_LOOKBACK_HOURS` window.
- [ ] Confirm `targetBatchSize` aligns with your HubSpot batch API limits (up to `100` for CRM v3 batch endpoints; `25` is a conservative default).
- [ ] Never commit real tokens, webhook URLs, portal IDs, or raw PII from execution logs into Git.

---

## Quick Start & Staged Go-Live Steps

### Step 1: Import & Configure Credentials (Safe Dry-Run Mode)
1. Copy `.env.example` to `.env` in your local tooling/deployment environment and fill in placeholder-free values from your credential vault.
2. Import `workflow.json` into n8n (`Workflows` -> `Import from File`).
3. Attach `YOUR_N8N_API_CREDENTIAL`, `YOUR_HUBSPOT_PRIVATE_APP_CREDENTIAL`, and `YOUR_WEBHOOK_AUTH_CREDENTIAL` to their respective trigger/HTTP nodes.
4. Leave `dryRun` as `true` (`PROFILER_DRY_RUN=true`).

### Step 2: Run a Controlled Dry-Run via Webhook
Trigger the webhook with a synthetic or bounded lookback window while keeping `dryRun: true`:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-429-profiler-run" \
  -H "Content-Type: application/json" \
  -H "X-Profiler-Auth: YOUR_WEBHOOK_SECRET_PLACEHOLDER" \
  -d '{
    "dryRun": true,
    "testMode": true,
    "lookbackHours": 24,
    "burstWindowSeconds": 10,
    "burst429Threshold": 3,
    "targetBatchSize": 25
  }'
```

Inspect the returned JSON report:
- Verify `safeMode.dryRun` is `true` and `safeMode.liveAlertsDispatched` is `false`.
- Verify `telemetryHealth.n8nExecutionsStatus` and `telemetryHealth.hubspotQuotaProbeStatus` report `"ok"`.
- Review `offenders` to confirm burst counts, peak burst windows, and recommended `recommendedCron` schedules match expectations. Compare your output structure against [examples/sample-output.md](examples/sample-output.md).

### Step 3: Staged Promotion to Live Alerting
1. Set `PROFILER_SLACK_WEBHOOK_URL` to a dedicated internal ops channel (`#ops-rate-limits-test` first).
2. Trigger a test run with `dryRun: false` and verify alert formatting and delivery.
3. Activate `Schedule Trigger (Every 6h)` only after confirming alert thresholds (`burst429Threshold`, `daily429WarnThreshold`, `dailyQuotaWarnPct`) do not produce false-positive noise.
4. Apply the recommended batch sizes (`recommendedBatchSize`), inter-batch delays (`interBatchDelayMs`), and staggered cron schedules (`recommendedCron`) to offender workflows in staging before touching live production schedules.

---

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `PROFILER_DRY_RUN` (`dryRun`) | `boolean` | `true` | Prevents live Slack alert dispatch when `true`. Always keep `true` during initial testing. |
| `PROFILER_TEST_MODE` (`testMode`) | `boolean` | `false` | Flags test/validation runs in `safeMode.testMode` for audit clarity. |
| `PROFILER_TEST_PREFIX` (`testPrefix`) | `string` | `zzz_TEST_` | Standardized test prefix convention recorded in `safeMode.testPrefix`. |
| `PROFILER_LOOKBACK_HOURS` (`lookbackHours`) | `number` | `24` | Lookback window in hours for filtering n8n execution `429` events. Must be `> 0`. |
| `PROFILER_BURST_WINDOW_SECONDS` (`burstWindowSeconds`) | `number` | `10` | Sliding window width in seconds used to detect short-burst `429` spikes. Must be `> 0`. |
| `PROFILER_BURST_429_THRESHOLD` (`burst429Threshold`) | `number` | `3` | Minimum `429` events within a single `burstWindowSeconds` window to flag a burst spike. |
| `PROFILER_DAILY_429_WARN_THRESHOLD` (`daily429WarnThreshold`) | `number` | `15` | Total `429` events across the lookback period that triggers a daily spike warning/alert. |
| `PROFILER_DAILY_QUOTA_WARN_PCT` (`dailyQuotaWarnPct`) | `number` | `75` | Daily HubSpot API quota usage percentage (`0–100`) that sets `quotaRiskTriggered = true`. |
| `PROFILER_TARGET_BATCH_SIZE` (`targetBatchSize`) | `number` | `25` | Recommended records per batch call for CRM object endpoints (`1–100` in HubSpot v3 batch APIs). |
| `PROFILER_MAX_EXECUTIONS_FETCH` (`maxExecutionsFetch`) | `number` | `200` | Maximum execution records fetched per run from `GET /api/v1/executions`. |
| `N8N_API_BASE_URL` | `string` | `https://your-n8n-instance.example/api/v1` | Base URL for the n8n REST API (trailing slashes are stripped automatically). |
| `HUBSPOT_API_BASE_URL` | `string` | `https://api.hubapi.com` | Base URL for HubSpot REST API quota header probes. |
| `PROFILER_SLACK_WEBHOOK_URL` | `string` | `""` | Incoming webhook URL used only when `alertRequired === true` and `dryRun === false`. |

---

## Data / Payload / Field / Assertion Reference

### Final Report Schema (`Finalize Profiler Report`)

| Field Path | Type | Description |
| :--- | :--- | :--- |
| `runId` | `string` | Timestamped run identifier (`run_YYYY-MM-DDTHH-mm-ss-sssZ`). |
| `evaluatedAt` | `string` (ISO-8601) | UTC timestamp when the profiling evaluation ran. |
| `safeMode.dryRun` | `boolean` | Whether live alert side effects are suppressed. |
| `safeMode.testMode` | `boolean` | Whether the run was invoked in test mode. |
| `safeMode.liveAlertsDispatched` | `boolean` | `true` only if a live Slack alert HTTP request succeeded. |
| `telemetryHealth.n8nExecutionsStatus` | `string` | `"ok"`, `"degraded_error"`, or `"missing"`. |
| `telemetryHealth.hubspotQuotaProbeStatus` | `string` | `"ok"`, `"rate_limited_429"`, `"degraded_error"`, or `"missing"`. |
| `quotaSummary.dailyQuotaUsedPct` | `number \| null` | Percentage of daily HubSpot quota consumed when headers are returned. |
| `summary.total429Events` | `number` | Total `429` / rate-limit events matched within `lookbackHours`. |
| `summary.burstSpikeStreams` | `number` | Count of `(workflowId, endpoint)` streams meeting `maxBurst429InWindow >= burst429Threshold`. |
| `summary.alertRequired` | `boolean` | `true` if daily threshold, burst threshold, quota threshold, or `429` probe condition is met. |
| `offenders[]` | `array<object>` | Ranked list of offending workflow/endpoint streams and tuning recommendations. |

### Offender Recommendation Rules

- **Burst Detection:** Uses a sliding window of `burstWindowSeconds` over sorted `429` timestamps per `(workflowId, endpoint)`. Any stream with `maxBurst429InWindow >= burst429Threshold` is flagged as a burst spike.
- **Cron Staggering:** Assigns `staggerMinute = (idx * 7) % 60` across ranked streams so high-frequency syncs do not fire on minute `:00` simultaneously. Streams with `>= 10` `429` events in the window receive a 2-hour interval (`*/2`) instead of every hour (`*/1`).
- **Batch & Pacing Guidance:** Recommends `useBatchEndpoint = true` for `/objects/(contacts|companies|deals|tickets)` endpoints, sets `recommendedBatchSize` to `targetBatchSize`, and sets `interBatchDelayMs` to `1200` ms for burst offenders (`500` ms otherwise).

---

## Error Handling, Rate Limits & Edge Cases

- **Invalid Configuration (`lookbackHours <= 0` or `burstWindowSeconds <= 0`):** Halts before external calls and returns `{ "status": "invalid_config", ... }`.
- **n8n API Unavailable or Unauthorized:** `Fetch n8n Execution Logs` routes to `Handle n8n Fetch Error`, setting `n8nExecutionsStatus: "degraded_error"` and `executions: []` while still allowing the HubSpot quota probe and summary report to complete.
- **HubSpot Quota Probe Returns `429` or Network Error:** `Probe HubSpot Rate Headers` routes to `Handle HubSpot Probe Error`, records `rate_limited_429` or `degraded_error`, and records a `429` event when `httpStatus === 429`.
- **Empty Execution History or Zero `429` Events:** Produces `total429Events: 0`, `offenders: []`, and `alertRequired: false` (unless `quotaRiskTriggered` is `true`).
- **Slack Webhook Failure:** `Send Slack Spike Alert` uses `onError: "continueErrorOutput"` so a failed Slack webhook still reaches `Finalize Profiler Report` with `liveAlertsDispatched: false` and `alertDispatchStatus: "skipped_or_failed"`.
- **Concurrency & Execution Ordering:** Uses `executionOrder: "v1"`. Keep scheduled intervals (`0 */6 * * *`) spaced wider than typical run duration (~2–10 seconds) to prevent overlapping runs.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `telemetryHealth.n8nExecutionsStatus` is `"degraded_error"` | Missing or invalid `X-N8N-API-KEY` credential or wrong `N8N_API_BASE_URL`. | Verify `YOUR_N8N_API_CREDENTIAL` header name (`X-N8N-API-KEY`) and confirm `/api/v1/executions` is reachable from n8n. |
| `telemetryHealth.hubspotQuotaProbeStatus` is `"degraded_error"` | Invalid Private App token or missing `crm.objects.contacts.read` scope. | Check `YOUR_HUBSPOT_PRIVATE_APP_CREDENTIAL` (`Bearer <token>`) and enable `crm.objects.contacts.read` on the profiling app. |
| `total429Events` is `0` despite known past `429`s | Lookback window too short, `maxExecutionsFetch` too low, or old executions were pruned. | Increase `PROFILER_LOOKBACK_HOURS` and `PROFILER_MAX_EXECUTIONS_FETCH`, and verify n8n execution history retention settings. |
| `quotaSummary.dailyQuotaUsedPct` is `null` | HubSpot response did not include both daily limit and daily remaining headers on the probe call. | Confirm the endpoint/account returns `x-hubspot-ratelimit-daily` and `x-hubspot-ratelimit-daily-remaining` headers. |
| No Slack alert sent even when `total429Events` is high | `dryRun` is `true` or `PROFILER_SLACK_WEBHOOK_URL` is empty. | Set `dryRun: false` in the request/env and configure a valid `PROFILER_SLACK_WEBHOOK_URL` after staging validation. |

---

## Repository Layout

```text
n8n-hubspot-api-rate-limit-429-burst-traffic-profiler/
├── workflow.json              # Importable n8n workflow JSON with error branches & safe defaults
├── README.md                  # Full architecture, setup, configuration, and operations guide
├── DISCLAIMER.md              # Standalone liability limitation and automation risk disclaimer
├── LICENSE                    # MIT License (Copyright 2026 dhRobin Systems)
├── CHANGELOG.md               # Release history in Keep a Changelog format (v1.0.0)
├── .env.example               # Safe environment variable template with placeholders
├── .gitignore                 # Git ignore rules for secrets, local env files, and OS/editor artifacts
└── examples/
    └── sample-output.md       # Sanitized example JSON report and tuning plan
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-api-rate-limit-429-burst-traffic-profiler`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
