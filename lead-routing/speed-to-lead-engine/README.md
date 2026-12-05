# Speed-to-Lead Engine

## Problem Statement

Inbound leads from web forms and paid ads decay rapidly when sales teams rely on manual CRM checks or delayed email digests. This workflow captures inbound lead webhooks, normalizes and validates contact fields, deduplicates by email in Google Sheets, and dispatches an instant Telegram alert to the sales rep.

## Architecture

```mermaid
flowchart LR
    A[POST /webhook/speed-to-lead] --> B[Normalize Lead]
    B --> C{Valid Contact?}
    C -- No --> D[Respond 400 Invalid]
    C -- Yes --> E[Upsert in Google Sheets]
    E --> F[Send Telegram Rep Alert]
    F --> G[Respond 200 OK]
```

## Prerequisites & Credentials

1. **n8n** (self-hosted or cloud)
2. **Google Sheets OAuth2** credential (with access to a sheet containing a `Leads` tab and columns: `email`, `name`, `phone`, `source`, `received_at`)
3. **Telegram Bot API** credential + target `chatId`

## Setup Instructions

1. Import [`workflow.json`](./workflow.json) into n8n (**Workflows → Import from File**).
2. Open **Upsert Lead in Google Sheets** and replace `YOUR_GOOGLE_SHEET_ID` with your Google Sheet ID, then select your Google Sheets credential.
3. Open **Send Telegram Rep Alert**, replace `YOUR_TELEGRAM_CHAT_ID` with your Telegram chat/group ID, and select your Telegram credential.
4. Activate the workflow.

## Testing Instructions

Send a synthetic test payload to your n8n webhook URL:

```bash
curl -X POST https://your-n8n-domain.example.com/webhook/speed-to-lead \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Alex Rivera",
    "email": "alex.rivera@example.com",
    "phone": "+10000000000",
    "source": "landing-page"
  }'
```

**Expected Output (`200 OK`):**
```json
{ "status": "accepted", "email": "alex.rivera@example.com" }
```

## Error Handling & Limitations

- Requests missing both `email` and `phone` are rejected with HTTP `400`.
- Deduplication uses `appendOrUpdate` matched on `email`; leads with only a `phone` number will append as new rows.
- For high-volume production traffic, pair this workflow with a global error workflow (see `error-handling/`).
