# Security Policy

## Reporting a Vulnerability

If you discover a security issue, exposed credential, or unsafe pattern in any workflow or script in this repository, please **do not** open a public issue with sensitive details.

Instead, report it privately by emailing:
- **Email:** `mangal@usevance.com`

Please include:
- A description of the issue and the affected file(s).
- Steps to reproduce or remediate.

## Repository Security Guidelines

- All workflows in this repository must use **n8n Credentials** or **environment variables** — never hardcoded secrets.
- Sample payloads must use synthetic/placeholder data only (e.g., `example.com`, `+10000000000`).
