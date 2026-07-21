# Known limitations & future improvements

## Known limitations
1. **Google Sheets as database** — no transactions, ~10M-cell ceiling, race conditions possible under heavy parallel writes. Fine to ~500 requests/day; migrate to PostgreSQL beyond that (schema is migration-ready, see `config/sheets-schema.md`).
2. **DOCX extraction** — n8n's Extract From File has no native DOCX operation; DOCX falls through to the text fallback, which yields imperfect text. Production fix: add a conversion step (Gotenberg/ConvertAPI HTTP node) on the docx branch.
3. **ZIP handling** is one level deep — nested archives inside a ZIP are not re-expanded.
4. **OCR via GPT-4o vision** is accurate but not a certified OCR engine; for compliance-grade OCR swap the node for Google Cloud Vision or Azure Document Intelligence.
5. **Approval links are unauthenticated resume URLs** — anyone with the link can click Approve. Mitigate with the unguessable suffix (already applied), HTTPS, and short wait windows; a production hardening step is fronting the resume URL with an SSO-protected form.
6. **24h Wait executions** hold state on the instance; very high approval volume needs queue mode and generous execution retention.
7. **Timezone** is fixed to Asia/Karachi in workflow settings — adjust per deployment.
8. **completedAt** is not set automatically; closing a request currently requires a manual sheet update or an additional "closure" workflow.

## Future improvements
- PostgreSQL + Prisma-style migrations replacing Sheets; Airtable as a mid-step
- Microsoft Planner branch alongside Google Tasks (env-switched)
- Discord notification branch (optional in spec — trivially added in WF3's channel switch)
- Vector-store memory of past resolutions so the AI can propose answers, not just routing
- Per-department fine-tuned prompts and few-shot examples pulled from the Departments sheet
- SLA-breach predictor in the weekly analytics
- Human-in-the-loop UI (n8n Forms) for low-confidence classifications (< 0.6)
