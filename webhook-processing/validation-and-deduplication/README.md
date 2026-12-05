# Webhook Validation and Deduplication

## Problem Statement
Protect downstream CRM and notification pipelines from malformed or duplicate webhook payloads.

## Architecture

```mermaid
flowchart LR
    A[POST Webhook] --> B[Validate & Normalize]
    B --> C{Valid Payload?}
    C -- Yes --> D[Notify & Respond 200]
    C -- No --> E[Respond 400]
```

## Prerequisites & Setup
1. Import [`workflow.json`](./workflow.json) into n8n.
2. Configure your notification credential (e.g., Telegram) and activate the webhook.

## Testing Status
- Sanitized template; test with synthetic `curl` payloads before enabling in production.
