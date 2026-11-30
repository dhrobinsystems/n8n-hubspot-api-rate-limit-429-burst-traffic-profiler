```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-api-rate-limit-429-burst-traffic-profiler`  
**Author / Publisher:** dhRobin Systems (`https://dhrobinsystems.com`)

## 1. Educational & Architectural Demonstration Purpose

Use at your own risk. The workflows, configurations, documentation, and example payloads provided in this repository (`n8n-hubspot-api-rate-limit-429-burst-traffic-profiler`) are provided strictly for educational and architectural demonstration purposes on an "as-is" and "as-available" basis, without warranties of any kind, whether express, implied, or statutory, including warranties of merchantability, fitness for a particular purpose, accuracy, completeness, or non-infringement.

## 2. No Liability

To the maximum extent permitted by applicable law, the author (Mohammad Deluar Hossain / DH Robin) and **dhRobin Systems** assume no responsibility or liability whatsoever for any direct, indirect, incidental, special, punitive, or consequential damages—including, without limitation, loss of revenue, loss of profits, business interruption, lost or corrupted data, API quota exhaustion, service suspension, or reputational harm—arising out of or relating to the use, inability to use, modification, misuse, or deployment of the workflows, scripts, or documentation in this repository, even if advised of the possibility of such damages.

## 3. CRM Data, Rate-Limit, Routing & Alerting Risks

Revenue operations, workflow orchestration, and API telemetry automation carry inherent operational risks:

- **API Quota & Throttling Risks:** Polling execution logs or probing API endpoints too frequently, or applying uncalibrated batch sizes and concurrency settings to production workflows, can consume API rate limits or trigger additional HTTP `429` responses.
- **CRM Data, Lead Routing & SLA Risks:** Misconfigured workflow filters, incorrect property mappings, malformed API payloads, or poorly timed schedule changes can cause delayed or missed lead routing, inaccurate SLA alerts, unintended ownership changes, or overwritten CRM records.
- **Alerting & Operational Noise Risks:** Improperly tuned thresholds or unthrottled notification endpoints can flood Slack channels or incident queues with noisy or repetitive alerts.

Always verify behavior in `dryRun` / staging mode and review recommended batching windows and cron schedules with system owners before modifying live production workflows or notification channels.

## 4. User Responsibility & Legal Compliance

You are solely responsible for:

1. **Regulatory & Contractual Compliance:** Ensuring all telemetry collection, log retention, and workflow changes comply with applicable laws, regulations, and third-party agreements, including data-protection and privacy laws (such as GDPR, CCPA, and CASL), workplace or performance-monitoring rules where applicable, and the terms of service and API policies of HubSpot, n8n, Slack, and any connected services.
2. **Credential & Secret Hygiene:** Storing API keys, tokens, and webhook URLs securely in dedicated secret managers or credential vaults, rotating credentials periodically, and never committing secrets or unredacted customer/execution data to version control.
3. **Staging & Pre-Production Validation:** Testing thoroughly in a non-production or staging environment with `dryRun` enabled before connecting any workflow to production credentials, live CRM environments, or live alerting channels.

## 5. License Reference

This repository is licensed under the MIT License. See [LICENSE](LICENSE) for full license terms.