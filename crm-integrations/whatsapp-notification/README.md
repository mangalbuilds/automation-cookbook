# WhatsApp Notification (CallMeBot)

## Problem Statement
Send instant, zero-config WhatsApp lead alerts when a new inbound webhook arrives, using [`n8n-nodes-whatsapp-callmebot`](https://www.npmjs.com/package/n8n-nodes-whatsapp-callmebot).

## Architecture

```mermaid
flowchart LR
    A[Inbound Webhook] --> B[CallMeBot WhatsApp Node]
    B --> C[Instant WhatsApp Alert]
```

## Canonical Workflow

This category shares the canonical workflow located at:
- [`community-node-examples/whatsapp-callmebot/workflow.json`](../../community-node-examples/whatsapp-callmebot/workflow.json)

## Prerequisites & Setup
1. Install `n8n-nodes-whatsapp-callmebot` in n8n (**Settings → Community Nodes**).
2. Import [`../../community-node-examples/whatsapp-callmebot/workflow.json`](../../community-node-examples/whatsapp-callmebot/workflow.json) and configure your CallMeBot API key and recipient phone number.

## Testing Status
- **JSON validated:** Yes
- **Import tested:** No (no running n8n instance available)
- **Mock execution tested:** No
- **Live API tested:** No (not tested due to missing CallMeBot API key)
