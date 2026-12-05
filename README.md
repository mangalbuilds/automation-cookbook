# Open Automation Cookbook

A curated, open-source collection of practical, reusable, production-oriented **n8n** automation workflows and system patterns.

Designed for developers, automation engineers, and independent builders who want well-documented, real-world automation blueprints without proprietary lock-in or boilerplate.

---

## Workflow Catalog

| Workflow | Category | Description | Status |
| :--- | :--- | :--- | :--- |
| [**Speed-to-Lead Engine**](./lead-routing/speed-to-lead-engine/) | `lead-routing` | Webhook intake, lead validation, deduplication, instant notifications, and CRM synchronization. | `Implemented` |
| **WhatsApp Notifications** | `crm-integrations` | Zero-config WhatsApp alerts using [`n8n-nodes-whatsapp-callmebot`](https://www.npmjs.com/package/n8n-nodes-whatsapp-callmebot). | `Planned` |
| **AI Job Hunter Copilot** | `ai-agents` | Automated job discovery, AI relevance scoring, deduplication, Google Sheets logging, and Telegram alerts. | `Planned` |
| **Global Error Notifier** | `error-handling` | Workflow failure detection, structured error logging, and instant Telegram alerts. | `Planned` |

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
