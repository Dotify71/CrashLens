# Architecture

## Core Pipeline (Year 1 MVP)

```
[Log File / stdin]
       |
       v
1. Log Ingestion (JSON & plain-text stack trace parser)
       |
       v
2. PII & Secret Scrubber (local regex/pattern redaction)
       |
       v
3. License & Grace-Period Gate (Active / Grace Period / Expired)
       |
       v
4. Root-Cause Engine (30-second report from masked logs)
       |
       v
5. Report Output (Terminal summary: What, Why, Where, Suggested Fix)
```

## Key Design Boundaries

- **Read-Only:** The pipeline never writes to or modifies the user's application source code.
- **Local-First Redaction:** Step 2 runs 100% locally before any network call in Step 4.
- **Fail-Closed Privacy:** If the scrubber encounters an unparseable or suspiciously raw secret block, it redacts conservatively.
