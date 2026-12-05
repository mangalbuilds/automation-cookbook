# Contributing to Open Automation Cookbook

Thank you for considering contributing to **Open Automation Cookbook**!

## How to Contribute

1. **Fork the repository** and create a new branch from `main` (e.g. `feat/webhook-dedup-workflow`).
2. **Choose the right category folder** (`lead-routing`, `crm-integrations`, `ai-agents`, `error-handling`, `webhook-processing`, `data-processing`, or `scheduled-tasks`).
3. **Create a dedicated subfolder** for your workflow (e.g. `webhook-processing/stripe-signature-verifier/`).
4. **Follow the workflow documentation standard:**
   - `README.md` covering:
     - Problem statement
     - Architecture diagram (Mermaid)
     - Prerequisites & credential setup
     - Setup & testing instructions
     - Sample input and expected output
     - Error handling and limitations
   - Sanitized `.json` n8n workflow file.

## Security & Hygiene Rules (Strict)

- **Never commit real credentials:** No API keys, OAuth tokens, webhook URLs, personal phone numbers, or real client data.
- **Sanitize n8n exports:** Remove `id`, `pinData`, `staticData`, and any hardcoded secrets from exported workflow JSONs.
- **Be honest about status:** Only mark a workflow as tested/validated if you have actually run and verified it.

## Pull Request Checklist

- [ ] Workflow JSON is sanitized and importable in n8n.
- [ ] `README.md` follows the documentation standard.
- [ ] No secrets, tokens, or personal data are present.
- [ ] Root `README.md` catalog is updated if adding a new workflow.
