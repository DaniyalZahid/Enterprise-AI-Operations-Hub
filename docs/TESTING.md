# Testing guide

## Strategy
Test bottom-up: utilities → error handler → notification → escalation → AI processing → intake. Sub-workflows can be run manually: open the workflow, pin the sample payload onto the `Execute Workflow Trigger` node (right-click → *Pin data*), then *Test workflow*.

## 1. Shared Utility (`08`)
Pin `tests/payloads/utility-mask-pii.json` → run. Expected: `payload` returned with `[EMAIL]`, `[PHONE]`, `[CARD]` substitutions and `ok: true`.

## 2. Error Handler (`05`)
Pin `tests/payloads/error-direct-call.json` on **When Called Directly** → run. Expected: one new row in `Errors`, one in `AuditLogs`, a Slack message in the ops channel (severity `error` → non-critical path). Change the message to contain `401 credential` and re-run → severity `critical`, Slack alert + admin email.

## 3. Notification (`03`)
Pin `tests/payloads/notification-routed.json` → run. Expected: Slack post, Teams message, HTML email to the sender address, audit row. Set `notifyChannel` to `email` to exercise single-channel routing.

## 4. Escalation (`06`)
Pin `tests/payloads/approval-request.json` → run. Expected: `Approvals` row status pending, approval email with Approve/Reject buttons. Click **Approve** → chain advances (two-level chain) → second email → approve again → `Requests.status = approved`, notification fired. Re-run and wait 24h (or temporarily lower the Wait limit to 1 minute) to test reminder → escalation.

## 5. AI Processing (`02`)
Pin `tests/payloads/ai-processing-input.json` → run. Expected output per stage:
- Classify → valid JSON with all 12 keys; `department: "Finance"`, `priority` P2/P3, confidence > 0.7
- Finance Rules → `approvalChain` includes `finance` (amount 15,400 > 10,000 adds `director`)
- Sheets `Requests` row updated to `status: routed` with `dueDate`
- Approval sub-workflow called; task created; notification sent

## 6. Main Intake (`01`) — end-to-end
Send an email matching `AIOPS_GMAIL_QUERY` to the intake mailbox, e.g. the text in `tests/payloads/e2e-email-body.txt`, with `tests/payloads/sample-invoice.csv` attached. Expected within ~1 minute:
1. `Requests` row created (status received → classified → routed)
2. attachment text present inside `fullContent`
3. Slack ops notification + confirmation email to sender
4. `AuditLogs` rows from workflows 01, 02, 03
Send the **same email again** → duplicate path: Slack "duplicate ignored", no new Requests row.

## 7. Reporting (`04`) & Analytics (`07`)
Run manually (*Test workflow*). Expected: Analytics row appended, HTML dashboard email received, Slack digest posted. With an empty Requests sheet the KPI node degrades to zeros — no crash.

## 8. Health monitor (`08`)
Insert 5+ fake rows into `Errors` with current timestamps → run the schedule branch manually → Slack health alert listing "Error burst".
