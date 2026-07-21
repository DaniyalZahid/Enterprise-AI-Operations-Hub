# Credential setup guide

Create these in n8n under *Credentials → New*. Names below match what the workflows expect (any name works — you re-link on import — but keeping these names keeps the JSON self-documenting).

## 1. Gmail OAuth2 (`Gmail OAuth2`)
Google Cloud Console → new project → enable **Gmail API** → OAuth consent screen (Internal) → OAuth client (Web) → redirect URI from the n8n credential dialog → paste Client ID/Secret → Connect. Scopes: modify + send. Used by: intake trigger, notification emails, approval emails, reports.

## 2. Google Sheets OAuth2 (`Google Sheets OAuth2`)
Same project → enable **Google Sheets API** + **Google Drive API** → reuse the OAuth client → new n8n credential of type Google Sheets OAuth2.

## 3. Google Calendar OAuth2 (`Google Calendar OAuth2`)
Enable **Google Calendar API**. Meet links are generated via the conference-data option on event creation.

## 4. Google Tasks OAuth2 (`Google Tasks OAuth2`)
Enable **Google Tasks API**.

## 5. Slack OAuth2 (`Slack OAuth2`)
api.slack.com → Create App → OAuth scopes: `chat:write`, `chat:write.public`, `channels:read` → install to workspace → use n8n's Slack OAuth2 credential flow. Invite the bot to the three channels referenced by `AIOPS_SLACK_*`.

## 6. Microsoft Teams OAuth2 (`Microsoft Teams OAuth2`)
Azure Portal → App registration → delegated Graph permissions: `Chat.ReadWrite`, `ChannelMessage.Send`, `offline_access` → redirect URI from n8n → Client ID/Secret into the n8n Teams credential.

## 7. OpenAI API (`OpenAI API`)
platform.openai.com → API key → n8n credential type **OpenAI**. All OpenAI calls in this project are HTTP Request nodes using `predefinedCredentialType: openAiApi`, so the key is injected by n8n and never appears in the workflow JSON.

## Security rules
- Secrets live only in n8n's encrypted credential store or host env vars — never in nodes, never in Git.
- All Google/Microsoft/Slack access is OAuth2 with refresh tokens; no long-lived API keys except OpenAI.
- The audit logger truncates inputs to 5 KB and the `maskPII` utility redacts emails/phones/cards/IBANs before anything is persisted to logs.
