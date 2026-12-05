# Open Automation Cookbook

A curated, open-source collection of practical, reusable, production-oriented **n8n** automation workflows and system patterns.

Designed for developers, automation engineers, and independent builders who want well-documented, real-world automation blueprints without proprietary lock-in or boilerplate.

---

## Workflow Catalog

| Workflow | Category | Description | Status |
| :--- | :--- | :--- | :--- |
| [**Speed-to-Lead Engine**](./lead-routing/speed-to-lead-engine/) | `lead-routing` | Webhook intake, lead validation, deduplication, instant notifications, and CRM synchronization. | `Implemented` |
| [**WhatsApp Notification**](./crm-integrations/whatsapp-notification/) | `crm-integrations` | Instant WhatsApp alerts using [`n8n-nodes-whatsapp-callmebot`](https://www.npmjs.com/package/n8n-nodes-whatsapp-callmebot). | `Implemented` |
| [**Autonomous Job Hunter**](./ai-agents/autonomous-job-hunter/) | `ai-agents` | Automated job discovery, filtering, and Google Sheets / Trello tracking. | `Implemented` |
| [**Validation & Deduplication**](./webhook-processing/validation-and-deduplication/) | `webhook-processing` | Webhook payload validation and notification routing. | `Implemented` |
| **Global Error Notifier** | `error-handling` | Workflow failure detection, structured error logging, and instant Telegram alerts. | `Planned (Missing)` |
| **Data Cleaning & Normalization** | `data-processing` | Reusable ETL, deduplication, and field normalization patterns. | `Planned (Missing)` |
| **Automated Daily Business Report** | `scheduled-tasks` | Scheduled daily metrics aggregation and digest delivery. | `Planned (Missing)` |

## Community Node Examples

Practical example workflows for our published open-source npm packages:

| Package | Example | npm |
| :--- | :--- | :--- |
| `n8n-nodes-whatsapp-callmebot` | [WhatsApp CallMeBot Example](./community-node-examples/whatsapp-callmebot/) | [npm](https://www.npmjs.com/package/n8n-nodes-whatsapp-callmebot) |
| `n8n-nodes-ashby` | [Ashby ATS Example](./community-node-examples/ashby/) | [npm](https://www.npmjs.com/package/n8n-nodes-ashby) |
| `n8n-nodes-shiprocket` | [Shiprocket Example](./community-node-examples/shiprocket/) | [npm](https://www.npmjs.com/package/n8n-nodes-shiprocket) |
| `n8n-nodes-razorpayx` | [RazorpayX Example](./community-node-examples/razorpayx/) | [npm](https://www.npmjs.com/package/n8n-nodes-razorpayx) |

---

## Repository Structure

```text
automation-cookbook/
├── lead-routing/          # Inbound lead capture, validation, and routing
├── crm-integrations/      # CRM syncs, WhatsApp/SMS/email notifications
├── ai-agents/             # LLM-powered scoring, enrichment, and copilots
├── error-handling/        # Global error catchers, retries, and dead-letter alerts
├── webhook-processing/    # Webhook ingestion, signature checks, and payloads
├── data-processing/       # ETL, deduplication, and data transformation
├── scheduled-tasks/       # Cron-based scrapers, digests, and sync jobs
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
└── README.md
```

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mangalbuilds/automation-cookbook.git
   cd automation-cookbook
   ```
2. **Browse a category** and pick a workflow marked as implemented.
3. **Import the workflow JSON** into your self-hosted or cloud n8n instance (**Workflows → Import from File**).
4. **Configure credentials** in n8n using the workflow's `README.md` prerequisites (never hardcode API keys in JSON files).
5. **Test with sample payloads** before enabling the workflow in production.

---

## Documentation Standards

Every implemented workflow in this repository follows a consistent structure:
- **Problem Statement** — What business or engineering problem it solves.
- **Architecture Diagram** — Visual flow using Mermaid.
- **Prerequisites & Credentials** — Required n8n nodes, external APIs, and credential setup.
- **Importable Workflow JSON** — Sanitized, ready-to-import n8n JSON.
- **Setup & Testing Instructions** — Step-by-step configuration with sample input/output.
- **Error Handling & Limitations** — Known edge cases and failure modes.

---

## Related Open-Source Projects

- **[n8n-nodes-whatsapp-callmebot](https://www.npmjs.com/package/n8n-nodes-whatsapp-callmebot)** — Open-source n8n community node for sending WhatsApp notifications via CallMeBot.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) and [SECURITY.md](./SECURITY.md) before opening a pull request.

## License

This project is licensed under the [MIT License](./LICENSE).
