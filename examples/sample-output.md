# Sample Profiler Output & Tuning Plan

Below is a sanitized sample report produced by `n8n-hubspot-api-rate-limit-429-burst-traffic-profiler` during a staging dry-run (`dryRun: true`). All identifiers, endpoints, and timestamps are synthetic examples.

```json
{
  "runId": "run_2026-11-30T12-00-00-000Z",
  "evaluatedAt": "2026-11-30T12:00:00.000Z",
  "safeMode": {
    "dryRun": true,
    "testMode": true,
    "testPrefix": "zzz_TEST_",
    "liveAlertsDispatched": false
  },
  "telemetryHealth": {
    "n8nExecutionsStatus": "ok",
    "n8nExecutionsError": null,
    "executionsScanned": 148,
    "hubspotQuotaProbeStatus": "ok",
    "hubspotQuotaProbeError": null
  },
  "quotaSummary": {
    "dailyLimit": 500000,
    "dailyRemaining": 98500,
    "dailyQuotaUsedPct": 80.3,
    "minutelyRemaining": 74,
    "concurrencyLimit": 10,
    "quotaRiskTriggered": true
  },
  "summary": {
    "lookbackHours": 24,
    "total429Events": 19,
    "uniqueOffenderStreams": 2,
    "burstSpikeStreams": 1,
    "alertRequired": true
  },
  "offenders": [
    {
      "rank": 1,
      "workflowId": "wf_sample_enrichment_01",
      "workflowName": "Sample Lead Enrichment Sync",
      "endpoint": "/crm/v3/objects/contacts",
      "affectedNodes": [
        "Upsert HubSpot Contact"
      ],
      "total429Count": 14,
      "maxBurst429InWindow": 6,
      "burstWindowSeconds": 10,
      "peakBurstWindow": "2026-11-30T06:00:01.000Z -> 2026-11-30T06:00:08.000Z",
      "severity": "critical",
      "recommendation": {
        "useBatchEndpoint": true,
        "recommendedBatchSize": 25,
        "interBatchDelayMs": 1200,
        "maxConcurrency": 4,
        "recommendedCron": "0 */2 * * *",
        "rationale": "Detected 6x 429s within 10s; switch to batch API (25/call), add 1200ms pacing, and stagger cron to minute 0."
      }
    },
    {
      "rank": 2,
      "workflowId": "wf_sample_deal_stage_02",
      "workflowName": "Sample Deal Stage Backfill",
      "endpoint": "/crm/v3/objects/deals",
      "affectedNodes": [
        "Patch HubSpot Deal"
      ],
      "total429Count": 5,
      "maxBurst429InWindow": 2,
      "burstWindowSeconds": 10,
      "peakBurstWindow": "2026-11-30T06:00:04.000Z -> 2026-11-30T06:00:11.000Z",
      "severity": "moderate",
      "recommendation": {
        "useBatchEndpoint": true,
        "recommendedBatchSize": 25,
        "interBatchDelayMs": 500,
        "maxConcurrency": 4,
        "recommendedCron": "7 * * * *",
        "rationale": "Detected 5x 429s over 24h; chunk payloads into batches of 25 and stagger schedule to cron `7 * * * *`."
      }
    }
  ],
  "sampleEvents": [
    {
      "timestamp": "2026-11-30T06:00:01.000Z",
      "tsMs": 1764482401000,
      "executionId": "exec_sample_1001",
      "workflowId": "wf_sample_enrichment_01",
      "workflowName": "Sample Lead Enrichment Sync",
      "nodeName": "Upsert HubSpot Contact",
      "endpoint": "/crm/v3/objects/contacts",
      "httpStatus": 429
    }
  ],
  "alertDispatchStatus": "skipped_or_failed"
}