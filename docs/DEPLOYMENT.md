# Deployment guide

## Hosting options

| Option | Notes |
|---|---|
| n8n Cloud | Fastest. Set env vars under *Settings → Variables* (use `$vars.*` instead of `$env.*` if on Cloud — do a find/replace across the JSON, or define both). |
| Docker (recommended self-host) | `docker run -d --name n8n --env-file .env -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n` |
| npm | `npx n8n` with variables exported in the shell profile. Not recommended for production. |

Production self-hosting checklist:
- Put n8n behind HTTPS (reverse proxy) — the approval Wait-webhook resume URLs are emailed to approvers and must be reachable + TLS-protected.
- Set `WEBHOOK_URL=https://n8n.yourco.com/` so resume URLs are generated with the public host.
- Set `EXECUTIONS_DATA_PRUNE=true` and a sensible `EXECUTIONS_DATA_MAX_AGE` — Wait nodes keep executions alive for up to 24h each.
- Use queue mode (`EXECUTIONS_MODE=queue` + Redis + workers) once volume exceeds ~200 emails/day.

## Import order

1. Import `05-error-handler.json` first (others reference it).
2. Then `03-notification.json`, `06-escalation-approvals.json`, `02-ai-processing.json`.
3. Then `01-main-intake.json`, `04-reporting-daily.json`, `07-scheduled-analytics.json`, `08-shared-utility-health.json`.
4. Open every **Execute Workflow** node and re-select the target from the dropdown (workflow IDs are generated per instance; names match).
5. Re-link credentials on every node showing a ⚠ (Gmail, Sheets, Slack, Teams, Calendar, Tasks, OpenAI).
6. In workflows 01, 02, 03, 04, 06, 07: *Workflow Settings → Error Workflow* → select **05 - Error Handler Workflow**.

## Activation matrix

| Workflow | Activate? | Why |
|---|---|---|
| 01 Main Intake | ✅ | Gmail polling trigger |
| 02 AI Processing | ❌ | sub-workflow only |
| 03 Notification | ❌ | sub-workflow only |
| 04 Daily Reporting | ✅ | cron |
| 05 Error Handler | ✅ | error trigger must be active |
| 06 Escalation | ❌ | sub-workflow only (Wait webhooks still work) |
| 07 Weekly Analytics | ✅ | cron |
| 08 Utility + Health | ✅ | 15-min health cron |

## Exporting back to GitHub

CLI (self-hosted): `n8n export:workflow --all --separate --output=workflows/` then commit. Or UI: *⋯ → Download* per workflow. Strip credential IDs before committing (`"id": "REPLACE_AFTER_IMPORT"` pattern used in this repo).
