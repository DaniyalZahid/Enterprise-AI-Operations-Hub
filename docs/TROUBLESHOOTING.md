# Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Execute Workflow node: "workflow not found" | Instance-specific IDs not re-selected after import | Open the node, re-pick the target workflow from the dropdown |
| `$env.AIOPS_*` resolves empty | Variable not set on host / using n8n Cloud | Self-host: restart n8n after adding env vars. Cloud: define under Variables and replace `$env.` with `$vars.` |
| Sheets append writes to wrong columns | Header row edited or reordered | `autoMapInputData` matches JSON keys to headers — restore headers exactly per `config/sheets-schema.md` |
| Classification always fails validation | Model without `json_object` support | Set `AIOPS_OPENAI_MODEL` to a JSON-mode model (gpt-4o, gpt-4o-mini) |
| Approval buttons 404 | `WEBHOOK_URL` not set / n8n not publicly reachable | Set `WEBHOOK_URL=https://your-host/` and expose via HTTPS |
| Approval always times out instantly | Execution pruning deleted the waiting execution | Raise `EXECUTIONS_DATA_MAX_AGE` above the 24h wait window |
| Gmail trigger fires on old mail | Query too broad | Tighten `AIOPS_GMAIL_QUERY` (e.g. `is:unread to:requests@...`), mark backlog as read |
| Slack "channel_not_found" | Bot not invited / wrong channel ID | Invite the app to each `AIOPS_SLACK_*` channel; use IDs (C0…) not names |
| 429 from OpenAI under load | Burst of parallel intakes | Retries with backoff are already enabled; for sustained volume enable queue mode and add a Wait via the Shared Utility `rateLimit` op before the classify node |
| OCR node fails on large images | Base64 body exceeds request limits | Downscale attachments upstream or raise `N8N_PAYLOAD_SIZE_MAX` |
| Duplicate detection misses forwarded copies | Different messageId/sender | Extend the hash input in "Request Hash (SHA256)" to include a normalized subject, or add attachment-hash matching |
