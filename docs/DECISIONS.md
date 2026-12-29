# Decisions

1. **Read-Only Boundary (Year 1):** CrashLens will never autonomously edit or deploy production code. Developers stay in control.
2. **Privacy-First Redaction:** All PII and secrets must be masked locally before any analysis leaves the machine.
3. **License & Grace-Period Model:** Access is controlled via a license key with an explicit expiry timer and grace-period warnings to support B2B subscriptions cleanly.
