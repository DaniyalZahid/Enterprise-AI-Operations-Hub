# Enterprise AI Operations Hub (n8n)

A production-grade, multi-workflow n8n automation platform that acts as an **AI employee**: it ingests business requests arriving by email, extracts content from attachments (PDF / XLSX / CSV / images / ZIP / text), classifies each request with OpenAI, applies department-specific business rules (HR, IT, Finance, Procurement, Operations, Legal), runs multi-level approvals, schedules meetings, creates tasks, notifies stakeholders on Slack / Teams / Email, and produces daily KPI dashboards plus a weekly GPT-written executive summary.

**137 nodes across 8 modular workflows**, connected with `Execute Workflow` calls, backed by a normalized Google Sheets database, with enterprise error handling, audit logging, health monitoring and duplicate detection.

## Workflows

| # | File | Workflow | Trigger |
|---|------|----------|---------|
| 1 | `workflows/01-main-intake.json` | Main Intake | Gmail Trigger (polls every minute) |
| 2 | `workflows/02-ai-processing.json` | AI Processing | Called by Intake |
| 3 | `workflows/03-notification.json` | Notification | Called by AI Processing / Escalation |
| 4 | `workflows/04-reporting-daily.json` | Daily Reporting | Cron `0 7 * * 1-5` |
| 5 | `workflows/05-error-handler.json` | Error Handler | Error Trigger + direct calls |
| 6 | `workflows/06-escalation-approvals.json` | Escalation & Approvals | Called by AI Processing |
| 7 | `workflows/07-scheduled-analytics.json` | Weekly Analytics | Cron `0 16 * * 5` (Friday) |
| 8 | `workflows/08-shared-utility-health.json` | Shared Utility + Health Monitor | Called by any workflow + 15-min cron |

## Architecture

```mermaid
flowchart LR
    G[Gmail Inbox] --> W1[01 Main Intake]
    W1 -->|dedup, extract, register| W2[02 AI Processing]
    W2 -->|classify + route| W6[06 Escalation / Approvals]
    W2 --> CAL[Google Calendar]
    W2 --> TSK[Google Tasks]
    W2 --> W3[03 Notification]
    W6 --> W3
    W3 --> SL[Slack]
    W3 --> MT[MS Teams]
    W3 --> EM[HTML Email]
    CRON1[Daily 07:00] --> W4[04 Reporting]
    CRON2[Friday 16:00] --> W7[07 Weekly Analytics]
    CRON3[Every 15 min] --> W8[08 Health Monitor]
    W1 & W2 & W3 & W4 & W6 & W7 -. on error .-> W5[05 Error Handler]
    W1 & W2 & W3 & W4 & W5 & W6 & W7 --> DB[(Google Sheets DB)]
    W4 & W7 --> EXEC[Executive Email]
    W5 & W8 --> ALERT[Slack Alerts + Admin Email]
```

## Quick start

1. **Create the Google Sheet database** — one spreadsheet with tabs: `Requests`, `Users`, `Departments`, `AuditLogs`, `Errors`, `Analytics`, `Approvals`, `Tasks`. Header rows are listed in `config/sheets-schema.md`.
2. **Set environment variables** on your n8n host — copy `config/.env.example` and fill in real values.
3. **Create credentials in n8n** — see `docs/CREDENTIALS.md` (Gmail, Google Sheets, Calendar, Tasks, Slack, Teams, OpenAI — all OAuth2 except OpenAI).
4. **Import workflows** — n8n → *Workflows → Import from File*, in order `01 → 08`. Re-link credentials on each node showing a warning (import intentionally ships without credential IDs).
5. **Re-select sub-workflow references** — open each `Execute Workflow` node and pick the imported workflow from the list (IDs are instance-specific).
6. **Set the Error Workflow** — in workflows 01–04, 06, 07: *Settings → Error Workflow → "05 - Error Handler Workflow"*.
7. **Activate** workflows 01, 04, 05, 07, 08. Workflows 02, 03, 06 stay inactive-callable (sub-workflows).
8. **Test** with the payloads in `tests/payloads/` — see `docs/TESTING.md`.

## Repository layout

```
enterprise-ai-ops-hub/
├── README.md
├── workflows/                  # importable n8n JSON, one file per workflow
│   ├── 01-main-intake.json
│   ├── 02-ai-processing.json
│   ├── 03-notification.json
│   ├── 04-reporting-daily.json
│   ├── 05-error-handler.json
│   ├── 06-escalation-approvals.json
│   ├── 07-scheduled-analytics.json
│   └── 08-shared-utility-health.json
├── config/
│   ├── .env.example            # every environment variable, documented
│   └── sheets-schema.md        # normalized Google Sheets database design
├── docs/
│   ├── DEPLOYMENT.md           # hosting, import/export, activation order
│   ├── CREDENTIALS.md          # per-service OAuth2 setup
│   ├── TESTING.md              # test payloads and expected outputs
│   ├── TROUBLESHOOTING.md
│   ├── LIMITATIONS.md          # known limitations + future improvements
│   ├── word/
│   │   └── Enterprise-AI-Ops-Hub-Workflow-Guide.docx
│   └── diagrams/
│       └── architecture.mermaid
└── tests/
    └── payloads/               # sample inputs per workflow
```

## Design principles

- **Modularity** — 8 single-responsibility workflows glued with `Execute Workflow`; templates, business rules and approver maps live in one node each so they can be changed without touching the graph.
- **Idempotency** — SHA-256 request hashing over `messageId|threadId|sender` plus a Sheets lookup stops duplicate processing before any cost is incurred.
- **Resilience** — every external call carries `retryOnFail` (3 tries, backoff); AI JSON output is schema-validated with one strict re-prompt; residual failures route to the Error Handler which logs, classifies severity and alerts.
- **Observability** — audit records (workflow, node, timestamp, duration, status, retry count) written by every workflow; a 15-minute health monitor detects error bursts, credential failures and slow executions.
- **Security** — no hardcoded secrets; all IDs, emails and channels come from `$env.*`; OAuth2 everywhere; a `maskPII` utility redacts emails, phone numbers, card numbers and IBANs before logging.

## License / usage

Internal automation template. Review the AI prompts, SLA tables and approval chains against your own policies before production use.
