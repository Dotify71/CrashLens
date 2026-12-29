# Roadmap

## Year 1: Month-by-Month Execution & Testing Plan

### Month 1: Core Log Parser & PII Masking
- **What to do:** Build the log/stack-trace ingestion module and the automatic PII/secret scrubber.
- **Tests to perform:**
  - Unit tests for parsing JSON and plain-text stack traces.
  - Security test: run 20 sample logs containing fake API keys, JWTs, passwords, and emails; verify 100% are redacted.

### Month 2: 30-Second Root-Cause Engine
- **What to do:** Connect the masked log output to the root-cause report generator (what broke, why, file/line, suggested fix).
- **Tests to perform:**
  - Benchmark on 10 real or reproduced bugs from your own projects.
  - Verify each report is generated in < 30 seconds and accurately identifies the root cause.

### Month 3: CLI / Local Runner & Dogfooding
- **What to do:** Package the tool as a simple CLI/local runner with a 5-minute setup. Use it on your own apps.
- **Tests to perform:**
  - Usability test with 5 developer friends/classmates: measure setup time (< 5 min) and time-to-fix compared to their normal workflow.

### Month 4: License Timer & Billing Gate
- **What to do:** Implement license key validation, expiry countdown, grace-period warnings, and service lock when expired.
- **Tests to perform:**
  - Integration tests for all 3 states: Active, Grace Period (warning shown, analysis works), and Expired (analysis blocked, renewal prompt shown).

### Month 5-6: Web Dashboard & Team Sharing
- **What to do:** Build a simple web dashboard to view past crash reports, search incident history, and manage license keys.
- **Tests to perform:**
  - End-to-end test: ingest a crash -> mask PII -> generate report -> view and share in the web dashboard.

### Month 7-9: Beta Launch & First Paying Users
- **What to do:** Onboard 5-10 small teams/startups (e.g., local Bangalore agencies/startups). Collect feedback and fix edge cases.
- **Tests to perform:**
  - Track weekly active usage, crash-to-fix time saved, and first paid conversions.

### Month 10-12: Year 1 Polish & Year 2 Prep
- **What to do:** Add multi-language log support, improve accuracy based on beta feedback, and prepare Git-commit correlation.
- **Tests to perform:**
  - Regression test suite across all supported log formats before Year 2 rollout.

---

## Years 2-4: Long-Term Vision

- **Year 2 (Prevent & Context):** Git-commit & deploy correlation, regression memory ("never fix twice"), and pre-prod PR risk checks.
- **Year 3 (Deep Team Integration & Trust Layer):** Automated Slack/Teams incident rooms, human-approved patch PRs (with confidence score + test case), and SOC2-friendly audit logs.
- **Year 4 (System Health Brain):** Predictive anomaly detection, cloud/token cost optimization, and self-hosted enterprise Docker tier (₹25,000-₹1,00,000+/month).
