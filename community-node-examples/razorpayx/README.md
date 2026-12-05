# RazorpayX Example (Test Mode)

Example workflow using [`n8n-nodes-razorpayx`](https://www.npmjs.com/package/n8n-nodes-razorpayx) (`v0.1.0` on npm) to initiate a payout with a mandatory `X-Payout-Idempotency` key.

## Financial Safety
- Always use **Test** mode (`rzp_test_...`) during development.
- Replace `accountNumber`, `fundAccountId`, and `idempotencyKey` with your sandbox values.
- Never treat payout initiation (`queued` / `processing`) as final settlement.

## Testing Status
- **JSON validated:** Yes
- **Import tested:** No (no running n8n instance available)
- **Mock execution tested:** No (`n8n-nodes-razorpayx` package itself has 4/4 mocked Jest unit tests passing)
- **Live API tested:** No (not tested due to missing RazorpayX sandbox credentials)
