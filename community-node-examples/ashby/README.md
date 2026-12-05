# Ashby ATS Example

Example workflow using [`n8n-nodes-ashby`](https://www.npmjs.com/package/n8n-nodes-ashby) (`v0.1.0` on npm) to fetch listed public job postings from Ashby.

## Setup
1. Install `n8n-nodes-ashby` in n8n (**Settings → Community Nodes**).
2. Import [`workflow.json`](./workflow.json) and configure your **Ashby API** credential.

## Testing Status
- **JSON validated:** Yes
- **Import tested:** No (no running n8n instance available)
- **Mock execution tested:** No (`n8n-nodes-ashby` package itself has 6/6 mocked Jest unit tests passing)
- **Live API tested:** No (not tested due to missing Ashby API key)
