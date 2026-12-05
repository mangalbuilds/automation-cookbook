# Shiprocket Example

Example workflow using [`n8n-nodes-shiprocket`](https://www.npmjs.com/package/n8n-nodes-shiprocket) (`v0.1.0` on npm) to check courier serviceability between two PIN codes.

## Setup
1. Install `n8n-nodes-shiprocket` in n8n (**Settings → Community Nodes**).
2. Import [`workflow.json`](./workflow.json) and configure your **Shiprocket API** credential (API User email & password).

## Testing Status
- **JSON validated:** Yes
- **Import tested:** No (no running n8n instance available)
- **Mock execution tested:** No (`n8n-nodes-shiprocket` package itself has 4/4 mocked Jest unit tests passing)
- **Live API tested:** No (not tested due to missing Shiprocket API user credentials)
