# Google Sheets database schema

One spreadsheet (`AIOPS_SHEET_ID`) with eight tabs. Row 1 of every tab must contain the headers below **exactly** — all workflows use `autoMapInputData`, which matches JSON keys to header names.

## Requests (primary table)
| Column | Type | Notes |
|---|---|---|
| requestId | string | `REQ-YYYYMMDD-XXXXXXXX` — primary key |
| requestHash | string | SHA-256 of `messageId|threadId|sender` — dedup key |
| messageId | string | Gmail message id |
| threadId | string | Gmail thread id |
| subject | string | |
| sender | string | requester email (FK → Users.email) |
| cc | string | semicolon-separated |
| receivedAt | ISO datetime | |
| attachmentCount | number | |
| fullContent | string | email body + extracted attachment text |
| department | enum | HR / IT / Finance / Procurement / Operations / Legal (FK → Departments) |
| category | string | |
| priority | enum | P1–P4 |
| urgency | enum | immediate / high / normal / low |
| sentiment | enum | positive / neutral / negative / frustrated |
| requiredAction | string | |
| summary | string | AI summary ≤ 60 words |
| entities | JSON string | people / dates / amounts / systems / vendors |
| requestedApprovals | JSON string | |
| estimatedEffortHours | number | |
| suggestedOwner | string | AI suggestion |
| assignedOwner | string | after business rules |
| aiConfidence | number 0–1 | |
| slaHours | number | from rule engine |
| dueDate | ISO datetime | receivedAt + slaHours |
| needsApproval | boolean | |
| approvalChain | JSON string | e.g. `["manager","director"]` |
| scheduleMeeting | boolean | |
| detectedAmount | number | Finance rules only |
| ruleSet | string | e.g. `FIN-v1` |
| status | enum | received / classified / routed / approved / rejected / escalated / completed |
| completedAt | ISO datetime | set manually or by future workflow |

## Users
| email | name | department | managerEmail | role | slackId | active |

## Departments
| deptId | name | headEmail | slackChannel | defaultSlaHours | escalationEmail |

## AuditLogs
| workflow | node | timestamp | durationMs | input | status | retryCount | executionId |

## Errors
| errorId | timestamp | sourceWorkflow | failedNode | errorMessage | executionUrl | requestId | retryCount | severity | raw |

## Analytics
| reportDate / weekEnding | received24h | totalRequests | completed | pending | escalated | avgProcessingHours | avgAiConfidence | byDepartment | topCategories | overdueCount | errorCount | lowConfidence |

## Approvals
| approvalId | requestId | level | currentRole | currentApprover | status | reminders | decision | approvedAt | rejectedAt |

## Tasks
| taskId | requestId | title | owner | dueDate | priority | status | createdAt |

> **Migration path:** the schema is deliberately flat and keyed so it can be lifted into PostgreSQL or Airtable later — swap the Google Sheets nodes for Postgres nodes; the column mapping carries over unchanged.
