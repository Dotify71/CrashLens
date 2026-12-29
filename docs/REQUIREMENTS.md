# Requirements

## Functional Requirements

### FR-1: Log & Stack-Trace Ingestion
- Accept crash logs and stack traces via local file path, standard input (`stdin`), or a lightweight local runner.
- Support common error formats (JSON logs, plain text stack traces, HTTP/API error dumps).

### FR-2: Automatic PII & Secret Masking
- Scan all ingested logs before analysis and redact sensitive data: API keys, bearer tokens, passwords, database connection strings, emails, and phone numbers.
- Replace redacted values with deterministic placeholders (e.g., `[REDACTED_API_KEY]`, `[REDACTED_EMAIL]`).

### FR-3: 30-Second Root-Cause Report
- Produce a structured report containing:
  - **What broke:** Plain-English summary of the error.
  - **Why it broke:** Likely root cause based on the stack trace and surrounding log context.
  - **Where it broke:** Exact file path and line number (when present in the trace).
  - **Suggested fix:** Actionable next steps for the developer to review and apply manually.

### FR-4: License Key & Grace-Period Timer
- Enforce subscription access using a license key with an expiration timestamp.
- Support three states: **Active**, **Grace Period** (configurable extra days with renewal warning/call-to-action), and **Expired** (service locked until renewed).

## Non-Functional Requirements

- **NFR-1 (Strictly Read-Only):** CrashLens must never modify, commit, or execute production code.
- **NFR-2 (Privacy-First):** No unmasked PII or secrets may leave the user's machine or server.
- **NFR-3 (Speed):** Root-cause report generation must complete in under 30 seconds for standard crash logs.
- **NFR-4 (Simplicity):** Setup for a new project must take under 5 minutes.

## Acceptance Criteria

- [ ] 100% of test secrets, tokens, and emails are masked before any external/AI analysis call.
- [ ] A developer can run CrashLens on a sample crash log and get a readable root-cause report in < 30 seconds.
- [ ] Expired licenses cleanly block analysis after the grace period ends and show a clear renewal message.
