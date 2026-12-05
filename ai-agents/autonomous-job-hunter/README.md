# Autonomous Job Hunter

## Problem Statement
Automate daily job discovery, relevance filtering, and tracking in Google Sheets / Trello so builders don't miss high-signal roles.

## Architecture

```mermaid
flowchart LR
    A[Schedule Trigger] --> B[Search API]
    B --> C[Filter & Score]
    C --> D[Google Sheets / Trello]
```

## Prerequisites & Setup
1. Import [`workflow.json`](./workflow.json) into n8n.
2. Configure your search API key, Google Sheets / Trello credentials, and notification channel.

## Testing Status
- Sanitized template derived from an existing workflow; requires live API credentials to run end-to-end.
